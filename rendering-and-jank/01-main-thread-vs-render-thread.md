# 메인 스레드 vs RenderThread — UI 준비와 GPU 제출의 분업

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 한 프레임을 만드는 일을 왜 두 스레드(메인·RenderThread)로 나눴는가?
- DisplayList는 정확히 무엇이며, 메인 → RenderThread로 *무엇이* 넘어가는가?
- 메인 스레드만 빠르면 jank가 사라지는가? RenderThread도 깨질 수 있는가?
- Perfetto에서 "메인 스레드 트랙"과 "RenderThread 트랙" 중 어디를 먼저 봐야 하는가?
- HWUI · Skia · Vulkan은 어디서 어떻게 연결되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 한 스레드가 UI 트리 빌드와 GPU 명령 제출을 다 하면 16.6ms를 못 지킨다

```kotlin
// 가상의 단일 스레드 렌더 (Honeycomb 이전 모델에 가깝다)
fun drawFrame() {
    // [1] 입력 디스패치 (1~3ms)
    InputDispatcher.process()
    // [2] 애니메이션 콜백 (1~2ms)
    Choreographer.doAnimations()
    // [3] measure / layout / draw (3~8ms)
    rootView.measure()
    rootView.layout()
    rootView.draw(canvas)         // ← 여기서 GPU 명령까지 만들고 제출
    // [4] GPU 큐에 명령 전송 + 동기화 (2~5ms)
    glFlush(); eglSwapBuffers()
}
// 합계 7~18ms. 입력이 한 번 길어지면 즉시 프레임 초과.
```

```
문제의 본질:
  "UI 트리를 만든다" 와 "GPU에 그림 명령을 던진다" 는 성격이 다르다.
  전자: Kotlin/Java 객체 트리 탐색, View 인스턴스 메서드 호출 — CPU 바운드
  후자: OpenGL/Vulkan API 호출, 텍스처 업로드, 동기화 — GPU 드라이버 바운드

  같은 스레드에 묶으면:
  [1] 메인 스레드의 일은 길어진다 (입력+레이아웃+드로우+제출)
  [2] GPU 명령을 만드는 동안 입력 이벤트는 큐에 쌓인다
  [3] 둘 중 하나만 느려도 프레임 16.6ms를 통째로 깬다
```

Android 4.1 (Project Butter) 이후로 Android는 **메인 스레드는 UI 객체 트리를 가지고 DisplayList만 만든다**, **RenderThread가 그 DisplayList를 GPU 명령으로 번역해 제출한다** 라는 분업 구조를 채택했습니다. 이 문서는 그 분업의 의미와 어디서 깨지는지를 다룹니다.

---

## 😱 잘못된 이해

### Before: "메인 스레드 = UI 스레드 = 그림도 그리는 스레드"

```kotlin
// ❌ 잘못된 이해
// "View.onDraw(canvas)에서 canvas.drawRect()가 실제로 픽셀을 GPU에 그린다"
// → 그래서 onDraw가 무거우면 GPU가 느려진다고 생각한다.

class MyView : View() {
    override fun onDraw(canvas: Canvas) {
        canvas.drawRect(rect, paint)
        // 이 호출은 GPU에 명령을 보내지 않는다.
        // DisplayList(=Skia의 RecordingCanvas)에 "drawRect" 명령을 *기록*만 한다.
    }
}

// ✅ 실제:
// onDraw가 호출되는 시점에 canvas는 "기록용 RecordingCanvas"다.
// 실제 GPU 명령 변환·제출은 RenderThread에서 별도로 일어난다.
// 메인 스레드의 onDraw가 느린 이유는 "그림이 무거워서"가 아니라
// "DisplayList를 기록하는 동안 객체 할당·계산이 길어서"이다.
```

### Before: "프레임이 깨지면 무조건 메인 스레드 잘못이다"

