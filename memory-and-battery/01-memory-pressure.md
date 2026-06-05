# 메모리 압박 — 힙 제한과 Low Memory Killer

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 안드로이드 앱의 힙은 왜 시스템 RAM 전체를 쓰지 못하고 192~512MB로 제한되는가?
- `android:largeHeap="true"`는 정말로 "메모리를 더 쓸 수 있다"는 뜻인가, 비용은 무엇인가?
- Low Memory Killer는 어떤 우선순위(`oom_adj`)로 어떤 프로세스부터 죽이는가?
- `OutOfMemoryError`는 정확히 어느 시점에 발생하는가 — 시스템 RAM이 부족할 때인가, 앱 힙이 가득 찰 때인가?
- `onTrimMemory`/`onLowMemory` 콜백은 어떤 신호이며, 어떻게 반응해야 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 한 앱이 RAM을 독점하면 시스템 전체가 죽는다

```
안드로이드는 멀티프로세스 환경:
  포그라운드 앱 1개 + 시스템 서비스 + 백그라운드 앱 10~30개가 동시에 살아 있음
  RAM 8GB 디바이스라도 system_server, surfaceflinger, zygote 등이 ~1.5GB 점유
  사용 가능 RAM = 4~5GB 정도

만약 앱마다 힙 제한이 없다면:
  메모리 누수가 있는 앱 하나가 4GB를 점유
  → 다른 앱들이 모두 강제 종료됨
  → 시스템 응답성 붕괴 (kswapd가 CPU 90% 점유)
  → "전화 받기"조차 안 되는 상황

해결: 앱별 dalvik 힙 한계 + LMK(Low Memory Killer)
  ActivityManager가 manifest의 `largeHeap` 플래그를 보고
  zygote fork 시 RLIMIT_AS / Runtime.getRuntime().maxMemory() 를 설정
  앱 힙이 이 값을 넘으면 GC가 폭주하고 결국 OOM
  시스템 전체 RAM이 부족해지면 LMK가 oom_adj 순으로 프로세스 사살
```

이 두 가지 메커니즘이 "한 앱의 누수가 시스템을 죽이지 않는" 격리를 만든다.

---

## 😱 잘못된 이해

### Before: "메모리는 디바이스 RAM 만큼 쓸 수 있다"

```kotlin
// ❌ 잘못된 가정
// "Pixel 8 Pro는 12GB RAM이니까 1GB 비트맵 캐시 정도는 괜찮겠지"
val cache = LruCache<String, Bitmap>(1024 * 1024 * 1024)  // 1GB

// ✅ 실제:
// 일반 앱의 힙 제한은 디바이스마다 다르지만 보통 192~512MB
// `Runtime.getRuntime().maxMemory()` 가 실제 한계
// 1GB 캐시 선언 자체로 OOM이 나진 않지만, 256MB 한계인 디바이스에서
// 100MB만 차도 GC 빈도가 폭증, 256MB를 넘으면 OutOfMemoryError
```

### Before: "largeHeap=true 하면 큰 메모리 작업이 안전해진다"

```xml
<!-- ❌ 잘못된 사용 -->
<application android:largeHeap="true">
  <!-- "이제 메모리 걱정 없이 큰 비트맵 처리 가능!" -->
</application>

<!--
✅ 실제:
- largeHeap은 힙 한계를 ~512MB → ~1GB로 늘릴 뿐
- 그 대가로:
  [1] GC pause가 길어진다 (스캔할 힙이 커지므로)
  [2] LMK 우선순위에서 불리해진다 (큰 RSS = 죽이면 회수 큰 이득)
  [3] 다른 앱들의 캐시가 더 빨리 evict 됨 → 콜드 스타트 증가
- 문서에도 "use only when you really need" 명시
- 진짜 필요한 케이스: 이미지 편집기, PDF 뷰어, 게임 등 한정
-->
```

---

## ✨ 올바른 이해와 패턴

### After: 힙 한계를 코드로 확인하고 적응한다

