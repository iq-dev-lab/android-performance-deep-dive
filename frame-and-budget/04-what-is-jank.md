# jank의 정의 — 프레임 예산 초과 = 드롭

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "jank" 는 정확히 어떤 사건인가? 단순히 "느린 프레임"이 아닌 이유는?
- Perfetto 의 Expected Timeline 과 Actual Timeline 은 무엇을 보여주며 둘이 다른 순간이 왜 곧 jank 인가?
- jank rate, frozen frame rate, p50/p95/p99 frame duration — 무엇을 언제 보고해야 하나?
- Google Play 의 "Slow rendering 20%, Frozen 0.1%" 임계값은 어떻게 계산되며 왜 그 숫자인가?
- 평균 frame time 으로 보고하면 안 되는 이유는?

---

## 🔍 왜 이게 존재하는가

### 문제: "끊김"을 객관적 사건으로 정의해야 한다

```
사용자: "스크롤할 때 가끔 끊긴다"
개발자: 측정해야 한다. 그러려면 "끊김"이 무엇인지부터 정의해야 한다.

후보 정의:
  (a) FPS 가 50 미만으로 떨어진 순간?
  (b) 한 프레임이 20ms 를 넘었을 때?
  (c) 한 프레임이 vsync 주기보다 길어 다음 vsync 에 새 버퍼가 없을 때?
  (d) 두 vsync 연속으로 같은 프레임이 표시될 때?

표준 답: (c) 또는 (d)
  → "프레임 예산을 초과한 결과로 다음 vsync 가 드롭된 사건" 이 jank
  → (a), (b) 는 결과를 잘못 측정한 것
```

```kotlin
// 잘못된 정의가 만드는 측정 오류
// ────────────────────────────────────
// (a) FPS 정의:
//   1초 동안 새 프레임 수를 세는 것
//   문제 1: 1초 안에서 분포를 알 수 없음
//   문제 2: 100ms 정지 + 900ms 정상 → "평균 FPS 54" 로 그럴싸하게 보임
//   문제 3: 사용자는 100ms 정지를 명확히 인지하지만 숫자는 가린다
//
// (b) "프레임 > 20ms" 정의:
//   60Hz 에선 OK 지만 120Hz (예산 8.3ms) 에선 모든 프레임이 20ms 이하라도 jank
//   → 절대 시간 기반 정의는 주사율에 의존적
//
// (c) "vsync 드롭" 정의:
//   주사율에 자동 적응
//   하드웨어 진실 (디스플레이가 같은 프레임을 다시 그렸는가) 과 일치
//   → 안드로이드의 표준 정의
```

> jank 는 "느린 프레임"이 아니라 **"디스플레이가 새 프레임을 제때 받지 못한 사건"** 이다. 정의를 명확히 해야 측정이 정확해진다.

---

## 😱 잘못된 이해

### Before: "평균 FPS 가 60 가까우면 부드럽다"

```kotlin
// ❌ 잘못된 이해
class FpsMeter {
    private var frameCount = 0
    private var startNs = System.nanoTime()

    fun onFrame() {
        frameCount++
        val elapsed = (System.nanoTime() - startNs) / 1_000_000_000.0
        if (elapsed >= 1.0) {
            Log.d("fps", "FPS = ${frameCount / elapsed}")
            frameCount = 0
            startNs = System.nanoTime()
        }
    }
}
// "FPS = 58.7 — 양호" 로 보고됨
// 실제로는 100ms 짜리 frozen frame 이 1초에 한 번씩

// ✅ 실제
// 평균은 분포의 worst-case 를 가린다.
// 사용자는 평균을 경험하지 않고 worst frame 을 경험한다.
// → 분포 (p50/p95/p99) + jank rate (예산 초과 비율) + frozen rate (700ms 초과 비율)
```

### Before: "16.6ms 넘었으니 jank"

```kotlin
// ❌ 잘못된 이해
fun isJank(frameDurationNs: Long): Boolean {
    return frameDurationNs > 16_666_667L  // 60Hz 하드코딩
}

// ✅ 실제
// jank 의 기준은 절대 ms 가 아니라 "현재 vsync 주기"
// 120Hz 기기에서는 8.3ms 가 기준
// 그리고 단순히 "16.6ms 넘음" 이 아니라 "다음 vsync 에 새 버퍼 없음" 이 진짜 정의
// → SurfaceFlinger 의 Actual Timeline 이 진짜 기준
```

