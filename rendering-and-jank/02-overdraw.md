# 오버드로 — 같은 픽셀을 여러 번 그리는 비용

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "오버드로 4x" 는 정확히 무엇이 4번 일어났다는 뜻인가?
- GPU의 어느 단계(vertex / fragment / blend)가 오버드로의 비용 단위인가?
- 개발자 옵션의 빨강/초록/파랑 색은 무엇을 의미하며 어디서 줄여야 하나?
- 테마 `windowBackground` 와 액티비티 루트 배경이 둘 다 켜져 있으면 무엇이 일어나나?
- `clipRect`, `ViewOutlineProvider`, `clipChildren=false` 는 오버드로와 어떻게 관련되나?

---

## 🔍 왜 이게 존재하는가

### 문제: 화면 한 픽셀에 대해 GPU가 여러 번 fragment shader 를 돌린다

```
2D UI 의 흔한 합성 (모바일 화면 1080x2400 가정):

  Layer 1: Window background     (전체 화면 흰색)
  Layer 2: Activity root layout 의 배경  (전체 화면 옅은 회색)
  Layer 3: 카드 컨테이너 배경      (대부분 영역 흰색)
  Layer 4: 카드 안쪽 내용 배경      (카드 영역 흰색)
  Layer 5: 텍스트 / 아이콘        (실제로 사용자가 보는 픽셀)

  → 한 픽셀이 fragment shader를 5번 통과
  → 1080 × 2400 = 2.59M 픽셀 × 5 = 13M fragment 실행
  → 모바일 GPU 의 fill-rate(픽셀/초) 예산을 빠르게 소진
```

```
숫자 감각:
  현대 모바일 GPU 대략적 픽셀 fill-rate: ~5 ~ 20 GPixel/s
  16.6ms 한 프레임 예산 안에 그릴 수 있는 픽셀 합계 ≈ 80~330M
  1080p 한 화면 = 2.59M 픽셀
  → 이론적으로 30 ~ 130x 오버드로까지 버틸 수 있지만,
    실제로는 셰이더 복잡도·블렌딩·텍스처 샘플 때문에 4x를 넘으면 위험.
  → 그래서 Android 의 권장: "평균 오버드로 ≤ 2.5x"
```

오버드로는 "보이지 않는 픽셀을 그리는 낭비"입니다. CPU 측 메인 스레드는 한가해도 GPU 측 fragment 단계에서 16.6ms를 통째로 깰 수 있습니다.

---

## 😱 잘못된 이해

### Before: "오버드로는 GPU만의 문제다, 메인 스레드와 무관하다"

```kotlin
// ❌ 잘못된 이해
// "오버드로는 GPU가 처리, 메인 스레드는 무관"

// ✅ 실제:
// 오버드로 = "그릴 명령이 그만큼 많다" = DisplayList 크기도 증가
// → 메인 스레드의 onDraw 도 그만큼 명령을 더 기록한다 (작은 비용)
// → RenderThread 의 command issue 도 그만큼 길어진다 (중간 비용)
// → GPU fragment 처리 비용 증가 (큰 비용)
// 영향은 GPU에 집중되지만 RenderThread 시간으로도 측정된다.
```

### Before: "Window background 는 그냥 둬도 된다, 위에서 다 덮인다"

```xml
<!-- ❌ 잘못된 이해 -->
<style name="Theme.MyApp" parent="Theme.MaterialComponents.DayNight">
    <item name="android:windowBackground">@color/white</item>
</style>

<!-- 위의 LinearLayout 이 전체 화면을 회색으로 덮음 -->
<LinearLayout
    android:background="@color/light_gray"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    ...
</LinearLayout>

<!-- ✅ 실제:
GPU는 "위에서 덮일 것이다" 를 미리 알지 못한다 (OpenGL ES 기본은 그렇다).
draw call 순서대로 fragment shader를 돌린다 → 흰색 → 회색 → ... 모두 실행.
Vulkan/Tile-Based GPU의 Tile-Based Deferred Rendering 은 가려진 픽셀을 일부 컬링하지만
그건 불투명 + 정렬 + 깊이 정보가 명확할 때 한정.
2D UI 는 알파 블렌딩이 끼면 컬링 효과가 약하다.
→ 같은 픽셀이 진짜로 두 번 fragment shader 통과.
-->
```

