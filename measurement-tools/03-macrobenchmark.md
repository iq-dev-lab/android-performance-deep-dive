# Macrobenchmark — 시작과 프레임의 회귀 측정

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Macrobenchmark는 *왜* 별도 모듈이어야 하며, 그 결정이 측정의 신뢰도를 어떻게 끌어올리는가?
- `StartupBenchmark`의 cold / warm / hot은 정확히 무엇을 다르게 만드는가? 어떻게 재현 가능하게 측정하나?
- `FrameTimingMetric`의 median / p90 / p99 / jankFrameCount는 같은 jank를 어떤 각도로 보여주는가?
- `compilationMode = None / Partial / Full`이 측정값에 미치는 영향과 BaselineProfile과의 관계는?
- CI(GitHub Actions / Firebase Test Lab)에 통합해 회귀를 자동 감지하려면 어떤 메트릭 임계값을 둘 것인가?

---

## 🔍 왜 이게 존재하는가

### 문제: "출시 빌드의 실제 성능"을 흔들리지 않게 측정하고 싶다

```
Profiler 측정:
  debuggable=true 강제 → release 환경 아님
  Sample 모드는 통계적 → 절대값 신뢰 어려움
  사람이 매번 실행 → 측정마다 워밍업/디바이스 상태 다름

Perfetto 캡처:
  release 빌드 캡처 가능 — but 자동화 안 됨
  분포 추출은 SQL 수동
  CI에서 "성능이 5% 나빠졌다"는 자동 알림 못 보냄

회귀 추적의 진짜 요구:
  [1] 같은 워크플로 30회 실행한 평균 + 분포 (분포 안정성)
  [2] release 빌드 + AOT compile (출시와 같은 조건)
  [3] CI 자동 실행 + 회귀 임계값 (사람 손 떼고 추적)
  [4] cold / warm / hot 시작 재현 가능 (시작 측정의 표준 절차)
  [5] FrameTimingMetric으로 jank rate 자동 (UI 안정성 회귀)

→ Macrobenchmark = 위 모든 요구의 표준 답
→ androidx.benchmark.macro 라이브러리
→ 별도 모듈에서 prod 빌드를 launch → 메트릭 수집
```

---

## 😱 잘못된 측정

### Before: 같은 모듈에서 release 빌드를 디버그처럼 실행

```kotlin
// app 모듈 안에 벤치 코드 직접
@Test
fun measureStartup() {
    val start = System.currentTimeMillis()
    ActivityScenario.launch(MainActivity::class.java)
    val end = System.currentTimeMillis()
    println("startup: ${end - start}ms")
}
```

```
문제:
  [1] debuggable=true 환경 → release 환경 측정 아님
  [2] Activity가 이미 인스턴스화된 상태에서 다시 launch (cold 아님)
  [3] 한 번 측정 → 분포 없음
  [4] 다른 Test와 같은 프로세스 공유 → 캐시 오염
  [5] AOT 컴파일이 안 됨 → JIT 환경

→ 측정값은 변동이 크고, release 출시값과 무관
→ "느려졌는지" 판단 불가
```

### Before: 매번 다른 디바이스/배터리 상태에서 측정

```
같은 코드, 다른 환경:
  새 디바이스, 충전 100%        → cold start 580ms
  같은 디바이스, 충전 18%         → 920ms (저전력 모드, CPU clamp)
  열 받은 디바이스                → 1100ms (thermal throttle)
  USB 디버깅 활성, ADB 연결 중    → 700ms (perfd 오버헤드)

→ 환경 통제 없이는 회귀 판단 불가
→ Macrobenchmark는 "iteration 안의 상태 reset"으로 일부 해결
→ CI에서는 동일 디바이스 풀(Firebase Test Lab) + 상태 표준화 필요
```

---

## ✨ 올바른 측정 방법

```
[1] 별도 :macrobenchmark 모듈 생성
    → androidx.benchmark.macro.junit4 의존성
    → :app 모듈을 testTarget으로 launch
    → :app은 release(또는 benchmark) build type으로 빌드

[2] :app의 build.gradle에 benchmark build type 추가
    → debuggable=false, minifyEnabled=false, profileable=true
    → release와 거의 동일 + perfetto 트레이스 가능

[3] StartupBenchmarkRule / MacrobenchmarkRule 사용
    → iterations N회 (보통 5~10) 자동 반복
    → 각 iteration의 환경 reset (process kill, cache clear)

[4] CompilationMode 명시
    → None / Partial(BaselineProfile) / Full(AOT) 비교

[5] 실기기 또는 Firebase Test Lab
    → 에뮬은 CPU/메모리 모델이 달라 측정 신뢰 낮음

[6] CI 통합 → 회귀 임계값 정의 (예: p95 startup > +10% → fail)
```

