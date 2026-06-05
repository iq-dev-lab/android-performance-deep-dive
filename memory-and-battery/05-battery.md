# 배터리 — wakelock, Doze, WorkManager

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `PowerManager.WakeLock` 1초 점유가 정확히 무엇을 막고, 어떤 전력 비용을 만드는가?
- Doze 모드와 App Standby Buckets는 어떤 단계로 앱의 백그라운드 작업을 제한하는가?
- `AlarmManager.setExact`, `JobScheduler`, `WorkManager`는 정확히 어떤 보장이 다른가?
- `WorkManager`의 constraints(charging, network, idle)는 시스템에서 어떻게 처리되는가?
- Battery Historian으로 어떤 통계를 어떻게 읽고, 누가 wakelock을 잡았는지 어떻게 찾는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 백그라운드 앱이 배터리를 먹는다

```kotlin
// 10년 전 흔했던 패턴 — 5초마다 서버 폴링
class NewsService : Service() {
    private val handler = Handler(Looper.getMainLooper())

    override fun onCreate() {
        super.onCreate()
        val wakeLock = (getSystemService(POWER_SERVICE) as PowerManager)
            .newWakeLock(PARTIAL_WAKE_LOCK, "News:Polling")
        wakeLock.acquire()  // ⚠️ 영구 점유 — 화면 꺼져도 CPU 켜짐

        val task = object : Runnable {
            override fun run() {
                fetchNews()  // 네트워크 호출 (모뎀 깨움)
                handler.postDelayed(this, 5_000)
            }
        }
        handler.post(task)
    }
}

// 이 서비스의 비용:
// - CPU 항상 깨어있음 (PARTIAL_WAKE_LOCK)
// - 5초마다 모뎀이 high-power 상태로 (~150~200mW per request)
// - 결과: 야간 8시간 방치 → ~30%+ 배터리 소모
// - Play Store 리뷰: "이 앱 깔면 배터리 다 닳음"
```

```
배터리 소모의 진짜 원인은 보통 "CPU 점유 시간"보다 "wakeup 횟수":
  Suspend → Active 전환 자체에 비용 (PMIC 안정화, 캐시 워밍업 등)
  잦은 wakeup = 짧은 active period의 누적
  → 결과적으로 평균 power 가 일정 active power 수준

도즈와 App Standby는 이 문제에 대한 시스템의 대응:
  앱이 백그라운드에 가면 wakeup, network, alarm 등을 강제 제한
  → 개발자가 "배터리 의식적" 코드를 안 짜도 시스템이 강제
```

---

## 😱 잘못된 이해

### Before: "WakeLock 잡으면 작업이 안정적으로 완료된다"

```kotlin
// ❌ 잘못된 이해
fun uploadInBackground() {
    wakeLock.acquire()
    try {
        api.upload(largeFile)  // 30초 소요
    } finally {
        wakeLock.release()
    }
}

// ✅ 실제:
// - WakeLock은 CPU만 깨움 — Doze 모드는 여전히 네트워크/AlarmManager 차단
// - Doze 진입 후 wakelock 점유는 시스템에 보고되며 "악성 앱"으로 분류 위험
// - Android 9.0+ : 백그라운드 wakelock은 자동 release 됨 (1분 후)
// - 진짜 안정적 완료가 필요하면 → ForegroundService 또는 WorkManager
```

### Before: "AlarmManager.setExact 쓰면 정확히 그 시간에 깬다"

```kotlin
// ❌ "5분 후 정확히 실행" 의도
alarmManager.setExact(RTC_WAKEUP, System.currentTimeMillis() + 5*60_000, pi)

// ✅ 실제:
// - Doze 모드 진입 후엔 maintenance window 까지 알람 연기됨
// - "Exact" 의 보장은 깨어있는 상태에서만 ms 단위 정확
// - 백그라운드에서 정확한 실행이 필요하면 `setExactAndAllowWhileIdle`
//   그러나 이 API는 분당 1회 제한 (시스템이 카운팅)
// - 추천: WorkManager + setRequiresDeviceIdle(false)
//        또는 정말 시간 critical 하면 ForegroundService
```

