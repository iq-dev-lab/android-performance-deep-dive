# ANR이란 무엇인가 — 5초 임계값의 의미

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- ANR(Application Not Responding)은 정확히 어떤 사건이며, 누가 감지하는가?
- 입력 5초·서비스 20초·BroadcastReceiver 10초의 서로 다른 임계값은 왜 다른가?
- 메인 스레드가 단순히 "느린 것"과 ANR이 발생하는 것은 어떻게 다른가?
- 포그라운드와 백그라운드에서 ANR 정책이 왜 달라지는가?
- Google Play의 "0.47% ANR rate" 기준은 어디서 왔고 무엇을 의미하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 사용자는 응답 없는 화면을 "고장"으로 인식한다

```
사용자 멘탈 모델:
  탭/스와이프/입력 → 시각적 피드백 (≤ 100ms) → "반응한다"
  탭 → 무반응 → "프리징" → "고장난 앱" → 강제 종료

OS의 딜레마:
  메인 스레드가 1초 멈춤 = 불쾌하지만 회복 가능
  메인 스레드가 30초 멈춤 = 사실상 "죽은 앱"
  → 어디서 "이건 더 못 봐줘"라고 선을 그을 것인가?

답: 인지 심리학적 임계값
  지각 가능 지연(~ 100ms) << 짜증 임계(~ 1s) << 포기 임계(~ 5s)
  Android는 "포기 임계"를 시스템 보호 경계선으로 채택했다.
  → 입력 ANR 5000ms 의 근거
```

ANR은 *버그가 아니라 시스템 보호 메커니즘*이다. system_server가 "이 앱은 더 이상 사용자 입력을 받을 수 없는 상태"라고 판단하면, 사용자에게 "Wait / Close app" 다이얼로그를 띄워 *탈출구를 제공*한다. 즉 ANR은 앱을 죽이려는 행위가 아니라, 사용자를 인질에서 풀어주는 행위다.

### 문제: "메인 스레드 점유"라는 단일 원인이 너무 다양한 형태로 나타난다

DB 쿼리 한 번이 320ms 걸리고, 그 뒤로 또 한 번이 280ms, 또 한 번이 410ms ... 이런 식으로 *짧지만 누적된* 점유는 한 번에 5초를 넘기지 않아도 사용자 체감을 망친다. 반대로 단 한 번의 `Thread.sleep(6000)`처럼 *명백히 한 번에* 5초를 넘기는 경우도 있다. Android는 두 경우 모두 같은 ANR 시그널로 잡아내야 한다 — *입력이 처리되지 않는 시간*이라는 단일 척도로.

---

## 😱 잘못된 이해

### Before: ANR = 메인 스레드가 5초 동안 100% 멈춘 경우

```kotlin
// ❌ 잘못된 이해
// "Thread.sleep(5000)을 메인 스레드에서 호출해야만 ANR이 난다"

// ✅ 실제:
// ANR의 기준은 "메인 스레드 점유"가 아니라 "입력 이벤트 미처리 시간"이다.
// 메인 스레드가 100ms씩 짧게짧게 일하더라도,
// 그 사이사이 큐에 쌓인 입력 이벤트가 5초 동안 디큐되지 못하면 ANR이 발생한다.

// 예: onTouch 처리 자체가 4.9초씩 걸리는데 입력이 매초 들어오면
//     → 각 입력은 처리되긴 하나, 큐의 가장 오래된 입력이
//        5초 넘게 대기 → ANR
```

### Before: ANR = 무조건 5초

```kotlin
// ❌ 잘못된 이해
// "Android에서 5초가 마지노선"

// ✅ 실제: 임계값은 컨텍스트마다 다르다
// 입력 이벤트(터치, 키)        : 5초 (KEY_DISPATCHING_TIMEOUT_MS)
// 포그라운드 BroadcastReceiver: 10초
// 백그라운드 BroadcastReceiver: 60초
// 포그라운드 Service.onStart  : 20초
// 백그라운드 Service.onStart  : 200초
// JobService                : 10분 (스케줄링 정책)
// ContentProvider 응답       : 10초

// 5초만 외우면 BroadcastReceiver의 10초 ANR을 놓친다.
```

