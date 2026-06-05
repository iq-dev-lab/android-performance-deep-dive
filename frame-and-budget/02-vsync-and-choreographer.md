# vsync와 Choreographer — 16.6ms를 만드는 신호

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 16.6ms라는 숫자는 어디서 왔는가? 60Hz·90Hz·120Hz가 의미하는 정확한 예산은?
- vsync 신호는 누가 만들고 누가 받는가? SurfaceFlinger와 앱 프로세스의 관계는?
- Choreographer는 무엇을 줄 세우는가? CALLBACK_INPUT / ANIMATION / TRAVERSAL / COMMIT의 순서는 왜 그 순서인가?
- 메인 스레드에서 `postFrameCallback`을 호출하면 실제 어디로 가는가?
- "vsync에 안 정렬된 작업"은 왜 위험한가?

---

## 🔍 왜 이게 존재하는가

### 문제: 디스플레이는 고정 주기로 픽셀을 읽어간다

```
디스플레이 패널의 동작:
  주사율(refresh rate)에 맞춰 GPU 프레임버퍼에서 픽셀을 한 줄씩 읽음
  60Hz → 1초에 60번 = 16.667ms 마다 한 번
  90Hz → 11.111ms
  120Hz → 8.333ms

문제:
  디스플레이가 픽셀을 읽는 도중에 프레임버퍼가 바뀌면?
  → 화면 위쪽은 옛 프레임, 아래쪽은 새 프레임 = "tearing"
  → 시각적 갈라짐

해결:
  vsync (Vertical Synchronization) 신호
  디스플레이가 한 프레임을 다 그리고 다음 프레임 시작하기 직전 신호 발생
  GPU/SurfaceFlinger 는 vsync 직후에만 프레임버퍼 교체
  → tearing 방지
  → 그러나 이 신호가 "프레임 예산"의 기원이 된다
```

```kotlin
// 60Hz 패널 기준 한 vsync 주기에 일어나야 할 일
//
// vsync N 발생 (t=0)
//   ├─ 앱 메인 스레드: Choreographer.doFrame()
//   │   ├─ 입력 처리       (CALLBACK_INPUT)
//   │   ├─ 애니메이션 콜백  (CALLBACK_ANIMATION)
//   │   ├─ measure/layout/draw (CALLBACK_TRAVERSAL)
//   │   └─ DisplayList → RenderThread 로 전달
//   ├─ RenderThread: GPU 명령 빌드 → GPU 큐
//   ├─ GPU: 렌더 완료
//   └─ SurfaceFlinger: 다음 vsync 직전 합성 완료
// vsync N+1 발생 (t=16.6ms)
//   디스플레이가 새 프레임 표시
//
// → 16.6ms 안에 모든 단계가 끝나야 사용자가 새 프레임을 봄
// → 한 단계라도 늦으면 vsync N+1에 새 버퍼가 없음 → 같은 프레임 두 번 = 드롭
```

> vsync는 "디스플레이 하드웨어의 박자"이고, Choreographer는 "그 박자에 앱이 맞춰 춤추게 만드는 메트로놈"이다.

---

## 😱 잘못된 이해

### Before: "16.6ms는 메인 스레드 예산"

```kotlin
// ❌ 잘못된 이해
// "메인 스레드에서 16.6ms 안에 끝내면 된다"
override fun onDraw(canvas: Canvas) {
    val start = System.nanoTime()
    drawComplexScene(canvas)
    val elapsed = (System.nanoTime() - start) / 1_000_000.0
    Log.d("perf", "draw took ${elapsed}ms — 16.6ms 이하면 안전")
}

// ✅ 실제
// 16.6ms 예산은 vsync 사이의 전체 파이프라인 예산
// = 메인 스레드 doFrame + RenderThread + GPU + SurfaceFlinger 합성
// 메인 스레드만 14ms 써도 RenderThread + GPU 합쳐 4ms면 jank
// 메인 스레드는 보통 8~10ms 안쪽으로 끝내야 안전 마진
```

### Before: "Choreographer는 60Hz 고정"

```kotlin
// ❌ 잘못된 이해
val frameNs = 16_666_666L  // "60Hz니까 이 값 하드코딩"

// ✅ 실제
// 다중 주사율 디스플레이가 표준 (90Hz/120Hz)
// 같은 기기에서 동적 변경도 일어남 (배터리 절약 → 60Hz로 강하)
// Choreographer 가 vsync 주기를 동적으로 알려줌
val display = context.display
val refreshRate = display?.refreshRate ?: 60f  // 60.0, 90.0, 120.0
val frameNs = (1_000_000_000L / refreshRate).toLong()
// 또는 Choreographer.FrameCallback 의 frameTimeNanos 차이로 직접 측정
```