---

## ✨ 올바른 이해와 패턴

### After: WorkManager에 작업 위임

```kotlin
class SyncWorker(ctx: Context, params: WorkerParameters) : CoroutineWorker(ctx, params) {
    override suspend fun doWork(): Result {
        return try {
            repo.syncAll()
            Result.success()
        } catch (e: IOException) {
            Result.retry()  // 지수 백오프
        } catch (e: Exception) {
            Result.failure()
        }
    }
}

// 등록 — 배터리 친화적 제약
val request = PeriodicWorkRequestBuilder<SyncWorker>(15, TimeUnit.MINUTES)
    .setConstraints(
        Constraints.Builder()
            .setRequiredNetworkType(NetworkType.UNMETERED)  // Wi-Fi 만
            .setRequiresBatteryNotLow(true)                 // 배터리 낮으면 패스
            .setRequiresCharging(false)                     // 충전 중 아니어도 OK
            .setRequiresDeviceIdle(false)                   // idle 아니어도 OK
            .build()
    )
    .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
    .build()

WorkManager.getInstance(context)
    .enqueueUniquePeriodicWork("sync", ExistingPeriodicWorkPolicy.KEEP, request)
```

```
WorkManager는 시스템과 협상한다:
  - 제약 충족될 때까지 대기
  - Doze 모드 중에는 maintenance window 까지 연기
  - 디바이스 재부팅에도 살아남음 (DB에 영속)
  - 백오프 정책으로 실패 시 재시도
  - 내부적으로 JobScheduler(API 23+) 또는 AlarmManager 사용
```

### After: ForegroundService는 진짜 필요한 경우만

```kotlin
// 음악 재생, 실시간 위치 추적, 사용자가 보는 다운로드 — 적합
class MusicService : Service() {
    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        startForeground(NOTIF_ID, buildNotification())  // 사용자에게 보임
        player.play()
        return START_STICKY
    }
}

// Android 10+ 부터 ForegroundService 시작 시 사용 권한 검증 강화
// Android 14+ 부터 foregroundServiceType 명시 필수 (camera, location, media 등)
```

핵심 원칙: **"가능하면 WorkManager, 사용자에게 보여야 하면 ForegroundService, 그 외엔 시작하지 마라"**.

---

## 🔬 내부 동작 원리

### 1. WakeLock 의 정확한 의미

```
PARTIAL_WAKE_LOCK     CPU 만 깨움. 화면, 키보드 OFF 가능
SCREEN_DIM_WAKE_LOCK  CPU + 화면 어두운 상태로 ON
SCREEN_BRIGHT_WAKE_LOCK  CPU + 화면 밝게 ON
FULL_WAKE_LOCK        CPU + 화면 + 키보드 (deprecated)
PROXIMITY_SCREEN_OFF_WAKE_LOCK  근접 센서 기반 (통화 앱용)

내부 동작:
  PowerManagerService 가 wakelock 카운터 관리
  - 어떤 앱이 어떤 reason 으로 잡았는지 기록
  - 0이 되면 비로소 시스템 suspend 가능
  - Linux 커널의 epoll_wait 가 wakelock 신호 따라 idle 진입

배터리 비용:
  CPU idle (suspend) = ~5mW
  CPU active (wakelock 잡힘) = 50~150mW (코어 frequency 따라)
  → wakelock 1시간 = 약 100mWh = 한국 일반 폰 배터리의 ~2%
```

### 2. Doze 모드의 단계

