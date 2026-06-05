# 사용자 체감 성능 — 부드러움·응답성·시작·안정성의 네 축

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 사용자가 "느리다"고 말할 때 실제로 가리키는 것은 무엇인가? 단일 지표로 환원 가능한가?
- 부드러움(jank rate)·응답성(INP)·시작(TTID/TTFD)·안정성(crash/ANR rate)은 각각 어떤 사용자 경험에 매핑되는가?
- Google Play Console의 Android vitals가 "Bad behavior threshold"로 정해 둔 숫자는 왜 그 값인가?
- 네 축은 서로 트레이드오프가 있는가? 한 축을 개선하다가 다른 축이 무너지는 시나리오는?
- "전반적으로 빠르게"가 왜 잘못된 목표 설정인가?

---

## 🔍 왜 이게 존재하는가

### 문제: "느리다"는 단일 차원이 아니다

```
사용자 A: "스크롤이 끊긴다"
사용자 B: "버튼이 눌리고 한참 있다 반응한다"
사용자 C: "앱을 켜면 한참 흰 화면이 보인다"
사용자 D: "쓰다 보면 갑자기 죽는다"

→ 네 명 모두 "느리다"라고 표현하지만,
   실제 측정해야 할 지표는 모두 다르다.
   원인도 다르고, 고치는 코드 위치도 다르다.

A: 프레임 예산 16.6ms 초과   → 부드러움 (jank rate)
B: 입력 → 다음 프레임 지연    → 응답성 (INP, input latency)
C: 콜드 스타트 시 첫 프레임   → 시작 (TTID, TTFD)
D: 비정상 종료              → 안정성 (crash rate, ANR rate)
```

```kotlin
// 한 가지 지표만으로 성능을 말하는 것의 위험
// ─────────────────────────────────────────────
// 예: "우리 앱은 FPS 60을 유지합니다"
// → 시작 시간이 5초여도 60 FPS는 유지 가능
// → ANR이 매일 0.5% 사용자에게 발생해도 60 FPS는 유지 가능
// → "빠른 앱"의 정의가 아예 다른 사용자에게 그것은 거짓말

// Google Play의 Android vitals 는 네 축을 따로 추적한다.
// - Crash rate (user-perceived crash rate)
// - ANR rate
// - Slow rendering (jank rate)
// - Slow cold start
// → 각각 "Bad behavior threshold"를 따로 가짐
```

> 성능은 단일 스칼라가 아니라 **4차원 벡터**다.
> 차원마다 측정 지표, 원인, 수정 위치가 모두 다르다.

---

## 😱 잘못된 이해

### Before: "FPS 60이면 빠른 앱이다"

```kotlin
// ❌ 잘못된 이해
// "Profiler로 봤더니 평균 60 FPS — 성능 문제 없음"
fun checkPerformance(): Boolean {
    val avgFps = profiler.measureAverageFps()
    return avgFps >= 58.0  // 평균만 보는 함수
}

// ✅ 실제
// - 평균은 거의 의미가 없다.
//   100 프레임 중 99 프레임이 8ms, 1 프레임이 200ms → 평균은 여전히 양호
//   하지만 그 1 프레임이 사용자에게는 "끊김"으로 인지됨
// - 분포(p50/p95/p99)와 jank rate가 진짜 지표
// - 그리고 jank rate만 봐도 응답성·시작·안정성은 알 수 없다
```

### Before: "콜드 스타트만 빠르면 된다"

```kotlin
// ❌ 잘못된 이해
// "Application.onCreate를 비웠더니 콜드 스타트가 1.2초 → 0.8초"
// "이제 끝났다"
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        // 모든 초기화를 lazy로 미룸 — 시작은 빨라졌다
    }
}

// ✅ 실제
// 시작은 빨라졌지만 첫 화면에서 lazy init이 한꺼번에 발동
// → 첫 인터랙션에서 150ms 블로킹
// → 사용자는 "켤 때는 빠른데 누르면 느린 앱"이라고 느낌
// → 축 한 개를 개선하다 다른 축을 망친 전형적 사례
```

### Before: "ANR은 드물게 일어나니 무시해도 된다"

```kotlin
// ❌ 잘못된 이해
// "ANR rate가 0.1%라서 양호함"

// ✅ 실제
// Google Play의 "Bad behavior threshold":
//   user-perceived ANR rate > 0.47% → 검색 노출 제한
//   crash rate > 1.09% → 검색 노출 제한
// → 0.1%는 양호하지만 그것은 "이번 분기"의 숫자
// → 회귀가 한 번 일어나면 임계값을 쉽게 넘는다
// → 안정성은 임계값 기반 관리가 본질
```