```kotlin
class MemoryAwareCache(context: Context) {
    private val cacheSize: Int

    init {
        val am = context.getSystemService(ActivityManager::class.java)
        // 우리 앱에게 주어진 힙 한계 (MB 단위)
        val memoryClass = am.memoryClass         // 일반: 192~512
        val largeMemoryClass = am.largeMemoryClass  // largeHeap: 384~1024

        // largeHeap 사용 중인지 확인
        val isLargeHeap = (context.applicationInfo.flags and
            ApplicationInfo.FLAG_LARGE_HEAP) != 0
        val available = if (isLargeHeap) largeMemoryClass else memoryClass

        // 1/8을 캐시로 (Glide·Coil 기본 정책과 동일)
        cacheSize = (available * 1024 * 1024) / 8
    }
}
// → 디바이스가 알려준 한계에 비례해 캐시 크기를 결정
// → 256MB 디바이스에서는 32MB, 1GB largeHeap에서는 128MB
```

### After: trim 콜백으로 시스템 압박에 협조

```kotlin
class MyApp : Application(), ComponentCallbacks2 {
    override fun onTrimMemory(level: Int) {
        when (level) {
            // 백그라운드 가서 시스템 캐시 LRU의 가장자리에 있다 — 약한 신호
            TRIM_MEMORY_BACKGROUND -> {
                imageCache.trimToSize(imageCache.maxSize() / 2)
            }
            // 곧 죽을 가능성이 높다 — 모든 것을 비워라
            TRIM_MEMORY_COMPLETE -> {
                imageCache.evictAll()
                tempFiles.delete()
            }
            // 포그라운드인데 시스템 메모리가 매우 낮다 — UI 안 보이는 것 줄여라
            TRIM_MEMORY_RUNNING_CRITICAL -> {
                imageCache.trimToSize(imageCache.maxSize() / 4)
            }
        }
    }
}
```

핵심 원칙: **"시스템이 압박 신호를 줄 때 협조하지 않으면, 시스템은 우리 앱을 죽인다"**.

---

## 🔬 내부 동작 원리

### 1. 앱 힙 제한은 zygote fork 시 결정된다

```
시스템 부팅 시:
  zygote 프로세스가 미리 떠 있음 (DEX 로드, 핵심 클래스 로드 완료 상태)

앱 시작 시:
  ActivityManagerService.startProcessLocked
    → Process.start("android.app.ActivityThread", ...)
    → zygote가 fork()로 새 프로세스 생성
    → 새 프로세스에서 ActivityThread.main() 실행

힙 한계 설정 지점:
  AppZygote / ZygoteInit.handleSystemServerProcess 단계에서
  Runtime의 maxHeapSize / heapGrowthLimit 가 결정됨
  build.prop / framework_res 에 정의된 값:

    dalvik.vm.heapgrowthlimit  = 256m   // 일반 앱 한계
    dalvik.vm.heapsize         = 512m   // largeHeap 한계
    dalvik.vm.heapstartsize    = 16m    // 초기 힙
    dalvik.vm.heaptargetutilization = 0.75

  Manifest의 android:largeHeap="true" 인 앱은
    heapsize(512m)을 한계로 받음
  그렇지 않은 앱은
    heapgrowthlimit(256m)을 한계로 받음

  Runtime.getRuntime().maxMemory() 가 정확히 이 값을 반환한다.
```

디바이스별 차이:

| 디바이스 RAM | 일반 heapgrowthlimit | largeHeap heapsize |
|---|---|---|
| 2GB (저가) | 96MB | 192MB |
| 4GB (보급) | 192MB | 384MB |
| 8GB (플래그십) | 256MB | 512MB |
| 12GB+ | 512MB | 1024MB |

### 2. Low Memory Killer Daemon (lmkd) 와 oom_adj