```
사용자가 화면 끄고 폰 두고 가면:

[Phase 1: Pre-Doze] ~30분
  화면 OFF, 충전 안 함, 움직임 없음
  → AlarmManager.setAndAllowWhileIdle 만 동작
  → WorkManager 정상 동작

[Phase 2: Idle Maintenance Window 모드 진입] ~1시간 후
  앱의 백그라운드 작업 모두 정지:
    - Wakelock 무시 (PARTIAL은 살아있지만 잡히지 않은 것과 같음)
    - 네트워크 액세스 차단
    - JobScheduler / WorkManager 작업 연기
    - AlarmManager 작업 maintenance window 까지 대기
    - GPS / Wi-Fi 스캔 차단

[Phase 3: Maintenance Window]
  주기적으로 ~1분 깨어남 (간격은 시간이 지날수록 길어짐 — 1시간 → 2시간 → 4시간)
  이 동안 보류된 작업들이 batch 로 실행됨
  실행 후 다시 doze

[Phase 4: Light Doze] (Android 7.0+)
  화면 OFF + 충전 안 함만 충족하면 부분 doze 시작
  네트워크는 살아있음, JobScheduler는 연기
  → 일반 사용 중에도 빠르게 진입 가능
```

### 3. App Standby Buckets (Android 9.0+)

```
시스템이 앱을 사용 패턴에 따라 5개 버킷으로 분류:

ACTIVE      (0)   현재 사용 중 또는 최근 사용
                  → 제약 없음

WORKING_SET (10)  거의 매일 사용
                  → JobScheduler 약간 지연

FREQUENT    (20)  주 몇 번 사용
                  → 작업 빈도 제한 (예: 2시간에 한 번)

RARE        (30)  드물게 사용
                  → 작업 빈도 매우 제한 (예: 24시간에 한 번)

RESTRICTED  (40)  사용자가 "배터리 사용 제한" 설정
                  → 거의 모든 백그라운드 작업 차단
                  → Foreground service만 가능

버킷 결정:
  사용자의 사용 빈도, 알림 클릭, 위젯 사용 등을 ML로 예측
  Android 12+ 에서 사용자가 직접 RESTRICTED 로 설정 가능
  설정 > 앱 > 배터리 > "백그라운드 활동 허용"

버킷 확인:
  adb shell am get-standby-bucket com.example.app
  → "10" (working set 의미)
```

### 4. WorkManager 의 내부 동작

```
WorkManager API
  → WorkManagerImpl
  → WorkContinuation (의존성 그래프)
  → Worker 실행
       ├─ API 23+ : JobScheduler 사용
       │   └─ JobInfo.Builder().setRequiredNetworkType(...) 으로 변환
       │   └─ JobScheduler 가 Doze, App Standby 와 협상
       └─ API 23 미만 : AlarmManager + BroadcastReceiver

영속성:
  Room DB 에 작업 상태 저장
  프로세스 죽거나 재부팅 후에도 작업 복원
  → 사용자가 앱 강제 종료해도 재실행 시 큐에 있던 작업 처리

Constraints 충족 검사:
  주기적으로 또는 시스템 이벤트(네트워크 변화, 충전 시작)에
  ConstraintTracker 가 충족 여부 확인
  → 모든 constraint 충족 시 Worker.doWork() 호출

백오프:
  EXPONENTIAL: 30s → 60s → 120s → 240s → ...
  LINEAR: 30s → 60s → 90s → ...
  실패한 작업은 백오프 후 재시도
```

### 5. JobScheduler vs WorkManager

```
JobScheduler (API 21+)
  - Doze, App Standby 와 완전히 통합된 시스템 API
  - 직접 사용 시 boilerplate 많음
  - 재부팅 시 작업 복원 직접 처리 필요

WorkManager (Jetpack)
  - JobScheduler 의 wrapper + Room 영속화
  - API 21 미만에선 AlarmManager + BroadcastReceiver 사용 (자동 폴백)
  - Coroutines, RxJava, Java Callback 모두 지원
  - 작업 의존성 그래프 (A → B → C) 지원
  - Constraints API 더 풍부 (storage low, idle 등)

언제 어느 것?
  새 코드 → 무조건 WorkManager
  기존 JobScheduler 코드 → 점진적 마이그레이션
  AlarmManager → "정확한 시각" 필요한 경우만 (캘린더 알람, 약 복용 알람 등)
```