```kotlin
// ❌ 잘못된 이해
// "jank는 메인 스레드 16.6ms 초과뿐이다."

// ✅ 실제:
// 한 프레임의 총 시간 = 메인 스레드 시간 + RenderThread 시간 (실제로는 일부 파이프라인됨)
// 메인 스레드가 8ms 안에 끝나도 RenderThread가 15ms를 쓰면 프레임은 깨진다.
//
// 흔한 경우:
// [1] 큰 비트맵 첫 업로드 → RenderThread의 텍스처 업로드가 길다 (10~30ms 가능)
// [2] 복잡한 클립·셰이더·블러 → RenderThread/GPU에서 픽셀 처리가 길다
// [3] 큰 Canvas.saveLayer (오프스크린 버퍼) → 추가 GPU 패스
// 이 경우 메인 스레드 트랙은 한가한데 RenderThread 트랙이 빨갛게 길다.
```

---

## ✨ 올바른 이해와 패턴

### After: 두 스레드의 정확한 역할

```
메인 스레드 (UI thread, 보통 tid=프로세스 pid):
  • Choreographer.FrameCallback 수신
  • 입력 디스패치 (View.dispatchTouchEvent)
  • 애니메이션 진행 (Animator.doAnimationFrame)
  • View 트리 traversal:
       performMeasure / performLayout / performDraw
  • performDraw 안에서:
       각 View의 onDraw(RecordingCanvas) 호출
       → DisplayList(=Skia의 SkPicture/DisplayListData) 갱신
  • 갱신된 DisplayList "트리"를 RenderThread에 전달 (syncFrameState)
  • 여기까지 끝나면 메인 스레드는 다음 프레임 콜백 대기

RenderThread (process 내 별도 스레드, 이름: "RenderThread"):
  • 메인 스레드가 넘긴 DisplayList 트리를 받음
  • 변경된 노드만 GPU 명령으로 번역 (HWUI → Skia → OpenGL/Vulkan)
  • EGL/Vulkan에 commands flush, swap buffers
  • GPU 작업 완료 fence 대기 → 다음 프레임 동기화
```

### After: 메인 스레드가 끝났다 = 프레임이 보인다? — 아니다

```kotlin
// 메인 스레드 doFrame 흐름 (개념적)
fun doFrame(frameTimeNanos: Long) {
    // [1] 입력
    inputCallbacks.run(frameTimeNanos)
    // [2] 애니메이션
    animationCallbacks.run(frameTimeNanos)
    // [3] traversal (measure/layout/draw → DisplayList 기록)
    traversalCallbacks.run(frameTimeNanos)
    // [4] 메인 스레드는 RenderThread에 "syncFrameState" 신호만 보내고 끝
    //     → 다음 vsync 콜백 대기
    //
    // RenderThread는 그동안 GPU 명령 제출 진행
    // 둘은 *부분적으로 병렬*이지만, 다음 프레임 시작 전에 두 스레드 모두
    // 자기 일을 끝내야 한다.
}
```

핵심은 **"두 스레드가 16.6ms 안에 각자의 일을 끝내야 한다"** 입니다. 한쪽만 빠르면 의미가 없습니다.

---

## 🔬 내부 동작 원리

### 1. HWUI 파이프라인 — DisplayList가 두 스레드를 잇는다

```
frameworks/base/libs/hwui/ (네이티브 측)

메인 스레드 (Java/Kotlin)         RenderThread (네이티브)
┌──────────────────────┐         ┌──────────────────────┐
│ View.draw()          │         │ DrawFrameTask         │
│   ↓                  │         │   ↓                  │
│ updateDisplayListIfDirty  │ →→→ │ syncFrameState        │
│   - RecordingCanvas  │  sync   │ flushLayerUpdates     │
│   - drawRect/Path 기록 │         │ Skia/Vulkan에 명령    │
│   - 자식 View들 재귀  │         │ EGLContext::swap      │
└──────────────────────┘         └──────────────────────┘

DisplayList 의 정체:
  • Skia의 SkPicture 또는 RenderNode가 가진 draw 명령 시퀀스
  • "drawRect(0, 0, 100, 100, paint)" 같은 Op 들이 직렬화된 버퍼
  • Skia는 이 버퍼를 받아 GPU 명령으로 번역 (CPU 측 OpRender)
  • 변경되지 않은 RenderNode는 재기록 없이 그대로 재사용 → invalidate된 노드만 갱신
```

### 2. View.invalidate()의 의미 — 무엇이 다시 그려지는가