---

## ✨ 올바른 이해와 패턴

### After: 네 축을 따로 측정하고 따로 관리한다

```
┌────────────────────────────────────────────────────────────┐
│                  사용자 체감 성능의 4축                       │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  [1] 부드러움 (Smoothness)                                   │
│      측정: jank rate, frozen frame rate, frame duration 분포  │
│      도구: Perfetto, JankStats, FrameTimingMetric            │
│      예산: 60Hz=16.6ms / 90Hz=11.1ms / 120Hz=8.3ms            │
│      Play 임계: slow rendering 20% (jank), 0.1% (frozen)      │
│                                                            │
│  [2] 응답성 (Responsiveness)                                 │
│      측정: input → first visual update 지연 (INP의 안드로이드版)│
│      도구: Perfetto input dispatcher 트랙, EventTime          │
│      예산: tap → 다음 vsync 안에 시각적 피드백 (≤ 100ms)         │
│      극단: 5초 입력 미반응 → ANR                              │
│                                                            │
│  [3] 시작 (Startup)                                          │
│      측정: TTID (Time To Initial Display)                    │
│            TTFD (Time To Full Display)                       │
│      도구: Macrobenchmark StartupBenchmark, displayed log     │
│      예산: cold < 5s (Play 임계), 권장 < 1s                    │
│                                                            │
│  [4] 안정성 (Stability)                                       │
│      측정: crash rate, ANR rate (user-perceived 기준)         │
│      도구: Google Play Console Android vitals, Crashlytics    │
│      예산: crash < 1.09%, ANR < 0.47% (Bad behavior threshold)│
│                                                            │
└────────────────────────────────────────────────────────────┘
```

```kotlin
// 코드 예: 성능 대시보드를 네 축으로 분리해 보고
data class PerformanceVector(
    val smoothness: SmoothnessMetric,    // jank rate, p95 frame duration
    val responsiveness: ResponseMetric,  // input latency p95
    val startup: StartupMetric,          // TTID p50/p95
    val stability: StabilityMetric,      // crash/ANR rate per user
)

// 회귀 감지: 어느 축이 무너졌는지 즉시 식별 가능
fun detectRegression(current: PerformanceVector, baseline: PerformanceVector) {
    if (current.smoothness.jankRate > baseline.smoothness.jankRate * 1.1) {
        alert("부드러움 축 회귀: jank rate ${baseline.smoothness.jankRate} → ${current.smoothness.jankRate}")
    }
    // ... 네 축 각각 검사
}
```

---

## 🔬 내부 동작 원리

### 1. 부드러움 — Choreographer가 정한 vsync 예산

부드러움은 **"매 vsync 신호마다 새 프레임을 제공했는가"** 의 문제다. 60Hz 디스플레이는 16.6ms마다 한 번 vsync를 쏘고, 그 시점에 SurfaceFlinger가 합성할 새 버퍼가 준비되어 있어야 한다. 메인 스레드의 doFrame이 16.6ms를 넘기면 그 vsync 주기는 "드롭"되고 사용자는 같은 화면을 두 번 보게 된다.

```
60Hz 디스플레이의 한 프레임:
  vsync ───── doFrame ───── DisplayList ───── RenderThread ─── GPU ─── SurfaceFlinger
   |           메인 스레드      메인 스레드        GPU 명령 빌드            합성
   0ms      ≤ 16.6ms 안에 모두 끝나야 함

90Hz: 11.1ms
120Hz: 8.3ms
→ 고주사율은 예산이 더 빡빡함. 같은 코드가 60Hz에선 jank 0%, 120Hz에선 jank 5%일 수 있다.
```

자세한 메커니즘은 Ch1-02 vsync와 Choreographer, Ch1-03 프레임 생명주기 참고.

### 2. 응답성 — 입력에서 다음 vsync까지의 거리

응답성은 **"손가락이 닿은 순간부터 화면에 시각적 변화가 보일 때까지의 시간"** 이다. 안드로이드에서는 InputDispatcher가 입력 이벤트를 메인 스레드 MessageQueue에 던지고, Choreographer의 다음 CALLBACK_INPUT 단계에서 처리한다.

