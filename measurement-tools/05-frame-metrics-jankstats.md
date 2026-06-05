# Frame metrics — JankStats로 프로덕션 jank 추적

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 개발 환경에서 측정한 jank와 실 사용자 환경의 jank는 *왜* 다르고, JankStats는 그 격차를 어떻게 메우는가?
- `Window.OnFrameMetricsAvailableListener`(API 24+)가 보고하는 frame 단계별 시간(`INPUT_HANDLING_DURATION` 등)은 무엇이고, JankStats는 그 위에 무엇을 더 얹는가?
- `jankHeuristicMultiplier`로 jank 임계를 어떻게 조정하는가? 60Hz와 120Hz에서 임계가 어떻게 달라야 하는가?
- 화면별 / 사용자 집단별 jank 분포를 어떻게 분류 수집하고 대시보드로 만드나? (State Tag)
- Crashlytics / Firebase Performance / 자체 백엔드와의 연동 패턴은?

---

## 🔍 왜 이게 존재하는가

### 문제: "내 디바이스에선 안 끊기는데"의 한계

```
개발자 측정:
  Pixel 6, 충전 100%, 백그라운드 깨끗
  → frame p50 8ms, p95 14ms, jank rate 0.5%
  → "잘 동작한다"

실 사용자:
  저사양 Galaxy A12 (4GB RAM, 메인 코어 1.8GHz)
  배터리 30%, 백그라운드에 카톡/유튜브/Gmail
  발열 → CPU throttle
  네트워크 4G, 가끔 패킷 손실
  → frame p50 18ms, p95 42ms, jank rate 14%

격차의 출처:
  [1] 디바이스 스펙 분포 (top 1%만 보고 있던 측정자)
  [2] OS 버전 분포 (API 23~34)
  [3] 백그라운드 상태 (다른 앱 메모리 압박)
  [4] 실제 데이터 (10000개 항목 사용자 vs 10개 사용자)
  [5] 시점 (cold/warm/hot 분포)

→ 개발 환경 측정 + Macrobenchmark CI만으로는 못 잡는 영역
→ 프로덕션 실시간 jank 수집 도구가 필요
→ JankStats (androidx.metrics.performance)
```

---

## 😱 잘못된 측정

### Before: 자체 Choreographer 콜백으로 frame 시간 측정

```kotlin
class CustomFrameTimer : Application() {
    override fun onCreate() {
        super.onCreate()
        var lastFrame = 0L
        Choreographer.getInstance().postFrameCallback(object : Choreographer.FrameCallback {
            override fun doFrame(frameTimeNanos: Long) {
                if (lastFrame != 0L) {
                    val deltaMs = (frameTimeNanos - lastFrame) / 1_000_000f
                    if (deltaMs > 16.6) {
                        // jank!
                        log("jank: $deltaMs ms")
                    }
                }
                lastFrame = frameTimeNanos
                Choreographer.getInstance().postFrameCallback(this)
            }
        })
    }
}
```

```
함정:
  [1] Choreographer 콜백은 frame이 *시작*된 시각만 알려줌
      → 그 frame이 끝나는 시각은 모름
      → "다음 콜백까지의 간격"은 vsync 간격과 그냥 같을 수 있음
  [2] 다음 콜백이 오기까지 sleep 시간도 포함 → 진짜 frame 시간 아님
  [3] frame 단계별 분해 불가 (input/animation/layout/draw)
  [4] 자기 자신이 메인 스레드를 점유 → 측정이 측정을 왜곡
  [5] 모든 사용자 트래킹에 부적합 (오버헤드)

올바른 API:
  Window.addOnFrameMetricsAvailableListener (API 24+)
  → 시스템이 frame 끝난 후 각 단계 시간을 모아 보고
  → 오버헤드 거의 0 (시스템 측 보고)
```

### Before: 모든 화면을 같은 임계로 측정

