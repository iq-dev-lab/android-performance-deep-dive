# 프레임 생명주기 — 입력에서 GPU까지

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 한 프레임은 정확히 어떤 단계들을 거치는가? 입력에서 픽셀까지의 끝까지 본 적이 있는가?
- 메인 스레드의 doFrame과 RenderThread의 일은 어떻게 분업하며 어디서 동기화되는가?
- DisplayList란 무엇이고, 왜 그것을 별도 스레드에 넘기는 설계가 부드러움에 결정적인가?
- 16.6ms 예산은 단계별로 어떻게 나뉘는가? 어느 단계가 가장 큰 비중을 차지하는가?
- HWUI 파이프라인이 깨지면 어디서 어떻게 보이는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "프레임이 느리다"를 단계로 환원해야 한다

```
시나리오: "스크롤하면 끊긴다"

이대로는 못 고친다.
어디가 느린지 모르면 어디를 고쳐야 할지 모른다.

가능한 후보 단계:
  [a] 입력 이벤트 디스패치가 늦음
  [b] onTouchEvent 처리에서 무거운 일
  [c] measure 패스가 깊은 뷰 계층에서 폭주
  [d] layout 패스가 ConstraintLayout 의 SAT 풀이로 길어짐
  [e] draw 패스에서 Canvas 명령 폭주
  [f] DisplayList 빌드가 큼
  [g] RenderThread 가 직전 프레임 GPU 대기로 블로킹됨
  [h] GPU 가 텍스처 업로드 stall
  [i] SurfaceFlinger 합성이 길어짐

각각 다른 도구·다른 트레이스·다른 코드 위치에서 고친다.
프레임 생명주기를 모르면 단계 자체를 식별할 수 없다.
```

```kotlin
// "끊긴다"의 코드적 답이 한 가지가 아닌 이유
// 단계 [c] measure 폭주:    뷰 계층 평탄화 / Compose 안정성 (Ch2-03, Ch2-04)
// 단계 [e] draw 폭주:       오버드로 제거 (Ch2-02)
// 단계 [g] GPU 대기:        텍스처 압축·해상도 조절 (gpu-graphics 레포)
// 단계 [i] 합성 길어짐:     SurfaceView 도입 검토

// → 같은 증상, 다른 단계, 다른 처방.
// → 단계를 모르고 "끊김 = 메인 스레드 가볍게" 같은 일반론은
//   엉뚱한 곳을 만져 시간만 쓰고 jank 는 그대로
```

> 한 프레임은 약 10개의 서로 다른 단계로 분해할 수 있다. 각 단계는 분석 도구·예산·수정 방법이 다르다.

---

## 😱 잘못된 이해

### Before: "프레임 = 한 번의 draw"

```kotlin
// ❌ 잘못된 이해
// "프레임이 느리면 onDraw 가 느린 것"
class MyView : View(...) {
    override fun onDraw(canvas: Canvas) {
        // 여기만 빠르면 프레임이 빠르다고 생각
    }
}

// ✅ 실제
// onDraw 는 measure → layout → draw 중 draw 만의 일
// 그리고 draw 도 메인 스레드의 일부 (DisplayList 빌드)일 뿐
// 실제 픽셀 출력까지는 RenderThread + GPU + SurfaceFlinger 의 일이 남음
// onDraw 가 1ms 여도 measure 가 12ms 면 jank
```

### Before: "RenderThread가 알아서 다 한다"

```kotlin
// ❌ 잘못된 이해
// "메인 스레드는 명령만 던지고 RenderThread 가 그린다"

// ✅ 실제
// RenderThread 는 명령을 GPU 큐에 빌드해서 던질 뿐
// GPU 자체 부하 (텍스처 업로드, 셰이더 컴파일) 는 별개
// 그리고 RenderThread 는 메인 스레드 의 doFrame 이 끝나야만
// DisplayList 를 받아 일을 시작할 수 있음
// → 메인 스레드 doFrame 시간 = RenderThread 시작 지연
```

### Before: "draw 가 가벼우면 모든 게 가볍다"