---

## ✨ 올바른 이해와 패턴

### After: 개발자 옵션 "Debug GPU overdraw" 색상 해석

```
설정 → 개발자 옵션 → "GPU 오버드로 디버그" → "오버드로 영역 표시" 켜기

색상이 의미하는 픽셀별 그리기 횟수:
  원본 색상  = 1x  (한 번만 그려졌다 — 이상적)
  연한 파랑  = 2x  (오버드로 1번)
  연한 초록  = 3x  (오버드로 2번)
  연한 빨강  = 4x  (오버드로 3번)
  진한 빨강  = 5x+ (위험)

권장:
  화면 대부분이 원본 또는 파랑 → 좋다
  넓은 초록 영역 → 점검 필요
  빨강이 보이면 → 즉시 수정 대상

자주 보이는 패턴:
  화면 전체가 파랑 → windowBackground + 루트 layout background 중복
  카드 영역이 초록 → 카드 안에 또 카드, 또 배경
  텍스트 영역이 빨강 → 그림자 + 배경 + 부모 배경 + windowBackground 모두 켜져 있음
```

### After: 줄이는 다섯 가지 패턴

```xml
<!-- [1] windowBackground 끄기 — 루트 layout이 어차피 덮는 경우 -->
<style name="Theme.MyApp" parent="Theme.MaterialComponents.DayNight">
    <item name="android:windowBackground">@null</item>
</style>

<!-- 또는 액티비티별로:
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    window.setBackgroundDrawable(null)   // 한 줄로 오버드로 1단계 제거
    setContentView(R.layout.activity_main)
}
-->
```

```xml
<!-- [2] 중첩 배경 제거 -->
<!-- ❌ Before -->
<FrameLayout android:background="@color/white">
    <LinearLayout android:background="@color/white">
        <TextView android:background="@color/white" />
    </LinearLayout>
</FrameLayout>

<!-- ✅ After: 같은 색이면 최상위 하나만 남긴다 -->
<FrameLayout android:background="@color/white">
    <LinearLayout>
        <TextView />
    </LinearLayout>
</FrameLayout>
```

```kotlin
// [3] Custom View: clipRect 로 부모 영역 일부만 그리기
override fun onDraw(canvas: Canvas) {
    canvas.save()
    canvas.clipRect(visibleRect)        // 이 사각형 밖은 fragment 실행 X
    drawHeavyContent(canvas)
    canvas.restore()
}
```

```kotlin
// [4] ViewOutlineProvider — 둥근 모서리 clip을 하드웨어 가속
view.outlineProvider = object : ViewOutlineProvider() {
    override fun getOutline(view: View, outline: Outline) {
        outline.setRoundRect(0, 0, view.width, view.height, cornerRadiusPx)
    }
}
view.clipToOutline = true
// → Canvas.clipPath (anti-aliased path clip) 보다 훨씬 싸다
// → saveLayer 도 안 만든다
```

```kotlin
// [5] 불투명한 영역 명시 — View.setWillNotDraw / opaque hint
class OpaqueBackgroundView : View() {
    init {
        setBackgroundColor(Color.WHITE)
        // 이 View는 자식이 없고 자기 영역을 완전히 덮는다 → 합성 단순화
    }
}
// 자식 View가 자기 영역을 완전 덮는 불투명 배경을 가지면
// ViewGroup 의 배경을 그리지 않도록 분리 가능.
```

---

## 🔬 내부 동작 원리

### 1. GPU 파이프라인에서 fragment shader 의 위치

```
GPU 그래픽 파이프라인 (단순화):

  Vertex Shader  →  Rasterization  →  Fragment Shader  →  Blending  →  Framebuffer
   (정점 좌표)      (픽셀 후보 생성)    (픽셀별 색상 계산)   (이전 픽셀과 합성)

오버드로의 비용 위치:
  • Vertex 단계는 그릴 사각형이 늘어난 만큼만 (수십 ~ 수백 개, 매우 가벼움)
  • Fragment 단계: 사각형이 차지하는 픽셀 수 × 셰이더 명령 수
       → 1080x2400 전체 화면을 5번 = 13M × 셰이더 명령 길이
  • Blending 단계: 알파가 있는 경우 추가 read-modify-write
       → 모바일 메모리 대역폭 부담

비용 함수 (개념):
  오버드로 비용 ∝ (덮인 픽셀 수) × (fragment shader 복잡도) × (블렌딩 여부)
```