```
"jank threshold = 16.6ms" 단일 임계:
  - 60Hz 디바이스에서만 맞음
  - 90Hz / 120Hz 디바이스는 11.1ms / 8.3ms가 진짜 예산
  - 같은 코드가 90Hz 디바이스에서는 jank, 60Hz에서는 아님
  - 일률적 16.6 임계 → 90Hz 사용자의 jank를 못 잡음

올바른 접근:
  refresh rate 동적 조회 (Display.getRefreshRate)
  frame deadline = 1000 / refreshRate
  JankStats는 자동으로 디바이스 refresh rate 적용
```

---

## ✨ 올바른 측정 방법

```
[1] androidx.metrics.performance:metrics-performance 의존성

[2] JankStats.createAndTrack(window) — Activity onCreate에서
    → Window.addOnFrameMetricsAvailableListener 자동 등록
    → frame 끝날 때마다 콜백 호출

[3] OnFrameListener 구현 → 모든 frame 보고 또는 jank만 필터링

[4] PerformanceMetricsState.getHolderForHierarchy 로 State Tag 추가
    → 화면별 / 시나리오별 분류

[5] 콜백 안에서 가벼운 처리만
    → 즉시 in-memory aggregate
    → 주기적으로 백엔드/Firebase에 batch upload

[6] jankHeuristicMultiplier 조정으로 임계 튜닝
    → 기본 2.0 (deadline의 2배 = jank)
    → 더 엄격: 1.5, 더 느슨: 3.0
```

---

## 🔬 내부 동작 원리

### 1. Window.OnFrameMetricsAvailableListener (API 24+)

```kotlin
// JankStats 안 쓰고 직접 사용 예
window.addOnFrameMetricsAvailableListener({ _, frameMetrics, _ ->
    val totalMs = frameMetrics.getMetric(FrameMetrics.TOTAL_DURATION) / 1_000_000f
    val unknownDelayMs = frameMetrics.getMetric(FrameMetrics.UNKNOWN_DELAY_DURATION) / 1_000_000f
    val inputMs = frameMetrics.getMetric(FrameMetrics.INPUT_HANDLING_DURATION) / 1_000_000f
    val animationMs = frameMetrics.getMetric(FrameMetrics.ANIMATION_DURATION) / 1_000_000f
    val layoutMs = frameMetrics.getMetric(FrameMetrics.LAYOUT_MEASURE_DURATION) / 1_000_000f
    val drawMs = frameMetrics.getMetric(FrameMetrics.DRAW_DURATION) / 1_000_000f
    val syncMs = frameMetrics.getMetric(FrameMetrics.SYNC_DURATION) / 1_000_000f
    val cmdIssueMs = frameMetrics.getMetric(FrameMetrics.COMMAND_ISSUE_DURATION) / 1_000_000f
    val swapMs = frameMetrics.getMetric(FrameMetrics.SWAP_BUFFERS_DURATION) / 1_000_000f
    val gpuMs = frameMetrics.getMetric(FrameMetrics.GPU_DURATION) / 1_000_000f  // API 31+
    // ...
}, Handler(handlerThread.looper))
```

```
FrameMetrics 단계 (frame당 한 번 보고):
  UNKNOWN_DELAY     이전 frame 끝 ~ 이번 frame 시작 (스레드 sleep)
  INPUT_HANDLING    입력 이벤트 dispatch + 처리
  ANIMATION         애니메이션 콜백
  LAYOUT_MEASURE    measure + layout 패스
  DRAW              View#draw → DisplayList 빌드
  SYNC              메인 ↔ RenderThread 동기화
  COMMAND_ISSUE     RenderThread GPU 명령 빌드
  SWAP_BUFFERS      eglSwapBuffers
  GPU_DURATION      GPU 실제 실행 시간 (Vulkan 측 보고)
  TOTAL_DURATION    프레임 전체

→ jank 발생 시 어느 단계가 부풀었는지 정확히 알 수 있음
→ Choreographer 콜백으로는 못 얻는 정보
```

### 2. JankStats가 그 위에 더하는 것