### Before: "사용자가 인지하지 못한 작은 끊김은 jank 가 아니다"

```kotlin
// ❌ 잘못된 이해
// "1프레임 드롭은 안 보임. 보고 가치 없음."

// ✅ 실제
// 1프레임 드롭 자체는 인지가 어려울 수 있지만
// 1프레임 드롭이 자주 모이면 그것이 "끊긴다" 의 정체
// 그리고 1프레임 드롭은 "다음 프레임이 늦었다" 의 신호이므로 추적 대상
// frozen frame (>700ms) 은 별도로 추적 (확실히 인지됨)
// → 두 지표 모두 보고
```

---

## ✨ 올바른 이해와 패턴

### After: jank 의 두 단계 정의

```
[ Light jank ]  Slow rendering
  한 프레임의 실제 처리 시간이 vsync 주기보다 길어
  다음 vsync 에 새 버퍼를 제출하지 못한 사건
  사용자 인지: 미묘함 (반복되면 "스크롤이 매끄럽지 않다")
  Play 임계: 전체 프레임의 20% 초과 시 Bad behavior

[ Severe jank ] Frozen frame
  한 프레임의 실제 처리 시간이 700ms 를 넘은 사건
  사용자 인지: 명백 ("멈췄다")
  Play 임계: 전체 프레임의 0.1% 초과 시 Bad behavior

→ 두 임계의 비율이 다른 이유:
   light jank 는 가끔 있어도 큰 문제 아님 (20% 까지 허용)
   frozen 은 한 번 발생 = 사용자 신뢰 큰 손상 (0.1% 만 허용)
```

### After: 분포 기반 보고

```kotlin
data class FrameDistribution(
    val p50: Double,   // 중간값
    val p90: Double,   // 보통 사용자의 worst
    val p95: Double,   // 의미 있는 회귀 감지선
    val p99: Double,   // worst-case 의 worst-case
    val jankRate: Double,    // 예산 초과 프레임 비율
    val frozenRate: Double,  // 700ms 초과 프레임 비율
)

// 잘못된 보고:
//   "평균 14ms"  → 분포 정보 0
//
// 올바른 보고:
//   "p50 12ms, p95 19ms, p99 38ms, jank 8.2%, frozen 0%"
//   → 분포가 명확. 회귀 시 어느 분위가 무너지는지 식별 가능.
```

---

## 🔬 내부 동작 원리

### 1. Expected vs Actual Timeline — SurfaceFlinger 의 두 가지 진실

```
시간 →   vsync ┃ vsync ┃ vsync ┃ vsync ┃ vsync ┃
              N      N+1     N+2     N+3     N+4

Expected Timeline (시스템이 약속한 timing):
  frame N    : ▮▮▮▮▮▮ (도달해야 할 deadline = vsync N+1)
  frame N+1  : ▮▮▮▮▮▮ (deadline = vsync N+2)
  frame N+2  : ▮▮▮▮▮▮ (deadline = vsync N+3)
  frame N+3  : ▮▮▮▮▮▮ (deadline = vsync N+4)

Actual Timeline (실제 일어난 일):
  frame N    : ▮▮▮▮▮▮         ✅ 제때
  frame N+1  : ▮▮▮▮▮▮▮▮▮▮▮▮  ❌ vsync N+2 못 맞춤 → JANK
  frame N+2  : (없음 — 위 N+1이 늦은 결과로 누락) ❌ JANK (cascading)
  frame N+3  : ▮▮▮▮▮▮         ✅ 회복

→ 한 프레임이 늦으면 다음 프레임까지 영향 (cascading jank)
→ Actual Timeline 의 빨간 막대 수가 jank 카운트
```

이 데이터는 안드로이드 12+ 의 SurfaceFlinger 가 직접 기록하며, Perfetto trace 에서 두 개의 별도 트랙으로 시각화된다.

### 2. Trace 의 `actual_frame_timeline_slice` 테이블

Perfetto trace 는 SQL 로 쿼리 가능하다. Actual Timeline 의 jank 식별은 결국 다음 쿼리로 환원된다.