### Before: ANR이 뜨면 앱이 죽는다

```
❌ 잘못된 이해
"ANR 다이얼로그 = 앱 강제 종료"

✅ 실제:
ANR 다이얼로그는 "Wait" 옵션을 제공한다.
사용자가 Wait를 누르면 시스템은 앱을 죽이지 않고 회복을 기다린다.
앱이 결국 메시지를 처리하기 시작하면 다이얼로그가 사라진다.
사용자가 "Close app"을 누르면 그때 비로소 force-stop.

그러나 Android 11+ 에서는 다이얼로그 표시 자체가 생략되고
백그라운드 ANR은 사용자에게 보이지 않은 채 시스템 로그에만 남는 경우도 있다.
즉 "ANR = 항상 다이얼로그"도 아니다.
```

---

## ✨ 올바른 이해와 패턴

### After: ANR을 "입력 미처리 시간"으로 환원

```
ANR의 핵심 척도는 단 하나:
  "InputDispatcher가 앱에 보낸 이벤트가
   ANR_TIMEOUT 안에 컨슈머에 의해 finished 되었는가?"

이것이 곧:
  메인 스레드가 InputEventReceiver로부터 이벤트를 가져가서
  처리(콜백 호출, onTouchEvent 반환)를 완료한 시점.

→ 사용자 관점에서 "터치가 먹히지 않는다"는 체감이 곧 ANR의 정의.
```

### After: 컨텍스트별 임계값 (AOSP 정의 발췌)

```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
// (대략적인 의미를 보여주기 위한 발췌, AOSP 소스 인용)

// 입력 이벤트 처리
public static final int KEY_DISPATCHING_TIMEOUT_MS = 5 * 1000;

// 포그라운드 BroadcastReceiver onReceive
static final int BROADCAST_FG_TIMEOUT = 10 * 1000;

// 백그라운드 BroadcastReceiver onReceive
static final int BROADCAST_BG_TIMEOUT = 60 * 1000;

// 포그라운드 Service.onStartCommand / onCreate
static final int SERVICE_TIMEOUT = 20 * 1000;

// 백그라운드 Service
static final int SERVICE_BACKGROUND_TIMEOUT = SERVICE_TIMEOUT * 10; // 200초

// ContentProvider 게시 응답
static final int CONTENT_PROVIDER_PUBLISH_TIMEOUT_MILLIS = 10 * 1000;
```

```
설계 의도:
  사용자가 직접 보고 있는 컴포넌트일수록 짧게.
  입력 5초 < BR 포그라운드 10초 < 서비스 포그라운드 20초.
  눈에 안 보이는 백그라운드는 길게 (60초, 200초).

  포그라운드 vs 백그라운드 구분은 "사용자 인지" 기준.
  포그라운드 = 사용자가 화면을 보고 기다리는 중.
```

### After: 포그라운드 vs 백그라운드 ANR 정책

```
포그라운드 ANR:
  사용자에게 즉시 보이는 영향 → 다이얼로그 표시 (또는 시스템 알림)
  Play Console → "vital" 메트릭으로 집계
  앱 품질 점수에 직접 반영

백그라운드 ANR:
  사용자에게 보이지 않음 → 다이얼로그 X
  그러나 시스템 로그(logcat, dropbox)와 traces 파일에는 기록
  WorkManager·JobScheduler 같은 백그라운드 진입점에서 자주 발생
  Play Console에는 보이지만 사용자 체감 직접 영향은 적음
```

---

## 🔬 내부 동작 원리

### 1. ANR 감지의 두 가지 경로