---

## 💻 실험으로 확인하기

### 실험 1: Doze 모드 강제 진입

```bash
# 디바이스에 ADB로 연결
adb shell

# Doze 시뮬레이션
$ dumpsys deviceidle force-idle
# → 디바이스가 즉시 Doze 모드로

# 현재 상태 확인
$ dumpsys deviceidle | grep mState
# mState=IDLE

# 우리 앱의 WorkManager / AlarmManager 가 어떻게 동작하는지 관찰
$ logcat | grep -E "(WorkManager|AlarmManager|deviceidle)"

# Doze 해제
$ dumpsys deviceidle unforce
$ dumpsys deviceidle disable
```

### 실험 2: App Standby Bucket 확인 및 조정

```bash
# 현재 버킷
adb shell am get-standby-bucket com.example.app
# 10  (= WORKING_SET)

# 강제 변경 (테스트용)
adb shell am set-standby-bucket com.example.app rare
adb shell am set-standby-bucket com.example.app restricted

# 테스트 후 원래대로
adb shell am set-standby-bucket com.example.app working_set
```

### 실험 3: wakelock 점유 시간 측정

```bash
# 배터리 통계 초기화
adb shell dumpsys batterystats --reset

# 앱 사용 시나리오 실행 (예: 백그라운드 동기화 시뮬)
# ...

# 통계 덤프
adb shell dumpsys batterystats com.example.app > stats.txt

# 또는 Battery Historian 도구로 시각화
# https://github.com/google/battery-historian
adb bugreport bugreport.zip
# bugreport.zip 을 historian 에 업로드

# 결과:
# - 우리 앱이 PARTIAL_WAKE_LOCK 을 얼마나 잡았는지
# - GPS, Wi-Fi 스캔, 네트워크 사용 시간
# - 다른 앱과 비교한 배터리 점유율
```

### 실험 4: WorkManager 작업 강제 실행

```bash
# 등록된 모든 작업 확인
adb shell dumpsys jobscheduler | grep -A 5 "com.example.app"

# constraint 무시하고 즉시 실행
adb shell cmd jobscheduler run -f com.example.app <job-id>

# WorkManager 작업 강제
adb shell dumpsys jobscheduler | grep "com.example.app"
# 그 안의 job id를 위 명령에 사용
```

---

## ⚡ 성능 임팩트

```
배터리 소모 실측 (Pixel 7, 4355mAh, 일반 사용):

[나쁜 패턴 — 옛날 폴링 서비스]
  PARTIAL_WAKE_LOCK 영구 점유
  5초마다 HTTP 호출 (모뎀 활성)
  → 야간 8시간: 배터리 35% 소모
  → 사용자 불만 다수

[중간 — JobScheduler 사용, constraint 없음]
  주기적 작업이 Doze 무시 못함
  Maintenance window 마다 실행
  → 야간 8시간: 배터리 8% 소모
  → 받아들일 수준

[좋은 패턴 — WorkManager + 적절한 constraint]
  setRequiresBatteryNotLow(true)
  setRequiredNetworkType(NetworkType.UNMETERED)
  setRequiresDeviceIdle(false)
  → 야간 8시간: 배터리 2% 소모
  → 거의 측정 불가 수준

[최고 — Push 사용]
  서버 → FCM push → 앱 깨어남
  Wakelock 거의 없음, 모뎀은 push 채널만 활성 (시스템 공유)
  → 야간 8시간: 배터리 <1% 소모
  → "이 앱 배터리 안 먹어요" 리뷰

wakelock 통계:
  영구 wakelock 1시간 = 100~150mWh 소모
  모뎀 wakeup 1회 = ~50mJ (잦은 폴링이 진짜 적)
  Wi-Fi scan 1회 = ~100mJ
  GPS scan 1회 = ~200mJ (열어둔 채면 분당 1500mWh)
```