```
LMK는 커널의 OOM Killer를 안드로이드용으로 재구현한 데몬:
  - /sys/module/lowmemorykiller/parameters/minfree   (각 레벨의 free page 임계)
  - /sys/module/lowmemorykiller/parameters/adj       (각 레벨의 oom_score_adj)

ActivityManagerService가 프로세스 상태에 따라 oom_score_adj를 설정:
  /proc/<pid>/oom_score_adj  (-1000 ~ 1000)

대표값:
  -1000  NATIVE_ADJ              (init, ueventd 등 — 절대 죽이지 않음)
   -900  SYSTEM_ADJ              (system_server)
      0  FOREGROUND_APP_ADJ      (포그라운드 앱)
    100  VISIBLE_APP_ADJ         (보이지만 포그라운드 아님)
    200  PERCEPTIBLE_APP_ADJ     (음악 재생 같은 인지 가능)
    300  BACKUP_APP_ADJ
    400  HEAVY_WEIGHT_APP_ADJ
    500  SERVICE_ADJ             (백그라운드 서비스)
    600  HOME_APP_ADJ            (런처)
    700  PREVIOUS_APP_ADJ        (직전 앱)
    800  SERVICE_B_ADJ           (덜 중요한 서비스)
    900  CACHED_APP_MIN_ADJ      (캐시된 빈 앱)
    906  CACHED_APP_LMK_FIRST_ADJ
    999  CACHED_APP_MAX_ADJ      (가장 먼저 죽음)

시스템 free memory가 임계에 도달하면 lmkd가:
  oom_score_adj가 높은 프로세스부터 SIGKILL
  같은 adj 안에서는 RSS(실제 메모리 점유)가 큰 프로세스 우선

→ "내 앱이 백그라운드에 가면 oom_adj가 900대로 올라간다"
→ "메모리 잘 쓰는(작은 RSS) 앱이 살아남기 유리"
```

### 3. OutOfMemoryError가 발생하는 정확한 시점

```
앱이 new Object() / new byte[] 를 호출하면:
  ART의 RegionSpace 에서 메모리 할당 시도
    [1] 빈 영역에 즉시 할당 가능 → 성공
    [2] 빈 영역 없음 → concurrent GC 트리거
        → free memory 확보 후 재시도
    [3] GC 후에도 부족 → heap 확장 (heapgrowthlimit 한계 내에서)
    [4] heapgrowthlimit 도달 → full GC + heap compaction
    [5] 그래도 부족 → OutOfMemoryError throw

시스템 RAM과는 별개:
  디바이스에 RAM이 4GB 남아 있어도
  내 앱의 힙이 256MB(=heapgrowthlimit)에 도달하면 OOM
  → "디바이스가 메모리 부족하다"가 아니라
    "내 앱이 받은 할당량을 다 썼다"가 OOM의 원인

예외: native heap (Bitmap, NIO buffer)
  Android 8.0+ 부터 Bitmap의 픽셀 데이터는 native heap에 저장
  native heap은 dalvik 한계와 별개 — 시스템 RAM이 한계
  → 큰 비트맵은 dalvik OOM 대신 native OOM (SIGABRT) 발생
  → tombstone 파일에 abort 메시지: "Could not allocate native bitmap"
```

### 4. ComponentCallbacks2.onTrimMemory 레벨

```
포그라운드 상태:
  TRIM_MEMORY_RUNNING_MODERATE  (60)  — 시스템 RAM 약간 부족
  TRIM_MEMORY_RUNNING_LOW       (10)  — 더 부족, 캐시 줄여라
  TRIM_MEMORY_RUNNING_CRITICAL  (15)  — 곧 LMK 발동, 모든 캐시 비워라

백그라운드 상태:
  TRIM_MEMORY_UI_HIDDEN         (20)  — onStop, UI 리소스 풀어라
  TRIM_MEMORY_BACKGROUND        (40)  — 백그라운드 LRU 가장자리
  TRIM_MEMORY_MODERATE          (60)  — LRU 중간
  TRIM_MEMORY_COMPLETE          (80)  — LMK가 곧 죽일 것이다

호출 트리거:
  AMS의 update_oom_adj 루프가 시스템 메모리 상태를 보고
  IActivityManager.scheduleOnTrimMemory(level)를 Binder로 호출
  ActivityThread가 Application·Activity의 콜백 디스패치
```

