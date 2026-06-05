# 측정 우선 원칙 — 추측이 아닌 데이터로

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "느린 것 같다" 를 "measure 패스가 12ms" 로 환원하는 절차는 무엇인가?
- Perfetto, Profiler, Macrobenchmark 는 같은 jank 를 어떻게 다르게 보여주며 언제 무엇을 써야 하나?
- 추측 기반 최적화의 기회비용은 구체적으로 얼마인가? 실제 사례로 보면?
- 백엔드의 USE 방법론 (Utilization, Saturation, Errors) 을 안드로이드 클라이언트에 어떻게 적용하는가?
- 측정 → 가설 → 검증 → 수정 → 재측정 사이클을 어떻게 짧게 만드는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 추측은 거의 항상 틀린다

```
프로덕트 매니저: "이 화면이 느린 것 같아요"
주니어 개발자:   "RecyclerView 가 무거우니까 LazyColumn 으로 바꾸자"
                "이미지 로딩 라이브러리를 Glide 에서 Coil 로 바꾸자"
                "코루틴 dispatcher 를 Default 에서 IO 로 바꾸자"
                ... (3주 후)
                "별 차이 없네"

실제 원인:
  메인 스레드에서 SharedPreferences.commit() 호출 = 120ms IO 블로킹
  Perfetto 트레이스 1번이면 5분 안에 발견 가능했던 것

손실:
  3주의 엔지니어링 시간
  엉뚱한 코드 변경의 리스크 (LazyColumn 마이그레이션 버그)
  진짜 원인은 그대로 → 사용자 경험 안 개선
  → "측정 안 한 채 시작한 최적화" 의 전형
```

```kotlin
// 추측 기반 vs 측정 기반의 절차 차이
// ──────────────────────────────────
// 추측 기반:
//   1. "느린 것 같다" 라는 인지
//   2. "보통 X가 느림" 같은 일반론 적용
//   3. 일단 X 를 고쳐봄
//   4. 안 빨라지면 Y, Z 도 시도
//   5. ROI 0 에 가까운 시간 손실
//
// 측정 기반:
//   1. "느린 것 같다" 라는 인지
//   2. Perfetto trace 캡처 → 어느 단계가 예산 초과?
//   3. 단계별 분해 → 어느 메서드가 시간 잡아먹나?
//   4. 가설 1개 → 수정 1개 → 다시 측정
//   5. 데이터로 회귀 또는 개선 검증
```

> "측정하지 않은 최적화는 거의 항상 틀린다." 안드로이드는 측정 도구가 풍부하다 — 추측해선 안 되는 환경이다.

---

## 😱 잘못된 이해

### Before: "보통 X가 느려요" 라는 일반론 적용

```kotlin
// ❌ 잘못된 이해
// "Stack Overflow 에서 RecyclerView 가 느리다고 했음"
// "그래서 그것부터 바꾼다"

class FixingByGuess {
    // 변경 1: RecyclerView → LazyColumn
    // 변경 2: ViewHolder 재사용 강화
    // 변경 3: DiffUtil 도입
    // ... 그러나 측정은 안 함

    // 결과: 실제 병목은 메인 스레드 SharedPreferences.commit
    // 위 변경들은 모두 무관 → 시간 손실
}

// ✅ 실제
// 측정 후 가설을 1개 세우고 그 가설만 검증
val trace = capturePerfettoTrace(durationSec = 10)
val bottleneck = analyzeFrameStages(trace)
// → "메인 스레드 binder 호출에서 120ms 블로킹 발견"
// → 가설: SharedPreferences sync 호출이 IO 블로킹
// → 검증: 그 호출만 async 로 변경 → 다시 측정 → 120ms 사라짐
```

### Before: "Profiler 만 쓰면 된다"