```kotlin
// View 시스템에서 invalidate는 "DisplayList를 다시 기록해야 한다"는 표시
view.invalidate()
// → View.mPrivateFlags |= PFLAG_INVALIDATED
// → 부모로 전파, 루트는 다음 traversal 때 이 View의 onDraw를 다시 호출
//
// 그러나 같은 RenderNode를 공유하는 자식들은 메인 스레드의 onDraw는 호출되지 않고,
// RenderThread에서 캐시된 DisplayList를 그대로 사용한다.
//
// 즉, "invalidate 안 한 View는 메인 스레드 작업이 0이다" — 이게 RenderNode의 핵심 이득.
```

### 3. RenderThread의 작업 — GPU 명령 제출과 텍스처 업로드

```
RenderThread가 하는 무거운 일:

[A] 텍스처 업로드
    BitmapFactory.decodeResource → RGBA 픽셀 데이터
    → 첫 그리기 시 GL_TEXTURE_2D 로 GPU에 업로드
    → 큰 이미지 (4096x4096 ARGB_8888 = 64MB) 는 업로드만 수십 ms

[B] 셰이더 컴파일
    LinearGradient, RadialGradient, BlurMaskFilter 등은 셰이더 변형 생성
    첫 사용 시 GLSL 컴파일 (수 ms 가능)
    → "첫 프레임만 유난히 느림" 의 한 원인

[C] saveLayer 처리
    Canvas.saveLayer = 오프스크린 버퍼에 그리고 합성
    → 추가 framebuffer, 추가 GPU 패스
    → CardView의 그림자, 둥근 모서리 clip 등에서 자주 발생

[D] GPU 명령 제출 + sync
    glDrawElements, vkCmdDraw...
    GPU가 끝나길 기다리는 fence (보통 다음 vsync 직전)
```

### 4. Skia → OpenGL/Vulkan 선택

```
Android 9 까지: OpenGL ES 백엔드가 기본
Android 10+: Skia 가 그래픽 스택의 단일 진입점
Android 12+: Vulkan 백엔드 비중 증가
  → DEBUG.hwui.renderer 시스템 프로퍼티로 변경 가능
  → 일부 기기는 기본이 vulkan/skiagl/skiavk

선택의 결과:
  • OpenGL ES: 드라이버 호환성 넓음, 그러나 멀티스레드 제출 약함
  • Vulkan: 멀티스레드 명령 버퍼 제출 가능, 오버헤드 적음
  → 같은 앱이 기기에 따라 RenderThread 시간이 다른 이유 중 하나
```

### 5. 메인 ↔ RenderThread 동기화 지점 — syncFrameState

```
한 프레임 안의 두 스레드의 일은 부분적으로 파이프라인된다:

  메인:    [입력][애님][트래버설      ][sync]──────────────
  Render:                              [GPU 명령][제출][fence]──

  메인 스레드의 traversal이 끝나면 syncFrameState가 호출되어
  현재 DisplayList 트리의 변경 사항을 RenderThread로 넘긴다.
  넘기는 동안은 두 스레드가 짧게 만나야 한다 (sync barrier).

  메인 스레드가 traversal을 18ms 끌면:
    → RenderThread 시작도 그만큼 늦어짐
    → 결과: 프레임 통째로 늦음

  RenderThread가 12ms 끌면 (텍스처 업로드 큰 이미지 등):
    → 메인은 다음 프레임 traversal을 끝낼 수 있지만 sync에서 대기
    → 결과: 다음 프레임도 늦어짐 → 연쇄 jank
```

> 더 깊은 GPU 측 동작은 `gpu-graphics-deep-dive` 의 SurfaceFlinger·BufferQueue 문서로 이어집니다.

---

## 💻 실험으로 확인하기

### 실험 1: Perfetto에서 두 트랙을 함께 보기

```bash
# 시스템 트레이스 캡처 (10초)
adb shell perfetto -o /data/misc/perfetto-traces/trace.perfetto-trace -t 10s \
    sched freq idle am wm gfx view binder_driver hal dalvik

# pull 후 ui.perfetto.dev에 드롭
adb pull /data/misc/perfetto-traces/trace.perfetto-trace

# 분석 포인트:
# [1] 앱 프로세스 트랙 열기
# [2] "메인 스레드" 와 "RenderThread" 두 행이 보임
# [3] "Expected Timeline" / "Actual Timeline" 트랙으로 jank 프레임 식별
# [4] jank 프레임에서 두 스레드 중 어느 쪽 막대가 16.6ms를 넘는지 확인
```

