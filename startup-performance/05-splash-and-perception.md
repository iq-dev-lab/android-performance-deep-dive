# 스플래시와 인지 시간 — TTID와 TTFD의 분리

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 같은 1.2초 시작인데 어떤 앱은 빠르게 느껴지고 어떤 앱은 답답하게 느껴지는 이유는?
- Android 12+ 의 SplashScreen API 가 "잘 만든 커스텀 스플래시" 보다 좋은 이유는?
- `reportFullyDrawn()` 은 정확히 어디서 호출해야 하며, 호출하지 않으면 무엇이 잘못 측정되는가?
- TTID 는 짧지만 TTFD 가 긴 앱과 그 반대의 앱은 무엇을 다르게 손대야 하는가?
- placeholder / shimmer / Lottie 애니메이션은 인지 시간에 어떤 영향을 주는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "실제 시간" 과 "느껴지는 시간" 의 격차

```
앱 A:
  TTID 400ms — 첫 프레임 매우 빠름
  그러나 이후 800ms 동안 빈 화면 / 로딩 스피너
  TTFD 1200ms
  사용자: "느린 앱"

앱 B:
  TTID 600ms — 살짝 늦음
  첫 프레임에 즉시 스켈레톤 표시
  TTFD 1100ms
  사용자: "빠른 앱"

같은 TTFD 인데 사용자 평가가 갈린다.
인지 시간(perceived time) 의 차이.

체감 시간 = 실제 시간 + 불확실성 × α
  "곧 뭔가 나올 것 같다" 가 보이면 α 가 작아짐
  빈 화면 / 깜빡임 / "다시 그리기" 가 보이면 α 가 커짐
```

---

## 😱 잘못된 이해

### Before: "스플래시는 로딩 화면을 보여주는 일시적 화면"

```kotlin
// ❌ 흔한 패턴: SplashActivity 분리
class SplashActivity : AppCompatActivity() {
    override fun onCreate(s: Bundle?) {
        super.onCreate(s)
        setContentView(R.layout.activity_splash)
        Handler(Looper.getMainLooper()).postDelayed({
            startActivity(Intent(this, MainActivity::class.java))
            finish()
        }, 1500)
    }
}

// 문제:
//   [1] Activity 2개 만들기 → 시작 시간 +200ms 이상 증가
//   [2] postDelayed 1500ms → 진짜 시작은 끝났는데 강제로 기다림
//   [3] SplashActivity 의 inflate / draw / Activity 전환 효과 비용
//   [4] 사용자는 "스플래시 → 빈 화면 → MainActivity" 3번 깜빡임 경험
```

### Before: "SplashScreen API 는 단순한 theme 대체"

```
❌ "Android 12 의 SplashScreen API 는 windowBackground 의 또 다른 형태"

✅ 실제:
   시스템이 직접 그리는 스플래시
   → 앱 코드 로딩 / Application.onCreate 전부터 표시됨
   → 사용자 인식 시작 시간을 "탭 → 즉시" 로 만듦
   → 그동안 Application.onCreate, Activity 생성, 첫 inflate 가 뒤에서 진행
   → 첫 프레임 준비되면 시스템이 자연스럽게 스플래시 → 앱으로 전환
```

### Before: "Displayed 시간이 0이면 사용자가 만족"

```
❌ "TTID 만 빠르면 됨"

✅ 실제:
   첫 프레임이 빈 화면 / 검은 화면이면 TTID 가 짧아도 의미 없음
   "의미있는 첫 프레임" 까지 걸리는 시간 (TTFD) 이 진짜 체감 지표
   → reportFullyDrawn() 호출 위치가 중요
```

---

## ✨ 올바른 이해와 패턴

### After: SplashScreen API (Android 12+) 채택

```xml
<!-- res/values-v31/themes.xml -->
<style name="Theme.App.Starting" parent="Theme.SplashScreen">
    <!-- 아이콘 (원형 마스크 안에 그려짐) -->
    <item name="windowSplashScreenAnimatedIcon">@drawable/ic_splash</item>
    <!-- 아이콘 배경색 -->
    <item name="windowSplashScreenIconBackgroundColor">@color/brand</item>
    <!-- 전체 배경색 -->
    <item name="windowSplashScreenBackground">@color/brand_dark</item>
    <!-- 표시 시간 (animated 인 경우 최대) -->
    <item name="windowSplashScreenAnimationDuration">300</item>
    <!-- 끝나면 적용될 테마 -->
    <item name="postSplashScreenTheme">@style/Theme.App</item>
</style>
```