### 2. Tile-Based Rendering 의 부분적 구원

```
모바일 GPU (Adreno, Mali, Apple GPU) 는 Tile-Based:
  화면을 16x16 또는 32x32 픽셀 타일로 나누고
  각 타일을 GPU의 빠른 온칩 SRAM에서 처리한 뒤 한 번에 framebuffer 로 flush

Tile-Based 의 이점:
  • framebuffer DRAM 접근을 타일 1개당 한 번으로 줄임
  • 가려질 픽셀에 대한 Hidden Surface Removal (HSR) 일부 가능
  → 이론적 fill-rate 의 효과적 한도가 더 높다

그러나 HSR 이 작동 안 하는 경우:
  • 알파 블렌딩이 있는 픽셀 → 깊이 비교만으로 컬링 불가
  • 셰이더 안에 discard 가 있는 경우
  • 텍스처 알파에 따른 컷아웃
  → UI 의 그림자, 알파 PNG, 둥근 모서리 alpha 가장자리 등은 HSR 우회

결론: 2D UI 는 알파가 많아서 HSR 이득이 제한적
       → 오버드로를 줄이는 일이 여전히 의미 있다
```

### 3. saveLayer 의 진짜 비용 — 오프스크린 패스

```kotlin
canvas.saveLayer(rect, paint)   // ← 여기서 오프스크린 framebuffer 가 새로 만들어진다
drawSomething(canvas)
canvas.restore()                 // ← 오프스크린을 본 framebuffer 로 블렌딩 합성
```

```
saveLayer 의 결과 (RenderThread + GPU 측):
  [1] 새 GL framebuffer 객체 + 텍스처 메모리 할당 (또는 풀에서)
  [2] 안쪽 그리기는 그 오프스크린에 fragment shader 실행 (한 번 더)
  [3] restore 시 본 framebuffer 와 블렌딩 (또 한 번 더)
  → 같은 영역에 대해 최소 2배의 fragment 실행 + 메모리 대역폭
  → "투명도 + 그림자 + 둥근 모서리" 의 흔한 조합에서 자주 발생

언제 saveLayer가 일어나는가:
  • View.setAlpha 가 1.0 미만이고 자식이 다수 있을 때
  • CardView 의 software-clip 폴백
  • Canvas.clipPath (anti-aliased path)
  • LAYER_TYPE_SOFTWARE

피하는 법:
  • alpha 가 필요한 View 가 단일 컴포넌트면 그 컴포넌트 자체의 alpha 만 조정
  • 둥근 모서리는 ViewOutlineProvider + clipToOutline (하드웨어 clip)
  • 그림자는 elevation + outline (RenderNode 의 그림자 패스)
```

### 4. 배경 색 vs 이미지 — 불투명 보장 비트

```
View 가 자기 영역을 완전히 덮으면 GPU는 이론적으로 뒤를 그릴 필요가 없다.
Android 는 이걸 알리기 위해 setWillNotDraw / mPrivateFlags 의 opacity 힌트 사용.

그러나 일반 ColorDrawable 은 자동으로 처리됨:
  • 불투명 색 (alpha=255) → 합성 시 그 픽셀의 뒤는 그리지 않아도 안전
  • 그러나 부모/형제 그리기 순서가 이미 정해진 뒤라 도움이 제한적

핵심 조언:
  "위 View 가 완전히 덮을 영역에는 아래 View의 배경을 칠하지 마라."
  → 결국 windowBackground 제거 + 중복 배경 제거가 가장 큰 효과
```

> RenderThread → GPU의 더 깊은 동작은 `gpu-graphics-deep-dive` 의 SurfaceFlinger·BufferQueue·합성 문서로 이어집니다.

---

## 💻 실험으로 확인하기

### 실험 1: Window background 끄기 전후 비교