---

## 🔬 내부 동작 원리

### 1. 모듈 구조

```
프로젝트/
  ├── app/
  │   ├── src/main/...
  │   └── build.gradle.kts        # benchmark build type 추가
  ├── macrobenchmark/             # 새 모듈
  │   ├── src/main/...
  │   └── build.gradle.kts        # com.android.test 플러그인
  └── settings.gradle.kts
```

```kotlin
// macrobenchmark/build.gradle.kts
plugins {
    id("com.android.test")
    id("org.jetbrains.kotlin.android")
    id("androidx.baselineprofile")
}

android {
    namespace = "com.example.macrobenchmark"
    compileSdk = 34
    defaultConfig {
        minSdk = 28
        targetSdk = 34
        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }
    targetProjectPath = ":app"
    experimentalProperties["android.experimental.self-instrumenting"] = true
}

dependencies {
    implementation("androidx.test.ext:junit:1.2.1")
    implementation("androidx.test.espresso:espresso-core:3.6.1")
    implementation("androidx.test.uiautomator:uiautomator:2.3.0")
    implementation("androidx.benchmark:benchmark-macro-junit4:1.3.0")
}
```

```kotlin
// app/build.gradle.kts (benchmark build type)
android {
    buildTypes {
        create("benchmark") {
            initWith(getByName("release"))
            signingConfig = signingConfigs.getByName("debug")
            matchingFallbacks += listOf("release")
            isDebuggable = false
            // AndroidManifest.xml: <profileable android:shell="true" />
        }
    }
}
```

### 2. StartupBenchmark — cold / warm / hot

```kotlin
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {
    @get:Rule
    val benchmarkRule = MacrobenchmarkRule()

    @Test
    fun startupCold() = benchmarkRule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(StartupTimingMetric()),
        iterations = 10,
        startupMode = StartupMode.COLD,
        compilationMode = CompilationMode.Partial(),  // BaselineProfile 적용
    ) {
        pressHome()
        startActivityAndWait()
    }

    @Test
    fun startupWarm() = benchmarkRule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(StartupTimingMetric()),
        iterations = 10,
        startupMode = StartupMode.WARM,
        compilationMode = CompilationMode.Partial(),
    ) {
        startActivityAndWait()
    }

    @Test
    fun startupHot() = benchmarkRule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(StartupTimingMetric()),
        iterations = 10,
        startupMode = StartupMode.HOT,
    ) {
        startActivityAndWait()
    }
}
```

```
StartupMode 내부 동작:
  COLD  - iteration 시작 시 process kill + page cache drop
          → Zygote fork부터 첫 프레임까지 측정
          → 측정값: timeToInitialDisplayMs (TTID)
  WARM  - process는 살아있지만 Activity는 destroy
          → Activity.onCreate부터 첫 프레임까지
  HOT   - Activity도 살아있음 (백그라운드 상태)
          → onResume부터 첫 프레임까지

iteration 사이:
  - 디바이스 sleep 50ms
  - thermal/throttle 상태 모니터링 → 이상이면 측정 폐기
  - 같은 시작 조건 강제
```

### 3. FrameTimingMetric — jank 분포 자동

```kotlin
@Test
fun scrollPerformance() = benchmarkRule.measureRepeated(
    packageName = "com.example.app",
    metrics = listOf(FrameTimingMetric()),
    iterations = 10,
    startupMode = StartupMode.COLD,
    compilationMode = CompilationMode.Partial(),
) {
    startActivityAndWait()
    val list = device.findObject(By.res(packageName, "feed_list"))
    list.setGestureMargin(device.displayWidth / 5)
    repeat(5) {
        list.fling(Direction.DOWN)
        device.waitForIdle()
    }
}
```

```
FrameTimingMetric이 산출하는 메트릭:
  frameDurationCpuMs       — 각 프레임의 CPU 작업 시간 (median/p90/p99)
  frameOverrunMs           — vsync 예산 초과량
  jankFrameCount           — 예산 초과 프레임 개수 (deprecated → frameOverrunMs)

샘플 출력:
  frameDurationCpuMs    P50    7.2 ms,  P90   11.1 ms,  P99   28.4 ms
  frameOverrunMs        P50   -9.4 ms,  P90   -5.5 ms,  P99    7.8 ms

해석:
  P50 frame이 7.2ms → 11.1ms 예산(90Hz) 안에 여유 있음
  P99가 28.4ms → 1% 프레임은 예산을 17ms 초과 (큰 jank)
  frameOverrunMs P99가 +7.8ms → 90Hz에서 가끔 8ms 늦음 = 1프레임 드롭
```