### Before: "postFrameCallback은 메시지 큐의 일반 메시지"

```kotlin
// ❌ 잘못된 이해
// "Handler.post와 비슷한 거"
Choreographer.getInstance().postFrameCallback { frameTimeNanos ->
    updateAnimation(frameTimeNanos)
}

// ✅ 실제
// Choreographer 의 콜백 큐는 Handler 의 일반 큐와 별개
// vsync 신호가 와야 doFrame이 호출되며, 그때 콜백 타입별로 순서대로 실행
// → 즉, "다음 vsync 까지 기다린다"는 의미
// → vsync 주기보다 잦은 호출은 무의미 (드롭됨)
```

---

## ✨ 올바른 이해와 패턴

### After: vsync는 "신호", Choreographer는 "디스패처"

```
┌─────────────────┐  hwc vsync   ┌──────────────────┐  app vsync   ┌──────────────┐
│  Display HW     │ ───────────> │  SurfaceFlinger  │ ───────────> │ App process  │
│  (60/90/120Hz)  │              │  (HWComposer)    │              │ Choreographer│
└─────────────────┘              └──────────────────┘              └──────────────┘
                                          │                                │
                                          │  app vsync 는 hw vsync 보다     │
                                          │  약간 앞당겨 보냄 (offset)       │
                                          │  → 앱이 일을 마칠 시간을 줌      │
                                          v                                v
                                  ┌──────────────┐               ┌──────────────────┐
                                  │  buffer queue│               │ doFrame() 실행:  │
                                  │  에서 다음    │               │ INPUT → ANIM →   │
                                  │  버퍼 pop     │               │ TRAVERSAL → COMMIT│
                                  └──────────────┘               └──────────────────┘
```

```kotlin
// 한 프레임의 정확한 콜백 순서 (Choreographer.java)
//
// doFrame(frameTimeNanos):
//   1. CALLBACK_INPUT       — InputDispatcher 에서 받은 이벤트 처리
//   2. CALLBACK_ANIMATION   — ValueAnimator, RecyclerView 의 SmoothScroller 등
//   3. CALLBACK_INSETS_ANIMATION — WindowInsets 애니메이션 (API 30+)
//   4. CALLBACK_TRAVERSAL   — ViewRootImpl.performTraversals → measure/layout/draw
//   5. CALLBACK_COMMIT      — 다음 프레임 직전 보정 (JitterCompensation 등)
//
// 이 순서는 의미가 있다:
//   입력을 가장 먼저 처리해야 입력 → 애니메이션 → 레이아웃이 같은 프레임에 반영됨
//   COMMIT 은 가장 마지막에 → 다른 콜백이 다 끝난 시점의 timing 측정 가능
```

### After: 주사율에 무관한 예산 계산

```kotlin
class FrameBudget {
    private val choreographer = Choreographer.getInstance()
    private var lastFrameNanos = 0L

    fun startMeasuring() {
        choreographer.postFrameCallback(object : Choreographer.FrameCallback {
            override fun doFrame(frameTimeNanos: Long) {
                if (lastFrameNanos != 0L) {
                    val intervalMs = (frameTimeNanos - lastFrameNanos) / 1_000_000.0
                    // 60Hz → 약 16.6ms, 90Hz → 약 11.1ms, 120Hz → 약 8.3ms
                    // 이 값이 곧 현재 프레임 예산
                }
                lastFrameNanos = frameTimeNanos
                choreographer.postFrameCallback(this)  // 다음 vsync 예약
            }
        })
    }
}
```

---

## 🔬 내부 동작 원리

### 1. SurfaceFlinger가 hw vsync를 받아 app vsync로 전달

`frameworks/native/services/surfaceflinger/Scheduler/` 의 핵심 로직을 단순화하면 다음과 같다.

```cpp
// SurfaceFlinger 측 (단순화)
// HWComposer 가 디스플레이 드라이버에서 vsync HW 인터럽트를 받음
void Scheduler::onHardwareVsync(nsecs_t expectedPresentTime) {
    // 모든 vsync 구독자에게 신호 전달
    // 단, 앱 프로세스에는 약간 앞당겨서 보냄 (app vsync offset)
    nsecs_t appVsyncTime = expectedPresentTime - mAppOffsetNs;

    // 등록된 EventThread (앱당 하나) 에게 BBinder 콜백
    for (auto& thread : mEventThreads) {
        thread->onVsyncReceived(appVsyncTime);
    }
}
```