```kotlin
// ❌ 잘못된 이해
// Android Studio Profiler 의 CPU 트레이스만 본다.
// 메서드별 self time 으로 정렬 → 그것만 최적화

// ✅ 실제
// Profiler 는 앱 프로세스 안의 메서드 호출만 본다.
// 보이지 않는 것:
//   - GPU 부하 (gpu-graphics 레포 도구)
//   - SurfaceFlinger 합성
//   - 시스템 binder 대기 (다른 프로세스에 블록됨)
//   - GC pause
//   - 다른 프로세스의 CPU 경쟁
// → 시스템 전반은 Perfetto / systrace 가 필요
// → Profiler 와 Perfetto 는 보완재이지 대체재가 아님
```

### Before: "한 번 측정해서 빠르면 끝"

```kotlin
// ❌ 잘못된 이해
// 로컬에서 한 번 측정 → 12ms → "완료"

// ✅ 실제
// 한 번 측정은 통계적 노이즈 가능성 큼
// 다양한 기기 (저가형 / 플래그십), 다양한 상태 (메모리 압박 / 정상) 에서 측정
// CI 에 회귀 알람 — 다음 PR 이 이 개선을 까먹지 않게
// → 측정 → 수정 → 재측정 → CI 알람 의 사이클
```

---

## ✨ 올바른 이해와 패턴

### After: 세 도구의 분담 — 같은 문제를 다른 각도에서

```
┌──────────────────────────────────────────────────────────────────┐
│                         도구 분담                                  │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Perfetto / systrace        ← "시스템 전반 일관 시각화"               │
│    범위: 모든 프로세스, GPU, SF, sched, binder, GC, freq            │
│    강점: 단계 식별, cascading 추적, 다른 프로세스 간섭 식별            │
│    약점: 앱 내부 메서드 호출은 ATrace 마킹 없으면 안 보임              │
│    사용: 첫 진단 — "어디서 막혔나"                                   │
│                                                                  │
│  Android Studio Profiler   ← "앱 프로세스 메서드 깊이 분석"           │
│    범위: 앱 프로세스의 CPU, 메모리, 네트워크, 에너지                   │
│    강점: 메서드별 self/total time, 할당 추적, 인터랙티브             │
│    약점: 시스템 외부 (GPU, SF, 다른 프로세스) 안 보임                │
│    사용: 두 번째 진단 — "어느 함수가 느렸나"                         │
│                                                                  │
│  Macrobenchmark             ← "회귀 측정 + CI"                     │
│    범위: 시작 시간, jank rate, p95 분포                            │
│    강점: 재현 가능, 자동화, CI 통합                                 │
│    약점: 일회성 깊이 분석에 부적합 (집계 결과만)                      │
│    사용: 회귀 추적 — "안 느려졌나"                                  │
│                                                                  │
│  + 보조: Layout Inspector / Compose Compiler Metrics /             │
│         LeakCanary / StrictMode / JankStats / FrameMetrics         │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### After: 측정 사이클 표준 절차

```kotlin
// 측정 사이클 — 한 사이클 안에 다음 단계를 반드시 통과
sealed class DiagnosisCycle {
    object Capture: DiagnosisCycle()      // 1. 트레이스 캡처
    object Decompose: DiagnosisCycle()    // 2. 단계 분해 (Perfetto)
    object Hypothesis: DiagnosisCycle()   // 3. 가설 1개
    object Verify: DiagnosisCycle()       // 4. Profiler 로 메서드 검증
    object Fix: DiagnosisCycle()          // 5. 코드 수정 (최소 범위)
    object Reverify: DiagnosisCycle()     // 6. 다시 캡처 → 개선 확인
    object Regress: DiagnosisCycle()      // 7. CI 회귀 알람 추가
}