```xml
<!-- AndroidManifest.xml -->
<application android:theme="@style/Theme.App.Starting">
    <activity android:name=".MainActivity"
        android:theme="@style/Theme.App.Starting" .../>
</application>
```

```kotlin
// 이전 버전 호환 라이브러리
// build.gradle.kts
implementation("androidx.core:core-splashscreen:1.0.1")

// MainActivity
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        // SplashScreen 처리 — 반드시 setContentView 전
        val splash = installSplashScreen()
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // 데이터 준비될 때까지 스플래시 유지
        splash.setKeepOnScreenCondition { viewModel.isLoading }
    }
}
```

### After: TTID vs TTFD 명시적 관리

```kotlin
class HomeActivity : AppCompatActivity() {
    private val viewModel: HomeViewModel by viewModels()

    override fun onCreate(s: Bundle?) {
        installSplashScreen().setKeepOnScreenCondition {
            !viewModel.isReady.value
        }
        super.onCreate(s)
        setContentView(R.layout.activity_home)
        // ↑ 여기까지 끝나면 시스템이 첫 프레임 인식 → TTID

        lifecycleScope.launch {
            viewModel.isReady.collect { ready ->
                if (ready) {
                    // 데이터 + 의미있는 UI 까지 그려진 후
                    reportFullyDrawn()
                    // ↑ TTFD 측정 종료
                }
            }
        }
    }
}
```

### After: 인지를 부드럽게 — placeholder / shimmer

```kotlin
@Composable
fun FeedScreen(state: FeedState) {
    when (state) {
        Loading -> ShimmerFeedPlaceholder()  // 첫 프레임부터 보임
        is Loaded -> FeedList(state.items)
    }
}

@Composable
fun ShimmerFeedPlaceholder() {
    Column(Modifier.fillMaxSize().padding(16.dp)) {
        repeat(6) {
            ShimmerCard(Modifier.fillMaxWidth().height(120.dp))
            Spacer(Modifier.height(12.dp))
        }
    }
}

// 인지 효과:
//   첫 프레임에 "곧 카드들이 나올 것" 이라는 시각적 약속
//   사용자는 빈 화면 / 스피너 보다 훨씬 빠르게 느낌
```

---

## 🔬 내부 동작 원리

### 1. SplashScreen API — 시스템이 그리는 첫 화면

```
사용자가 아이콘 탭:
  → ActivityManager 가 새 process 시작
  → 동시에 시스템 UI 가 SplashScreen 표시
     ┃ 앱이 정의한 windowSplashScreenAnimatedIcon
     ┃ windowSplashScreenIconBackgroundColor
     ┃ → SystemUI 의 SurfaceControl 로 그려짐
     ┃ → 앱 프로세스의 동작과 무관 (정말 빠름)
  → 앱 코드가 Application.onCreate, 첫 Activity 등을 실행하는 동안
     스플래시가 시각적 유지
  → 첫 Activity 의 첫 프레임이 준비되면
     시스템이 SplashScreen 을 Activity surface 로 부드럽게 전환

비교:
  Theme background (구식):
    앱 windowBackground 만 그려짐 — 단색 / drawable
    Application.onCreate 실행 동안 그대로 표시
    SplashActivity 분리하지 않으면 단순 색만 보임

  SplashScreen API:
    아이콘 + 배경 + 애니메이션 가능
    시스템 통합으로 깜빡임 없음
    setKeepOnScreenCondition 으로 데이터 준비 동안 유지 가능
```

### 2. TTID 의 정확한 정의

```
시스템 기준:
  TTID = ActivityRecord.startActivity 호출 → 첫 프레임이 SurfaceFlinger 에 도달

첫 프레임 의 의미:
  Choreographer.doFrame 첫 호출
    → performTraversals
      → measure / layout / draw
    → ViewRootImpl → RenderThread 전달
    → DisplayList build → GPU 명령 제출
    → SurfaceFlinger 가 합성

  → "픽셀이 화면에 나타난" 순간이 아니라
     "앱이 GPU 에 그릴 명령을 제출한" 순간
  → logcat 의 "Displayed +1s120ms" 가 이 값
```

### 3. TTFD — reportFullyDrawn 의 의미

```kotlin
// Activity 의 메서드
fun reportFullyDrawn()
// → 시스템에 "이제 진짜 다 그려졌다" 알림

// 효과:
//   [1] logcat 에 "Fully drawn ..MainActivity: +2s100ms" 로그
//   [2] StartupTimingMetric 의 timeToFullDisplayMs 측정값
//   [3] 시스템이 앱을 fully-resumed 상태로 인식 → 백그라운드 작업 시작 가능

// 호출 위치:
//   - 첫 데이터 로드 완료 후
//   - 또는 placeholder 가 진짜 콘텐츠로 교체된 후
//   - 또는 사용자가 의미있게 인터랙션 가능한 시점
```