---

## 🤔 트레이드오프

```
WakeLock 직접 사용
  ✅ 정확한 점유 시간 제어
  ❌ 잊고 release 안 하면 누수 — 배터리 비상사태
  ❌ Doze 모드 무시 못함 — 사실상 시스템이 막음
  → 거의 모든 경우 WorkManager 가 낫다

ForegroundService
  ✅ Doze, App Standby 영향 받지 않음
  ✅ 작업이 완료될 때까지 살아있음 보장
  ❌ 사용자에게 상시 알림 표시 강제 (UX 비용)
  ❌ Android 12+ 시작 제약 (앱이 백그라운드일 땐 시작 어려움)
  ❌ Android 14+ foregroundServiceType 명시 강제
  → 음악, 위치, 사용자 트리거 다운로드 등에만 적합

WorkManager
  ✅ Doze, App Standby 와 협상 — 사용자 친화적
  ✅ 영속성 — 재부팅에도 살아남음
  ✅ Constraints, 백오프, 의존성 모두 지원
  ❌ "정확한 시각"엔 부적합 — maintenance window 까지 연기 가능
  ❌ "즉시 실행" 보장 없음 — 백그라운드에선 분~시간 단위 지연 가능

배터리 vs 응답성
  적극적인 폴링 / wakelock = 응답 빠름 + 배터리 빨리 닳음
  WorkManager + push = 약간 지연 + 배터리 보존
  → 사용자는 후자를 압도적으로 선호
  → "내 앱이 항상 최신 상태여야 한다" 는 보통 개발자만의 욕심
```

---

## 📌 핵심 정리

```
배터리 비용의 진짜 정체
  CPU 시간보다 wakeup 횟수 + 모뎀 활성 시간
  WakeLock = CPU active 강제 = 약 100mW
  모뎀 wakeup = ~50mJ per request
  GPS 활성 = ~1500mWh/min

Doze 모드 단계
  Light Doze: 화면 OFF만으로 진입, 부분 제약
  Deep Doze: 30분+ 가만히 → 거의 모든 백그라운드 차단
  Maintenance Window: 주기적으로 깨어 보류 작업 처리

App Standby Buckets
  ACTIVE → WORKING_SET → FREQUENT → RARE → RESTRICTED
  사용 빈도에 따라 작업 빈도 제한
  RESTRICTED는 거의 차단 (ForegroundService 만 가능)

WorkManager 가 답
  Constraints 로 배터리 친화적 조건 정의
  setRequiredNetworkType, setRequiresBatteryNotLow
  EXPONENTIAL 백오프로 실패 대응
  영속성 — 재부팅에도 살아남음

진단
  dumpsys deviceidle      Doze 상태
  dumpsys batterystats    앱별 배터리 사용
  Battery Historian       시각화
  dumpsys jobscheduler    예약된 작업

원칙
  가능하면 WorkManager
  사용자가 봐야 할 작업이면 ForegroundService
  실시간 통신은 Push (FCM)
  WakeLock 직접 사용은 최후의 수단
```

---

## 🤔 생각해볼 문제

**Q1.** "내 앱은 1초마다 서버에서 데이터를 받아와야 한다"는 요구사항을 들었을 때, 어떻게 대응해야 하는가? 1초 폴링을 그대로 구현하면 어떤 비용이 발생하는지 wakelock·모뎀·Doze 관점에서 설명하라.

**Q2.** Doze 모드에서 `AlarmManager.setExactAndAllowWhileIdle` 이 분당 1회로 제한된다. 이 제한이 없다면 어떤 시나리오에서 문제가 생기는가? 시스템이 이 제한을 둔 의도를 추론하라.