// 핵심 규칙:
// - 한 사이클에 가설은 1개. 동시 변경 X.
// - 측정 없이 4단계 (Fix) 로 점프 금지.
// - Reverify 에서 개선 안 보이면 가설이 틀린 것 → 1단계로
// - 사이클 안 돌리면 최적화 결과를 데이터로 보장 불가
```

---

## 🔬 내부 동작 원리

### 1. USE 방법론을 안드로이드로 가져오기

USE (Utilization · Saturation · Errors) 는 백엔드 성능 분석의 표준 방법론이다. 안드로이드 클라이언트에서도 똑같이 적용된다.

```
USE 방법론 — 자원별 세 가지 질문:

  Utilization (활용도)
    이 자원이 일하는 시간의 비율은?
    예: 메인 스레드의 doFrame 시간이 vsync 주기의 몇 %?
    예: GPU 가 idle 이 아닌 시간의 비율?

  Saturation (포화도)
    이 자원이 받지 못한 큐의 길이는?
    예: MessageQueue 의 대기 메시지 수?
    예: BufferQueue 의 대기 버퍼 수?
    예: 메모리 압박 (free memory / total) 가 임계 이하?

  Errors (오류)
    실패한 작업 수는?
    예: ANR 발생 수, crash, jank 카운트, GC OOM, dropped frame
```

```kotlin
// 안드로이드 자원별 USE 매핑
data class AndroidUSE(
    // 메인 스레드 (UI Thread)
    val mainThreadUtil: Double,         // doFrame 시간 / vsync 주기
    val mainQueueSaturation: Int,        // MessageQueue depth
    val mainErrors: AnrCount,            // ANR, blocked binder

    // RenderThread
    val renderThreadUtil: Double,        // RT 일한 시간 / vsync 주기
    val renderQueueSaturation: Int,      // GPU 명령 큐 깊이
    val renderErrors: Int,               // RT 가 받지 못한 sync

    // GPU
    val gpuUtil: Double,
    val gpuSaturation: Long,             // 텍스처 업로드 대기 bytes
    val gpuErrors: Int,                  // shader compile fail

    // 메모리 (ART heap)
    val heapUtil: Double,                // used / max
    val gcSaturation: Long,              // GC pending 객체
    val gcErrors: OomCount,              // OOM, force-stop

    // 입력 큐
    val inputUtil: Double,               // 입력 처리 시간
    val inputSaturation: Int,            // InputDispatcher 큐
    val inputErrors: Int,                // dropped events
)
```

자세한 USE 적용은 performance-testing-deep-dive 레포의 USE 문서 참고 — 백엔드와 안드로이드가 같은 방법론을 공유한다.

### 2. ATrace 마킹으로 앱 내부 코드를 Perfetto 에 가시화

Perfetto 는 기본적으로 앱 내부 메서드 호출을 보지 못한다. 그러나 ATrace API 로 마킹하면 앱 메서드 호출이 Perfetto 의 슬라이스로 나타난다.

```kotlin
import androidx.tracing.Trace

class Repository {
    suspend fun loadData() {
        Trace.beginSection("Repository#loadData")
        try {
            // 무거운 작업
            val data = withContext(Dispatchers.IO) {
                Trace.beginSection("IO#fetch")
                try { network.fetch() } finally { Trace.endSection() }
            }
            Trace.beginSection("parse")
            try { parse(data) } finally { Trace.endSection() }
        } finally {
            Trace.endSection()
        }
    }
}

// inline 사용 권장 (overhead ~수 us):
inline fun <T> traced(name: String, block: () -> T): T {
    Trace.beginSection(name)
    try { return block() } finally { Trace.endSection() }
}
```

이렇게 마킹된 메서드는 Perfetto 의 메인 스레드 트랙에 슬라이스로 나타나 시스템 컨텍스트 (GC, sched, binder) 와 함께 볼 수 있다 — Profiler 만으로는 절대 못 보는 그림.

### 3. Macrobenchmark — 재현 가능성과 회귀 알람

```kotlin
@RunWith(AndroidJUnit4::class)
class DiagnosticBenchmark {
    @get:Rule val rule = MacrobenchmarkRule()

