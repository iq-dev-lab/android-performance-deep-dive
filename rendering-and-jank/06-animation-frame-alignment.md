# 애니메이션과 프레임 정렬 — Choreographer 콜백의 의미

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 메인 스레드 애니메이션이 *왜* 메인 스레드의 다른 일에 끊기는가?
- `ValueAnimator` 와 `ViewPropertyAnimator` 는 어디가 다른가? "RenderThread Animator" 라는 표현의 정확한 의미는?
- `Choreographer.postFrameCallback` 으로 정렬한다는 게 무엇을 보장하나?
- Compose 의 `animate*AsState` / `Animatable` 은 어떤 메커니즘으로 프레임에 정렬되나?
- 디스플레이가 60Hz → 90Hz → 120Hz 로 가면 애니메이션 코드는 무엇을 알아야 하나?

---

## 🔍 왜 이게 존재하는가

### 문제: 애니메이션은 매 vsync 마다 값을 보간해 그려야 한다

```kotlin
// 가상의 "나쁜" 애니메이션 (잘못된 패턴)
val handler = Handler(Looper.getMainLooper())
val animateRunnable = object : Runnable {
    override fun run() {
        currentX += 5f
        view.translationX = currentX
        handler.postDelayed(this, 16)   // ❌ 약 60Hz 가정한 임의 간격
    }
}
handler.post(animateRunnable)

// 문제:
// [1] 16ms 는 60Hz 가정. 90/120Hz 디스플레이에서는 끊기게 보인다.
// [2] postDelayed 는 vsync 와 정렬 안 됨 → 매 프레임 다른 시점에 실행
// [3] 메인 스레드가 다른 일을 하고 있으면 임의로 늦어짐
// → 결과: 사용자 눈에 "고르지 않은 속도" 또는 "끊김"
```

```
vsync 와 정렬되어야 하는 이유:
  화면은 매 vsync 에 한 번씩 새 프레임을 표시
  애니메이션 값 보간이 vsync 사이의 임의 시점에 일어나면
    → 같은 프레임에 그려진 값이지만 보간 시각이 들쭉날쭉
    → 사용자가 느끼는 속도가 일정하지 않음
  Choreographer.postFrameCallback 은 정확히 vsync 시점에 콜백
    → "이번 프레임의 보간 값" 이 같은 vsync 기준으로 계산됨
```

---

## 😱 잘못된 이해

### Before: "Handler.postDelayed 로 16ms 마다 호출하면 60Hz 애니메이션"

```kotlin
// ❌ 잘못된 이해
handler.postDelayed({ updateAnimation() }, 16)

// ✅ 실제:
// 16ms 는 추정값, postDelayed 는 그 시점 *이후* 가능한 한 빨리 실행.
// 시스템 부하나 다른 메시지 때문에 17~30ms 가 흔히 나옴.
// 그리고 vsync 와 정렬 안 됨 → 프레임 안 어느 위치에 실행될지 모름.
// 결과: 일관성 없는 속도, 90/120Hz 에서는 명백히 끊김.
//
// 올바른 도구:
//   Choreographer.getInstance().postFrameCallback { frameTimeNanos -> ... }
//   또는 Animator/Animatable API (내부적으로 Choreographer 사용)
```

### Before: "ViewPropertyAnimator 는 그냥 ValueAnimator 의 짧은 표기"

```kotlin
// ❌ 잘못된 이해
// view.animate().translationX(300f) ≡ ValueAnimator.ofFloat(0f, 300f) + 매 프레임 set

// ✅ 실제:
// ViewPropertyAnimator 의 translation/alpha/rotation 등 일부 속성은
// RenderThread 가 직접 처리 가능 → 메인 스레드의 보간 작업이 거의 없음.
// 메인 스레드가 길게 막혀도 애니메이션이 RenderThread 에서 계속 진행됨.
// (단, 모든 속성이 그런 건 아님. 예: textColor 같은 건 메인 스레드 그리기 필요)
```

---

## ✨ 올바른 이해와 패턴

### After: 세 가지 애니메이션 모델