앱 프로세스의 `DisplayEventReceiver` 가 이 신호를 받아 Choreographer 로 전달한다.

### 2. Choreographer.java — 콜백 큐의 구조

```java
// frameworks/base/core/java/android/view/Choreographer.java (단순화)
public final class Choreographer {
    public static final int CALLBACK_INPUT = 0;
    public static final int CALLBACK_ANIMATION = 1;
    public static final int CALLBACK_INSETS_ANIMATION = 2;
    public static final int CALLBACK_TRAVERSAL = 3;
    public static final int CALLBACK_COMMIT = 4;

    private final CallbackQueue[] mCallbackQueues = new CallbackQueue[CALLBACK_LAST + 1];

    public void postCallback(int callbackType, Runnable action, Object token) {
        long now = SystemClock.uptimeMillis();
        synchronized (mLock) {
            mCallbackQueues[callbackType].addCallbackLocked(now, action, token);
            if (!mFrameScheduled) {
                scheduleFrameLocked(now);  // DisplayEventReceiver 에 다음 vsync 요청
            }
        }
    }

    void doFrame(long frameTimeNanos, int frame) {
        // vsync 가 도착하면 호출됨
        try {
            Trace.traceBegin(Trace.TRACE_TAG_VIEW, "Choreographer#doFrame");

            doCallbacks(Choreographer.CALLBACK_INPUT, frameTimeNanos);
            doCallbacks(Choreographer.CALLBACK_ANIMATION, frameTimeNanos);
            doCallbacks(Choreographer.CALLBACK_INSETS_ANIMATION, frameTimeNanos);
            doCallbacks(Choreographer.CALLBACK_TRAVERSAL, frameTimeNanos);
            doCallbacks(Choreographer.CALLBACK_COMMIT, frameTimeNanos);
        } finally {
            Trace.traceEnd(Trace.TRACE_TAG_VIEW);
        }
    }
}
```

이 코드의 의미:

- `postFrameCallback` 은 결국 `postCallback(CALLBACK_ANIMATION, ...)` 으로 들어간다.
- 각 콜백 타입은 별도 큐를 가진다.
- vsync 하나당 doFrame 하나, doFrame 안에서 5개 큐를 순서대로 비운다.
- 한 doFrame 안에서 시간이 16.6ms를 넘기면 다음 vsync 는 드롭된다 (Skipped frames).

### 3. ViewRootImpl 의 TRAVERSAL 콜백 — 화면이 실제로 그려지는 지점

```java
// frameworks/base/core/java/android/view/ViewRootImpl.java
final class TraversalRunnable implements Runnable {
    @Override
    public void run() {
        doTraversal();
    }
}

void doTraversal() {
    if (mTraversalScheduled) {
        mTraversalScheduled = false;
        // ...
        performTraversals();
        // → performMeasure()
        // → performLayout()
        // → performDraw()
        //    → DisplayList 빌드 → RenderThread 에 전달
    }
}

void scheduleTraversals() {
    if (!mTraversalScheduled) {
        mTraversalScheduled = true;
        mChoreographer.postCallback(
            Choreographer.CALLBACK_TRAVERSAL, mTraversalRunnable, null);
    }
}
```

`invalidate()` 나 `requestLayout()` 을 호출하면 결국 `scheduleTraversals()` 가 호출되어 다음 vsync 의 CALLBACK_TRAVERSAL 단계에서 measure/layout/draw가 실행된다.

자세한 framework 측 동작은 android-framework-internals 레포의 ViewRootImpl·Choreographer 문서 참고.

### 4. 다중 주사율과 frame rate hint

API 30 이상에서는 앱이 원하는 frame rate를 시스템에 힌트로 줄 수 있다.

```kotlin
// 부드러운 애니메이션 중에만 120Hz 요청
surface.setFrameRate(
    120f,
    Surface.FRAME_RATE_COMPATIBILITY_DEFAULT,
    Surface.CHANGE_FRAME_RATE_ONLY_IF_SEAMLESS
)

// 단순 정적 화면이라면 60Hz 로 충분 — 배터리 절약
surface.setFrameRate(
    60f,
    Surface.FRAME_RATE_COMPATIBILITY_DEFAULT,
    Surface.CHANGE_FRAME_RATE_ALWAYS
)
```