```kotlin
// ❌ 잘못된 이해
override fun draw(canvas: Canvas) {
    canvas.drawColor(Color.WHITE)  // "한 줄이라 빠름"
}

// ✅ 실제
// 이 한 줄도:
//   - DisplayList 에 명령 추가 (메인 스레드)
//   - DisplayList → RenderThread 로 IPC
//   - RenderThread 가 GPU 명령 빌드 (Vulkan/GLES)
//   - GPU 가 픽셀 페인트
//   - SurfaceFlinger 가 합성
//   각 단계마다 비용. 단순한 코드의 비용은 GPU·합성에 더 크다.
// → 코드 줄 수가 비용을 직접 반영하지 않는다.
```

---

## ✨ 올바른 이해와 패턴

### After: 한 프레임의 ASCII 생명주기 다이어그램

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  vsync N                                                          vsync N+1   │
│  │                                                                       │   │
│  ▼                                                                       ▼   │
│  ┌─────────────────────── 메인 스레드 (UI Thread) ──────────────────────────┐ │
│  │                                                                        │ │
│  │  [1] InputDispatcher → MessageQueue                                    │ │
│  │   │                                                                    │ │
│  │  [2] Choreographer.doFrame()                                           │ │
│  │   ├─ CALLBACK_INPUT      → onTouchEvent / GestureDetector              │ │
│  │   ├─ CALLBACK_ANIMATION  → ValueAnimator, SmoothScroller, Choreo callbacks│
│  │   ├─ CALLBACK_INSETS_ANIMATION → WindowInsetsAnimation                  │ │
│  │   ├─ CALLBACK_TRAVERSAL  → ViewRootImpl.performTraversals               │ │
│  │   │  ├─ performMeasure   (View.measure 재귀)                            │ │
│  │   │  ├─ performLayout    (View.layout 재귀)                             │ │
│  │   │  └─ performDraw      (Canvas → DisplayList 빌드)                    │ │
│  │   └─ CALLBACK_COMMIT     → frame metrics, jitter compensation           │ │
│  │                                                                        │ │
│  │  [3] Sync to RenderThread  (DisplayList 핸드오프 - 짧은 락)              │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  ┌─────────────────────── RenderThread ───────────────────────────────────┐ │
│  │  [4] DisplayList → GPU 명령 (DrawFrameTask)                             │ │
│  │   ├─ DamageAccumulator      (변경된 영역만 재그리기 계산)                  │ │
│  │   ├─ HWUI 의 BakedOpRenderer / FrameBuilder                            │ │
│  │   └─ Vulkan/OpenGL 명령 큐에 enqueue                                    │ │
│  │  [5] eglSwapBuffers / vkQueuePresent  → GPU 큐 제출                     │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  ┌─────────────────────── GPU + SurfaceFlinger ──────────────────────────┐  │
│  │  [6] GPU 가 명령 실행 (텍스처 샘플링, 셰이더, 픽셀 페인트)                  │  │
│  │  [7] BufferQueue 에 완성 버퍼 produce                                    │  │
│  │  [8] SurfaceFlinger (sf vsync) — 모든 윈도우의 버퍼 합성 (HWComposer)      │  │
│  │  [9] Display HW: vsync N+1 시점에 새 프레임 표시                          │  │
│  └────────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────┘

핵심:
  [1]~[3] 은 메인 스레드     : "UI 상태 결정"
  [4]~[5] 은 RenderThread    : "GPU 명령 빌드"
  [6]~[9] 은 GPU + SF        : "실제 픽셀 + 합성"
  한 vsync 안에 [1]~[9] 가 모두 끝나야 다음 vsync 에 새 프레임 표시