```
[A] 메인 스레드 애니메이션 (ValueAnimator 의 일반적 사용)
    Choreographer.postFrameCallback 으로 매 vsync 콜백
    콜백에서 값 보간 → View.setter → invalidate → 다음 draw 패스
    → 메인 스레드의 다른 일이 길어지면 함께 끊김

[B] RenderThread Animator (ViewPropertyAnimator + setStateListAnimator)
    View 의 RenderNode 가 자기 속성 (translation, alpha 등) 을 가지고 있음
    RenderThread 가 보간 값을 직접 RenderNode 에 적용
    → 메인 스레드가 길어져도 애니메이션은 부드럽게 진행
    → Material elevation 의 selected 상태 색 변화 등

[C] Compose Animatable / animate*AsState
    Compose 의 frameClock 이 매 vsync 마다 boundary 를 만듦
    State 가 변경되면 다음 frame 에 새 값으로 합성
    내부적으로 Choreographer 와 정렬
```

### After: 권장 패턴 표

```
시각적 transform (translate, scale, rotate, alpha):
  View: ViewPropertyAnimator (animate().translationX(...))
        → RenderThread 에서 진행 가능
  Compose: Modifier.graphicsLayer { translationX = animateFloatAsState(...) }

색/배경/텍스트 변화:
  View: ValueAnimator + ColorEvaluator (메인 스레드)
        또는 StateListAnimator (xml)
  Compose: animateColorAsState

복잡한 path/사용자 입력 추적:
  Choreographer.postFrameCallback 으로 직접 정렬
  또는 Compose 의 Animatable + LaunchedEffect

긴 애니메이션 (수 초 ~ 분):
  Compose 의 InfiniteTransition / rememberInfiniteTransition
  View 의 ObjectAnimator + setRepeatCount(INFINITE)
```

### After: 가변 주사율 (60/90/120Hz) 대응

```kotlin
// 잘못된 패턴: 16ms 가정한 step
val step = 5f                // 60Hz 에서 초당 300px
view.translationX += step    // 90Hz 에서는 초당 450px (너무 빠름)

// 올바른 패턴: 시간 기반 보간
Choreographer.getInstance().postFrameCallback(object : Choreographer.FrameCallback {
    val startNanos = System.nanoTime()
    override fun doFrame(frameTimeNanos: Long) {
        val elapsedMs = (frameTimeNanos - startNanos) / 1_000_000.0
        val progress = (elapsedMs / DURATION_MS).coerceIn(0.0, 1.0)
        view.translationX = (300.0 * progress).toFloat()
        if (progress < 1.0) Choreographer.getInstance().postFrameCallback(this)
    }
})
// → 디스플레이 주사율과 무관하게 1초에 300px 이동 보장
// → 60Hz: 60 콜백, 90Hz: 90 콜백, 120Hz: 120 콜백
// → 보간 식이 시간 기반이므로 어느 주사율에서도 같은 속도
```

---

## 🔬 내부 동작 원리

### 1. Choreographer 의 콜백 종류

```
Choreographer 는 vsync 시점에 등록된 콜백을 순서대로 실행:

  CALLBACK_INPUT       → 입력 디스패치
  CALLBACK_ANIMATION   → Animator/Animation 진행 (ValueAnimator 등)
  CALLBACK_INSETS_ANIMATION → 키보드 등 인셋 애니메이션
  CALLBACK_TRAVERSAL   → measure / layout / draw
  CALLBACK_COMMIT      → 최종 commit (frame 발행 직전)

postFrameCallback API:
  Choreographer.getInstance().postFrameCallback { frameTimeNanos ->
      // ANIMATION 큐에 등록
  }
  → 다음 vsync 의 ANIMATION 단계에 한 번 실행
  → 반복하려면 콜백 안에서 다시 postFrameCallback
```

### 2. ValueAnimator 의 내부

```
ValueAnimator.start():
  AnimationHandler.singleton 이 Choreographer 콜백을 한 번 등록
  → 매 vsync ANIMATION 단계에 모든 활성 Animator 의 보간 계산
  → 각 Animator 의 listener (TypeEvaluator) 호출
  → View setter (translationX, alpha 등) 호출 → invalidate
  → 다음 traversal 에서 draw 갱신

문제 발생 지점:
  - 메인 스레드의 traversal/draw 가 길어지면 다음 vsync 의 ANIMATION 단계도 늦어짐
  - 메인 스레드의 다른 IPC, IO 가 ANIMATION 단계 전에 시간을 잡아먹으면 끊김
  → ValueAnimator 는 메인 스레드 부담에 직접 노출됨
```