### 4. CompilationMode — AOT 비교

```kotlin
// 비교 측정
@Test fun startupNone() = measure(CompilationMode.None())
@Test fun startupPartial() = measure(CompilationMode.Partial())  // BaselineProfile
@Test fun startupFull() = measure(CompilationMode.Full())        // 전체 AOT

private fun measure(mode: CompilationMode) =
    benchmarkRule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(StartupTimingMetric()),
        iterations = 10,
        startupMode = StartupMode.COLD,
        compilationMode = mode,
    ) {
        pressHome()
        startActivityAndWait()
    }
```

```
샘플 결과 (Pixel 6, 동일 시나리오):
  None        timeToInitialDisplay  p50  920ms,  p95  1080ms
  Partial     timeToInitialDisplay  p50  680ms,  p95   780ms   (-26%)
  Full        timeToInitialDisplay  p50  640ms,  p95   720ms   (-30%)

해석:
  None: JIT 의존 → cold start에서 핫 메서드를 매번 컴파일
  Partial: BaselineProfile에 명시된 핫 경로만 AOT
       → 효과 대부분을 가져옴, 앱 크기 증가 최소
  Full: 전체 AOT → 추가 이득 적음, 앱 크기 크게 증가
       → 출시용으로는 Partial이 정석

CompilationMode.None()의 의미:
  실제 출시 환경이 아님 (출시는 BaselineProfile 또는 ART의 자동 dexopt)
  → 회귀 측정의 기준선 / BaselineProfile 효과 비교용
```

### 5. BaselineProfileRule — 핫 경로 자동 추출

```kotlin
@RunWith(AndroidJUnit4::class)
class BaselineProfileGenerator {
    @get:Rule
    val rule = BaselineProfileRule()

    @Test
    fun generate() = rule.collect(
        packageName = "com.example.app",
        includeInStartupProfile = true,
    ) {
        pressHome()
        startActivityAndWait()
        // 주요 사용자 시나리오 실행
        device.findObject(By.text("Feed")).click()
        device.waitForIdle()
    }
}
```

```
생성된 profile:
  build/outputs/managed_device_android_test_additional_output/
      pixel6Api34/BaselineProfileGenerator_generate-baseline-prof.txt

profile 내용 (각 라인 = 핫 메서드):
  HSPLcom/example/app/MainActivity;->onCreate(Landroid/os/Bundle;)V
  HSPLcom/example/app/FeedRepository;->load()Ljava/util/List;
  ...
  H = startup 시 사용
  S = post-startup도 사용
  P = profile-guided 컴파일

→ app/src/main/baseline-prof.txt로 복사
→ R8/AGP가 자동으로 ART에 제공
→ 설치 시 ART가 이 경로를 AOT 컴파일
```

### 6. CI 통합 (GitHub Actions 예시)

```yaml
# .github/workflows/macrobenchmark.yml
name: Macrobenchmark
on: [pull_request]

jobs:
  benchmark:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { java-version: '17', distribution: 'temurin' }

      - name: Run Macrobenchmark on Firebase Test Lab
        run: |
          ./gradlew :macrobenchmark:assembleBenchmark
          ./gradlew :app:assembleBenchmark
          gcloud firebase test android run \
            --type instrumentation \
            --app app/build/outputs/apk/benchmark/app-benchmark.apk \
            --test macrobenchmark/build/outputs/apk/benchmark/macrobenchmark-benchmark.apk \
            --device model=Pixel6,version=33 \
            --results-bucket=gs://benchmark-results-${{ github.repository }}

      - name: Compare with baseline
        run: |
          python compare_metrics.py \
            --baseline baseline.json \
            --current ftl-results.json \
            --threshold 0.10  # p95가 10% 이상 회귀하면 fail
```

---

## 💻 실험으로 확인하기

### 실험 1: cold start 분포 추출

```kotlin
@Test
fun startupCold() = benchmarkRule.measureRepeated(
    packageName = "com.example.app",
    metrics = listOf(StartupTimingMetric()),
    iterations = 10,
    startupMode = StartupMode.COLD,
    compilationMode = CompilationMode.Partial(),
) {
    pressHome()
    startActivityAndWait()
}
```