```sql
-- Perfetto trace processor 에서
SELECT
  ts AS frame_start,
  dur AS frame_duration_ns,
  jank_type,         -- 'AppDeadlineMissed', 'BufferStuffing', 'SurfaceFlingerScheduling' 등
  present_type       -- 'Late', 'On time', 'Early'
FROM actual_frame_timeline_slice
WHERE jank_type != 'None'
ORDER BY ts;

-- jank 타입의 의미:
--   AppDeadlineMissed  : 앱 프로세스(메인 스레드 또는 RenderThread)가 늦음
--   BufferStuffing     : 너무 일찍 그려서 버퍼가 쌓임 (오히려 메모리·latency 문제)
--   SurfaceFlingerScheduling : SF 자체가 늦음 (시스템 부하)
```

### 3. JankStats 와 OnFrameMetricsAvailableListener

라이브러리 측은 Window.OnFrameMetricsAvailableListener (API 24+) 로 각 프레임의 FrameMetrics 를 받고, 단계별 nanos 의 합이 vsync 주기를 넘으면 jank 로 카운트한다.

```kotlin
// androidx.metrics.performance.JankStats (단순화)
private val listener = Window.OnFrameMetricsAvailableListener { _, metrics, _ ->
    val totalNs = metrics.getMetric(FrameMetrics.TOTAL_DURATION)
    val expectedNs = computeExpectedFrameNs(window)  // 현재 주사율 기반

    val isJank = totalNs > expectedNs
    val frameData = FrameData(
        frameStartNanos = metrics.getMetric(FrameMetrics.INTENDED_VSYNC_TIMESTAMP),
        frameDurationUiNanos = totalNs,
        isJank = isJank,
        states = currentStates,  // "scrolling", "tap" 같은 사용자 정의 상태 태그
    )
    onFrameListener(frameData)
}
```

여기서 흥미로운 점: **JankStats 는 현재 주사율을 알아서 jank 기준을 동적으로 적용한다.** 그래서 60Hz/120Hz 어디서 측정해도 일관된 의미의 jank rate 를 얻는다.

### 4. 700ms 의 의미 — frozen frame

700ms 임계는 임의의 숫자가 아니다. 사용자 인지 연구에서 **"이 정도 멈추면 사용자가 명확히 '멈췄다' 고 인지한다"** 는 경계로 잡힌 값이다. Android Vitals 의 frozen frame 카운트가 이 기준으로 동작한다.

```kotlin
val FROZEN_THRESHOLD_NS = 700L * 1_000_000L

fun classifyFrame(totalNs: Long, expectedNs: Long): JankSeverity = when {
    totalNs > FROZEN_THRESHOLD_NS -> JankSeverity.FROZEN
    totalNs > expectedNs          -> JankSeverity.JANK
    else                          -> JankSeverity.NONE
}
```

### 5. cascading jank — 한 번 늦으면 연쇄 드롭

```
시간 →

  vsync 0   1   2   3   4   5   6
        ▼   ▼   ▼   ▼   ▼   ▼   ▼

frame A: ▮▮▮▮▮▮▮▮▮▮▮▮▮▮▮▮▮▮▮▮▮▮  (40ms)
                                  → vsync 1, 2 에 새 프레임 없음
                                  → vsync 3 에 frame A 첫 표시
frame B:                          ▮▮▮▮▮  (10ms, 정상)
                                       → vsync 4 표시
frame C:                                ▮▮▮▮▮▮  (정상)
                                             → vsync 5 표시

결과:
  vsync 1, 2 는 같은 화면 두 번 (jank ×2)
  하나의 메인 스레드 stall 이 두 vsync 의 jank 를 만든다
  → jank rate 계산 시 cascading 이 중요한 의미
  → "원인이 된 stall 횟수" 와 "드롭된 vsync 수" 는 다른 수

Perfetto Actual Timeline 은 cascading 도 모두 빨간 막대로 보여줌.
JankStats 의 isJank 도 cascading 의 각 vsync 를 별도 jank 로 카운트.
```

---

## 💻 실험으로 확인하기

### 실험 1: JankStats 로 프로덕션 jank 분포 수집