```kotlin
// Before 측정 코드: 오버드로 색상 캡처
class OverdrawDemoActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // window.setBackgroundDrawable(null)   // ← 주석 해제로 After
        setContentView(R.layout.activity_main)

        // 단계별 FrameMetrics 로깅
        window.addOnFrameMetricsAvailableListener({ _, m, _ ->
            val cmd = m.getMetric(FrameMetrics.COMMAND_ISSUE_DURATION) / 1_000_000.0
            val draw = m.getMetric(FrameMetrics.DRAW_DURATION) / 1_000_000.0
            Log.d("OverdrawDemo", "draw=$draw cmd=$cmd")
        }, Handler(Looper.getMainLooper()))
    }
}
```

```bash
# 실험 절차:
# [1] 개발자 옵션 → "GPU 오버드로 디버그" → "오버드로 영역 표시"
# [2] 앱 실행 → 화면 색상 캡처
# [3] window.setBackgroundDrawable(null) 주석 해제, 다시 실행
# [4] 색상 비교 + FrameMetrics 비교
```

### 실험 2: saveLayer 의 비용 측정

```kotlin
class SaveLayerDemo @JvmOverloads constructor(
    ctx: Context, attrs: AttributeSet? = null
) : View(ctx, attrs) {
    private val paint = Paint().apply {
        color = Color.RED
        isAntiAlias = true
    }
    var useSaveLayer = false

    override fun onDraw(canvas: Canvas) {
        if (useSaveLayer) {
            // 오프스크린 패스 강제 발생
            val layerId = canvas.saveLayer(0f, 0f, width.toFloat(), height.toFloat(), paint)
            for (i in 0 until 200) {
                canvas.drawCircle((i * 5).toFloat(), (i * 5).toFloat(), 30f, paint)
            }
            canvas.restoreToCount(layerId)
        } else {
            // 직접 그림
            for (i in 0 until 200) {
                canvas.drawCircle((i * 5).toFloat(), (i * 5).toFloat(), 30f, paint)
            }
        }
    }
}

// 결과 (FrameMetrics 평균):
//   useSaveLayer=false: draw=2.1ms, cmd=3.4ms, total=8ms   (on-time)
//   useSaveLayer=true:  draw=2.3ms, cmd=11.2ms, total=18ms (드롭)
//   → saveLayer 한 줄 차이로 RenderThread/GPU 측 비용이 3배 이상
```

### 실험 3: ViewOutlineProvider vs clipPath

```kotlin
// [A] anti-aliased clipPath — saveLayer 트리거 가능성 큼
class ClipPathView(ctx: Context) : View(ctx) {
    override fun onDraw(canvas: Canvas) {
        val path = Path().apply {
            addRoundRect(
                0f, 0f, width.toFloat(), height.toFloat(),
                32f, 32f, Path.Direction.CW
            )
        }
        canvas.clipPath(path)            // ← anti-aliased clip → saveLayer 발생 가능
        drawChild(canvas)
    }
    private fun drawChild(c: Canvas) { /* ... */ }
}

// [B] ViewOutlineProvider — 하드웨어 clip, saveLayer 없음
class OutlineView(ctx: Context) : View(ctx) {
    init {
        outlineProvider = object : ViewOutlineProvider() {
            override fun getOutline(view: View, outline: Outline) {
                outline.setRoundRect(0, 0, view.width, view.height, 32f)
            }
        }
        clipToOutline = true
    }
    // 별도 clip 불필요. RenderNode 가 알아서 처리.
}

// 측정:
//   [A] 평균 cmd=9.4ms, 전체 16~22ms (가끔 드롭)
//   [B] 평균 cmd=3.1ms, 전체 9~12ms (on-time)
```

### 측정: Perfetto 와 개발자 옵션의 교차 검증

```
1. 개발자 옵션 "오버드로 영역 표시" 켜기
   → 시각적으로 4x+ 영역을 찾는다 (빨강)

2. Perfetto 캡처
   → 동일 시점의 RenderThread COMMAND_ISSUE 트랙이 길어졌는지 확인

3. saveLayer 발생 추적
   adb shell setprop debug.hwui.profile true
   → 다음 실행 시 Profile GPU rendering 의 보라색 막대 (오버드로 패스) 비중 확인
```

---

## ⚡ 성능 임팩트