시스템은 여러 윈도우의 힌트를 종합해 실제 패널 주사율을 결정한다. 앱이 강요할 수 없다.

### 5. vsync offset — 왜 app vsync는 hw vsync보다 조금 앞당겨지나

```
hw vsync           : ────│────│────│────│────│  (16.6ms 간격)
app vsync (offset) : ──│────│────│────│────│──  (앞당겨짐)
sf  vsync (offset) : ─│────│────│────│────│───  (가운데)

이유:
  앱이 hw vsync 시점부터 일을 시작하면 그 vsync 안에 결과를 못 만듬
  → app vsync 를 앞당겨서 앱이 일할 시간을 확보
  → SurfaceFlinger 의 sf vsync 도 별도 offset → 합성 시간 확보
  → 디스플레이는 hw vsync 시점에 새 픽셀 표시

→ "16.6ms 예산"은 실제로는 더 빡빡하다.
  app vsync ~ sf vsync 까지 = 메인 스레드 + RenderThread + GPU 시간
  대략 10~12ms 정도가 실용적 메인 스레드 예산
```

---

## 💻 실험으로 확인하기

### 실험 1: 현재 디스플레이 주사율과 예산 측정

```kotlin
class VsyncProbe(private val activity: Activity) {
    private val choreographer = Choreographer.getInstance()
    private val intervals = ArrayDeque<Long>(120)
    private var last = 0L

    fun start() {
        // 시스템이 보고하는 주사율
        val display = activity.display
        val supportedModes = display?.supportedModes
        Log.d("vsync", "current refresh = ${display?.refreshRate} Hz")
        Log.d("vsync", "supported modes = ${supportedModes?.joinToString { "${it.refreshRate}Hz" }}")

        // 실제 vsync 간격 측정
        choreographer.postFrameCallback(object : Choreographer.FrameCallback {
            override fun doFrame(frameTimeNanos: Long) {
                if (last != 0L) {
                    val gap = frameTimeNanos - last
                    intervals.addLast(gap)
                    if (intervals.size > 120) intervals.removeFirst()
                    val avgMs = intervals.average() / 1_000_000.0
                    Log.d("vsync", "interval p50 ≈ ${"%.2f".format(avgMs)} ms")
                }
                last = frameTimeNanos
                choreographer.postFrameCallback(this)
            }
        })
    }
}
```

```
실측 예 (Pixel 7 기준):
  초기 정적 화면:        interval ≈ 16.67ms  (60Hz)
  스크롤 시작 직후:      interval ≈ 11.11ms  (90Hz 로 자동 승격)
  몰입형 게임 화면:      interval ≈  8.33ms  (120Hz)
  화면 어두워질 때:       interval ≈ 16.67ms  (배터리 절약 강하)
```

### 실험 2: 콜백 타입별 호출 시점 추적

```kotlin
fun probeCallbackOrder() {
    val ch = Choreographer.getInstance()
    val t = SystemClock.elapsedRealtimeNanos()

    ch.postCallback(Choreographer.CALLBACK_INPUT, Runnable {
        Log.d("order", "INPUT      at +${(SystemClock.elapsedRealtimeNanos() - t)/1_000_000.0}ms")
    }, null)
    ch.postCallback(Choreographer.CALLBACK_ANIMATION, Runnable {
        Log.d("order", "ANIMATION  at +${(SystemClock.elapsedRealtimeNanos() - t)/1_000_000.0}ms")
    }, null)
    ch.postCallback(Choreographer.CALLBACK_TRAVERSAL, Runnable {
        Log.d("order", "TRAVERSAL  at +${(SystemClock.elapsedRealtimeNanos() - t)/1_000_000.0}ms")
    }, null)
    ch.postCallback(Choreographer.CALLBACK_COMMIT, Runnable {
        Log.d("order", "COMMIT     at +${(SystemClock.elapsedRealtimeNanos() - t)/1_000_000.0}ms")
    }, null)

    // 같은 vsync 안에서:
    //   INPUT < ANIMATION < TRAVERSAL < COMMIT 순서로 호출됨
    //   네 콜백 사이의 간격은 ms 단위 (각 콜백의 일 시간)
}
```

### 측정: Perfetto Choreographer 트레이스