### 5. ActivityManager.MemoryInfo 로 시스템 상태 읽기

```kotlin
val am = getSystemService(ActivityManager::class.java)
val info = ActivityManager.MemoryInfo()
am.getMemoryInfo(info)

info.totalMem        // 전체 RAM (~8GB)
info.availMem        // 사용 가능 RAM (free + buff/cached)
info.lowMemory       // LMK가 발동 임박이면 true
info.threshold       // 이 값 이하 availMem이면 lowMemory=true

// 우리 앱 힙
val rt = Runtime.getRuntime()
rt.maxMemory()       // 한계 (heapgrowthlimit or heapsize)
rt.totalMemory()     // 현재 확보된 힙
rt.freeMemory()      // 그 안에서 사용 가능
// 사용 중 = totalMemory - freeMemory
// 남은 여유 = maxMemory - (totalMemory - freeMemory)

// 더 정밀한 통계 (Android 6.0+)
val pids = intArrayOf(android.os.Process.myPid())
val stats = am.getProcessMemoryInfo(pids)[0]
stats.totalPss       // Proportional Set Size (KB)
stats.dalvikPss
stats.nativePss
```

---

## 💻 실험으로 확인하기

### 실험 1: 디바이스의 힙 한계 직접 확인

```kotlin
class HeapInfoActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val rt = Runtime.getRuntime()
        val am = getSystemService(ActivityManager::class.java)

        Log.d("HEAP", """
            maxMemory       = ${rt.maxMemory() / 1024 / 1024} MB
            memoryClass     = ${am.memoryClass} MB
            largeMemoryClass = ${am.largeMemoryClass} MB
            largeHeap?      = ${(applicationInfo.flags and
                ApplicationInfo.FLAG_LARGE_HEAP) != 0}
        """.trimIndent())
    }
}
// Pixel 7 (8GB) 예상 출력:
// maxMemory = 256 MB
// memoryClass = 256
// largeMemoryClass = 512
```

### 실험 2: OOM 임계까지 의도적으로 채워보기

```kotlin
// ⚠ 데모 전용 — 절대 프로덕션에서 하지 말 것
fun forceOOM() {
    val chunks = mutableListOf<ByteArray>()
    var i = 0
    try {
        while (true) {
            chunks += ByteArray(10 * 1024 * 1024)  // 10MB씩
            i++
            val rt = Runtime.getRuntime()
            val usedMB = (rt.totalMemory() - rt.freeMemory()) / 1024 / 1024
            Log.d("OOM", "$i chunks, used = ${usedMB}MB")
        }
    } catch (e: OutOfMemoryError) {
        Log.e("OOM", "터졌다 at $i chunks (=${i * 10}MB 시도)")
    }
}
// 256MB 한계 디바이스 → ~24 chunks (~240MB) 에서 OOM
// Profiler 의 Memory 트랙에서 톱니 모양 후 절벽처럼 끊김
```

### 실험 3: LMK 발동 관찰

```bash
# 디바이스에 연결 후
adb shell
$ logcat -b events | grep -E "am_kill|am_proc_died"

# 다른 터미널에서 RAM을 채우는 앱을 여러 개 실행 후
# 또는 stress 앱으로 시스템 RAM 압박
$ adb shell am start -n com.example.myapp/.MainActivity
# ...

# 결과 예:
# am_kill : [0,12345,com.example.myapp,900,empty]
#                                          ^ oom_adj
#                                              ^ 죽인 이유
# am_proc_died: [0,12345,com.example.myapp,18]
```

### 실험 4: trim memory 콜백 강제

```bash
# adb로 메모리 트림 시뮬레이션
adb shell am send-trim-memory <package> RUNNING_LOW
adb shell am send-trim-memory <package> COMPLETE

# 우리 코드의 onTrimMemory 로그가 찍히는지 확인
adb logcat | grep TrimMemory
```

---

## ⚡ 성능 임팩트