```
경로 A — InputDispatcher (입력 ANR)
  InputDispatcher는 native로 동작하는 system_server 컴포넌트.
  각 윈도우에 대해 "outbound queue"를 유지.
  이벤트를 앱에 보내고 finished 신호를 기다림.
  ANR_TIMEOUT(5초) 안에 finished가 안 오면 → onAnrLocked() 호출.

경로 B — ActivityManagerService (서비스/리시버/프로바이더 ANR)
  AMS가 BroadcastQueue/ActiveServices/ContentProviderHelper에서
  타임아웃 메시지를 직접 스케줄.
  메시지가 발화되면 appNotResponding() 호출.

두 경로 모두 최종적으로:
  ProcessRecord에 anrAnnotation 마킹
  → AnrHelper.appNotResponding()
  → ANR 다이얼로그 또는 silent ANR 로깅
```

### 2. InputDispatcher의 ANR 감지 (native 측)

```cpp
// frameworks/native/services/inputflinger/dispatcher/InputDispatcher.cpp
// 의미를 보여주기 위한 유사 코드, 실제 구조는 더 복잡.

void InputDispatcher::dispatchOnceInnerLocked(nsecs_t* nextWakeupTime) {
    const nsecs_t currentTime = now();

    // anrTracker는 각 connection의 "응답 기한"을 보관
    if (mAnrTracker.firstTimeout() <= currentTime) {
        processAnrsLocked();  // ← ANR 발견
        return;
    }
    // ...
}

void InputDispatcher::processAnrsLocked() {
    while (mAnrTracker.firstTimeout() <= now()) {
        sp<Connection> connection = mAnrTracker.firstConnection();
        onAnrLocked(connection);  // ← 콜백으로 정책 객체에 알림
    }
}

void InputDispatcher::onAnrLocked(const sp<Connection>& connection) {
    // anr 사유 메시지 구성
    std::string reason = StringPrintf(
        "%s is not responding. Waited %sms for %s",
        connection->getInputChannelName().c_str(),
        // ...
    );
    // 정책(InputDispatcherPolicyInterface)으로 토스
    mPolicy->notifyAnr(applicationHandle, windowHandle, pid, reason);
}
```

이 `notifyAnr` 콜백이 system_server의 자바 레이어로 올라가 결국 `ActivityManagerService.inputDispatchingTimeout()` 으로 연결된다.

### 3. ActivityManagerService 측 — anr 처리 파이프라인

```java
// frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java
// 의미적 유사 코드

void inputDispatchingTimedOut(ProcessRecord proc, ..., String reason) {
    // [1] 메인 스레드 스택 덤프 채집
    mAnrHelper.appNotResponding(
        proc,
        activityShortComponentName,
        appInfo,
        parentShortComponentName,
        parentProcess,
        aboveSystem,
        reason);
}

// AnrHelper는 별도 스레드에서 동작 (ANR 처리가 새로운 ANR을 만들지 않게)
class AnrHelper {
    void appNotResponding(ProcessRecord anrProc, ...) {
        // [a] traces.txt 덤프 트리거
        //     dumpStackTraces(anrProc.pid, firstPids, nativePids, ...)
        // [b] ProcessRecord에 anrAnnotation 저장
        // [c] AMS → ApplicationErrorReport 발사
        // [d] ANR 다이얼로그 트리거 (포그라운드일 때)
        // [e] dropbox 에 "data_app_anr" 로그 적재
    }
}
```

### 4. ANR_KILL_THRESHOLD — 사용자가 Close를 누르지 않아도

```java
// 사용자가 "Wait"를 눌렀거나 다이얼로그가 보이지 않는 백그라운드 ANR도
// 무한정 대기하지는 않는다.
// ProcessRecord 수준의 누적 ANR 카운트, 메모리 압박, oom_adj 등을 종합하여
// LMK(Low Memory Killer)와 별도로 AMS가 직접 kill 결정을 내릴 수 있다.

// 또한 Android 12+ 부터는 일부 컨텍스트에서
// "silent ANR" — 사용자 다이얼로그 없이 즉시 종료 — 정책이 강화됨.
```