    @Test
    fun coldStart() = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(
            StartupTimingMetric(),      // TTID
            FrameTimingMetric(),         // first frame 들의 jank
            TraceSectionMetric("Repository#loadData"),  // 특정 트레이스 섹션의 시간
        ),
        iterations = 20,                 // 통계적 안정성
        startupMode = StartupMode.COLD,
        compilationMode = CompilationMode.Partial(
            baselineProfileMode = BaselineProfileMode.UseIfAvailable,
        ),
        setupBlock = { pressHome() },
    ) {
        startActivityAndWait()
    }
}

// 출력:
//   timeToInitialDisplayMs  P50=812, P90=945, P95=1024
//   frameDurationCpuMs      P50=8.1, P95=14.3
//   Repository#loadData_ms  P50=234, P95=312
//
// CI 에 회귀 알람:
//   "직전 빌드 대비 P95 +10% 초과 시 빌드 실패"
```

자세한 Macrobenchmark 사용은 Ch6-03, performance-testing 레포의 회귀 자동화 문서 참고.

### 4. StrictMode — 메인 스레드 위반의 사전 탐지

```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        if (BuildConfig.DEBUG) {
            StrictMode.setThreadPolicy(
                StrictMode.ThreadPolicy.Builder()
                    .detectAll()           // 디스크 IO, 네트워크, custom slow
                    .penaltyLog()          // logcat 에 위반 출력
                    .penaltyFlashScreen()  // 화면 깜빡임
                    .build()
            )
            StrictMode.setVmPolicy(
                StrictMode.VmPolicy.Builder()
                    .detectLeakedSqlLiteObjects()
                    .detectLeakedClosableObjects()
                    .detectActivityLeaks()
                    .penaltyLog()
                    .build()
            )
        }
    }
}

// 의미:
//   메인 스레드 IO 등 "측정해야 발견되는 문제" 를 코드 작성 단계에서 자동 발견
//   측정 사이클을 짧게 — 작성 시점 = 측정 시점
```

### 5. 측정의 통계적 안정성 — 단일 측정은 거짓말

```kotlin
// ❌ 나쁜 측정
val ms = measureTimeMillis { doWork() }
Log.d("perf", "took $ms ms")
// → 한 번의 측정은 무엇이든 거짓

// ✅ 좋은 측정
val samples = (1..30).map {
    measureTimeMillis { doWork() }
}.sorted()
val p50 = samples[15]
val p95 = samples[28]
Log.d("perf", "p50=$p50 p95=$p95 stddev=${samples.stddev()}")
// → 분포로 보고. stddev 가 크면 신뢰 낮음

// 더 좋은 측정: Microbenchmark
@RunWith(AndroidJUnit4::class)
class WorkBenchmark {
    @get:Rule val rule = BenchmarkRule()

    @Test
    fun doWorkPerf() = rule.measureRepeated {
        doWork()
    }
}
// → JIT 워밍업, GC 차단, 캐시 효과 보정 자동 처리
```

---

## 💻 실험으로 확인하기

### 실험 1: 추측 vs 측정 — 같은 jank 의 다른 결론

```kotlin
// 상황: 스크롤 jank 가 있는 화면

// === 추측 시나리오 ===
// "RecyclerView 의 onBindViewHolder 가 느릴 것" 가설
// 변경: 이미지 크기 조절, ViewHolder 캐싱 강화
// 결과: jank rate 8% → 7.8% (거의 무변화)
// 시간 소비: 5일

// === 측정 시나리오 ===
// 1. Perfetto trace 캡처
adb shell perfetto -o /data/misc/perfetto-traces/scroll.pftrace -t 10s \
    sched freq idle am wm gfx view binder_driver hal dalvik

// 2. ui.perfetto.dev 에서 본 것:
//    메인 스레드 트랙:
//      Choreographer#doFrame ───── 평균 9ms (정상)
//      그러나 doFrame 사이의 gap 에 "MessageQueue.nativePollOnce" 빨간 막대 다수
//      = 메인 스레드가 binder 호출에서 블록됨
//
//    SQL 쿼리:
//      SELECT name, dur FROM slice
//      WHERE thread_name = 'main' AND dur > 10e6
//      ORDER BY dur DESC LIMIT 10
//
//    → "android.content.SharedPreferencesImpl$EditorImpl.commit" 117ms !