```
힙 사용량과 GC 빈도 (Pixel 7, 256MB 한계):
  64MB  사용 — GC ~0.5회/s, pause 3~5ms        — 정상
 128MB  사용 — GC ~2회/s, pause 5~8ms          — 약간 jank 위험
 192MB  사용 — GC ~6회/s, pause 8~12ms         — 명확한 jank
 230MB+ 사용 — GC ~15회/s, pause 10~20ms       — full GC 빈발
 256MB  도달 — OutOfMemoryError                 — 앱 크래시

LMK 발동 시 콜드 스타트 강제:
  백그라운드 앱이 oom_adj 900 상태에서 LMK에 죽으면
  → 다음에 사용자가 되돌아갈 때 콜드 스타트
  → Pixel 7 기준 일반 앱 ~800ms, 큰 앱 ~2.5s 추가 지연
  → 사용자 체감: "또 처음부터 로딩하네"

largeHeap=true 의 비용:
  GC pause 평균 6ms → 12ms (스캔할 힙 2배)
  LMK에서 같은 oom_adj 그룹 내 우선 타겟
  콜드 스타트 ~50~100ms 증가 (heap 초기화 비용)
  → "정말 큰 메모리가 필요한가" 가 아니면 안 켜는 게 낫다
```

---

## 🤔 트레이드오프

```
힙 한계 vs 표현력
  ✅ 제한이 있으므로 한 앱이 시스템을 죽이지 못함
  ✅ 디바이스 다양성(2GB ~ 12GB)을 추상화
  ❌ "내 데스크톱은 32GB인데" 같은 직관과 충돌
  ❌ 비트맵·ML 모델 등 큰 데이터 처리 시 제약

largeHeap 사용
  ✅ 한계가 2배로 늘어남 (PDF, 사진 편집 등에 필요)
  ❌ GC pause 길어짐 → jank 증가
  ❌ LMK 우선 타겟 → 더 자주 콜드 스타트
  ❌ 다른 앱 캐시 evict 가속 → 시스템 전반 응답성 저하
  → 진짜 필요한 경우만, 측정 후 결정

trim memory 협조
  ✅ 시스템 친화적 = LMK가 늦게 죽임 = 사용자 체감 좋음
  ❌ 캐시 비우면 다음 접근이 느려짐 → trade-off 명확히 설계
  ❌ TRIM_MEMORY_UI_HIDDEN 마다 모든 걸 비우면 알트탭이 느려짐

LMK 의 oom_adj 정책
  ✅ 포그라운드 앱은 거의 안 죽음 → 사용자 체감 보호
  ❌ 백그라운드 작업은 언제든 죽을 수 있음 — WorkManager 필수
  ❌ 캐시된 앱에서 "아 잠깐 두고 온 데이터" 가 자주 사라짐
```

---

## 📌 핵심 정리

```
앱 힙 한계는 zygote fork 시 결정
  Runtime.getRuntime().maxMemory() = heapgrowthlimit
  largeHeap=true 이면 heapsize 까지 확장
  디바이스 RAM 과 다르다 — 시스템이 정해준 몫일 뿐

OOM 의 정확한 시점
  앱 힙이 한계 도달 → ART가 GC + 확장 시도 → 실패 → OOM
  시스템 RAM 부족과 다른 사건
  비트맵의 native heap 은 별도 — 시스템 RAM 부족 시 abort

LMK 의 oom_adj 우선순위
  포그라운드(0) < 보이는(100) < 인지(200) < 서비스(500) < 캐시(900)
  같은 그룹 안에서는 RSS 큰 프로세스 우선
  → 메모리 잘 쓰는 앱이 살아남는다

trim memory 콜백
  RUNNING_LOW/CRITICAL — 포그라운드 압박, 캐시 줄여라
  UI_HIDDEN — 백그라운드 갔다, UI 리소스 풀어라
  COMPLETE — 곧 죽는다, 모두 비워라
  → 협조 = 더 오래 살아남음

largeHeap=true 의 진짜 비용
  GC pause 2배, LMK 우선 타겟, 콜드 스타트 증가
  "정말 필요한 경우" 외엔 켜지 말 것
```

---

## 🤔 생각해볼 문제