```
사례 1 — 평범한 카드 리스트 화면
  Before:
    windowBackground(@color/white) + root LinearLayout(@color/white)
    + CardView background + CardView 내부 LinearLayout background
    → 평균 오버드로 4x, RenderThread cmd 시간 9~11ms
    → 스크롤 시 60Hz에서 5~8% jank rate
  After:
    windowBackground=@null, 중복 배경 제거, 카드 내부 배경 제거
    → 평균 오버드로 2.1x, cmd 시간 4ms
    → jank rate 0.6%
  분석: 메인 스레드는 영향 미미. 차이는 모두 RenderThread/GPU.

사례 2 — Custom View 에 saveLayer 가 있는 차트
  Before:
    매 onDraw 마다 saveLayer 후 200개 데이터 포인트 그리기
    → cmd 시간 14ms, total 21ms (지속 드롭)
  After:
    saveLayer 제거 + ViewOutlineProvider로 둥근 모서리 처리
    → cmd 4ms, total 9ms

사례 3 — RecyclerView 아이템의 elevation + 알파 PNG 그림자
  Before:
    아이템마다 elevation=4dp + 배경에 그림자 9-patch
    → 화면당 오버드로 5x+, 빨강 영역 70%
  After:
    9-patch 그림자 제거, elevation만 유지 (RenderNode 그림자 패스 활용)
    → 오버드로 평균 2.8x, 빨강 영역 0%
    → 스크롤 평균 FPS 49 → 59
```

---

## 🤔 트레이드오프

```
windowBackground 제거:
  ✅ 1단계 오버드로 제거 (전 화면)
  ❌ 액티비티 첫 프레임 직전 빈 검정 화면이 보일 수 있음
     → SplashScreen API 로 처리하거나 루트 layout 가 즉시 배경을 그리도록 보장

ViewOutlineProvider + clipToOutline:
  ✅ 하드웨어 가속 clip, saveLayer 없음
  ❌ Outline 모양 제약 (rect, round rect, path 의 일부) — 임의 path 곡선은 불가
     → 임의 path는 결국 clipPath 가 필요

setLayerType(LAYER_TYPE_HARDWARE):
  ✅ 자기 영역을 텍스처로 캐시 → 재그리기 부담 감소
  ❌ 메모리 사용 (해당 영역 만큼의 텍스처)
  ❌ 갱신이 잦으면 오히려 업로드 비용으로 손해

오버드로 최소화 vs 가독성:
  ✅ 줄일수록 GPU 부담 감소
  ❌ 코드에서 배경 색이 어디서 오는지 추적 어려워질 수 있음 → 일관된 테마 사용
```

---

## 📌 핵심 정리

```
오버드로 = 같은 픽셀에 fragment shader 가 여러 번 실행됨
  단위: 화면 픽셀당 그려진 횟수
  비용: 주로 GPU fragment + 메모리 대역폭, RenderThread cmd 시간으로 측정됨

개발자 옵션 색상
  원본 = 1x | 파랑 = 2x | 초록 = 3x | 연빨 = 4x | 진빨 = 5x+
  화면 대부분이 원본/파랑이면 OK, 초록 이상은 점검

흔한 원인 (영향 순서)
  [1] windowBackground + 루트 배경 중복
  [2] saveLayer (anti-aliased clip, alpha View, 그림자 software 폴백)
  [3] 중첩 배경 (카드 안 카드 안 카드)
  [4] alpha 그림자 9-patch, 큰 알파 PNG

처방
  windowBackground=@null (또는 setBackgroundDrawable(null))
  중복 배경 제거
  ViewOutlineProvider + clipToOutline (둥근 모서리)
  elevation 으로 그림자 (9-patch 대신)
  알파가 필요한 View 는 가능한 leaf 에만

측정
  개발자 옵션 "GPU 오버드로 디버그" (시각)
  FrameMetrics.COMMAND_ISSUE_DURATION (RenderThread 측 측정)
  Perfetto 의 RenderThread 트랙 + drawFrame sub-slice
  Profile GPU rendering 의 보라 막대 비중

연결
  gpu-graphics-deep-dive: SurfaceFlinger·BufferQueue·합성·HSR
  Ch2-04 Compose jank: Compose 의 alpha 처리와 오버드로
```

---

## 🤔 생각해볼 문제