### 3. RenderThread Animator 의 정체

```
View 의 RenderNode (frameworks/base/.../RenderNode.java) 는
자기 transform 행렬과 alpha 를 자체 보관:
  RenderNode.setTranslationX(float)
  RenderNode.setAlpha(float)

ViewPropertyAnimator 가 translation 등 RenderNode 가 처리 가능한 속성을 애니메이트할 때:
  - 메인 스레드는 시작/끝 값과 곡선만 RenderThread 에 전달 (한 번)
  - RenderThread 가 매 vsync 마다 자기 시점으로 보간해서 RenderNode 에 직접 적용
  - 메인 스레드가 길어져도 RenderThread 는 자기 콜백에서 진행

핵심:
  메인 스레드가 200ms 일을 한 상황에서:
    ValueAnimator(translation): 200ms 동안 같은 위치, 끝난 뒤 점프 → 보기 흉함
    ViewPropertyAnimator(translation): 200ms 동안에도 RenderThread 가 부드럽게 진행
                                       (단, 다음 invalidation 이 필요한 경우 메인 도움 필요)

setStateListAnimator (Material):
  Button pressed 상태 등에서 elevation 변화도 RenderThread 측에서 진행
  → 누르고 다른 작업 시작해도 elevation 변화는 부드럽게
```

### 4. Compose 의 frameClock

```
Compose 의 Recomposer 는 MonotonicFrameClock 을 가짐.
프로덕션에서는 AndroidUiDispatcher 가 제공하는 Clock 이며,
내부적으로 Choreographer.postFrameCallback 으로 매 vsync 깨어남.

animateFloatAsState / Animatable 의 동작:
  내부 LaunchedEffect 가 withFrameNanos 를 계속 호출
  withFrameNanos 는 frameClock 이 다음 vsync 에 깨워줌 → 콜백
  콜백에서 새 값 계산 → State.value 갱신 → 구독한 컴포저블만 재합성

Recomposer 의 boundary:
  한 vsync 사이클 안에서 invalidation 된 컴포저블만 재합성
  → 메인 스레드 한 패스 안에 모든 애니메이션 상태 반영
```

### 5. 90/120Hz 디스플레이의 의미

```
디스플레이 주사율 변경:
  60Hz  → vsync 간격 16.6ms, 1초에 60번 콜백
  90Hz  → 11.1ms, 90번
  120Hz → 8.3ms, 120번

Choreographer 는 자동으로 현재 주사율에 맞춰 콜백 빈도 조정.
ValueAnimator 도 자동으로 더 자주 콜백.
→ 코드가 frameTimeNanos 기반 시간 보간을 하고 있으면 자동 대응
→ "16ms 가정" 같은 하드코딩은 즉시 깨짐

가변 주사율 (Variable Refresh Rate):
  앱이 Surface.setFrameRate 로 선호 주사율 힌트 제공
  배터리 절약을 위해 정적 화면은 60Hz, 스크롤/애니메이션은 120Hz
  → 콜백 간격이 동적으로 변할 수 있음
```

> 더 깊은 SurfaceFlinger 의 frame timing 협상은 `gpu-graphics-deep-dive` 의 frame pacing 문서로 이어집니다.

---

## 💻 실험으로 확인하기

### 실험 1: ValueAnimator vs ViewPropertyAnimator 의 메인 스레드 부하 노출

```kotlin
// [A] ValueAnimator + 메인 스레드 부하
ValueAnimator.ofFloat(0f, 500f).apply {
    duration = 2000
    addUpdateListener { view.translationX = it.animatedValue as Float }
    start()
}
Handler(Looper.getMainLooper()).postDelayed({
    val start = System.nanoTime()
    while (System.nanoTime() - start < 300_000_000L) {}   // 메인 300ms 점유
}, 500)

// 결과:
//   500ms 시점부터 800ms 까지 view 가 *정지*
//   메인 스레드가 풀린 뒤 갑자기 점프
//   → 사용자 눈에 끊김 명확

// [B] ViewPropertyAnimator (RenderThread 측)
view.animate().translationX(500f).setDuration(2000).start()
Handler(Looper.getMainLooper()).postDelayed({
    val start = System.nanoTime()
    while (System.nanoTime() - start < 300_000_000L) {}
}, 500)

// 결과:
//   500~800ms 동안에도 view 가 RenderThread 콜백으로 보간 진행
//   완벽하지는 않지만 점프 없이 진행 (다음 draw 가 필요한 경우 메인 도움 필요)
//   → 끊김 없는 transform 가능
```