```

### After: 전형적 60Hz 앱의 단계별 평균 예산 분배

```
한 프레임 16.6ms 안의 단계별 평균 (스크롤 중인 RecyclerView, 보통의 앱):

  단계                       평균    p95    누적
  ─────────────────────────────────────────────
  Input dispatch              0.5    1.0    0.5
  CALLBACK_INPUT              0.3    0.8    0.8
  CALLBACK_ANIMATION          0.2    0.5    1.0
  performMeasure              2.8    5.5    3.8
  performLayout               1.4    3.0    5.2
  performDraw (DisplayList)   1.8    3.5    7.0
  Sync to RenderThread        0.4    0.8    7.4
  RenderThread (GPU 명령)      2.5    5.0    9.9
  GPU 실행                    1.8    4.0   11.7    (RT와 부분 병렬)
  SurfaceFlinger 합성          1.6    3.0   13.3
  ─────────────────────────────────────────────
                                     안전 마진  3.3

  → 메인 스레드 단독은 약 7ms (cumulative measure+layout+draw)
  → RenderThread + GPU 는 약 4ms
  → SurfaceFlinger 는 약 2ms

  → "메인 스레드 16.6ms 예산"은 거짓. 실용 예산은 10ms 안쪽.
```

---

## 🔬 내부 동작 원리

### 1. 입력 디스패치 — 가장 먼저 처리되는 이유

InputReader 가 evdev (`/dev/input/event*`) 에서 raw event 를 읽고, InputDispatcher 가 윈도우 매니저에 묻어 해당 윈도우의 메인 스레드 InputChannel 로 전송한다. 메인 스레드는 이를 받아 Choreographer 의 INPUT 콜백 큐에 enqueue 한다.

```java
// frameworks/base/core/java/android/view/InputEventReceiver.java (단순화)
private void dispatchInputEvent(int seq, InputEvent event) {
    mSeqMap.put(event.getSequenceNumber(), seq);
    onInputEvent(event);
    // → ViewRootImpl 의 InputStage chain
    // → 최종적으로 onTouchEvent 등 호출
}
```

입력이 가장 먼저 처리되는 이유는 **같은 프레임 안에 입력 → 애니메이션 → 레이아웃이 일관되게 반영되도록** 하기 위함이다. 입력으로 인한 setState 가 즉시 measure/layout/draw 에 반영되면 사용자는 "즉각 반응"을 인지한다.

### 2. measure 패스 — 깊이 우선 재귀

```java
// frameworks/base/core/java/android/view/ViewGroup.java (단순화)
@Override
protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
    final int count = getChildCount();
    for (int i = 0; i < count; i++) {
        final View child = getChildAt(i);
        measureChild(child, widthMeasureSpec, heightMeasureSpec);
        // measureChild → child.measure → child.onMeasure 재귀
    }
}
```

깊이 D, 노드 N 의 뷰 계층은 measure 비용이 O(N) 이며, 일부 ViewGroup 은 자식을 두 번 측정한다 (RelativeLayout, LinearLayout weight). 그 결과 실측은 O(N) ~ O(N²) 사이가 된다.

Compose 는 매 measure 가 한 번이지만 (RFC: single-pass measure) 리컴포지션 자체가 그 안에 들어간다. 자세한 측정 비용 분석은 Ch2-03 레이아웃 비용 참고.

### 3. draw 패스 — DisplayList 빌드

```java
// frameworks/base/core/java/android/view/View.java (단순화)
public void draw(Canvas canvas) {
    // 1. 배경
    drawBackground(canvas);
    // 2. 스크롤 페이드
    // 3. 자식들 그리기 → dispatchDraw
    // 4. 데코레이션 (foreground, scrollbar)
}