```kotlin
class JankStatsHolder(window: Window, scope: CoroutineScope) {
    private val jankStats = JankStats.createAndTrack(window) { frame ->
        if (frame.isJank) {
            // 프로덕션에서 분포 수집
            metricsClient.report(
                frameDurationMs = frame.frameDurationUiNanos / 1_000_000.0,
                states = frame.states.joinToString(",") { "${it.key}=${it.value}" },
            )
        }
    }

    fun setScrollingState(scrolling: Boolean) {
        // 상태 태그로 jank 의 컨텍스트 추적
        // 예: "scroll 중 jank rate vs 정적 화면 jank rate"
        if (scrolling) {
            PerformanceMetricsState.getHolderForHierarchy(rootView)
                .state?.putState("scrollState", "scrolling")
        }
    }
}
```

### 실험 2: Perfetto SQL 로 jank 분포 추출

```bash
adb shell perfetto -o /data/misc/perfetto-traces/jank.pftrace -t 30s \
    sched freq idle am wm gfx view binder_driver hal
adb pull /data/misc/perfetto-traces/jank.pftrace
```

```sql
-- ui.perfetto.dev 의 SQL Query 패널에서
WITH frame_durations AS (
  SELECT
    dur / 1e6 AS duration_ms,
    jank_type
  FROM actual_frame_timeline_slice
  WHERE upid IN (
    SELECT upid FROM process WHERE name = 'com.example.app'
  )
)
SELECT
  COUNT(*) AS total_frames,
  SUM(CASE WHEN jank_type != 'None' THEN 1 ELSE 0 END) AS jank_frames,
  SUM(CASE WHEN duration_ms > 700 THEN 1 ELSE 0 END) AS frozen_frames,
  ROUND(100.0 * SUM(CASE WHEN jank_type != 'None' THEN 1 ELSE 0 END) / COUNT(*), 2) AS jank_rate_pct,
  -- 분위 (approximate)
  ROUND(PERCENTILE_CONT(0.50) WITHIN GROUP (ORDER BY duration_ms), 2) AS p50_ms,
  ROUND(PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY duration_ms), 2) AS p95_ms,
  ROUND(PERCENTILE_CONT(0.99) WITHIN GROUP (ORDER BY duration_ms), 2) AS p99_ms
FROM frame_durations;

-- 예상 결과:
--   total_frames  jank_frames  frozen_frames  jank_rate_pct  p50  p95  p99
--   1734          142          0              8.19           11.2 19.4 28.7
```

### 실험 3: Macrobenchmark FrameTimingMetric

```kotlin
@RunWith(AndroidJUnit4::class)
class JankBenchmark {
    @get:Rule
    val rule = MacrobenchmarkRule()

    @Test
    fun scrollJank() = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(FrameTimingMetric()),
        iterations = 10,
        startupMode = StartupMode.WARM,
    ) {
        startActivityAndWait()
        val list = device.findObject(By.res("main_list"))
        repeat(5) {
            list.fling(Direction.DOWN)
            device.waitForIdle()
        }
    }
}

// 출력:
//   frameDurationCpuMs  P50 = 6.4, P90 = 11.2, P95 = 14.6, P99 = 23.1
//   frameOverrunMs      P50 = -10.2, P95 = -2.0, P99 = +6.5
//                                                       ↑ 양수 = 예산 초과
```

### 측정: 두 시각화의 교차 확인

```
JankStats (프로덕션 실 사용자):
  jank rate 8.2%, frozen 0%
  → 분포가 사용자 단말에서 실제로 어떤지

Perfetto (로컬 캡처):
  Actual Timeline 의 빨간 막대 12개 / 총 200 프레임 = 6%
  → 어느 프레임이 왜 늦었는지 단계까지 분해

Macrobenchmark (CI):
  매 빌드마다 p95, jank rate
  → 회귀 자동 감지
```

---

## ⚡ 성능 임팩트