### 5. Google Play의 ANR 메트릭

```
Android Vitals 산정:
  ANR rate = (ANR을 한 번이라도 경험한 daily active user) /
             (daily active user)

Bad behavior threshold:
  ANR rate > 0.47% (사용자 200명 중 1명꼴)
  → 검색·추천에서 노출 페널티

Excessive ANR rate (더 심각):
  > 1.24%
  → 더 강한 페널티

이 숫자는 "사용자 체감 가능 빈도"를 기준으로 책정.
즉 "1000회 세션 중 5회 ANR"이 절대 허용 임계.
```

이 메트릭의 의미는 *프로덕션의 실 사용자*에서 측정되므로, 개발 환경에서는 잘 안 보이는 *기기·로드·메모리 압박*이 결합된 ANR이 노출된다는 점이다. 그래서 단순히 emulator에서 안 보였다고 안심할 수 없다.

---

## 💻 실험으로 확인하기

### 실험 1: 의도적 ANR — 5초 임계값 확인

```kotlin
// 메인 스레드를 6초간 명시적으로 점유한다.
// 이걸 사용자가 화면을 터치할 수 있는 상태에서 실행해야 ANR 다이얼로그가 뜬다.
class AnrLabActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            Button(onClick = ::blockMainThread) { Text("ANR 발동") }
        }
    }

    private fun blockMainThread() {
        // 명백한 sleep — 정확히 6초.
        Thread.sleep(6_000)
    }
}

// 확인 절차:
// 1. 버튼을 누른다 → 즉시 메인 스레드가 잠긴다.
// 2. 1~2초 후 다시 화면을 탭한다 → 이벤트가 큐에 쌓이기 시작.
// 3. 큐의 가장 오래된 입력이 5초를 넘어서면 ANR 다이얼로그 출현.
// 4. logcat:
//    ActivityManager: ANR in com.example.app
//    Reason: Input dispatching timed out (Waited 5005ms for ...)
//    Load: 1.2 / 0.9 / 0.7
//    CPU usage from 10000ms to 0ms ago: ...
```

### 실험 2: BroadcastReceiver 10초 임계값

```kotlin
class SlowReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        // 포그라운드 리시버에서 11초를 잡아먹는다.
        // → BROADCAST_FG_TIMEOUT(10초) 초과 → ANR.
        Thread.sleep(11_000)
    }
}

// 등록은 일반 BR로:
// adb shell am broadcast -a com.example.SLOW
//
// logcat:
//   BroadcastQueue: Timeout of broadcast ...
//   ActivityManager: ANR in com.example.app (broadcast)
//   Reason: Broadcast of Intent { ... } not finished.
```

### 실험 3: 입력 큐 적체 확인

```kotlin
// 한 번에 5초를 넘기지 않더라도 누적으로 적체되는 경우.
class AccumulatedAnrActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            Box(Modifier.fillMaxSize().pointerInput(Unit) {
                detectTapGestures {
                    // 매 탭마다 1.2초 소요.
                    // 사용자가 빠르게 5번 연속 탭하면 마지막 입력 대기시간이 6초 → ANR.
                    Thread.sleep(1_200)
                }
            })
        }
    }
}
```

### 실험 4: 임계값을 코드로 가져오기

```bash
# 디바이스에서 현재 시스템의 ANR 관련 상수를 dumpsys로 간접 확인.
adb shell dumpsys activity settings | grep -i timeout
adb shell dumpsys input | grep -i timeout
```

---

## ⚡ 성능 임팩트