// 하드웨어 가속 모드에서 canvas 는 RecordingCanvas (DisplayListCanvas)
// 실제 픽셀이 아니라 명령을 "녹화"한다.
// 녹화된 DisplayList 는 RenderNode 에 저장되고 RenderThread 로 전달.
```

**핵심**: 메인 스레드의 `draw()` 는 실제 픽셀을 그리지 않는다. 명령을 기록할 뿐이다. 픽셀은 GPU 가 그린다.

### 4. RenderThread 와 DisplayList 핸드오프

```cpp
// frameworks/base/libs/hwui/renderthread/RenderProxy.cpp (단순화)
void RenderProxy::syncAndDrawFrame() {
    // [1] 메인 스레드가 RenderNode 트리(=DisplayList 묶음)에 락을 잡고
    // [2] RenderThread 가 그 트리의 스냅샷을 만든다
    // [3] 락 해제 → 메인 스레드는 다음 doFrame 으로 진행 가능
    // [4] RenderThread 는 자기 페이스로 GPU 명령 빌드
    mRenderThread.queue().post([=]() {
        DrawFrameTask::run(...);
    });
}
```

이 핸드오프 락은 짧다 (보통 1ms 미만). 그러나 RenderThread 가 직전 프레임 GPU 대기로 블로킹 중이면 메인 스레드도 락에서 기다리며 jank 가 된다.

자세한 RenderThread 동작은 Ch2-01 메인 스레드 vs RenderThread, gpu-graphics-deep-dive 레포 참고.

### 5. GPU 와 SurfaceFlinger — 비동기지만 결국 한 vsync 안에

GPU 가 명령 실행을 마치면 BufferQueue 의 슬롯 하나에 완성된 버퍼를 produce 한다. SurfaceFlinger 는 sf vsync 마다 모든 윈도우의 BufferQueue 를 검사하여 새 버퍼가 있으면 합성한다.

```
앱 윈도우 ─┐
상태바 ───┼─ SurfaceFlinger HWComposer ─→ 디스플레이
네비바 ───┘    (HWC 가 가능한 만큼 합성을 GPU 가 아닌 디스플레이 H/W에 위임)

HWComposer 의 합성 모드:
  - GPU composition: SurfaceFlinger 가 직접 모든 레이어를 GPU 로 합성 (느림)
  - HW overlay: 디스플레이 컨트롤러가 합성 (빠름, 전력 효율)
  → HWC 가 자동 결정. 레이어 수 > overlay 슬롯 수면 GPU로 fallback.
```

### 6. Triple buffering 과 deadline

```
시간 →

   메인        |frame N |frame N+1|frame N+2|
   RenderThread|         |frame N  |frame N+1|frame N+2|
   GPU         |             |frame N  |frame N+1|frame N+2|
   SF          |                  |frame N  |frame N+1|frame N+2|
   Display     |                       |frame N  |frame N+1|...

→ 같은 시점에 3~4개 프레임이 파이프라인 안에 있다.
→ 한 프레임의 deadline 은 vsync 발생 시점이 아니라
   "이 프레임이 SF 의 sf vsync에 합성될 수 있는 시점"
→ 실제로는 두 vsync 정도의 latency 가 입력 → 화면 사이에 존재
```

---

## 💻 실험으로 확인하기

### 실험 1: Perfetto 로 단계별 시간 측정

```bash
adb shell perfetto -o /data/misc/perfetto-traces/lifecycle.pftrace -t 10s \
    sched freq idle am wm gfx view binder_driver hal
# 동안 앱에서 스크롤 등 수행
adb pull /data/misc/perfetto-traces/lifecycle.pftrace
```

ui.perfetto.dev 에서:

```
메인 스레드 (UI Thread):
  Choreographer#doFrame                ← 전체 doFrame 시간
    ├─ animation                       ← CALLBACK_ANIMATION
    ├─ Choreographer#doCallbacks       ← TRAVERSAL
    │  ├─ measure                      ← measure 패스
    │  ├─ layout                       ← layout 패스
    │  └─ draw                         ← draw 패스 (DisplayList 빌드)
    └─ Trace.endSection

RenderThread:
  DrawFrame                            ← RenderThread 의 한 프레임
    ├─ syncFrameState                  ← 메인 스레드 sync (짧음)
    ├─ flush commands                  ← GPU 명령 큐 제출
    └─ eglSwapBuffers                  ← (GLES 모드)

이 다이어그램이 16.6ms 안에 빠짐없이 들어가야 함.
```

### 실험 2: ViewRootImpl 의 단계별 micro-bench

```kotlin
class FrameStageProbe(private val rootView: View) {
    private val choreographer = Choreographer.getInstance()
    private var t0 = 0L