```kotlin
// 안드로이드 X JankStats 사용 예
class MainActivity : AppCompatActivity() {
    private lateinit var jankStats: JankStats

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        jankStats = JankStats.createAndTrack(window, jankFrameListener)
        jankStats.jankHeuristicMultiplier = 2.0f  // 기본 2.0
    }

    override fun onResume() {
        super.onResume()
        jankStats.isTrackingEnabled = true
    }

    override fun onPause() {
        super.onPause()
        jankStats.isTrackingEnabled = false
    }

    private val jankFrameListener = JankStats.OnFrameListener { frameData ->
        // frameData.isJank == true 일 때만 jank
        // frameData.frameDurationUiNanos == 메인 스레드 작업 시간
        // frameData.states == 이 frame의 State Tag 목록
        if (frameData.isJank) {
            log.add(frameData)
            reportToBackend(frameData)
        }
    }
}
```

```
JankStats가 추가하는 가치:
  [1] 디바이스 refresh rate 자동 적용 → deadline 계산
      jank = frameDurationUi > deadline × jankHeuristicMultiplier
  [2] State Tag 시스템 → 화면별·시나리오별 분류
  [3] 라이프사이클 안전 (isTrackingEnabled로 on/off)
  [4] 라이브러리화된 API → 백엔드 무관
  [5] FrameData에 메타데이터 동봉 (timestamp, states)

기본 jank 정의 (jankHeuristicMultiplier = 2.0):
  60Hz: frameDurationUi > 16.6 × 2 = 33.2 ms → jank
  90Hz: frameDurationUi > 11.1 × 2 = 22.2 ms → jank
  120Hz: frameDurationUi > 8.3 × 2 = 16.6 ms → jank

→ 1프레임 드롭은 jank로 안 잡힘 (2배 임계라서)
→ "체감되는 끊김"만 보고 → 노이즈 줄임
→ 더 엄격하게 보려면 multiplier 1.0~1.5로 낮춤
```

### 3. State Tag — 화면별 분류

```kotlin
// PerformanceMetricsState로 현재 컨텍스트 태깅
private lateinit var metricsState: PerformanceMetricsState

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    metricsState = PerformanceMetricsState.getHolderForHierarchy(window.decorView).state!!
    metricsState.putState("Activity", "MainActivity")
}

// 화면 전환 시
fun onShowFeed() {
    metricsState.putState("Screen", "Feed")
    metricsState.putState("FeedSize", "large")  // 100+ items
}

fun onShowDetail() {
    metricsState.removeState("FeedSize")
    metricsState.putState("Screen", "Detail")
}

// 일시적 (한 번 보고)
metricsState.putSingleFrameState("Action", "ScrollFling")
```

```
jankFrameListener에서 받는 FrameData.states:
  [
    StateInfo("Activity", "MainActivity"),
    StateInfo("Screen", "Feed"),
    StateInfo("FeedSize", "large"),
    StateInfo("Action", "ScrollFling"),   // 그 frame에만 적용
  ]

→ 백엔드 집계 시 화면별 / 액션별 jank rate 분해 가능
→ "Feed 화면의 ScrollFling 액션에서만 jank가 28%" 같은 분석
```

### 4. Compose에서의 활용

```kotlin
// Compose 측정 시
@Composable
fun PerformanceMetricsStateHolder() {
    val view = LocalView.current
    DisposableEffect(Unit) {
        val state = PerformanceMetricsState.getHolderForHierarchy(view).state!!
        state.putState("Composable", "FeedScreen")
        onDispose {
            state.removeState("Composable")
        }
    }
}

@Composable
fun FeedScreen() {
    PerformanceMetricsStateHolder()
    LazyColumn { /* ... */ }
}
```

### 5. 백엔드 보고와 집계

```kotlin
// 보고 패턴 — 메모리에 batch, 주기적 flush
class JankReporter {
    private val pending = mutableListOf<JankReport>()

    fun add(frameData: FrameData) {
        pending += JankReport(
            ts = System.currentTimeMillis(),
            durMs = frameData.frameDurationUiNanos / 1_000_000,
            states = frameData.states.associate { it.key to it.value },
            deviceModel = Build.MODEL,
            sdkInt = Build.VERSION.SDK_INT,
        )
        if (pending.size >= 50) flush()
    }

    fun flush() {
        val batch = pending.toList()
        pending.clear()
        // Firebase Performance / Crashlytics / 자체 endpoint
        analytics.recordJankBatch(batch)
    }
}
```