```
Studio "Run startupCold" → 실기기에서 10회 자동 반복

샘플 결과 출력:
  StartupTimingMetric
    timeToInitialDisplayMs   min  618.4   median  678.1   max  742.0
                             P50  678.1   P90    721.4   P99  738.0
    timeToFullDisplayMs      min  920.5   median  1020.3  max  1180.1

→ 분포가 좁아야 신뢰 (max-min < median × 0.3 권장)
→ thermal throttle 또는 백그라운드 작업이 outlier 만들면 측정 폐기
```

### 실험 2: BaselineProfile 적용 전후 비교

```
[1] CompilationMode.None()으로 측정 → 기준선
[2] BaselineProfile 생성 (BaselineProfileGenerator 실행)
[3] CompilationMode.Partial()로 재측정
[4] 두 결과 비교

샘플 결과:
                        None       Partial     변화
  TTID p50              920ms      680ms      -26%
  TTID p95             1080ms      780ms      -28%
  TTFD p50             1450ms     1020ms      -30%
  앱 크기               18.4MB     19.1MB      +0.7MB

해석:
  TTID p95가 300ms 줄음 → 사용자 체감 큰 개선
  앱 크기 0.7MB 증가는 baseline-prof.txt + 추가 AOT 산물
  대부분의 앱은 이 트레이드오프가 명백히 유리
```

### 실험 3: scroll jank 회귀 추적

```kotlin
@Test
fun scrollFeed() = benchmarkRule.measureRepeated(
    packageName = "com.example.app",
    metrics = listOf(FrameTimingMetric()),
    iterations = 10,
    startupMode = StartupMode.WARM,
    compilationMode = CompilationMode.Partial(),
) {
    startActivityAndWait()
    val feed = device.findObject(By.res(packageName, "feed_list"))
    repeat(8) {
        feed.fling(Direction.DOWN)
        device.waitForIdle()
    }
}
```

```
샘플 결과:
  frameDurationCpuMs    P50  7.2ms,  P90  11.4ms,  P99  31.2ms
  frameOverrunMs        P50 -9.4ms,  P90  -5.2ms,  P99   9.8ms

코드 수정(LazyColumn → key 추가) 후 재측정:
  frameDurationCpuMs    P50  6.8ms,  P90   9.1ms,  P99  18.4ms  ← P99 크게 개선
  frameOverrunMs        P50 -9.8ms,  P90  -7.5ms,  P99  -3.2ms  ← jank 거의 사라짐

해석:
  median은 거의 안 변함, P99가 31 → 18ms로 감소
  "가끔 끊긴다" 종류의 jank는 tail에서 보임 → P99/P95 추적이 중요
```

### 실험 4: 트레이스도 자동 캡처

```kotlin
@Test
fun startupWithTrace() = benchmarkRule.measureRepeated(
    packageName = "com.example.app",
    metrics = listOf(
        StartupTimingMetric(),
        TraceSectionMetric("MainActivity#onCreate"),  // 특정 슬라이스
    ),
    iterations = 5,
    startupMode = StartupMode.COLD,
) {
    pressHome()
    startActivityAndWait()
}
```

```
Macrobenchmark가 각 iteration마다 perfetto 트레이스를 자동 저장:
  /data/local/tmp/<benchmark-id>/iter000.perfetto-trace
  ...

→ 회귀 발견 시 그 iteration의 트레이스를 ui.perfetto.dev에서 열어
   원인을 즉시 분석 (Ch6-02 절차)

→ 즉, "측정값 변화"와 "원인 분석"이 한 번의 CI 실행으로 연결
```

---

## ⚡ 성능 임팩트 / 측정 결과 해석

### 같은 jank를 Profiler / Perfetto / Macrobenchmark가 답하는 것

```
시나리오: feed 스크롤 시 가끔 끊김

Profiler:
  → 개발 중 인터랙티브 — "지금 어디가 비싼가" 즉시 확인
  → 단일 실행, 절대값 신뢰 낮음, 회귀 추적 불가

Perfetto:
  → "어느 프레임의 어느 단계가 길었는가" 정확 파악
  → 분포는 SQL로 수동 추출
  → release 빌드 캡처 가능

Macrobenchmark:
  → "10번 실행한 p50/p95/p99 분포"
  → 코드 수정 전후 통계적 비교
  → CI에서 회귀 자동 알림
  → release+AOT 환경 정확 재현
  → 그러나 "왜 깨졌나"는 보조 트레이스로

3종 세트 활용:
  개발:    Profiler / Perfetto로 원인 추적
  최적화: Macrobenchmark로 분포 측정
  방어:    Macrobenchmark CI로 회귀 차단
  사고:    Macrobenchmark가 회귀 알리고 첨부 트레이스로 즉시 분석
```