    fun start() {
        // CALLBACK_INPUT 시작 시점 근사: doFrame 진입 시점을 잡으려면
        // 가장 먼저 INPUT 콜백에 진입하도록 등록
        choreographer.postCallback(Choreographer.CALLBACK_INPUT, Runnable {
            t0 = SystemClock.elapsedRealtimeNanos()
        }, null)

        // TRAVERSAL 직전(=ANIMATION 끝)
        choreographer.postCallback(Choreographer.CALLBACK_ANIMATION, Runnable {
            val t = (SystemClock.elapsedRealtimeNanos() - t0) / 1_000_000.0
            Log.d("stage", "to ANIMATION end ≈ ${t}ms")
        }, null)

        // COMMIT (TRAVERSAL 끝 후)
        choreographer.postCallback(Choreographer.CALLBACK_COMMIT, Runnable {
            val t = (SystemClock.elapsedRealtimeNanos() - t0) / 1_000_000.0
            Log.d("stage", "to COMMIT (after TRAVERSAL) ≈ ${t}ms")
        }, null)
    }
}
// → ANIMATION 끝 ~ COMMIT 사이의 시간이 곧 TRAVERSAL (measure+layout+draw)
```

### 실험 3: FrameMetrics 로 단계별 nanoseconds 직접 받기

```kotlin
// Window 의 OnFrameMetricsAvailableListener — 각 프레임의 단계별 nanos 보고
window.addOnFrameMetricsAvailableListener({ _, metrics, _ ->
    val unknownDelayNs = metrics.getMetric(FrameMetrics.UNKNOWN_DELAY_DURATION)
    val inputNs       = metrics.getMetric(FrameMetrics.INPUT_HANDLING_DURATION)
    val animationNs   = metrics.getMetric(FrameMetrics.ANIMATION_DURATION)
    val layoutMeasureNs = metrics.getMetric(FrameMetrics.LAYOUT_MEASURE_DURATION)
    val drawNs        = metrics.getMetric(FrameMetrics.DRAW_DURATION)
    val syncNs        = metrics.getMetric(FrameMetrics.SYNC_DURATION)
    val commandIssueNs = metrics.getMetric(FrameMetrics.COMMAND_ISSUE_DURATION)
    val swapBuffersNs = metrics.getMetric(FrameMetrics.SWAP_BUFFERS_DURATION)
    val totalNs       = metrics.getMetric(FrameMetrics.TOTAL_DURATION)

    Log.d("frame", "total=${totalNs/1_000_000}ms" +
        " measure+layout=${layoutMeasureNs/1_000_000}ms" +
        " draw=${drawNs/1_000_000}ms" +
        " GPU command=${commandIssueNs/1_000_000}ms")
}, Handler(Looper.getMainLooper()))
```

이게 가장 직접적인 단계별 분해다. JankStats 라이브러리도 내부적으로 이 API 를 쓴다.

### 측정: 단계별 분포 분석

```
샘플 100 프레임 분석:
  LAYOUT_MEASURE_DURATION  : median 3.2ms, p95 11.8ms ← p95 이상치 식별
  DRAW_DURATION            : median 1.4ms, p95 2.9ms
  COMMAND_ISSUE_DURATION   : median 1.8ms, p95 4.1ms

→ median 만 보면 모두 양호 (총 6ms).
→ 그러나 p95 합 = 18.8ms → 16.6ms 예산 초과 → jank 발생.
→ 가장 큰 후보는 measure 패스의 이상치.
→ Layout Inspector + Compose Compiler Metrics 로 가시화 (Ch2-03, Ch2-04)
```

---

## ⚡ 성능 임팩트

```
시나리오: 깊은 뷰 계층의 RecyclerView 아이템 (depth=8, ConstraintLayout)

Before (평탄화 전):
  LAYOUT_MEASURE_DURATION : median 8.4ms, p95 19.2ms
  DRAW_DURATION           : median 2.1ms
  RenderThread            : median 4.0ms
  Total p95               : 28.4ms     ← 16.6ms 초과 → 명확한 jank

After (ConstraintLayout depth=2 로 평탄화):
  LAYOUT_MEASURE_DURATION : median 2.8ms, p95 6.1ms
  DRAW_DURATION           : median 1.6ms
  RenderThread            : median 3.8ms (변화 적음)
  Total p95               : 12.9ms     ← 예산 안 → jank 0