```
보고 시 함정:
  - 모든 frame 보고 → 트래픽 폭주 → 배터리 영향
  - jank만 보고가 정석 (또는 sampling)
  - 사용자 PII 포함 금지 (스택트레이스도 위험)
  - 백엔드 saturation: 너무 자세한 메타데이터 피하기

집계 패턴:
  화면별 jank rate    Screen=Feed: 3%, Screen=Detail: 1%
  디바이스별 분포     Build.MODEL × jank rate
  OS 버전별           sdkInt × jank rate
  사용자 코호트       신규 vs 1주+ 사용자 분포
```

---

## 💻 실험으로 확인하기

### 실험 1: JankStats 도입과 첫 보고

```kotlin
// build.gradle
implementation("androidx.metrics:metrics-performance:1.0.0-beta01")

// Activity
class MainActivity : AppCompatActivity() {
    private lateinit var jankStats: JankStats
    private val log = mutableListOf<FrameData>()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        jankStats = JankStats.createAndTrack(window) { data ->
            if (data.isJank) {
                log += data
                Log.w("jank", "${data.frameDurationUiNanos/1_000_000}ms states=${data.states}")
            }
        }
    }
}
```

```
실측 (Pixel 6, 90Hz):
  무거운 RecyclerView 5초 스크롤
  → 약 450 frames
  → jank 22회 (4.9%)
  → 가장 긴 frame: 38ms (animation 2 + layout 8 + draw 22 + sync 6)

저사양 디바이스 (Galaxy A12, 60Hz):
  같은 시나리오
  → 약 300 frames
  → jank 41회 (13.7%)
  → 가장 긴 frame: 72ms
  → 디바이스 격차가 jank rate에 큰 영향
```

### 실험 2: jankHeuristicMultiplier 조정 영향

```kotlin
// 기본 2.0
jankStats.jankHeuristicMultiplier = 2.0f
// → 60Hz에서 33.2ms 초과만 jank

// 더 엄격
jankStats.jankHeuristicMultiplier = 1.5f
// → 60Hz에서 25ms 초과 jank
// → 더 많은 jank 보고 (사용자가 살짝 끊김도 잡음)
```

```
같은 5초 스크롤:
  multiplier 1.0  jank 89회 (모든 예산 초과)
  multiplier 1.5  jank 47회 (살짝 끊김도)
  multiplier 2.0  jank 22회 (체감 끊김만)
  multiplier 3.0  jank 6회  (큰 끊김만)

권장:
  사용자 체감 정확 추적 → 2.0 (default)
  더 보수적 회귀 추적   → 1.5
  대형 jank만 알람       → 3.0
  multiplier마다 별도 메트릭으로 양쪽 추적도 가능
```

### 실험 3: State Tag로 화면 비교

```kotlin
// Activity
metricsState.putState("Activity", "Main")

// Screen 변경
fun onFeed() {
    metricsState.putState("Screen", "Feed")
}
fun onDetail() {
    metricsState.putState("Screen", "Detail")
}

// 액션 (single frame)
fun onFling() {
    metricsState.putSingleFrameState("Action", "Fling")
}
```

```
백엔드 집계 결과 (1주, 100,000 사용자):
  Screen=Feed
    jank rate     4.2%
    p95 frame     22ms
    fling jank    8.1%       ← 특정 액션에서만 심함
  Screen=Detail
    jank rate     0.8%
    p95 frame     12ms
    fling jank    1.2%

→ Feed 화면의 fling이 핫스팟
→ 디바이스/OS별 분해로 추가 분석
```

### 실험 4: 디바이스 분포 대시보드