**Q1.** 디바이스에 RAM이 4GB 남아 있는데도 내 앱에서 `OutOfMemoryError`가 발생할 수 있다. 왜인가? 그리고 native heap에 저장되는 비트맵에서는 어떤 OOM 양상이 다르게 나타나는가?

**Q2.** `largeHeap="true"`로 설정한 사진 편집 앱과 그렇지 않은 동일 기능 앱이 백그라운드에 함께 있다고 하자. 시스템 RAM이 부족해질 때 LMK는 어느 쪽을 먼저 죽일 가능성이 높은가? 그 이유는?

**Q3.** `onTrimMemory(TRIM_MEMORY_UI_HIDDEN)` 콜백을 받았을 때 모든 이미지 캐시를 비우는 구현은 좋은 패턴인가? 사용자가 알트탭으로 잠깐 다른 앱을 보고 돌아오는 시나리오에서 어떤 문제가 생기는가?

> 💡 **해설**
>
> **Q1.** 안드로이드의 힙 한계는 시스템 RAM이 아니라 zygote fork 시 결정된 `heapgrowthlimit`(보통 192~512MB)이다. 디바이스 RAM이 얼마나 남았는지와 무관하게, 내 앱의 dalvik 힙이 이 한계에 도달하면 ART는 GC와 확장을 시도하고 실패 시 `OutOfMemoryError`를 던진다. 이는 "한 앱이 시스템을 독점하지 못하게" 하는 격리 메커니즘이다. 반면 Android 8.0+에서 비트맵 픽셀은 native heap에 저장되며 native heap은 시스템 RAM이 한계다. 따라서 큰 비트맵 할당이 실패하면 `OutOfMemoryError`가 아닌 SIGABRT로 프로세스가 죽고 tombstone에 "Could not allocate native bitmap" 메시지가 남는다. 즉 같은 "메모리 부족"이라도 dalvik OOM과 native abort는 진단 경로가 완전히 다르다.
>
> **Q2.** largeHeap을 켠 앱이 먼저 죽을 가능성이 높다. LMK는 oom_adj 그룹별로 죽이되, 같은 그룹 안에서는 RSS(실제 메모리 점유)가 큰 프로세스를 우선 타겟으로 선택한다. 백그라운드 캐시 상태(oom_adj 900대)는 두 앱 모두 동일하지만, largeHeap 앱은 힙 한계가 2배라 실제로 256MB까지 잡고 있는 반면 일반 앱은 ~120MB 정도다. LMK 관점에서 "이 프로세스를 죽이면 회수되는 메모리"가 큰 쪽이 더 매력적인 타겟이다. 따라서 largeHeap의 진짜 비용은 "내가 더 큰 메모리를 쓴다"가 아니라 "내가 더 빨리 죽어서 사용자가 콜드 스타트를 더 자주 본다"가 된다.
>
> **Q3.** 좋지 않다. `TRIM_MEMORY_UI_HIDDEN`은 단순히 "Activity의 UI가 더 이상 보이지 않는다"는 신호일 뿐 시스템 RAM이 부족하다는 뜻이 아니다. 사용자가 알트탭으로 나갔다가 5초 후 돌아오면 모든 이미지 캐시가 비어 있어 다시 디스크/네트워크에서 디코딩해야 하고, 첫 프레임에 비트맵 디코딩 50~200ms가 추가되어 명확한 jank가 생긴다. 올바른 패턴은 RUNNING_LOW/CRITICAL(포그라운드 압박)이나 COMPLETE(곧 죽음 임박)에서 캐시를 적극적으로 비우고, UI_HIDDEN에서는 진짜 필요 없는 것(예: 보이지 않는 surface texture, 활성 Bitmap 뷰의 픽셀 데이터)만 정리하는 것이다. 시스템이 주는 신호의 강도(level)에 비례한 응답이 핵심이다.

---

<div align="center">

**[⬅️ 이전: 스플래시와 인지 시간](../startup-performance/05-splash-and-perception.md)** | **[다음: GC와 jank ➡️](./02-gc-and-jank.md)**

</div>