### 실험 2: 메인 스레드는 한가한데 RenderThread만 깨지는 케이스 — 큰 비트맵

```kotlin
// 4096x4096 ARGB_8888 비트맵을 첫 표시
class HeavyImageView(ctx: Context) : ImageView(ctx) {
    init {
        // 메인 스레드에서 decode (작은 비용)
        setImageBitmap(
            BitmapFactory.decodeResource(resources, R.raw.huge_image_4k)
        )
    }
}

// 결과:
//   메인 스레드 traversal: 4ms (이미지 디코드는 setImageBitmap에서 끝남, draw는 가벼움)
//   RenderThread:        28ms (4K 텍스처 업로드 + 첫 사용 셰이더 컴파일)
//   → 메인은 한가, RenderThread가 28ms → 두 프레임 드롭
```

### 실험 3: 측정 코드 — FrameMetrics 로 단계별 시간 보기

```kotlin
// Activity 에 부착
window.addOnFrameMetricsAvailableListener({ window, metrics, dropCountSinceLastInvocation ->
    val total       = metrics.getMetric(FrameMetrics.TOTAL_DURATION) / 1_000_000.0
    val unknownDelay = metrics.getMetric(FrameMetrics.UNKNOWN_DELAY_DURATION) / 1_000_000.0
    val input       = metrics.getMetric(FrameMetrics.INPUT_HANDLING_DURATION) / 1_000_000.0
    val animation   = metrics.getMetric(FrameMetrics.ANIMATION_DURATION) / 1_000_000.0
    val layout      = metrics.getMetric(FrameMetrics.LAYOUT_MEASURE_DURATION) / 1_000_000.0
    val draw        = metrics.getMetric(FrameMetrics.DRAW_DURATION) / 1_000_000.0       // 메인의 DisplayList 기록
    val sync        = metrics.getMetric(FrameMetrics.SYNC_DURATION) / 1_000_000.0       // 메인 → Render 동기화
    val commandIssue = metrics.getMetric(FrameMetrics.COMMAND_ISSUE_DURATION) / 1_000_000.0  // RenderThread의 GL 명령 제출
    val swap        = metrics.getMetric(FrameMetrics.SWAP_BUFFERS_DURATION) / 1_000_000.0    // RenderThread의 swap
    Log.d("FrameMetrics",
        "total=$total in=$input an=$animation la=$layout dr=$draw sy=$sync cmd=$commandIssue sw=$swap")
}, Handler(Looper.getMainLooper()))

// 출력 예 (정상):
// total=12.3 in=0.4 an=0.2 la=2.1 dr=3.0 sy=0.8 cmd=4.2 sw=1.6
//   → 메인 합계 ~5.7, RenderThread ~5.8

// 출력 예 (RenderThread 병목):
// total=24.8 in=0.3 an=0.1 la=1.8 dr=2.5 sy=0.6 cmd=18.0 sw=1.5
//   → cmd가 18ms → GPU 명령 제출이 병목 (saveLayer · 큰 텍스처 의심)
```

### 측정: Perfetto에서 보는 것

```
좋은 프레임:
  메인 스레드 막대:  ▮▮▮     (6ms)   [Choreographer#doFrame]
  RenderThread:           ▮▮▮▮  (7ms) [DrawFrame]
  Expected: 16.6ms   Actual: 13ms  → on-time

메인 스레드 jank:
  메인 스레드 막대:  ▮▮▮▮▮▮▮▮▮▮  (22ms) ← 빨강
  RenderThread:                  ▮▮▮  (4ms)
  → 원인: measure/layout 가 길거나, onDraw 안에서 객체 할당이 많거나, IO

RenderThread jank:
  메인 스레드 막대:  ▮▮▮ (4ms)
  RenderThread:        ▮▮▮▮▮▮▮▮▮▮▮▮▮ (20ms) ← 빨강
  → 원인: 큰 비트맵 첫 업로드, saveLayer 다수, 셰이더 첫 컴파일
```

---

## ⚡ 성능 임팩트