분석:
  병목은 measure 패스였다 (FrameMetrics 로 직접 식별).
  RenderThread 는 처음부터 작았다 — GPU 비싼 것 같다는 추측은 틀렸다.
  draw 패스도 작았다 — 오버드로 의심도 틀렸다.
  단계 식별 없이 추측했다면 GPU 도구 시간만 썼을 가능성.
```

---

## 🤔 트레이드오프

```
파이프라인의 단계 수가 많은 설계:
  ✅ 단계별 병렬화 (메인 스레드 ⏵ RenderThread ⏵ GPU 가 부분 동시 실행)
  ✅ 단계별 디버깅 가능 (FrameMetrics 가 단계 분리)
  ❌ 한 vsync 안의 입력 → 화면 latency 가 약 1.5~2 vsync 누적
  ❌ 단계 간 핸드오프 비용 (Sync 약 0.4~0.8ms)

DisplayList 도입의 의미:
  ✅ 메인 스레드는 명령 빌드만 (GPU 대기 없음)
  ✅ RenderThread 가 GPU 와 비동기 통신
  ❌ DisplayList 가 크면 RenderThread → GPU 명령 빌드도 길어짐
  ❌ DisplayList 무효화·재빌드의 비용
  → 작은 무효화 영역으로 유지하는 것이 핵심 (damage region)

언제 SurfaceView/TextureView 로 우회?
  영상·게임처럼 GPU 가 별도 큐로 frame 을 produce 하는 경우
  → 메인 스레드와 무관하게 frame 가능
  → 그러나 합성 비용은 그대로
```

---

## 📌 핵심 정리

```
한 프레임의 단계
  Input → INPUT → ANIMATION → MEASURE → LAYOUT → DRAW(DisplayList 빌드)
        → Sync → RenderThread (GPU 명령) → GPU → SurfaceFlinger → Display

세 개의 다른 스레드/주체
  메인 스레드      : UI 상태 결정 + DisplayList 빌드
  RenderThread    : DisplayList → GPU 명령 큐
  GPU + SF       : 실제 픽셀 + 합성

DisplayList 의 핵심 역할
  메인 스레드는 명령 녹화만 (실제 그리기 X)
  RenderThread 가 비동기로 그리기 → 메인 스레드는 다음 일로 진행 가능
  핸드오프 락은 짧지만 RT 가 GPU 대기로 막히면 메인 스레드 잼

예산 분배 (60Hz 16.6ms 기준 전형)
  measure   : 2~3ms (p95 5~6ms)
  layout    : 1~2ms
  draw      : 1~2ms
  RT+GPU    : 3~5ms
  SF 합성   : 1~2ms
  → 메인 스레드 단독 실용 예산 ≈ 10ms

FrameMetrics API
  Window.addOnFrameMetricsAvailableListener
  각 프레임의 단계별 ns 직접 보고
  JankStats 의 내부 데이터 소스

다음 문서
  Ch1-04 jank의 정의 — 어느 단계든 합이 16.6ms 넘으면 드롭
  Ch2-01 메인 스레드 vs RenderThread — 두 스레드 분업의 상세