**Q3.** `WorkManager` 에 `setRequiresCharging(true)` 와 `setRequiresDeviceIdle(true)` 두 constraint를 모두 설정한 작업이 있다. 이 작업은 언제 실행될 가능성이 가장 높은가? 사용자가 모바일 데이터 환경에서 폰을 활발히 사용하는 동안엔 실행되지 않는다는 점이 어떤 사용 사례에 적합한가?

> 💡 **해설**
>
> **Q1.** 먼저 "정말 1초인지" 의심해야 한다. 대부분 "최신 데이터를 빨리 보고 싶다" 정도이며 실제 요구사항은 push 또는 WebSocket으로 변환 가능하다. 만약 그대로 폴링 구현하면: PARTIAL_WAKE_LOCK을 잡고 1초마다 깨어나야 하므로 CPU가 거의 항상 active 상태(약 100mW). 매초 HTTP 호출은 모뎀이 high-power 상태로 들어가게 하고(150~200mW peak), TCP 핸드셰이크에 데이터까지 약 200~500ms 동안 활성. 결과적으로 시간 평균 전력이 ~150mW로 야간 8시간이면 배터리 ~30% 소모. 게다가 Android 6.0+ 부터는 백그라운드 진입 후 30분이면 Doze로 빠지면서 폴링이 멈춘다. 올바른 접근은 (1) 서버 → FCM push로 데이터 변경 알림 → 앱이 깨어나 최신 받기, (2) 사용자가 적극적으로 보는 화면에서만 WebSocket/SSE 사용, (3) 백그라운드는 WorkManager 주기 동기화로 분~시간 단위 갱신이다.
>
> **Q2.** 제한이 없다면 악성 또는 부주의한 앱이 분당 60회씩 디바이스를 깨워 Doze의 효과를 무력화할 수 있다. 예를 들어 "1초마다 알림 확인" 같은 무의미한 알람을 깐 앱이 100개의 사용자 폰에서 동시 동작하면 야간에 디바이스가 거의 active 상태가 되어 배터리 소모가 평시의 5~10배가 된다. 시스템이 분당 1회 제한을 둔 의도는 (1) 정말 critical한 알람(약 복용, 캘린더)은 분당 1회 미만으로 충분하다는 가정, (2) 그 이상의 빈도를 원하는 앱은 ForegroundService를 띄워 사용자에게 명시적으로 알리거나 push 기반으로 재설계하라는 강제, (3) 한 앱의 잘못된 코드가 전체 디바이스 배터리를 망치는 시나리오 차단이다. 또한 setExactAndAllowWhileIdle은 부정확할 가능성도 있다(maintenance window까지 약간 연기 가능) — 시스템이 batching 권한도 가지고 있음을 의미한다.
>
> **Q3.** charging + device idle은 일반적으로 사용자가 잠들고 폰을 충전기에 꽂아둔 야간에 충족된다. 사용자가 활발히 사용 중인 낮 시간엔 idle이 아니므로 실행되지 않는다. 모바일 데이터 환경에서 작업이 안 도는 것은 charging도 idle도 아니기 때문이다. 이 조합은 "사용자 경험에 절대 영향을 주면 안 되고, 배터리 비용도 미미해야 하지만 시간이 오래 걸려도 OK"인 작업에 적합하다. 대표적 예: ML 모델 재학습, 사진/동영상 미디어 인덱싱, 대용량 동기화, 캐시 정리/압축, 통계 집계 후 서버 전송 등이다. 충전 중이므로 배터리 걱정 없고, idle이므로 CPU·GPU·모뎀을 마음껏 써도 사용자 인지 jank 없으며, 백그라운드 ML 추론처럼 비용 큰 작업도 안전하게 수행 가능하다. 이는 "Sustainable computing" 원칙 — 시스템 전체 리소스가 가장 한가할 때 무거운 작업을 수행하라는 일반화된 패턴이다.

---

<div align="center">

**[⬅️ 이전: 메모리 누수](./04-memory-leaks.md)** | **[다음: 비트맵과 리소스 ➡️](./06-bitmap-and-resources.md)**

</div>