```
JankStats 보고 → BigQuery 적재 → Looker Dashboard

집계 차트 예:
  jank rate by Build.MODEL (top 20):
    Galaxy A12      14.2%   ← 큰 사용자 비중, 큰 jank
    Pixel 5         2.3%
    Galaxy S22      0.9%
    iPhone N/A
    ...

  jank rate by sdkInt:
    API 28          12%
    API 30          8%
    API 33          3%
    API 34          2%

  jank rate by user cohort:
    new (D0~D7)     11%   ← BaselineProfile 미적용 영향?
    week+           5%

→ ART의 bg-dexopt-job 효과로 시간이 지나면 jank 감소
→ BaselineProfile 적용 후 신규 사용자 jank rate도 3%로 떨어짐
```

### 실험 5: Firebase Performance와 연동

```kotlin
// Firebase Performance의 custom trace에 jank 보고
private val jankListener = JankStats.OnFrameListener { data ->
    if (data.isJank) {
        val trace = FirebasePerformance.getInstance().newTrace("jank_frame")
        trace.putAttribute("screen", data.states.find { it.key == "Screen" }?.value ?: "unknown")
        trace.putMetric("duration_ms", data.frameDurationUiNanos / 1_000_000)
        trace.start()
        trace.stop()
    }
}
```

```
Firebase 콘솔:
  Performance → custom trace "jank_frame"
  → 디바이스/OS/지역별 자동 분포
  → 새 PR 출시 후 jank rate 변화 추적
  → 회귀 감지 자동 알림 가능

대안:
  Crashlytics setCustomKey + 비치명 throwable 기록
  자체 백엔드 endpoint POST batch
  OpenTelemetry / Datadog RUM
```

---

## ⚡ 성능 임팩트 / 측정 결과 해석

### Macrobenchmark 결과와 JankStats 결과의 차이

```
같은 빌드, 같은 화면:

Macrobenchmark (Pixel 6, 통제 환경, 10 iterations):
  frameDurationCpuMs    p50  7.2ms,  p95 11.1ms,  p99 28.4ms
  jankFrameCount        per iter 평균 2

JankStats (실 사용자, 1주, 100K users):
  jank rate             평균 6.8%
  p50 frame             8.4ms
  p95 frame             24.1ms
  p99 frame             52.3ms

격차 해석:
  통제 환경 p99 28ms vs 실 환경 p99 52ms
  → 실 사용자 디바이스 분포·백그라운드·thermal·데이터 크기가 만든 추가 tail
  → "Pixel 6에서 잘 동작한다"가 사용자 50%의 경험을 보장하지 않음

  jank rate 4.2% (Macro)가 실 환경 6.8%로 늘어남
  → 디바이스 분포 보정 후의 진짜 jank
  → JankStats가 *유일한* 신뢰원
```

### 화면별 jank 분포 해석

```
보고된 jank 5000건 분석:

화면별 분포:
  Feed       62%   ← 핫스팟
  Search     18%
  Detail      8%
  Settings    5%
  Cart        4%
  Other       3%

Feed 내부 액션 분포:
  ScrollFling      54%   ← 큰 비중
  ItemTap          12%
  RefreshPull      24%
  Background        4%   ← 알 수 없는 idle jank

ScrollFling jank 분포:
  60Hz 디바이스    72%
  90Hz             21%
  120Hz             7%

→ "Feed의 ScrollFling을 60Hz 디바이스에서 우선 최적화" 결정
→ ROI 큰 영역에 집중 (Ch7-02 참조)
```

### 측정 산출물의 단계별 분해

```
한 jank frame (TOTAL 42ms)의 단계 breakdown:
  UNKNOWN_DELAY        2.1 ms
  INPUT_HANDLING       0.8 ms
  ANIMATION            0.3 ms
  LAYOUT_MEASURE      11.2 ms   ← 큰 비중
  DRAW                 5.8 ms
  SYNC                 2.4 ms
  COMMAND_ISSUE        4.1 ms
  SWAP_BUFFERS        14.6 ms   ← GPU 측 막힘?
  GPU_DURATION         9.2 ms

해석:
  LAYOUT_MEASURE 11.2ms → 깊은 뷰 계층 또는 measure 캐시 미스
  SWAP_BUFFERS 14.6ms → GPU 측 처리 늦음 (오버드로 가능성)
  COMMAND_ISSUE 4.1ms → DisplayList 큼

→ JankStats가 보고한 frame을 단계별로 분해해 원인 추정
→ 상세 분석은 Perfetto 트레이스로 (Ch6-02)
```