```

---

## 🤔 생각해볼 문제

**Q1.** 메인 스레드의 `performDraw()` 가 0.5ms 라고 측정되었다. 그러나 같은 앱에서 `FrameMetrics.COMMAND_ISSUE_DURATION` 은 6ms 이다. 이 차이의 의미는 무엇인가? draw 가 가벼우면 모든 게 가볍다는 통념이 왜 틀린지 설명하라.

**Q2.** 같은 vsync 안에 입력을 처리하고 그 결과를 화면에 반영하는 경우와, 입력 결과가 다음 vsync 의 프레임에서 보이는 경우가 있다. 어떤 조건이 둘을 가르는가? CALLBACK_INPUT 이 가장 먼저 호출되는 설계가 어떻게 이 결과에 기여하는가?

**Q3.** RenderThread 가 직전 프레임의 GPU 작업이 끝나기를 기다리느라 블로킹 중인 상태에서 메인 스레드의 doFrame 이 끝났다. 어떤 일이 벌어지며 사용자 입장에서 어떻게 보이는가? Perfetto 에서 이 상황을 어떻게 식별하는가?

> 💡 **해설**
>
> **Q1.** `performDraw` 는 메인 스레드가 Canvas (실제로는 RecordingCanvas) 에 명령을 녹화하는 시간이다. drawRect, drawText, drawBitmap 같은 메서드 호출이 DisplayList 에 enqueue 되는 시간 — 단순한 메모리 쓰기다. 반면 `COMMAND_ISSUE_DURATION` 은 RenderThread 가 그 DisplayList 를 순회하면서 실제 GPU API (Vulkan/GLES) 호출로 변환하는 시간이다. 이 단계에는 텍스처 바인딩, 셰이더 컴파일/캐시 조회, 정점 버퍼 업데이트, drawcall 큐잉 등이 포함되며 GPU 드라이버 와의 IPC 오버헤드까지 들어간다. 따라서 메인 스레드의 draw 가 0.5ms 여도 RenderThread 의 COMMAND_ISSUE 가 6ms 면 그 프레임의 RenderThread 단독 비용이 6ms 다. "draw 가 가벼우면 안전"이라는 통념은 메인 스레드만 보고 RenderThread 와 GPU 부담을 보지 않는 데서 온다. 부하의 위치를 식별하지 않으면 메인 스레드를 더 줄여도 jank 가 줄지 않는다.
>
> **Q2.** 입력 이벤트가 vsync N 직전에 도착했고, MessageQueue 에 enqueue 되었으나 vsync N 의 doFrame 이 이미 진행 중이거나 시작 직전인 경우 — InputDispatcher 가 자신의 입력을 그 doFrame 의 CALLBACK_INPUT 단계에서 처리하도록 inject 할 수 있다. 그러면 같은 vsync 안에서 입력 → setState → ANIMATION → measure → layout → draw 가 한꺼번에 진행되어 그 결과가 vsync N+1 에 화면에 보인다 (= "즉각 반응"). 반대로 vsync N 의 doFrame 이 이미 INPUT 단계를 지나간 후에 입력이 도착하면 그 입력은 vsync N+1 의 INPUT 단계에서 처리되며 결과는 vsync N+2 에 보인다 (= 한 프레임 더 늦음). CALLBACK_INPUT 이 가장 먼저인 설계는 "이번 vsync 에 들어온 가장 최신 입력을 우선 흡수해서 같은 프레임 안에 반영"이라는 의도를 구현한다. 입력 처리가 ANIMATION 이나 TRAVERSAL 보다 뒤였다면 항상 한 프레임 늦은 반응이 되었을 것이다.
>
> **Q3.** 메인 스레드의 doFrame 이 끝나면 `syncFrameState` 단계에서 RenderThread 와 핸드오프를 한다 — RenderNode 트리에 락을 잡고 변경사항을 RT 가 자기 사본으로 복사한 후 락을 풀어준다. RenderThread 가 직전 프레임의 GPU 명령 issue 또는 eglSwapBuffers 에서 블로킹 중이면 이 핸드오프 락에 메인 스레드가 기다리게 된다. 사용자 입장에서는 메인 스레드가 "할 일은 다 했는데" 다음 doFrame 이 늦어지는 형태 — 즉 그 프레임도 드롭, 다음 프레임도 시작이 늦어 연쇄 jank 가 발생한다. Perfetto 에서는 메인 스레드의 doFrame 끝에 `syncFrameState` 슬라이스가 비정상적으로 길어지고 (보통 0.5ms 미만 → 갑자기 5ms 이상), RenderThread 의 직전 프레임 `eglSwapBuffers` 가 길게 늘어진 형태로 식별된다. 원인은 보통 GPU 가 텍스처 업로드 stall, fragment shader 부담 과다, 또는 vsync 정렬 실패다 — gpu-graphics 레포의 GPU 파이프라인 문서가 깊이 다룬다.

---

<div align="center">

**[⬅️ 이전: vsync와 Choreographer](./02-vsync-and-choreographer.md)** | **[다음: jank의 정의 ➡️](./04-what-is-jank.md)**

</div>