```
ANR이 사용자 경험에 주는 직접 영향:
  - ANR 다이얼로그 노출 → 즉시 부정 평가
  - "Close app" 선택 시 세션 종료, 재진입 시 콜드 스타트
  - 동일 세션에서 반복 ANR → 앱 신뢰 무너짐

ANR이 비즈니스에 주는 영향:
  Play Console 노출 페널티 (> 0.47%)
  → 신규 설치 감소 → 매출 감소
  Google Play "vital" 알림으로 개발자에게 압박

ANR을 줄이는 노력 → 자연스럽게 jank 개선으로 이어짐:
  메인 스레드 IO 제거 → ANR 예방 + jank 개선
  메인 스레드 락 경합 제거 → ANR 예방 + 프레임 지터 감소

  반대로 jank 개선이 ANR 개선을 100% 보장하지는 않음:
  단발성 무거운 작업(예: 콜드 시작 직후 200ms 측정 패스)은
  jank만 만들고 ANR은 안 만들 수 있음.
  ANR은 "절대 임계"를 넘어야 발생.
```

```
임계값 근거 (인지 심리학 + 사용자 조사):
  100ms — "즉시 반응" 한계 (Nielsen)
  1s   — "흐름 유지" 한계
  5s   — "사용자가 다른 행동을 시도하기 시작"
  10s  — "사용자가 앱을 종료하려 함"

  Android는 5s를 입력 ANR 임계로 채택.
  IME/IMM 응답이나 시스템 다이얼로그 임계도 비슷한 범위.
```

---

## 🤔 트레이드오프

```
임계값을 더 짧게(예: 3초)?
  ✅ 더 빠른 사용자 보호
  ❌ 정당한 작업(콜드 시작, 큰 DB 마이그레이션)이 ANR로 잘못 분류
  ❌ 디바이스 성능 차이로 저가 기기에서 거짓 양성 폭증

임계값을 더 길게(예: 10초)?
  ✅ 거짓 양성 감소
  ❌ 사용자가 5초 시점에 이미 "고장" 인식
  ❌ 사용자 보호 의미가 약해짐
  → 5초가 인지 임계와 보호 능력의 균형점

포그라운드/백그라운드 구분의 트레이드오프:
  ✅ 백그라운드 작업에 충분한 시간 부여
  ❌ 백그라운드 ANR이 사용자 시야 밖에서 누적되어
     포그라운드 진입 시 메인 스레드가 이미 막혀 있을 수 있음
  → 개발자가 백그라운드 ANR도 적극 모니터링해야 함

Google Play의 0.47% 임계:
  ✅ 명확한 객관 지표
  ❌ 일부 기기/지역 편향이 ANR rate를 왜곡할 수 있음
  ❌ 절대값 임계라 신규 앱이 작은 표본에서 일시적으로 초과하기 쉬움
```

---

## 📌 핵심 정리

```
ANR은 메인 스레드 점유가 아닌 "입력 미처리 시간"으로 정의된다
  Input ANR = InputDispatcher가 5초 안에 finished 신호를 못 받음
  단발 sleep이 아니어도 누적 점유로 발생 가능

임계값은 컨텍스트마다 다르다
  입력 5초 < BR FG 10초 < Service FG 20초
  백그라운드는 6배 가량 길게 (BR BG 60s, Service BG 200s)
  ContentProvider 게시 10초

포그라운드 vs 백그라운드는 사용자 인지 기준
  포그라운드 ANR → 다이얼로그 (또는 silent)
  백그라운드 ANR → 로그에만 기록, 그러나 Play vitals 집계는 동일

system_server가 감지
  Input ANR: native InputDispatcher::onAnrLocked → AMS
  Service/BR/CP ANR: AMS 자체 타임아웃 메시지
  최종적으로 AnrHelper가 traces 덤프 + 다이얼로그 처리

Google Play 메트릭
  사용자 단위 ANR rate > 0.47% → bad behavior
  > 1.24% → excessive
  프로덕션의 실 디바이스에서만 드러나는 ANR이 많음

연결
  Ch3-02 ANR 메커니즘 → MessageQueue, Looper, anr_helper 내부
  Ch3-03 흔한 원인 → 메인 스레드 IO, 락
  android-framework-internals → Choreographer·메인 스레드 토대
```

---