---

## 🤔 트레이드오프

```
JankStats:
  ✅ 실 사용자 환경의 진짜 분포
  ✅ 디바이스/OS/화면/액션별 분해
  ✅ Window.OnFrameMetricsAvailableListener 기반 → 오버헤드 거의 0
  ✅ Compose/View 양쪽 호환
  ✅ State Tag로 컨텍스트 분류
  ❌ 인과 분석은 불가 (jank가 났다는 사실만, 왜는 모름)
  ❌ 백엔드 인프라 필요 (수집·집계)
  ❌ API 24+ (이전은 fallback)
  ❌ 사용자 데이터 → privacy 고려

언제 JankStats:
  - 프로덕션 jank rate 추적
  - 디바이스/OS별 분포 분석
  - 화면별 핫스팟 식별
  - 회귀의 사용자 영향 측정

언제 다른 도구:
  - 인과 분석 → Perfetto 트레이스
  - 코드 단위 핫스팟 → Profiler
  - 회귀 차단 → Macrobenchmark CI
  - 함수 비교 → Microbenchmark

데이터 수집 가이드:
  jank만 보고 (모든 frame 보고는 트래픽 폭주)
  sampling (예: 사용자 10%만)
  배치 업로드 (즉시 X)
  PII 제거 (스택은 더더욱)
  opt-out 옵션 제공
```

---

## 📌 핵심 정리

```
JankStats = 프로덕션 jank 분포 수집 라이브러리
  androidx.metrics.performance
  Window.OnFrameMetricsAvailableListener (API 24+) 위에 구현

핵심
  JankStats.createAndTrack(window, listener)
  jankHeuristicMultiplier (기본 2.0)
  PerformanceMetricsState.putState (Tag)
  FrameData.isJank / frameDurationUiNanos / states

frame 단계 (FrameMetrics)
  UNKNOWN_DELAY / INPUT / ANIMATION / LAYOUT_MEASURE /
  DRAW / SYNC / COMMAND_ISSUE / SWAP_BUFFERS / GPU_DURATION
  → 단계별 분해로 원인 추정

State Tag
  Activity / Screen / Action 컨텍스트
  putSingleFrameState로 일시적 액션
  백엔드에서 분해 집계

다른 도구와 역할
  Profiler:     개발 중 핫스팟
  Perfetto:     단일 시나리오 인과
  Macrobenchmark: CI 회귀 차단
  Microbenchmark: 함수 비교
  JankStats:    실 사용자 분포

운영
  jank만 보고, batch upload
  화면별/디바이스별 분해
  Firebase / Crashlytics / 자체 endpoint
  privacy 주의
```

---

## 🤔 생각해볼 문제

**Q1.** Macrobenchmark 결과 frame p95 11ms, JankStats 보고 p95 24ms로 같은 빌드의 측정값이 2배 차이 난다. 어느 쪽이 "진짜"이고 이 격차를 어떻게 해석해야 하나?

**Q2.** `jankHeuristicMultiplier`를 1.0으로 낮추면 더 많은 jank가 보고된다. 이게 항상 좋은 것은 아닌데, 어떤 부작용을 고려해야 하나?

**Q3.** JankStats 대시보드에서 60Hz 디바이스의 jank rate가 14%, 120Hz가 4%로 나온다. 같은 코드인데 왜 이렇게 차이가 나는지, 그리고 우선순위를 어떻게 정해야 하나?