```
손가락 down (t=0)
    │
    │  InputReader 가 evdev에서 읽음                    +2ms
    │  InputDispatcher → 윈도우로 전달                  +3ms
    │  메인 스레드 MessageQueue에 enqueue                +1ms
    │  → 메인 스레드가 idle? → 다음 vsync에 CALLBACK_INPUT
    │  → 메인 스레드가 다른 일 중? → 그 일이 끝날 때까지 대기 (블로킹의 원천)
    │
    ↓
다음 vsync 의 frame 처리
    └ measure/layout/draw → RenderThread → GPU → 화면

권장 예산: down → 다음 vsync 안에 시각적 피드백 (100ms 이내)
임계: 메인 스레드가 5초간 입력 처리 못함 → ANR
```

응답성이 깨지는 가장 흔한 경로는 메인 스레드 IO·DB·잘못된 락 — 자세한 분석은 Ch3 ANR과 메인 스레드 참고.

### 3. 시작 — TTID vs TTFD

시작 성능에는 두 개의 다른 지표가 있다.

- **TTID (Time To Initial Display)**: 프로세스 시작 → 첫 프레임이 그려진 시점. 빈 화면이라도 "뭐가 떴다"고 인식되는 순간.
- **TTFD (Time To Full Display)**: 첫 프레임 → 모든 콘텐츠(이미지, 비동기 데이터)가 채워진 시점. 사용자가 "쓸 수 있다"고 느끼는 시점.

```kotlin
// TTFD를 명시적으로 보고하는 표준 API
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // 비동기 데이터 로드 후
        lifecycleScope.launch {
            val data = repository.load()
            adapter.submitList(data)
            // 이 시점이 TTFD — 시스템에게 보고
            reportFullyDrawn()
        }
    }
}

// adb logcat 에서 확인:
// I ActivityTaskManager: Displayed com.example/.MainActivity: +823ms      ← TTID
// I ActivityTaskManager: Fully drawn com.example/.MainActivity: +1240ms    ← TTFD
```

자세한 분해는 Ch4-01 시작 단계, Ch4-05 스플래시와 인지 시간 참고.

### 4. 안정성 — user-perceived rate의 의미

Google Play Console의 안정성 지표는 단순한 crash 수가 아니라 **"user-perceived"** 비율이다. 즉, "포그라운드에서 사용자가 실제로 인식한 crash/ANR" 만 카운트한다. 백그라운드 서비스의 ANR은 별도 카운팅된다.

```
Android vitals — Bad behavior threshold (2024 기준):
  User-perceived crash rate:  1.09%
  User-perceived ANR rate:    0.47%
  Slow rendering (jank):      20% of frames > 16.6ms
  Frozen frames:              0.1% of frames > 700ms
  Slow cold startup:          5s (50th percentile)

→ 이 임계를 넘으면 Play Store 검색 노출이 제한된다.
→ 즉, "단순한 KPI"가 아니라 비즈니스 메트릭이다.
```

### 5. 네 축의 상호작용 — Pareto frontier

네 축은 독립적이지 않다. 한 축을 개선하다 다른 축이 후퇴하는 시나리오가 흔하다.

```
시나리오: "콜드 스타트를 줄이자"
  Application.onCreate에서 의존성 초기화를 lazy로 옮김
  → TTID 1.2s → 0.7s  ✅ 시작 축 개선
  → 첫 화면에서 lazy init 한꺼번에 발동
  → 첫 프레임 measure 80ms → 280ms  ❌ 부드러움 축 후퇴
  → 그 사이 입력 무시        ❌ 응답성 축 후퇴

시나리오: "GC 압박을 줄이자"
  객체 풀링을 도입해 할당 90% 감소
  → jank rate 8% → 2%  ✅ 부드러움 축 개선
  → 풀에서 dirty 객체가 재사용되며 미묘한 버그 발생
  → crash rate 0.3% → 0.8%  ❌ 안정성 축 후퇴

→ 한 축만 보는 최적화는 위험.
→ "어느 축을 우선?"은 비즈니스 결정이지 기술 결정이 아니다.
```

---

## 💻 실험으로 확인하기

### 실험 1: 네 축을 한 번에 측정하는 Macrobenchmark

```kotlin
@RunWith(AndroidJUnit4::class)
class FourAxisBenchmark {
    @get:Rule
    val rule = MacrobenchmarkRule()

    // 시작 축
    @Test
    fun startupCold() = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(StartupTimingMetric()),
        iterations = 10,
        startupMode = StartupMode.COLD,
        setupBlock = { pressHome() },
    ) {
        startActivityAndWait()
    }

    // 부드러움 축
    @Test
    fun scrollSmoothness() = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(FrameTimingMetric()),
        iterations = 10,
        startupMode = StartupMode.WARM,
    ) {
        startActivityAndWait()
        val list = device.findObject(By.res("main_list"))
        list.setGestureMargin(device.displayWidth / 5)
        repeat(5) {
            list.fling(Direction.DOWN)
            device.waitForIdle()
        }
    }

    // 응답성 축은 별도 측정 (Perfetto trace의 input latency 트랙)
    // 안정성 축은 Play Console / Crashlytics 로부터 수집
}
```