### 실험 2: 시간 기반 보간으로 가변 주사율 대응

```kotlin
class TimeBasedAnimator(val view: View, val durationMs: Long) {
    val choreographer = Choreographer.getInstance()
    var startNanos: Long = 0L
    val callback = object : Choreographer.FrameCallback {
        override fun doFrame(frameTimeNanos: Long) {
            if (startNanos == 0L) startNanos = frameTimeNanos
            val elapsedMs = (frameTimeNanos - startNanos) / 1_000_000.0
            val progress = (elapsedMs / durationMs).coerceIn(0.0, 1.0)
            view.translationX = (500.0 * progress).toFloat()
            if (progress < 1.0) choreographer.postFrameCallback(this)
        }
    }
    fun start() { startNanos = 0L; choreographer.postFrameCallback(callback) }
}

// 60Hz 디바이스: 약 120 콜백 (2초 동안)
// 120Hz 디바이스: 약 240 콜백 (2초 동안)
// → 둘 다 정확히 2초에 500px 이동
```

### 실험 3: Compose Animatable

```kotlin
@Composable
fun BouncingBox() {
    val offsetX = remember { Animatable(0f) }
    LaunchedEffect(Unit) {
        offsetX.animateTo(
            targetValue = 500f,
            animationSpec = tween(durationMillis = 1000)
        )
    }
    Box(
        modifier = Modifier
            .offset { IntOffset(offsetX.value.toInt(), 0) }
            .size(100.dp)
            .background(Color.Red)
    )
}

// 내부:
//   Animatable.animateTo 는 withFrameNanos 루프
//   매 vsync 마다 보간된 값으로 offsetX 갱신
//   Compose 가 그 State 를 읽는 컴포저블만 재합성
//   → BouncingBox 는 매 vsync 재합성되지만 작아서 부담 없음
```

### 측정: Perfetto 의 ANIMATION 단계

```
시스템 트레이스에서 메인 스레드 트랙:
  Choreographer#doFrame
    Animation        ← ValueAnimator 들의 보간 시간
    Traversal
      performMeasure
      performLayout
      performDraw

Animation 슬라이스가 3ms 넘으면:
  - Animator 가 너무 많음 (수십 개 동시 실행)
  - 보간 콜백 안에서 무거운 계산
  - TypeEvaluator 가 복잡한 객체 생성

RenderThread 트랙의 animator:
  ViewPropertyAnimator 가 처리 중인 transform 은 RenderThread 트랙에서 보임
  → 메인 트랙의 Animation 슬라이스에는 안 나타남
```

---

## ⚡ 성능 임팩트

```
사례 1 — 페이드 인 애니메이션 (전체 화면)
  Before: ValueAnimator + alpha listener → setAlpha → invalidate
    listener 안에서 매 프레임 자식 invalidate 전파
    페이드 중 다른 작업(네트워크 콜백)이 메인 스레드 점유 → 끊김
    평균 FPS 42, jank 8%
  After: view.animate().alpha(1f)
    RenderThread 측 alpha 보간 → 메인 부담 0
    평균 FPS 58, jank 0.4%

사례 2 — 스크롤 중 selected 상태 전환
  Before: 선택 시 ValueAnimator(elevation) 5개 동시 시작
    Animation 슬라이스 6ms → 스크롤 jank 발생
  After: setStateListAnimator (XML) → RenderThread 측 진행
    Animation 슬라이스 0.5ms, 스크롤 부드러움 유지

사례 3 — 60 → 120Hz 디바이스에서 16ms 가정 코드
  Before: Handler.postDelayed(16)
    120Hz 에서 vsync 간 8.3ms, 16ms 마다 콜백 → 매 두 프레임마다 1번 갱신
    → 명백한 끊김 (60Hz 처럼 보이지만 더 느껴짐)
  After: Choreographer.postFrameCallback + 시간 기반 보간
    120Hz 에서 매 vsync 콜백, 부드러움

사례 4 — Compose animateFloatAsState 다수
  Before: 한 화면에 50개 animateFloatAsState (가시 항목)
    매 vsync 50개 재합성 → 메인 4~5ms
  After: animate 가 필요한 leaf 컴포저블로 격리, 부모는 안정 파라미터
    재합성 영향 범위 축소 → 메인 0.8ms
```