> 💡 **해설**
>
> **Q1.** 둘 다 진짜이고 측정 대상이 다를 뿐이다. Macrobenchmark는 통제된 환경에서 단일 디바이스 모델로 10회 평균을 산출한다 — 고사양 디바이스(예: Pixel 6) + 충전 100% + 깨끗한 백그라운드 + 정해진 시나리오. 이 조건에서 p95 11ms는 "코드가 fast path에서 잘 동작한다"는 사실을 보장한다. JankStats는 실 사용자의 모든 디바이스/OS/백그라운드/데이터 조건의 분포다. 저사양 Galaxy A12, 60Hz, 배터리 30%, 백그라운드 풀, 발열로 throttle 된 사용자가 섞여 있다. 그 분포의 p95가 24ms라면 "10% 사용자는 가끔 24ms 이상 frame을 경험"한다는 뜻이다. 격차의 출처: 디바이스 스펙 분포(measurement device가 top 1%), 백그라운드 상태(다른 앱 메모리 압박), 실제 데이터(10000개 사용자 vs 10개 사용자), 시점(cold/warm 분포). 해석 가이드: Macrobenchmark는 회귀 차단의 기준선(절대 나빠지지 말기), JankStats는 실 사용자 경험 최적화의 기준선(실제 분포 개선). 둘은 보완 관계로 같이 봐야 한다.
>
> **Q2.** 부작용 (a): 1프레임 드롭(예산 정확히 초과)도 jank로 보고되므로 보고량이 5~10배로 폭주한다. 백엔드 비용 증가, 모바일 네트워크 사용량, 배터리 영향이 누적된다. (b): jank 알람의 신호대잡음비 악화 — 사용자가 체감 못 하는 미세 끊김까지 보고되어 "진짜 큰 끊김"이 묻힌다. 1.0 임계에서 92% jank rate가 나오면 어디부터 고쳐야 할지 우선순위 판단이 어려워진다. (c): 디바이스 간 의미 비교가 어려워진다 — 같은 multiplier 1.0이라도 60Hz와 120Hz에서 deadline 절대값이 다르므로 보고 분포의 의미가 달라진다. (d): A/B 테스트 노이즈 — 회귀 신호가 노이즈에 묻혀 통계적 유의성 도달이 어려워진다. 일반 가이드: 기본 2.0(체감 끊김만)을 메인 메트릭으로 두고, 보조로 1.5 또는 1.0을 별도 메트릭으로 동시 수집해 양쪽을 추적한다. 알람과 회귀 차단은 2.0 기준으로, 세부 디버깅과 트렌드 분석은 1.5 기준으로 활용하는 식으로 분리한다.
>
> **Q3.** 핵심은 deadline이 달라서 그렇다. JankStats의 jank 정의는 `frameDurationUi > deadline × multiplier`이고 deadline은 refresh rate의 역수다. 60Hz는 16.6ms, 120Hz는 8.3ms. 같은 frameDurationUi가 15ms라면 60Hz(16.6ms × 2.0 = 33.2ms 임계)에서는 jank 아니고, 120Hz(8.3ms × 2.0 = 16.6ms 임계)에서는 jank다. 그러나 14% vs 4%의 격차는 임계 차이만으로 다 설명되지 않는다 — 추가 요인: 60Hz 디바이스는 보통 저사양으로 CPU/GPU/RAM 자체가 약해 절대 frame duration이 더 크고, 또한 사용자 환경(백그라운드 앱 수, 발열, 배터리 상태)이 평균적으로 나쁠 가능성이 높다. 우선순위: 절대 사용자 영향으로 봐야 한다. 14% × 60Hz 사용자 비율 vs 4% × 120Hz 사용자 비율을 계산해 "전체 jank 경험"의 어디가 큰지 본다. 만약 사용자의 60%가 60Hz라면 60Hz의 14%가 압도적 영향 — 그쪽 우선 최적화. 또한 60Hz 디바이스에서의 핫스팟은 보통 저사양 공통 문제(메인 스레드 IO, 큰 layout, GC 압박)라 fix가 다른 사용자에게도 trickle-down 효과를 준다. 120Hz의 4%는 high-end 디바이스 특화 (예: heavy GPU shader)인 경우가 많아 ROI가 낮다. 즉 ROI 큰 영역부터 — Ch7-02의 ROI 기반 우선순위 사고 그대로 적용.

---

<div align="center">

**[⬅️ 이전: Microbenchmark](./04-microbenchmark.md)** | **[다음: 병목 특정 ➡️](../diagnosis-methodology/01-bottleneck-isolation.md)**

</div>