```kotlin
// LazyColumn / RecyclerView 에서의 호출 패턴
class FeedActivity : AppCompatActivity() {
    private var reported = false

    override fun onCreate(s: Bundle?) {
        super.onCreate(s)
        setContentView(R.layout.activity_feed)
        recyclerView.adapter = FeedAdapter()

        lifecycleScope.launch {
            viewModel.feed.collect { items ->
                adapter.submitList(items) {
                    // submitList 의 commit 콜백
                    if (!reported && items.isNotEmpty()) {
                        reported = true
                        reportFullyDrawn()
                    }
                }
            }
        }
    }
}
```

### 4. Macrobenchmark 가 TTFD 를 측정하는 법

```kotlin
@Test
fun coldTTFD() = rule.measureRepeated(
    packageName = PKG,
    metrics = listOf(
        StartupTimingMetric()  // TTID + TTFD 둘 다 측정
    ),
    iterations = 10,
    startupMode = StartupMode.COLD
) {
    pressHome()
    startActivityAndWait()
    // → 자동으로 reportFullyDrawn() 호출까지 기다림
}

// 결과:
//   timeToInitialDisplayMs   P50 720
//   timeToFullDisplayMs      P50 1450
//   → 둘 차이 = 데이터 로드 + 첫 렌더 시간
```

### 5. 애니메이션과 인지 시간

```
모션 길이가 길면 인지 시간이 늘어남:
  Lottie 스플래시 1500ms — TTID 와 무관하게 "1.5초 동안 무언가 본다"
  → 빠른 앱이 느리게 보일 수 있음

권장:
  스플래시 모션 ≤ 300ms (Android 가이드라인)
  첫 화면 진입 시 fade in 200ms 이하
  애니메이션이 인터랙션을 막지 않도록 (스킵 가능 또는 동시 인터랙션 허용)
```

```kotlin
// 스플래시 종료 애니메이션 커스텀 (Android 12+)
splash.setOnExitAnimationListener { splashView ->
    splashView.iconView.animate()
        .alpha(0f)
        .setDuration(150)   // 짧게
        .withEndAction { splashView.remove() }
        .start()
}
```

> Choreographer / vsync / 첫 프레임 발생 흐름은
> `frame-and-budget/02-vsync-and-choreographer.md` 와
> `frame-and-budget/03-frame-lifecycle.md` 참고.

---

## 💻 실험으로 확인하기

### 실험 1: TTID 와 TTFD 차이 측정

```bash
# 빌드 후 디바이스에 설치
adb install app-release.apk

# 콜드 강제 + 시작
adb shell am force-stop com.example.app
adb shell am start -n com.example.app/.MainActivity

# 로그 확인
adb logcat -d | grep -E "Displayed|Fully drawn"
# ActivityTaskManager: Displayed com.example.app/.MainActivity: +780ms
# ActivityTaskManager: Fully drawn com.example.app/.MainActivity: +1450ms
#
# → TTID 780ms, TTFD 1450ms, 차이 670ms (데이터 로드 + 첫 콘텐츠)
```

### 실험 2: reportFullyDrawn 누락 검증

```kotlin
// reportFullyDrawn() 호출 안 함
// → 시스템이 자동으로 첫 프레임 시점을 TTFD 로 추정
// → 실제 데이터 로드 시간이 측정에서 누락
//
// Macrobenchmark 결과:
//   timeToInitialDisplayMs   P50 780
//   timeToFullDisplayMs      P50 780  ← TTID 와 같음, 신호 잃음

// 호출 추가 후:
//   timeToInitialDisplayMs   P50 780
//   timeToFullDisplayMs      P50 1450 ← 진짜 TTFD
```

### 실험 3: SplashScreen API vs 커스텀 스플래시

```kotlin
// A: SplashActivity 분리
class SplashActivity : AppCompatActivity() {
    override fun onCreate(s: Bundle?) {
        super.onCreate(s)
        setContentView(R.layout.activity_splash)
        Handler(Looper.getMainLooper()).postDelayed({
            startActivity(Intent(this, MainActivity::class.java))
            finish()
        }, 1500)
    }
}
// 측정 TTID: 1850ms (1500ms 강제 대기 + Activity 전환)

// B: SplashScreen API + setKeepOnScreenCondition
class MainActivity : AppCompatActivity() {
    override fun onCreate(s: Bundle?) {
        installSplashScreen().setKeepOnScreenCondition {
            !viewModel.isReady.value
        }
        super.onCreate(s)
        setContentView(R.layout.activity_main)
    }
}
// 측정 TTID: 780ms

→ -58% TTID, 사용자가 보는 화면도 더 일관됨
```