**Q1.** `windowBackground` 를 null로 설정하면 액티비티 진입 시 잠깐 검은 화면이 보일 수 있다. 그래도 권장되는 이유와 그 부작용을 어떻게 다룰지 설명하라.

**Q2.** `View.setAlpha(0.5f)` 가 자식이 많은 ViewGroup 에 적용되면 왜 saveLayer 가 발생하나? 그리고 같은 시각 효과를 saveLayer 없이 얻는 두 가지 방법은?

**Q3.** 같은 화면을 "오버드로 영역 표시" 로 보면 빨강이 가득한데 Perfetto 의 RenderThread cmd 시간은 7ms로 짧다. 어떤 해석이 가능한가? 오버드로 색상이 항상 성능 문제와 1:1 대응이 아닌 이유는?

> 💡 **해설**
>
> **Q1.** windowBackground는 액티비티의 첫 프레임이 보일 때까지 시스템이 그리는 배경이다. null로 설정하면 그 단계가 사라져 전 화면 1단계 오버드로가 즉시 없어진다. 부작용은 첫 프레임 직전(보통 수십 ms) 검은 화면이 잠깐 노출되는 것. 다루는 법: (1) SplashScreen API로 시스템 스플래시를 사용해 그 구간을 가린다, (2) 루트 layout 의 배경을 즉시 그릴 색으로 명시해 ViewGroup 그리기 첫 패스가 그 색이 되게 한다, (3) `Theme.SplashScreen` 부모 테마 사용. 모바일에서 첫 프레임까지의 검은 화면은 사용자 인지 시간(TTFD)에 영향이 크지 않은 반면 화면 표시 후의 오버드로는 매 프레임 비용이라 후자를 줄이는 게 일반적으로 이득이다.
>
> **Q2.** ViewGroup에 alpha를 적용하면 "자식들이 먼저 알파 없이 합성된 결과에 0.5를 곱해야" 시각적으로 자연스럽다. 자식 각각에 0.5를 곱하면 겹치는 영역에서 0.25, 0.125 식으로 색이 어두워져 의도와 다르다. 그래서 Android는 자식이 다수인 경우 자동으로 saveLayer로 오프스크린 버퍼에 먼저 그리고 합성 단계에서 alpha를 적용한다. 우회 방법: (1) `View.setLayerType(LAYER_TYPE_HARDWARE, paint)`에 alpha를 미리 주면 RenderNode가 한 번 텍스처화한 뒤 합성에서 alpha를 곱한다(메모리 비용은 있지만 매 프레임 saveLayer는 피함), (2) alpha가 필요한 leaf View에만 alpha 적용(자식이 적거나 1개일 때), (3) 색 자체에 알파를 넣은 색을 직접 그리기(겹침이 없을 때만 의미). 가장 흔한 실수는 페이드 인/아웃 애니메이션을 컨테이너에 적용하는 것이며, 잎 컴포넌트의 alpha 또는 배경색 알파로 옮기는 게 일반적 처방이다.
>
> **Q3.** 오버드로 색상은 "픽셀에 fragment shader 호출이 몇 번 일어났는가"만 본다. 그러나 셰이더 자체가 매우 가벼우면(단색 + 알파 없음) 모바일 GPU가 5x 정도는 fill-rate 안에 흡수한다. 또 Tile-Based GPU의 HSR이 불투명 영역을 잘 컬링하면 fragment 비용이 줄어 RenderThread cmd가 길게 잡히지 않을 수 있다. 그래서 오버드로 색상은 "잠재 위험의 시각화"이지 "확정된 성능 문제"가 아니다. 의사결정은 항상 FrameMetrics(특히 COMMAND_ISSUE_DURATION)와 Perfetto의 실측 시간을 같이 본다. 반대로 오버드로가 별로 안 빨간데 cmd가 길면 saveLayer/큰 텍스처 업로드/복잡한 셰이더(블러·그라데이션) 등 픽셀 수가 아닌 셰이더 복잡도 쪽이 원인이다. "측정 우선" 원칙(Ch1-05)이 여기서도 적용된다.

---

<div align="center">

**[⬅️ 이전: 메인 스레드 vs RenderThread](./01-main-thread-vs-render-thread.md)** | **[다음: 레이아웃 비용 ➡️](./03-layout-cost.md)**

</div>