---

## 🤔 트레이드오프

```
RenderThread Animator (ViewPropertyAnimator) :
  ✅ 메인 스레드 부하에 강함
  ✅ transform 류는 GPU 가속 자연스러움
  ❌ 모든 속성을 지원하진 않음 (color, textColor 등은 메인 필요)
  ❌ 진행 중 cancel/reverse 가 메인-Render 동기화 필요

ValueAnimator (메인) :
  ✅ 임의 객체 보간 가능 (TypeEvaluator)
  ✅ 임의 listener 로 동작 자유도 높음
  ❌ 메인 스레드 부하에 노출
  ❌ 다수 동시 실행 시 Animation 슬라이스 시간 누적

Choreographer 직접 사용 :
  ✅ 정확히 vsync 정렬, 완전한 제어
  ❌ 코드가 길어짐, lifecycle 관리 책임
  → 게임 루프나 sensor 기반 추적 같은 특수 케이스에 적합

Compose 의 Animatable :
  ✅ 코루틴 친화, 취소/재개 자연스러움
  ✅ frameClock 정렬 자동
  ❌ 잘못 쓰면 (예: 부모에서 읽기) 광범위 재합성

가변 주사율 대응 비용:
  ✅ 더 부드러운 사용자 경험
  ❌ 더 자주 콜백 → 배터리 증가 가능
  → Surface.setFrameRate 로 필요할 때만 고주사율 요청
```

---

## 📌 핵심 정리

```
애니메이션은 vsync 와 정렬되어야 한다
  Handler.postDelayed(16) 같은 가정은 깨진다
  Choreographer.postFrameCallback 또는 Animator API 사용

세 모델
  메인 스레드 Animator (ValueAnimator): 자유도 높음, 메인 부하에 약함
  RenderThread Animator (ViewPropertyAnimator): transform 류는 부드러움 유지
  Compose Animatable / animate*AsState: frameClock 정렬, 코루틴 친화

가변 주사율 대응
  시간 기반 보간 (frameTimeNanos 사용)
  16ms 같은 하드코딩 금지
  Choreographer 가 자동으로 현재 주사율에 맞춰 콜백

권장 패턴
  transform/alpha: ViewPropertyAnimator (또는 Compose graphicsLayer)
  색/텍스트: ValueAnimator + ColorEvaluator (메인 부하 관리)
  복잡 경로: Choreographer 직접 또는 Compose Animatable
  selected 상태: StateListAnimator (XML)

측정
  Perfetto 의 Animation 슬라이스 시간
  메인 스레드 트랙 vs RenderThread 트랙 분리 분석
  FrameMetrics 의 ANIMATION_DURATION

연결
  framework-internals: Choreographer 의 vsync 콜백 메커니즘
  Ch2-01: 메인 스레드 vs RenderThread
  gpu-graphics: SurfaceFlinger 의 frame pacing
  Ch1-02 vsync 와 Choreographer (기초)
```

---

## 🤔 생각해볼 문제

**Q1.** `view.animate().translationX(300f)` 는 메인 스레드가 길게 막혀도 부드럽다고 했는데, 정확히 *어떤 한계*가 있는가? 메인 도움이 필요한 경우는?

**Q2.** 60Hz 가정 하드코딩한 애니메이션을 120Hz 디바이스에서 돌리면 사용자 눈에 어떻게 보이고, 왜 그렇게 보이는가? 단순히 "두 배 부드러워야 할 텐데" 가 아닌 이유는?

**Q3.** Compose `animateFloatAsState` 한 화면에 50개를 두면 매 vsync 마다 50개의 State 가 변하고 그걸 읽는 컴포저블이 재합성된다. 어떤 패턴으로 격리해야 부모 컴포저블이 함께 재합성되는 것을 막을 수 있나?