```
시나리오: 동일 앱의 측정 방법별 보고 차이

평균 FPS 만 보고:
  "FPS 58.4"
  → "양호함"
  → 회귀 감지 불가

분포 기반 보고:
  p50 frame: 8.1ms   ← 양호
  p95 frame: 18.4ms  ← 예산 초과! 분포의 윗쪽이 무너짐
  p99 frame: 42.7ms  ← 일부 사용자에게 frozen 직전
  jank rate: 7.8%
  frozen rate: 0.02%
  → "jank 가 있다, p95 가 위험" 명확

Bad behavior threshold 비교:
  jank rate 7.8% < 20%  → Play 임계 안
  frozen 0.02% < 0.1%   → Play 임계 안
  → 그러나 회귀 추적은 임계가 아니라 추세

분포 기반 보고 도입 후 6주:
  p95 18.4ms → 12.6ms (-31%)
  jank rate 7.8% → 3.4%
  CS 인입 (스크롤 끊김) 주 78건 → 주 22건

분석:
  단일 평균이 숨기던 worst-case 가 명확해지자
  "어디를 고쳐야 하는지" 가설이 즉시 좁아짐.
  p95 에 집중한 최적화가 ROI 가 가장 높았다.
```

---

## 🤔 트레이드오프

```
정의로서 "vsync 드롭":
  ✅ 하드웨어 진실 (디스플레이가 같은 프레임 두 번 그림) 과 일치
  ✅ 주사율 무관 (60/90/120Hz 자동 적응)
  ❌ 안드로이드 12 이전 기기는 SurfaceFlinger Timeline 데이터 부족
  ❌ Perfetto trace 가 필요 (실시간 로컬 측정 어려움)

대안 "FrameMetrics.TOTAL_DURATION > vsync 주기":
  ✅ 실시간 측정 가능 (JankStats 가 이걸 씀)
  ✅ 라이브러리 API 로 노출
  ❌ "다음 vsync 에 새 버퍼 못 줌" 이 아니라 "처리 시간이 길다" 의 근사
  ❌ 동시 처리 중인 프레임이 여러 개라 cascading 식별이 약함

p95/p99 보고:
  ✅ worst-case 의 worst-case 가시화 → 회귀 감지 강력
  ❌ 표본이 적을 때 (1000 프레임 미만) 통계적 노이즈 큼
  → CI 회귀 알람은 최소 N=5000 권장

frozen 임계 700ms:
  ✅ 사용자 인지 연구 기반
  ❌ 인지 임계는 컨텍스트 의존 (스크롤 중 vs 정적)
  → 보조 지표로 500ms 추적도 권장
```

---

## 📌 핵심 정리

```
jank 의 표준 정의
  "프레임 처리 시간이 vsync 주기를 초과해 다음 vsync 에 새 버퍼가 없는 사건"
  = SurfaceFlinger Actual Timeline 의 jank 마킹
  = JankStats 의 isJank=true

두 단계
  Slow rendering (light jank): vsync 주기 초과
  Frozen frame: 700ms 초과 → 사용자 명확 인지
  Play 임계: 각각 20%, 0.1%

평균은 거짓말한다
  사용자는 평균을 경험하지 않고 worst frame 을 경험
  반드시 분포 (p50/p95/p99) + jank rate + frozen rate

cascading jank
  한 stall 이 여러 vsync 의 드롭을 만듦
  drop 카운트 ≥ stall 카운트
  → 회복 시간이 핵심 지표 중 하나

세 가지 측정 도구
  Perfetto       : SQL 로 분포·jank 타입 추출 (로컬 깊이 분석)
  JankStats     : 프로덕션 실 사용자 분포 (가벼움)
  Macrobenchmark : CI 회귀 감지 (재현 가능)

framework 연결
  android-framework-internals 레포의 SurfaceFlinger 문서
  → Expected/Actual Timeline 의 내부 구조

다음 문서
  Ch1-05 측정 우선 원칙 — jank 가 정의되었으니 측정으로 가설을 검증한다
```

---

## 🤔 생각해볼 문제

**Q1.** 한 프레임이 40ms 걸렸을 때, jank 카운트는 1 인가 2 인가? 두 답이 가능한 이유와 각각의 의미를 cascading 개념으로 설명하라. 어느 카운트가 더 의미 있는 보고인가?

**Q2.** 같은 앱이 60Hz 모드에서는 jank rate 4%, 120Hz 모드에서는 jank rate 32% 였다. 코드가 같은데 왜 이런 차이가 나는가? 두 측정값 중 어느 쪽으로 회귀를 추적해야 하는가?