// 3. 가설: 메인 스레드 SharedPreferences.commit() 가 IO 블로킹
// 4. 수정: commit() → apply() 한 줄 변경
// 5. 다시 측정: jank rate 8% → 1.4%
// 시간 소비: 2시간

// 차이: 5일 vs 2시간 = 약 20배 ROI
```

### 실험 2: Profiler 와 Perfetto 의 교차 시각화

```bash
# 1. Perfetto trace + ATrace 마킹 결합
adb shell perfetto -o trace.pftrace -t 10s \
    sched freq idle am wm gfx view dalvik atrace

# 2. Profiler 메서드 트레이스 (Android Studio)
#    동일 시점에 Sample/Instrumented 트레이스 수집

# 3. 비교:
#    Perfetto:  "어느 시스템 자원이 점유됨?" — binder, GC, sched
#    Profiler:  "어느 메서드가 self time 큼?" — 특정 함수
#    두 도구는 다른 차원의 진실. 둘을 합쳐야 완전한 그림.
```

### 실험 3: Macrobenchmark 회귀 알람 자동화

```kotlin
// CI 의 build.gradle 에 회귀 알람 통합
android {
    testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    testInstrumentationRunnerArguments["androidx.benchmark.output.enable"] = "true"
}

// CI 스크립트:
// 1. ./gradlew :macrobenchmark:connectedReleaseAndroidTest
// 2. 결과 json 에서 p95 추출
// 3. baseline 과 비교 → +10% 이상 시 빌드 실패

// PR 단위 회귀 알람 → "안 느려졌다" 를 데이터로 보장
```

### 측정: 측정 사이클 시간 자체 측정

```
한 사이클의 시간 분포 (베테랑 개발자 기준):

  Capture:    Perfetto trace 캡처 + pull       2분
  Decompose:  ui.perfetto.dev 분석            10분
  Hypothesis: 가설 1개 결정                    3분
  Verify:     Profiler 메서드 확인             5분
  Fix:        코드 수정                         15분
  Reverify:   재캡처 + 비교                    10분
  Regress:    Macrobench 회귀 알람 추가         15분

총: 60분 (1시간)
→ "엉뚱한 곳 3주 만지고 ROI 0" 대비 100배 효율
```

---

## ⚡ 성능 임팩트

```
시나리오: 동일 jank 를 추측 vs 측정으로 접근

추측 기반:
  변경 5건 시도:
    1. RecyclerView 의 ViewHolder 캐싱 강화         (시간 1.5일, 효과 0)
    2. 이미지 라이브러리 Glide → Coil 마이그레이션     (시간 3일,  효과 0)
    3. Compose 로 화면 부분 마이그레이션             (시간 5일,  효과 +5%)
    4. Hilt 의존성 그래프 단순화                    (시간 2일,  효과 0)
    5. ProGuard 규칙 추가                          (시간 0.5일, 효과 0)
  총 시간:  12일
  jank rate: 8% → 7.6% (-5%)
  ROI:      매우 낮음, 다수 변경의 리스크 떠안음

측정 기반:
  1. Perfetto trace 캡처 → 메인 스레드 IO 식별           (1시간)
  2. SharedPreferences.commit() → apply() 1줄 수정      (5분)
  3. 재측정 + Macrobench 회귀 알람                      (30분)
  총 시간:  1.5시간
  jank rate: 8% → 1.4% (-82%)
  ROI:      추측 기반 대비 약 ~600배 (시간 × 효과)

분석:
  같은 문제, 같은 사람, 같은 코드베이스.
  유일한 차이는 "측정 먼저인가 추측 먼저인가".
  ROI 차이는 비논리적으로 크다. 그게 측정 우선 원칙의 정체.