```
사례 1 — 메인 스레드 onDraw에서 객체 할당
  Before:
    onDraw 에서 Paint, Path를 매번 new
    → 메인 스레드 draw 단계 9ms, GC 발동
    → 전체 프레임 22ms (드롭)
  After:
    Paint/Path를 클래스 필드로 캐싱
    → draw 단계 2.5ms, GC 사라짐
    → 전체 프레임 11ms (on-time)
  분석: 메인 스레드 측 비용이 핵심이었다. RenderThread는 처음부터 한가했음.

사례 2 — 큰 이미지 다수 표시 시 RenderThread 폭주
  Before:
    full-resolution 비트맵 30장을 RecyclerView 첫 표시
    → RenderThread 한 프레임 35ms (텍스처 업로드)
    → 첫 스크롤 5프레임 연속 드롭
  After:
    Coil/Glide로 화면 크기에 맞춰 다운샘플링 (1080x1080 → 360x360)
    → 텍스처 업로드 합계 6ms
    → 첫 스크롤 드롭 0
  분석: 메인 스레드는 둘 다 짧았다. 차이는 RenderThread 트랙에서만 보였다.

사례 3 — saveLayer 다수 (CardView 그림자가 깊은 트리)
  Before:
    중첩 CardView가 5단 → 각각 elevation + clipToOutline
    → RenderThread 한 프레임 19ms (오프스크린 패스 다수)
  After:
    상위 1개만 그림자 유지, 나머지는 평면 처리
    → RenderThread 한 프레임 8ms
  분석: 메인 스레드 측 변화 없음. RenderThread 측 패스 수가 줄었다.
```

---

## 🤔 트레이드오프

```
RenderThread 도입 (Android 5.0+):
  ✅ 메인 스레드와 GPU 제출을 분리 → 둘이 부분 병렬
  ✅ DisplayList 캐싱 → invalidate 안 한 View는 메인 비용 0
  ✅ ViewPropertyAnimator 같은 일부 애니메이션은 메인 도움 없이 진행 가능
  ❌ 디버깅이 두 스레드를 같이 봐야 가능 (Perfetto 필수)
  ❌ 메인 스레드 일이 짧다고 "성능 좋다" 단정 불가
  ❌ syncFrameState 시점에 짧게 만나야 하므로 RenderThread가 길면 메인도 다음 프레임 지연

DisplayList(RenderNode) 캐싱:
  ✅ 변경 없는 트리는 RenderThread에서 그대로 재사용 → 메인 비용 0
  ❌ 작은 변경에도 invalidate가 부모로 전파되면 무효화 범위가 커짐
  → setLayerType(LAYER_TYPE_HARDWARE) 로 명시적 레이어 분리 가능 (메모리 비용)

언제 두 스레드를 따로 보지 않아도 되나:
  앱이 작고 비트맵이 작고 메인 스레드 일이 명확히 짧을 때
  → 실무에서는 거의 없다. 항상 두 트랙을 같이 봐라.
```

---

## 📌 핵심 정리

```
한 프레임 = 메인 스레드 + RenderThread 의 협업
  메인:        UI 트리 traversal → DisplayList 기록
  RenderThread: DisplayList → GPU 명령 → swap buffers
  둘 다 16.6ms 안에 끝나야 한다. 한쪽만 빨라도 부족.

onDraw는 GPU에 그리는 게 아니다
  Canvas는 RecordingCanvas → DisplayList에 명령 기록
  실제 GPU 명령은 RenderThread가 만들고 제출

invalidate 안 한 RenderNode 는 메인 비용 0
  변경된 가지만 traversal + 기록
  → "잘 쪼개진 뷰 계층 = 작은 invalidate 범위 = 메인 비용 감소"

Perfetto 에서 항상 두 트랙을 같이 본다
  메인 스레드 트랙 + RenderThread 트랙 + Expected/Actual Timeline
  jank 프레임에서 어느 쪽이 길어졌는지가 곧 진단

전형적 병목 위치
  메인 측: measure/layout 폭주, onDraw 객체 할당, GC
  Render 측: 큰 텍스처 업로드, saveLayer, 셰이더 첫 컴파일

연결
  framework-internals: Choreographer 가 doFrame 을 호출하는 메커니즘
  gpu-graphics: SurfaceFlinger·BufferQueue·GPU 파이프라인 다음 단계
  performance-testing: USE 방법론으로 어느 스레드의 utilization이 saturated인지
```