### 실험 2: Perfetto로 네 축을 한 트레이스에서 분리

```bash
# 30초간 system trace 캡처
adb shell perfetto -o /data/misc/perfetto-traces/four-axis.pftrace -t 30s \
    sched freq idle am wm gfx view binder_driver hal dalvik input

adb pull /data/misc/perfetto-traces/four-axis.pftrace
# → ui.perfetto.dev 에 드롭
```

```
ui.perfetto.dev에서 보는 것:
  [1] Expected Timeline 트랙 → 매 vsync 마다의 기대 프레임
  [2] Actual Timeline 트랙   → 실제로 끝난 프레임 (빨간 막대 = jank)
  [3] InputDispatcher 트랙   → 입력 이벤트 큐 적체
  [4] App startup 메타데이터 → TTID/TTFD
  [5] Crash/ANR 은 별도 logcat 으로 교차 확인

→ 한 트레이스에서 네 축을 모두 읽어낼 수 있다.
```

### 측정: Android vitals 대시보드

```
Play Console → 품질 → Android vitals 에서:
  - User-perceived crash rate     (안정성)
  - User-perceived ANR rate       (안정성)
  - Slow rendering                (부드러움)
  - Frozen frames                 (부드러움)
  - Slow cold startup             (시작)
  - Excessive wakeups (배터리)    (별도 축으로 볼 수도)

→ 응답성은 Play 대시보드에 단일 지표가 없다.
→ JankStats 또는 자체 EventTime 측정으로 보완.
```

---

## ⚡ 성능 임팩트

```
실측 사례: 4축 분리 측정 도입 전후 (가상의 중대형 앱)

Before (단일 "FPS" 지표만 관리):
  평균 FPS:                   58.4    ← "양호"로 보고됨
  사용자 불만 (CS 인입):       주 230건
  Play Console 임계 도달:      Slow rendering 24% (임계 20% 초과)
  실제 문제:                  p95 frame duration 38ms, 콜드 스타트 4.2s

After (4축 분리 후 6주):
  부드러움 jank rate:          24% → 9%
  응답성 input latency p95:    180ms → 95ms
  시작 TTID p50:               4.2s → 1.8s
  안정성 user-perceived crash: 1.3% → 0.4%
  사용자 불만:                 주 230건 → 주 60건

분석:
  단일 지표 관리에서는 "평균 FPS"가 양호하다는 잘못된 신호가 났다.
  4축 분리 후 각 축마다 다른 팀이 다른 도구로 책임지게 됨.
  jank rate p95 가 핵심 KPI로 등극.
  결과적으로 사용자 인입 70% 감소.
```

---

## 🤔 트레이드오프

```
4축 분리 측정:
  ✅ 회귀 발생 시 어느 축인지 즉시 식별 가능
  ✅ 비즈니스 메트릭(Play Console)과 직결
  ✅ 팀별 책임 분리 (시작=시작팀, 부드러움=UI팀)
  ❌ 도구를 4개 다 알아야 함 (Perfetto, JankStats, Macrobench, Crashlytics)
  ❌ 축 간 트레이드오프를 합의해야 함 (lazy init 어디까지?)
  ❌ 단일 점수가 없어 경영진 보고가 복잡

언제 한 축에 집중?
  콜드 스타트가 임계를 넘은 신생 앱  → 시작 축 먼저
  ANR rate 가 임계를 넘는 라이브 앱   → 안정성 축 먼저
  → 그러나 다른 세 축의 회귀를 동시에 모니터링해야 한다.
  → "Pareto 최적"을 의도적으로 선택하는 것이 핵심.
```

---

## 📌 핵심 정리