## 🤔 생각해볼 문제

**Q1.** 메인 스레드에서 매 200ms마다 30ms씩 일하는 코드와, 한 번에 6초간 일하는 코드 — 둘 중 어느 쪽이 ANR을 더 잘 일으키는가? 그 이유는?

**Q2.** 포그라운드 BroadcastReceiver의 ANR 임계가 10초인데, 입력 ANR은 5초다. 같은 메인 스레드를 공유함에도 임계가 다른 이유를 사용자 인지 모델로 설명해보라.

**Q3.** 어떤 앱이 Play Console의 ANR rate가 0.5%로 나왔다. 개발자는 로컬 디바이스에서는 ANR을 한 번도 재현하지 못했다. 어떤 차이가 이 격차를 만들 수 있으며, 어디서부터 측정해야 하는가?

> 💡 **해설**
>
> **Q1.** 명백히 후자 — 한 번에 6초 — 가 ANR을 일으킨다. ANR 판정의 척도는 *입력이 큐에서 처리되기까지의 대기 시간*이다. 매 200ms마다 30ms씩 일하면 메인 스레드는 70% 가량 idle이고, 그 사이 입력이 들어오면 곧바로 처리된다. 6초 sleep은 입력 큐의 가장 오래된 이벤트의 대기 시간이 직선적으로 5초를 넘어가므로 즉시 ANR이다. 단, 매 100ms마다 90ms씩 일하는 경우라면 짧은 점유라도 누적되어 입력 처리 지연이 5초를 넘길 수 있다. 핵심은 "메인 스레드가 얼마나 바쁜가"가 아니라 "큐에서 입력이 얼마나 기다리는가"라는 점이다.
>
> **Q2.** 사용자가 보고 있는 대상이 다르다. 입력 ANR은 *사용자가 방금 탭한 결과*가 안 오는 상황이다. 사용자는 "내 입력이 먹혔나"를 1~2초 만에 의심하기 시작하고 5초가 한계다. 반면 BroadcastReceiver의 onReceive는 사용자가 직접 트리거한 상황이 아니거나, 트리거했어도 "백그라운드에서 처리 중"이라는 멘탈 모델이 있다 — 가령 "공유 시트를 통해 이미지 전송" 같은 시나리오에서 사용자는 10초 정도까지는 기다린다. 또 리시버는 *어차피 끝나면 결과가 다른 컴포넌트(서비스, 액티비티)로 전달되는* 짧은 작업이라는 가정이 있어 5초보다는 여유를 주되, 그래도 메인 스레드를 막는 위험은 그대로이므로 무한정 허용하지 않는다. 그 절충이 10초다.
>
> **Q3.** 격차의 주범은 기기·메모리·로드 다양성이다. 개발 디바이스는 보통 고사양·낮은 메모리 압박·캐시 hot 상태인 반면, 프로덕션 사용자의 30%는 저가 기기, 50% 이상은 백그라운드 앱이 많은 상태, 일부는 메모리 압박으로 GC가 자주 도는 상태다. 같은 코드가 디바이스에서 200ms 걸리는 작업이 저가 기기 + 메모리 압박 + 콜드 캐시에서 6초가 걸려 ANR을 만들 수 있다. 측정은 (1) Play Console ANR 상세에서 stack trace의 메인 스레드 함수를 보고, (2) 그 함수가 의존하는 IO/락/네트워크를 식별, (3) Macrobenchmark로 저사양 기기와 메모리 압박 상태(`adb shell am send-trim-memory`)에서 재현, (4) Perfetto로 해당 함수의 실제 소요를 트레이스. 추측 없이 *프로덕션 분포를 시뮬레이션*하는 것이 출발점이다.

---

<div align="center">

**[⬅️ 이전: 애니메이션과 프레임 정렬](../rendering-and-jank/06-animation-frame-alignment.md)** | **[다음: ANR 메커니즘 ➡️](./02-anr-mechanism.md)**

</div>