---

## 🤔 생각해볼 문제

**Q1.** `View.invalidate()` 를 호출하면 메인 스레드에서 그 View의 `onDraw()` 가 다시 호출된다. 그런데 같은 화면의 다른 View들도 다시 그려야 할까? RenderNode 캐시 관점에서 설명하라.

**Q2.** 어떤 화면에서 `FrameMetrics.DRAW_DURATION` 은 3ms로 짧은데 `FrameMetrics.COMMAND_ISSUE_DURATION` 이 18ms로 길다. 무엇을 의심해야 하며, 어떤 도구로 더 좁혀야 하는가?

**Q3.** "메인 스레드만 빠르면 jank가 없다" 라는 흔한 조언이 왜 거짓에 가까운가? RenderThread가 깨지는 두 가지 실제 시나리오를 들어 설명하라.

> 💡 **해설**
>
> **Q1.** 다른 View들은 메인 스레드 onDraw가 호출되지 않는다. 각 View의 RenderNode는 RenderThread 측에 직전 프레임의 DisplayList(=Skia SkPicture/DisplayListData)를 캐싱하고 있다. invalidate된 View만 메인 스레드에서 RecordingCanvas로 다시 onDraw하여 자기 RenderNode의 DisplayList를 갱신하고, 부모 RenderNode는 자식 RenderNode 참조만 가진다(연결만 갱신). RenderThread는 갱신된 노드만 재번역하고 나머지는 캐시된 명령을 재사용한다. 그래서 작게 잘 쪼개진 뷰 계층에서는 한 군데 invalidate가 메인·Render 양쪽 모두 비용이 거의 0이다. 반대로 큰 ViewGroup 하나가 invalidate되면 자기 onDraw는 가벼워도 자식 RenderNode들과의 합성이 RenderThread에서 다시 일어난다.
>
> **Q2.** RenderThread 측 병목이다. COMMAND_ISSUE_DURATION은 RenderThread에서 DisplayList를 GPU 명령으로 번역해 제출하는 시간이다. 의심 목록: (1) 큰 비트맵 첫 업로드 — `Bitmap.getAllocationByteCount` 합계가 큰지, (2) saveLayer/오프스크린 패스 — 그림자·둥근 모서리 clip의 중첩, (3) 첫 사용 셰이더 컴파일 — LinearGradient/Blur 등이 첫 프레임에 등장하는지, (4) 복잡한 Path stroke. 도구는 Perfetto의 RenderThread 트랙에서 sub-slice를 펼쳐 "uploadTexture", "drawRenderNode", "flushDrawingCommands" 같은 라벨을 확인하고, 개발자 옵션 "Profile GPU rendering"의 보라/주황 막대 비중을 본다. 더 들어가려면 GPU 측 트레이스(`gpu-graphics-deep-dive`의 SurfaceFlinger)로 넘긴다.
>
> **Q3.** (1) 첫 프레임에 큰 비트맵 또는 새 셰이더가 등장하면 RenderThread가 텍스처 업로드/GLSL 컴파일에 수십 ms를 쓴다. 메인 스레드는 이미 traversal을 끝냈는데 RenderThread가 막혀 다음 프레임도 못 시작한다. (2) saveLayer 중첩이 깊거나(중첩 CardView, 복잡한 alpha 합성) Canvas.clipPath로 anti-aliased clip을 많이 쓰면 RenderThread 측 오프스크린 패스가 늘어난다. 두 경우 모두 메인 스레드 트랙은 4~5ms로 짧지만 RenderThread 트랙이 20~30ms 빨갛게 길어진다. 그래서 진단은 항상 두 스레드 트랙을 같이 봐야 하고, 최적화 대상도 메인 스레드 일감 줄이기 ≠ RenderThread 일감 줄이기로 다른 처방이 필요하다. (메인은 객체 할당/측정 비용 줄이기, Render는 이미지 다운샘플링/saveLayer 회피.)

---

<div align="center">

**[⬅️ 이전: 측정 우선 원칙](../frame-and-budget/05-measure-first.md)** | **[다음: 오버드로 ➡️](./02-overdraw.md)**

</div>