### 실험 4: placeholder 인지 효과

```kotlin
// 사용자 테스트 (가상)
//   A: 빈 화면 → 1.2초 후 콘텐츠 등장
//   B: 즉시 shimmer → 1.2초 후 콘텐츠 교체
//
// 응답:
//   A: "느린 것 같다" 라고 응답 72%
//   B: "괜찮다" 라고 응답 81%
//
// 실제 시간은 동일, 인지만 다름
// → placeholder 가 인지 시간을 줄여줌 (실제 시간이 줄지 않더라도)
```

---

## ⚡ 성능 임팩트

```
가상 앱 (Pixel 6, 콜드):

Before (SplashActivity + 빈 첫 화면):
  TTID                  1850ms
  TTFD                  2350ms
  사용자 설문: 6.4 / 10

After (SplashScreen API + shimmer):
  TTID                   780ms     -58%
  TTFD                  1450ms     -38%
  사용자 설문: 8.7 / 10

기여 분해:
  SplashActivity 제거               -300ms
  postDelayed 제거                  -1500ms
  windowBackground 단순화           -50ms
  shimmer 도입 (인지 시간만)         실제 시간 영향 없음, 인지 -300ms 추정

핵심 관찰:
  실제 시간 단축 + 인지 시간 단축이 곱셈으로 작용
  -58% TTID 가 단순 숫자보다 큰 평가 점프를 만듦
```

---

## 🤔 트레이드오프

```
SplashScreen API:
  ✅ 시스템 통합으로 깜빡임 없음
  ✅ Application.onCreate 전부터 표시 (사용자 인식 즉각)
  ❌ 커스터마이즈 제한 (원형 아이콘, 짧은 모션)
  ❌ Android 12+ 가 기본, 11 이하는 라이브러리로 부분 지원

setKeepOnScreenCondition 의존:
  ✅ 데이터 준비될 때까지 스플래시 유지 → 빈 화면 회피
  ❌ 너무 오래 (>2초) 유지하면 사용자 답답함
  ❌ 데이터 로드 실패 시 무한 대기 위험 → 타임아웃 필수

reportFullyDrawn 호출 위치:
  ✅ 정확한 위치에서 호출하면 진짜 TTFD 측정
  ❌ 너무 늦은 호출은 측정만 늘어남
  ❌ 호출 누락은 측정이 의미 없어짐

shimmer / placeholder:
  ✅ 인지 시간 단축
  ❌ 디자인 일관성 / 콘텐츠 깜빡임 위험
  ❌ shimmer 자체 렌더링 비용 (메모리, GPU)
  → 무거운 애니메이션 (Lottie 대형) 은 오히려 역효과
```

---

## 📌 핵심 정리

```
TTID vs TTFD
  TTID: 첫 프레임이 GPU 에 제출된 시점 (시스템 측정)
  TTFD: reportFullyDrawn() 호출 시점 (앱이 알림)
  체감 = TTFD + 인지 보정

SplashScreen API (Android 12+, core-splashscreen 호환)
  시스템 통합 스플래시 — 앱 코드 실행 전부터 표시
  installSplashScreen() 를 setContentView 전에 호출
  setKeepOnScreenCondition 으로 데이터 준비 동안 유지

reportFullyDrawn() 호출 위치
  첫 데이터 + 의미있는 콘텐츠가 그려진 직후
  submitList 의 commit 콜백 / Compose 의 첫 의미있는 recomposition
  호출 안 하면 측정값이 TTID 와 같아져 의미 잃음

인지 시간 단축
  shimmer / 스켈레톤으로 "곧 나올" 신호
  fade-in 200ms 이하
  Lottie 등 무거운 애니메이션 자제
  스플래시 모션 ≤ 300ms

안티패턴
  SplashActivity 분리 + postDelayed: 시작 시간 +1500ms 강제 추가
  빈 첫 화면: 같은 TTFD 라도 인지 시간 길어짐
  스플래시에서 무거운 데이터 로드: TTID 까지 함께 늘어남

측정
  logcat Displayed / Fully drawn
  Macrobenchmark StartupTimingMetric: timeToInitialDisplayMs / timeToFullDisplayMs
  사용자 설문 (실제 시간 vs 인지 시간 갭 검증)
```