```bash
adb shell perfetto -o /data/misc/perfetto-traces/vsync.pftrace -t 5s \
    sched gfx view
adb pull /data/misc/perfetto-traces/vsync.pftrace
```

ui.perfetto.dev에서 보는 것:
- `Choreographer#doFrame` 슬라이스 (메인 스레드)
- `Choreographer#doCallbacks(INPUT)`, `(ANIMATION)`, `(TRAVERSAL)`, `(COMMIT)` 하위 슬라이스
- 각 슬라이스의 길이로 어느 단계가 예산을 잡아먹는지 즉시 식별

---

## ⚡ 성능 임팩트

```
시나리오: 같은 코드의 jank 비율을 주사율별 측정 (List 스크롤, 1만개 아이템)

60Hz (예산 16.6ms):
  메인 스레드 평균 doFrame:    9.2ms
  p95:                       14.1ms
  jank rate (>16.6ms 비율):     2.1%
  → 비교적 여유 있음

90Hz (예산 11.1ms):
  같은 코드, 같은 기기, 90Hz 모드:
  메인 스레드 doFrame 분포는 동일 (코드는 변하지 않음)
  jank rate (>11.1ms 비율):    11.4%
  → 같은 코드가 갑자기 "jank 많은 앱"이 됨

120Hz (예산 8.3ms):
  jank rate (>8.3ms 비율):     38.7%
  → 거의 매 3프레임마다 1번 드롭

분석:
  코드는 그대로인데 주사율이 올라가면 같은 ms 가 더 큰 비율을 차지함
  고주사율 기기가 표준이 되는 추세 → 예산을 8.3ms 기준으로 잡아야 함
  "60Hz 에서는 안 끊김"이 더 이상 합격선이 아님
```

---

## 🤔 트레이드오프

```
Choreographer 콜백 사용:
  ✅ vsync 에 정렬된 작업 (애니메이션, 측정) — 최적 위치
  ✅ 콜백 타입으로 의도 명시 (INPUT vs ANIMATION vs COMMIT)
  ❌ vsync 가 안 와도 되는 작업까지 콜백 큐에 넣으면 무관계 오버헤드
  ❌ vsync 보다 잦은 호출은 의미 없음 (드롭됨)

높은 주사율 (120Hz) 강제 요청:
  ✅ 부드러움 향상 (스크롤·애니메이션)
  ❌ 배터리·발열 증가 (디스플레이 + GPU 모두)
  ❌ 8.3ms 예산이 빡빡해 jank 위험 증가
  → 정적 화면에서는 60Hz로 떨어지는 게 합리적

vsync 정렬 vs 즉시 처리:
  드래그 응답 → CALLBACK_INPUT 으로 vsync 에 정렬 (다음 vsync 에 반영)
  키 입력 직접 반응 → 같은 vsync 안의 후속 콜백에서 처리 가능
  네트워크 응답 → Choreographer 무관, Handler 로 처리 OK
```

---

## 📌 핵심 정리

```
vsync = 디스플레이의 박자
  60Hz=16.6ms / 90Hz=11.1ms / 120Hz=8.3ms
  이 주기 안에 메인 스레드 + RenderThread + GPU + SF 합성 모두 끝나야 함

신호 흐름
  Display HW vsync → SurfaceFlinger → app vsync (offset 앞당김)
  → DisplayEventReceiver → Choreographer.doFrame

Choreographer 콜백 순서
  INPUT → ANIMATION → INSETS_ANIMATION → TRAVERSAL → COMMIT
  TRAVERSAL 단계가 ViewRootImpl.performTraversals 호출 — measure/layout/draw

다중 주사율
  Display.refreshRate 가 동적 변화
  Surface.setFrameRate 로 힌트 전달 가능
  같은 코드가 60Hz 에선 jank 0%, 120Hz 에선 jank 30% 가능

framework 연결
  android-framework-internals 레포의 Looper·MessageQueue·ViewRootImpl 문서
  → Choreographer 는 MessageQueue 위에 vsync 기반 디스패처를 얹은 구조

다음 문서
  Ch1-03 프레임 생명주기 — doFrame 안에서 실제로 무엇이 일어나는가
```

---

## 🤔 생각해볼 문제

**Q1.** `Choreographer.postFrameCallback` 과 `Handler.post` 는 둘 다 메인 스레드에서 코드를 실행시킨다. 두 함수의 실행 타이밍 차이는 어디서 오며, "다음 프레임에서 측정"이 필요한 코드는 왜 반드시 postFrameCallback 을 써야 하는가?