```
사용자가 "느리다" 라고 할 때 의미는 4가지
  부드러움 — jank rate, frame duration 분포
  응답성  — input → 시각적 피드백 지연
  시작    — TTID / TTFD
  안정성  — crash / ANR rate (user-perceived)

단일 지표는 거짓말한다
  평균 FPS는 분포를 숨긴다
  p95 / p99 / jank rate 가 진짜 지표

축마다 도구가 다르다
  부드러움 → Perfetto, JankStats, FrameTimingMetric
  응답성  → Perfetto input 트랙, EventTime
  시작    → Macrobenchmark StartupBenchmark, reportFullyDrawn
  안정성  → Play Console Android vitals, Crashlytics

Bad behavior threshold (Play Console)
  crash 1.09% / ANR 0.47% / slow rendering 20% / cold startup 5s
  → 검색 노출 제한 → 비즈니스 메트릭

축 간 트레이드오프 의식
  lazy init → 시작은 빠르지만 첫 인터랙션 jank
  객체 풀링 → 부드럽지만 안정성 위험
  → "한 축만"이 아닌 "Pareto 위에서의 선택"
```

---

## 🤔 생각해볼 문제

**Q1.** 한 앱이 "평균 FPS 59"를 자랑한다. 그러나 사용자 리뷰는 "스크롤이 자꾸 끊긴다"가 많다. 이 모순을 어떤 지표로 확인하고, 단일 지표 보고의 어떤 함정을 깨야 하는가?

**Q2.** TTID는 줄였지만 TTFD는 늘었다. 어떤 코드 패턴이 이 결과를 만드는가? 사용자 입장에서 어느 쪽이 더 중요한가?

**Q3.** 안정성 축은 다른 세 축과 본질적으로 다른 점이 있다. 무엇인가? 그 차이가 측정 방법론에 어떻게 반영되어야 하는가?

> 💡 **해설**
>
> **Q1.** 평균 FPS는 분포의 1차 모멘트만 보여준다. 100 프레임 중 95개가 8ms, 5개가 100ms인 경우 평균은 12.6ms로 계산되어 "FPS 약 79"처럼 보이지만, 사용자는 100ms 프레임 5개 = 0.5초 동안의 끊김을 명확하게 인지한다. 확인해야 할 지표는 (1) frame duration의 p95/p99, (2) jank rate (16.6ms 초과 프레임의 비율), (3) frozen frame rate (700ms 초과 비율)다. Perfetto의 Actual Timeline 트랙에서 빨간 막대로 시각화되며 SQL 쿼리로 분포를 뽑을 수 있다. 핵심 교훈: 사용자는 평균을 경험하지 않고 worst-case를 경험한다. 보고는 반드시 p95/p99로 해야 하고, "평균 FPS"는 마케팅 슬라이드에도 쓰지 말아야 한다.
>
> **Q2.** Application.onCreate와 첫 Activity.onCreate에서 모든 의존성 초기화를 lazy 로 옮기면 TTID는 줄어든다. 그러나 첫 화면의 데이터 로딩, DI 컨테이너 초기화, 이미지 디코딩 같은 작업이 첫 프레임 이후로 미뤄지면서 TTFD가 늘어난다. 사용자 입장에서는 "흰 화면이 빨리 사라지지만 실제 콘텐츠는 한참 후에 보이는" 경험이 된다. 어느 쪽이 더 중요한가는 앱의 성격에 따라 다르다. 정보성 앱(뉴스, SNS)은 TTFD가 사용 가능 시점이므로 더 중요하다. 진입 전환율이 핵심인 앱은 "빈 화면 회피"가 효과 큰 TTID가 더 중요할 수 있다. 정답은 "둘 다 측정하고 둘 다 임계 안에 두는 것"이며, reportFullyDrawn으로 TTFD를 명시 보고해야 Macrobenchmark가 정확히 잡는다.
>
> **Q3.** 안정성은 **이진(binary)** 지표다. 다른 세 축은 연속적인 분포를 갖고 (frame duration이 16ms든 17ms든 차이는 작다) 점진적 개선이 가능하다. 그러나 crash/ANR은 "발생했는가/안 했는가"의 이진 사건이며, 한 번의 crash가 사용자 세션 하나를 통째로 끝낸다. 측정 방법론에 반영되어야 할 점은 (1) 표본 크기가 충분해야 한다 (1만 세션 중 10건의 crash와 100만 세션 중 1000건의 crash는 다른 통계적 의미), (2) "user-perceived" 비율로 정규화해야 한다 (활성 사용자 수로 나눔), (3) 회귀는 임계값 기반 알람으로 관리 (점진적 추적 아님), (4) 새 버전 출시 시 staged rollout으로 위험 격리. Play Console이 user-perceived rate를 따로 계산하는 이유가 이것이며, 단순 절대 수치는 의미 없는 지표가 된다.

---

<div align="center">

**[⬅️ 이전: 홈으로 🏠](../README.md)** | **[다음: vsync와 Choreographer ➡️](./02-vsync-and-choreographer.md)**

</div>