### 회귀 임계값 선정

```
어떤 메트릭에 임계값을 둘 것인가:

[Startup]
  TTID p95     주요 회귀 알림     (+5%로 fail)
  TTID p50     평균 회귀 알림     (+10%로 fail)
  TTFD p95     보조 추적

[Frame]
  frameOverrunMs p95 > 0    이미 jank 있음 알림
  frameOverrunMs p99 > 16   큰 jank 잦음 알림
  jankFrameCount 추세 추적

[Size]
  APK 크기 +N% 알림

분산 고려:
  Macrobenchmark는 iteration 분산을 stddev로 보고
  stddev가 큰 메트릭은 임계값을 더 느슨하게
  → 신뢰구간 기반 (예: p95 + 2σ를 임계로)
```

---

## 🤔 트레이드오프

```
Macrobenchmark:
  ✅ release+AOT 환경 정확 재현
  ✅ 분포(p50/p95/p99) 자동 추출
  ✅ iteration 환경 reset → 재현성
  ✅ CI 통합 → 회귀 자동 차단
  ✅ 트레이스도 같이 캡처 → 원인 분석 연결
  ❌ 별도 모듈·build type 설정 필요
  ❌ 실기기 또는 Firebase Test Lab 필요 (에뮬 신뢰도 낮음)
  ❌ 실행 시간 김 (10회 iteration × N초)
  ❌ 단일 메서드 핫스팟 분석은 적합하지 않음

언제 Macrobenchmark:
  - 시작 시간 회귀 측정
  - 스크롤 jank rate 추적
  - BaselineProfile 효과 검증
  - 큰 기능 PR의 성능 영향
  - 출시 전 ship-block 체크

언제 안 쓰나:
  - 메서드 단위 핫스팟 → Profiler
  - 단일 시나리오 원인 추적 → Perfetto
  - 프로덕션 실 사용자 분포 → JankStats
  - 코드 조각 단위 비교 → Microbenchmark

비용 관리:
  Firebase Test Lab은 분당 과금
  주요 PR에만 풀 매트릭스 실행, 그 외엔 일부만
  iterations을 5로 줄이면 신뢰도↓ 비용↓
```

---

## 📌 핵심 정리

```
Macrobenchmark = release 빌드의 회귀 측정 표준
  별도 :macrobenchmark 모듈 + :app의 benchmark build type
  androidx.benchmark.macro.junit4

핵심 클래스
  MacrobenchmarkRule        시나리오 정의
  StartupTimingMetric       TTID / TTFD
  FrameTimingMetric         frameDurationCpu / frameOverrun (p50/p90/p99)
  TraceSectionMetric        특정 슬라이스 시간
  BaselineProfileRule       핫 경로 추출 → AOT 컴파일

설정
  StartupMode: COLD / WARM / HOT
  CompilationMode: None / Partial(BaselineProfile) / Full
  iterations: 5~10 권장

Cold start 효과
  None        TTID p50  920ms
  Partial     TTID p50  680ms  (-26%, BaselineProfile 효과)
  Full        TTID p50  640ms  (-30%, 크기 증가 큼)

CI 통합
  Firebase Test Lab + GitHub Actions
  회귀 임계값 (예: p95 startup +10% → fail)
  트레이스 자동 첨부 → 원인 분석 연결

다음
  코드 조각 단위 → Microbenchmark (Ch6-04)
  프로덕션 분포 → JankStats (Ch6-05)
```

---

## 🤔 생각해볼 문제

**Q1.** `CompilationMode.None()`으로 측정한 cold start가 920ms, `CompilationMode.Full()`로 측정한 값이 640ms로 나왔다. 실제 사용자 디바이스에서 같은 cold start는 어느 쪽 값에 더 가까울 가능성이 큰가?

**Q2.** `FrameTimingMetric`에서 P50 frameOverrunMs가 -9.4ms로 음수다. 이 음수의 의미는? 그리고 P99가 +9.8ms인 상황이 사용자에게 어떻게 체감되는가?