```

---

## 🤔 트레이드오프

```
측정 우선:
  ✅ 진짜 병목을 찾아 ROI 큰 변경에 집중
  ✅ 변경 범위 최소화 → 리스크 작음
  ✅ 데이터로 회귀 추적 → "안 느려졌다" 보장
  ❌ 측정 도구 학습 비용 (Perfetto SQL, Macrobench, ATrace)
  ❌ 처음에는 trace 분석에 시간 오래 걸림

언제 측정 없이 변경?
  코드 리뷰 단계에서 명백히 잘못된 코드 (메인 스레드 sleep)
  보안 패치 같이 성능 무관 변경
  → 그래도 회귀 측정은 반드시 해야 함

측정 사이클의 함정:
  로컬 측정만 → 실 사용자 환경 다름
  플래그십 기기만 측정 → 저가형 사용자 무시
  → 다양한 기기 + 프로덕션 JankStats 보완 필요

너무 자주 측정:
  매 PR 마다 전체 perf 측정 = CI 시간 폭증
  → 회귀 알람은 핵심 메트릭(시작·스크롤 jank)으로 한정
  → 깊은 분석은 분기/스프린트 단위
```

---

## 📌 핵심 정리

```
측정 우선 원칙
  "느린 것 같다" → "이 단계가 12ms" 로 환원
  추측은 거의 항상 틀린다 — 측정 도구가 풍부한 안드로이드에선 죄

도구 분담
  Perfetto       : 시스템 전반 (첫 진단, "어디서 막혔나")
  Profiler      : 앱 메서드 (두 번째 진단, "어느 함수 느렸나")
  Macrobenchmark : 재현 가능, CI 회귀 알람
  보조: ATrace 마킹, StrictMode, JankStats, LeakCanary

측정 사이클 (1시간)
  Capture → Decompose → Hypothesis → Verify → Fix → Reverify → Regress
  한 사이클에 가설 1개, 측정 없이 Fix 점프 금지

USE 방법론 (백엔드와 공유)
  Utilization · Saturation · Errors 를 자원별로
  메인 스레드, RenderThread, GPU, 메모리, 입력 큐 — 각각 USE 적용
  → performance-testing 레포와 같은 방법론

ATrace 마킹
  앱 내부 메서드를 Perfetto 슬라이스로 가시화
  Trace.beginSection / endSection (또는 inline traced{} )

통계적 안정성
  단일 측정은 거짓말 — 분포 (p50/p95/p99) + stddev
  Macrobenchmark / Microbenchmark 가 워밍업·노이즈 보정

다음 챕터로의 다리
  Ch2 부터는 단계별 깊이 — 메인 스레드 vs RenderThread, 오버드로, 레이아웃
  Ch6 측정 도구 — 각 도구의 깊이 사용법
  Ch7 진단 방법론 — 사이클을 실 프로덕트에 적용