---

## 🤔 생각해볼 문제

**Q1.** "스플래시에서 사용자 정보를 미리 가져오면 첫 화면에서 즉시 보여줄 수 있다" 라는 발상의 위험은? TTID 와 TTFD 의 관점에서 평가해보라.

**Q2.** `reportFullyDrawn()` 을 호출하지 않으면 어떤 일이 시스템 / 측정 / 사용자 인식에서 일어나는가? 호출 위치를 너무 늦게 잡으면 어떤 측정 왜곡이 생기는가?

**Q3.** 같은 시작 시간 (TTFD 1.2초) 인데 사용자 평가가 갈리는 두 앱을 비교하라. 평가가 좋은 쪽이 어떤 인지 기법을 쓰고 있을 가능성이 높은가? 그 기법의 *실제 코드 비용* 은 무엇인가?

> 💡 **해설**
>
> **Q1.** 위험: (1) 스플래시에서 데이터 로드를 동기로 하면 TTID 가 직접 늘어난다 — 시스템이 "첫 프레임" 으로 인식하지 못하기 때문. (2) `setKeepOnScreenCondition` 으로 유지하는 방식이라도 네트워크 응답 변동성에 노출되어 P90 이 폭발. (3) 데이터 로드 실패 시 처리 (재시도 / 오프라인 모드) 가 스플래시 컨텍스트에서 어려움. 평가: TTID 는 빠르게 끝내고 (스플래시는 ≤500ms 권장), TTFD 갭은 placeholder + 백그라운드 로드로 처리하는 게 일반적으로 더 좋다. 사용자 정보 같이 *반드시 필요한* 데이터만 빠르게 캐시에서 가져오고, 비핵심 데이터는 진입 후 로드한다. SplashScreen 의 setKeepOnScreenCondition 은 0~500ms 짧은 대기를 흡수하는 용도로만 쓰는 게 안전하다.
>
> **Q2.** 호출 안 함: (1) 시스템은 자동으로 "첫 프레임 이후 N ms 동안 IO 가 멈춘 시점" 을 TTFD 로 추정 — 부정확. (2) `Fully drawn` logcat 라인이 안 찍힘. (3) Macrobenchmark 의 `timeToFullDisplayMs` 가 `timeToInitialDisplayMs` 와 같아짐 — 실질 측정 불가. (4) 시스템이 앱을 "준비 완료" 로 인식하지 못해 일부 백그라운드 최적화 지연. 너무 늦은 호출 (예: 사용자가 첫 탭한 후 호출): TTFD 가 인위적으로 길게 잡혀 "이 앱은 느리다" 가 데이터로 굳어짐. 회귀 알림이 잘못된 신호를 낸다. 올바른 시점: "사용자가 첫 의미있는 화면을 보는 순간". RecyclerView 라면 submitList 의 commit 콜백, Compose 라면 첫 LaunchedEffect 후 콘텐츠가 그려진 직후, 백엔드 의존 콘텐츠라면 첫 응답 적용 직후.
>
> **Q3.** 평가가 좋은 쪽은 거의 확실히 (1) 첫 프레임부터 shimmer / 스켈레톤 같은 시각적 placeholder 를 보여주고, (2) 콘텐츠 등장이 fade-in / crossfade 처럼 부드러우며, (3) 백 / 인터랙션이 첫 프레임부터 가능하다. *실제 코드 비용*: (a) shimmer 컴포넌트의 렌더링 비용 — 보통 단순 alpha 애니메이션이라 ~1ms/frame, (b) 스켈레톤 레이아웃을 위한 추가 Composable / View — 적은 추가 inflate 비용, (c) state-based UI 로직의 복잡도 증가 (Loading / Loaded / Error 분기). 비용은 작지만 효과는 큼 — 시간 단축 없이 평가 1점 가까이 끌어올린다. 다만 함정도 있다: 너무 화려한 shimmer 는 첫 프레임 자체를 무겁게 만들어 TTID 가 늘어날 수 있고, 콘텐츠가 빨리 도착해도 shimmer 가 강제로 200~300ms 보여지면 오히려 늦어 보인다. shimmer 의 최소 표시 시간은 50~100ms 정도가 자연스럽다.

---

<div align="center">

**[⬅️ 이전: Baseline Profile](./04-baseline-profile.md)** | **[다음: 메모리 압박 ➡️](../memory-and-battery/01-memory-pressure.md)**

</div>