**Q3.** Macrobenchmark CI 결과에서 PR의 cold start TTID p50이 +12% 회귀했다. 그러나 p99는 변하지 않았고, 같은 PR을 5번 더 돌렸을 때 한 번만 회귀가 재현된다. 이를 진짜 회귀로 차단해야 하나, 아니면 false alarm으로 봐야 하나?

> 💡 **해설**
>
> **Q1.** 실제 사용자 디바이스는 두 중간값에 가깝지만 시간 의존적이다. 설치 직후 첫 cold start는 None에 가깝다 — ART가 아직 어떤 메서드가 핫한지 모르므로 JIT에만 의존하고, 핵심 경로마다 인터프리트 → JIT 컴파일 → 캐시 적재 과정이 매번 발생한다. 그러나 며칠 사용 후에는 ART의 `bg-dexopt-job`이 백그라운드에서 자동으로 프로파일을 수집해 핫 메서드를 AOT 컴파일한다. 이 시점부터는 Partial에 가까워진다. Full에 가까운 값은 일반적으로 도달하지 못한다 — ART의 자동 컴파일은 모든 코드를 컴파일하지 않기 때문이다. BaselineProfile을 출시하면 설치 시점부터 Partial 수준의 컴파일이 적용되므로, 첫 cold start부터 사용자가 Partial 측정값에 가까운 경험을 얻는다. 결론: BaselineProfile 없이 출시하면 "신규 사용자는 920ms, 일주일 후 680ms를 경험"하는 격차가 생기고, BaselineProfile을 출시하면 "첫 실행부터 680ms" 가 가능하다. 회귀 측정의 표준은 Partial이며, None은 BaselineProfile 효과의 비교 기준선으로만 의미 있다.
>
> **Q2.** frameOverrunMs는 "이 프레임이 vsync 예산을 얼마나 초과했는가"를 의미하며, 음수는 "예산 안에 여유 있게 끝났다"는 뜻이다. P50이 -9.4ms라면 90Hz(11.1ms 예산)에서 절반 이상의 프레임이 1.7ms 정도에 끝났다는 의미로 매우 건강하다. 그러나 P99 +9.8ms는 1%의 프레임이 예산을 9.8ms 초과했다는 뜻이고, 90Hz에서 이는 한 프레임을 완전히 놓치고 다음 vsync에 표시됨을 의미한다. 사용자 체감으로는 100프레임에 한 번꼴(60fps라면 약 1.6초당 한 번)로 미세한 끊김이 발생한다. 5초 스크롤에서 3회 미세 jank 정도로, 신경 쓰는 사용자는 "가끔 끊긴다"고 느끼고 대부분 사용자는 모르고 넘어간다. 추적해야 할 메트릭은 P99 frameOverrunMs가 양수가 되는 빈도 — 0보다 작게 유지하는 것이 이상적이고, 정기적으로 양수가 되면 회귀로 본다.
>
> **Q3.** 우선 false alarm 신호가 강하지만 닫지는 말아야 한다. 진짜 회귀라면 p99에도 보통 영향이 나타나며, 1/6 재현율은 측정 노이즈 범위에 들어간다. 확인 절차: 첫째, Macrobenchmark가 보고하는 stddev / 신뢰구간을 본다 — 그 PR 메트릭의 분산이 평소보다 큰지 확인하면 측정 자체의 불안정 가능성이 보인다. 둘째, 같은 PR을 같은 디바이스 모델 5대에서 동시 실행해 분산을 따로 본다. Firebase Test Lab의 디바이스 풀 변동이 원인이라면 디바이스 간 분산이 시간 분산보다 클 것이다. 셋째, 그 iteration의 perfetto 트레이스를 열어 회귀가 잡힌 실행과 정상 실행을 비교한다 — sched 트랙이나 freq 트랙이 다르면 thermal/throttle, 같은 코드 경로가 같은 시간을 쓰는데 sleep 시간만 길다면 다른 프로세스 간섭이다. 임시 결정: 단일 실행 12% 회귀는 가볍게 차단하기보다, "재실행 후 평균 +12% 이상이면 차단"으로 임계값을 다시 평가한다. CI 임계값은 단일 실행이 아니라 N회 평균에 두는 것이 정석이고, 그래야 false alarm으로 인한 개발 마찰을 줄이면서 진짜 회귀를 잡을 수 있다.

---

<div align="center">

**[⬅️ 이전: Perfetto / systrace](./02-perfetto-systrace.md)** | **[다음: Microbenchmark ➡️](./04-microbenchmark.md)**

</div>