```

---

## 🤔 생각해볼 문제

**Q1.** 한 jank 의 원인이 메인 스레드 SharedPreferences 라는 가설을 세웠다. 측정 사이클의 어느 단계에서 어떤 데이터로 이 가설을 검증할 것인가? 가설이 틀렸다면 어떻게 다음 가설로 넘어갈 것인가?

**Q2.** "Perfetto 가 모든 것을 보여주니 Profiler 는 불필요하다" 는 주장에 반박하라. 두 도구가 같은 jank 에서 보여주는 정보가 어떻게 다른지 구체적 예로 설명하라.

**Q3.** USE 방법론의 Saturation 지표는 안드로이드에서 어떤 자원에 적용하기 가장 어려운가? 그 어려움을 어떻게 우회하거나 근사값으로 측정할 수 있는가?

> 💡 **해설**
>
> **Q1.** Verify 단계에서 두 가지 데이터로 검증한다. 첫째, Profiler 의 메서드 트레이스에서 메인 스레드의 SharedPreferencesImpl$EditorImpl.commit (또는 그 안의 IoBridge.write) 의 self time 이 비정상적으로 큰지 (예: 100ms 이상). 둘째, Perfetto trace 에서 같은 시점의 메인 스레드 슬라이스가 "binder transaction" 또는 "write" 같은 시스템 호출 위에 멈춰 있는지 — 보통 nativePollOnce 안에 fsync 가 보임. 두 도구가 같은 사실의 다른 측면을 보여주면 가설이 강해진다. 가설이 틀렸다면 (예: 시간이 commit 에 없고 다른 곳에 있다면) Decompose 로 돌아가 트레이스의 다른 큰 슬라이스를 검사한다. 중요한 점은 "Fix 점프 금지" — 가설이 틀린 상태로 코드를 고치기 시작하면 또 다른 추측 사이클이 되어 시간만 손실. 가설 검증에 30분 쓰는 것이 잘못된 수정 3일보다 항상 싸다.
>
> **Q2.** Perfetto 는 시스템 전반의 일관 시각화를 제공하지만 앱 내부 메서드 호출은 (ATrace 마킹이 없으면) 빈 슬롯이다. 예: 메인 스레드의 doFrame 안에서 어느 ViewHolder 의 어느 메서드가 시간을 잡아먹는지는 보이지 않는다 — Perfetto 에는 "doFrame 12ms" 라는 큰 슬라이스만 있다. Profiler 의 Sample/Instrumented 트레이스는 그 12ms 안의 모든 메서드 호출과 self/total time 을 보여준다. 반대로 Profiler 는 시스템 외부 (다른 프로세스의 binder 서비스 응답 대기, GPU 부하, SurfaceFlinger 합성, 다른 앱의 CPU 경쟁) 를 못 본다. 같은 jank 에서 Perfetto 는 "메인 스레드가 binder transaction 대기 80ms" 라고 보여주고, Profiler 는 "BinderProxy.transact 메서드 self time 80ms" 라고 보여주는데 후자가 더 자세한 듯하지만 진짜 원인은 "그 binder 서비스 (예: package manager) 가 다른 클라이언트 응답으로 바빴기 때문" 이고 이건 Perfetto 의 시스템 컨텍스트에서만 보인다. 결론: 두 도구는 다른 차원의 진실이며 보완재다.
>
> **Q3.** GPU 의 Saturation 이 가장 어렵다. CPU 의 큐는 sched 트랙으로 볼 수 있고 메모리는 heap 사용량으로 볼 수 있지만, GPU 의 "큐에 쌓인 명령" 은 OEM·드라이버 의존이며 표준 API 가 없다. SurfaceFlinger 의 BufferQueue depth 가 부분적 근사 — "앱이 produce 한 버퍼가 합성을 대기하는 수" — 가 되지만 GPU 내부 큐는 아니다. 우회 방법은 (1) RenderThread 의 eglSwapBuffers 가 길어지는 빈도를 saturation 근사치로 보기 (GPU 가 따라잡지 못해 swap 이 블록), (2) gfxinfo dumpsys 의 "jank count" 와 "missed vsync" 의 비율, (3) gpu-graphics 레포 도구로 GPU profiler (벤더별 — Snapdragon Profiler, Mali Graphics Debugger) 사용. 또 다른 어려운 자원은 binder 큐 — 표준 트레이스로는 system_server 쪽 응답 대기 큐가 안 보인다. 근사: binder transaction 슬라이스의 duration 분포 추적. USE 의 일관 적용을 위해서는 "근사 saturation 지표" 의 목록을 자원별로 갖고 있어야 하며, 이는 안드로이드 성능 분석의 깊은 노하우 중 하나다.

---

<div align="center">

**[⬅️ 이전: jank의 정의](./04-what-is-jank.md)** | **[다음: 메인 스레드 vs RenderThread ➡️](../rendering-and-jank/01-main-thread-vs-render-thread.md)**

</div>