**Q3.** Frozen frame (>700ms) 이 한 번 발생한 세션의 사용자가 다음 세션도 사용할 확률이, 발생하지 않은 세션 사용자보다 명확히 낮다는 가설을 세웠다. 이를 검증하기 위해 어떤 데이터를 수집하고 어떤 분석을 해야 하는가? "frozen rate 임계 0.1%" 가 왜 그토록 빡빡한지 데이터 분석 관점에서 정당화하라.

> 💡 **해설**
>
> **Q1.** 60Hz (예산 16.6ms) 에서 한 프레임이 40ms 걸렸다면 vsync N+1 도 N+2 도 새 프레임이 없고, 새 프레임이 vsync N+3 시점에 표시된다. 따라서 "드롭된 vsync 의 수" 로 세면 jank=2 (N+1, N+2 에서 같은 프레임 두 번 표시). "stall 사건의 수" 로 세면 jank=1 (한 번의 40ms 처리). 사용자의 인지에 더 가까운 것은 "드롭된 vsync 수" 다 — 사용자는 같은 프레임이 두 번 보이는 시간이 길수록 더 끊겼다고 느낀다. SurfaceFlinger Actual Timeline 과 JankStats 는 둘 다 드롭된 vsync 별로 jank 를 카운트하며, 이것이 표준이다. cascading 을 인식하면 "긴 한 번의 stall" 이 보고 지표에서 더 큰 페널티를 받는 게 합리적임을 알 수 있다 — 5ms 짧은 초과 5번 보다 25ms 한 번의 초과가 사용자에게 더 나쁘다.
>
> **Q2.** 코드의 frame 처리 시간 분포는 같다 (예: median 13ms, p95 18ms). 60Hz 예산은 16.6ms 이므로 p95 18ms 가 살짝 초과 → jank rate 작음 (~5%). 120Hz 예산은 8.3ms 이므로 거의 모든 프레임이 초과 → jank rate 큼. 같은 절대 ms 도 예산 대비 비율로 보면 의미가 완전히 달라진다. 어느 쪽으로 회귀 추적? **둘 다 추적해야 한다.** 60Hz 측정만 보면 120Hz 기기 사용자의 경험을 놓친다 (요즘 플래그십은 모두 120Hz). 120Hz 측정만 보면 60Hz 기기 (저가형) 사용자 경험을 놓친다. 실용적 절충: (1) CI 회귀 추적은 가장 빡빡한 주사율 기준 (보통 120Hz, 또는 빌드의 minSdk 기기 패널), (2) 프로덕션 JankStats 는 주사율 별로 별도 대시보드 — 같은 빌드의 두 주사율 차이가 무엇을 말하는지 분리. 그리고 코드 자체는 "8.3ms 예산도 안전" 한 수준을 목표로 설계.
>
> **Q3.** 데이터 수집 측에서는 (1) 세션 단위로 frozen frame 발생 여부와 발생 시점, (2) 같은 사용자의 다음 세션 진입까지의 시간, (3) DAU/WAU 잔존 코호트, (4) 7일 잔존율을 세션 내 frozen 발생군 vs 미발생군으로 나눠 비교. 분석은 (a) survival analysis (Kaplan-Meier) 로 frozen 발생군의 잔존 곡선이 미발생군보다 통계적으로 유의하게 낮은지 검정, (b) 발생 시점의 컨텍스트 (어느 화면, 어느 액션) 별 차이 분석, (c) 회귀 분석으로 frozen 1회당 잔존율 감소량 추정. 정당화: 한 번의 frozen 이 N% 잔존율 손실이라고 가정할 때, 1% 사용자에게 frozen 이 발생한다면 사업 KPI 손실이 매우 크다. 0.1% 임계는 "이 정도면 비즈니스 영향이 무시 가능"한 선을 사용자 인지 연구 + 실 데이터로 잡은 것이며, 0.5% 정도가 되면 명확한 잔존율 감소가 관측된다는 안드로이드 비탈스 팀의 데이터 기반 결정이다. light jank 20% 와 비교하면 200배 빡빡한 임계인데, frozen 의 사용자 영향이 그만큼 비대칭적으로 크다는 의미다.

---

<div align="center">

**[⬅️ 이전: 프레임 생명주기](./03-frame-lifecycle.md)** | **[다음: 측정 우선 원칙 ➡️](./05-measure-first.md)**

</div>