> 💡 **해설**
>
> **Q1.** ViewPropertyAnimator 의 translation/alpha/rotation 등은 RenderNode 가 자체 행렬/alpha 를 가지고 있어, RenderThread 가 매 vsync 콜백에서 그 값만 보간해 적용한다. 메인 스레드가 막혀도 그 동안의 보간은 진행된다. 한계는 (1) 변경된 RenderNode 가 다음 draw 패스를 트리거하지만, 그 draw 자체가 다음 vsync 의 traversal 콜백에 의존 — 메인이 길게 막히면 *결과*가 화면에 반영되지 않을 수 있다(RenderNode 값은 이미 진행되었지만, 그걸 사용한 다음 합성이 일어나야 보임), (2) translation 외 속성 (textColor, 배경색, 텍스트 내용)은 메인 스레드의 onDraw 가 필요 → 메인 막힘에 그대로 노출, (3) cancel/reverse/listener 호출은 메인 측에서 동기화. 그래서 "transform 류는 부드럽지만 그 결과가 화면에 보이려면 결국 다음 traversal 이 필요" 가 정확한 상한이다. 실무에서는 메인 스레드가 막히는 일 자체를 줄이는 게 본질적 해결.
>
> **Q2.** 60Hz 가정 코드(`Handler.postDelayed(16, ...)`)는 16ms 간격으로 갱신을 시도한다. 120Hz 디스플레이는 8.3ms 마다 vsync — 1초에 120번 새 프레임을 보여줄 수 있는데, 우리는 60번만 새 값을 제공한다. 그러면 같은 값이 두 vsync 연속 표시되고 그 다음 새 값으로 점프하는 패턴이 된다. 사용자는 (1) "60Hz 처럼 보이지만 화면이 120Hz 임을 안다" → 끊김에 대한 감도가 높아짐, (2) 16ms 와 8.3ms 의 비율이 정수가 아닌 케이스(예: 90Hz 11.1ms)에서는 미세하게 일관성 없는 보간이 보임 — 어떤 vsync 는 새 값, 어떤 vsync 는 이전 값, (3) `postDelayed` 자체가 vsync 정렬이 안 되어 한 vsync 내 들쭉날쭉 시점에 실행되어 더 거슬림. 핵심은 "120Hz 라서 두 배 부드러워질 기회가 있다" 와 "내 코드가 그 기회를 활용하지 않는다" 의 차이가 보인다는 것. 시간 기반 보간 + Choreographer 정렬로 코드 한 군데만 고치면 120Hz 에서 자동으로 두 배 부드러워진다.
>
> **Q3.** 핵심 원칙은 "애니메이션 State 를 읽는 위치를 leaf 컴포저블로 격리" 이다. 잘못된 패턴: `val v = animateFloatAsState(...)` 를 부모에서 읽어 자식에 파라미터로 전달 → 부모와 모든 자식이 매 vsync 재합성. 올바른 패턴: (1) `Modifier.graphicsLayer { translationX = v.value }` 처럼 Modifier 의 lambda 안에서 State 읽기 — graphicsLayer 는 lambda 호출 단계에서 State 를 구독하므로 부모 컴포저블 재합성이 아니라 그 modifier 의 layer 갱신만 일어남, (2) State 를 자식 컴포저블의 파라미터로 lambda 형태(`provideValue: () -> Float`)로 넘기고 자식이 호출 — 자식에서 읽힐 때 비로소 invalidation 발생, (3) `derivedStateOf` 로 결과 변화 시점을 줄임 (의미 있는 경우). 또한 50개 항목이 동시에 다르게 애니메이트되면 어차피 메인 부하가 누적되므로 (LazyColumn 의 가시 영역 안에 보이는 것만 활성화), 가시 외 항목은 애니메이션을 정지하는 lifecycle 도 함께 고려한다. 측정은 Layout Inspector 의 Recomposition Counts 로 검증 — 부모 카운트가 1로 유지되고 자식 50개의 카운트만 증가하면 격리 성공.

---

<div align="center">

**[⬅️ 이전: 리스트 성능](./05-list-performance.md)** | **[다음: ANR이란 무엇인가 ➡️](../anr-and-main-thread/01-what-is-anr.md)**

</div>