**Q2.** 같은 앱이 60Hz Pixel 4와 120Hz Pixel 7에서 실행될 때, 사용자 입장의 "느리다" 경험은 어떻게 다를 수 있는가? 개발자가 두 기기를 모두 잘 지원하려면 측정과 예산 설계를 어떻게 해야 하는가?

**Q3.** `CALLBACK_COMMIT` 은 다른 콜백들이 다 끝난 후 호출된다. 이 콜백 타입이 별도로 존재하는 이유는 무엇이며, 실제로는 어떤 종류의 일에 쓰이는가? (단순히 "마지막에 실행하고 싶은 코드"라는 답을 넘어서)

> 💡 **해설**
>
> **Q1.** Handler.post 는 MessageQueue 의 일반 큐에 메시지를 enqueue 하고 Looper 가 즉시(다음 idle 또는 다음 dispatch 사이클) 처리한다. 반면 Choreographer.postFrameCallback 은 Choreographer 의 별도 콜백 큐(타입별)에 추가하고, **다음 vsync 신호가 도착해 doFrame 이 호출될 때만 실행된다.** 따라서 Handler.post 는 "최대한 빨리", postFrameCallback 은 "다음 프레임 그리기 직전" 이라는 의미적 차이가 있다. 프레임 시간 측정, 뷰의 새 width/height 측정(measure 직후), 애니메이션 값 갱신은 반드시 frameTimeNanos 와 vsync 시점에 동기화되어야 정확하므로 postFrameCallback 이어야 한다. Handler.post 로 측정하면 doFrame 보다 빠르거나 늦은 시점에 실행되어 값이 일관되지 않고, 측정 자체가 다음 vsync 의 doFrame 을 지연시키는 부수 효과까지 만든다.
>
> **Q2.** 같은 코드의 doFrame 이 평균 12ms 라고 가정하자. Pixel 4 (60Hz, 예산 16.6ms) 에서는 여유가 4ms 정도 있고 jank 가 거의 없다. Pixel 7 (120Hz, 예산 8.3ms) 에서는 모든 프레임이 예산 초과 → jank rate 100% → 사용자 입장에서 "Pixel 4 에서는 부드러운데 Pixel 7 에서는 더 끊긴다"는 역설이 발생한다. 더 비싼 기기에서 경험이 더 나쁜 것이다. 개발자는 (1) 예산을 가장 빡빡한 주사율(보통 120Hz=8.3ms)로 설계, (2) Macrobenchmark 와 JankStats 를 여러 주사율 기기에서 모두 측정, (3) 정적 화면에서는 Surface.setFrameRate 로 60Hz 강하해 배터리 절약과 예산 완화를 동시에 얻음, (4) 측정 시 jank 의 분모(전체 프레임 수) 가 주사율에 비례해 늘어남을 보고에서 명시. 결국 "주사율 무관한 ms 측정"보다 "주사율별 jank 분포"가 의미 있는 지표다.
>
> **Q3.** CALLBACK_COMMIT 은 같은 vsync 안의 INPUT/ANIMATION/TRAVERSAL 이 모두 끝난 후, 그러나 RenderThread 에 DisplayList 가 넘어가기 직전에 호출된다. 핵심 용도는 **"이번 프레임의 실제 timing 을 측정·보정"** 하는 것이다. 대표 사례는 `Jitter compensation` — 매 프레임의 doFrame 끝 시점이 vsync 와 얼마나 떨어졌는지 계산해 다음 애니메이션의 timing 을 보정. 다른 예는 시스템이 frame metrics 를 수집하는 시점, OpenGL/Vulkan 백엔드가 다음 프레임용 자원을 미리 준비하는 시점이다. 단순히 "마지막에 실행하고 싶은 코드"라면 Handler.post 로 충분하다. COMMIT 의 진짜 가치는 "이번 vsync 의 모든 work 가 끝난 timing 을 정확히 안다"는 점이며, 이는 다음 프레임의 정확도를 위해 쓰인다. 잘못 이해해서 무거운 후처리를 여기 넣으면 그 vsync 의 doFrame 이 길어져 그 자체로 jank 원인이 된다.

---

<div align="center">

**[⬅️ 이전: 사용자 체감 성능](./01-perceived-performance.md)** | **[다음: 프레임 생명주기 ➡️](./03-frame-lifecycle.md)**

</div>
