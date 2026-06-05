# Microbenchmark — 코드 조각 벤치의 함정

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 마이크로벤치마크는 *언제 거짓말*을 하는가? JIT 워밍업·dead code elimination·캐시 효과를 어떻게 통제하나?
- `androidx.benchmark.junit4.BenchmarkRule`의 `measureRepeated` 블록 안에서 *무엇이* 자동으로 일어나는가?
- 반환값을 안 쓰면 JIT가 코드를 통째로 제거할 수 있다 — 어떻게 막는가?(Blackhole 패턴)
- 인스트루먼테이션 환경의 마이크로벤치와 순수 JVM JMH의 차이는?
- 같은 함수의 마이크로벤치 결과가 빠르다는데 앱은 안 빨라진다 — 어디서 추론이 깨졌는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "함수 두 개 중 어느 게 빠른가"를 정확히 비교하고 싶다

```
실무 질문:
  HashMap vs SparseArray 어떤 게 작은 N에서 빠른가?
  string concat vs StringBuilder 분기 임계는?
  코틀린 시퀀스 vs 즉시 컬렉션 어디서 역전?
  새 알고리즘 A가 기존 B보다 정말 빠른가?

Macrobenchmark는 너무 거시적:
  Activity launch, 화면 스크롤 단위 — 함수 한 줄 비교는 잡음에 묻힘

Profiler는 너무 부정확:
  Sample 1ms 간격 — 0.001ms 함수는 잡히지도 않음
  Instrumented는 측정 자체가 왜곡

함수 단위 정확 비교를 위한 도구가 필요:
  → androidx.benchmark.junit4 (인스트루먼테이션 마이크로벤치)
  → 또는 JMH (순수 JVM, 안드로이드 외)
```

### 그러나 마이크로벤치는 가장 거짓말이 많은 측정

```
정확히 작성하지 않은 마이크로벤치는 자주 거짓말한다:
  [1] JIT가 코드 통째로 제거 (dead code elimination)
  [2] JIT 워밍업 없이 측정 → 인터프리트 속도 측정
  [3] 같은 입력 캐시 hit → 실제 워크로드와 다른 분포
  [4] 분기 예측이 너무 잘 맞음 → 실제보다 빠르게 보임
  [5] 측정 코드 자체가 핫루프 → 시스템 throttle
  [6] GC가 끼어들면 결과 폭주

  → 함정을 알고 통제해야 신뢰 가능
```

---

## 😱 잘못된 측정

### Before: 그냥 시간 재고 끝

```kotlin
@Test
fun fast() {
    val start = System.nanoTime()
    repeat(100_000) {
        myFunction(it)
    }
    val end = System.nanoTime()
    println("avg: ${(end - start) / 100_000} ns")
}
```

```
이 코드의 함정:
  [1] myFunction 반환값을 안 씀 → JIT가 호출 전체를 제거 가능
      → "0 ns/op" 같은 황당한 결과
  [2] 워밍업 없음 → 첫 호출은 인터프리트, 그 다음 JIT 컴파일 트리거
      → 측정 구간에 컴파일 시간 섞임
  [3] 한 번만 측정 → 측정 분산 모름
  [4] GC가 도중에 발동하면 결과에 +1~5ms
  [5] CPU 거버너가 throttle 했을 수도
  → 신뢰할 수 없는 숫자
```

### Before: 입력을 매번 같은 값으로

```kotlin
@Test
fun lookup() {
    val map = HashMap<String, Int>()
    repeat(1000) { map["k$it"] = it }

    val start = System.nanoTime()
    repeat(1_000_000) {
        map["k500"]  // 매번 같은 키
    }
    val end = System.nanoTime()
    println("lookup: ${(end - start) / 1_000_000} ns")
}
```

```
함정:
  - 같은 키 반복 → L1 캐시 hit, 분기 예측 완벽
  - 실제 워크로드와 패턴 불일치
  - 결과: 8ns (캐시된 best case)
  - 실 환경: 35ns (다양한 키, 캐시 miss 포함)
  → 4배 차이

올바른 측정:
  랜덤 키 또는 미리 섞은 시퀀스
  워크로드의 실제 접근 패턴 시뮬레이션
```

### Before: 인스트루먼테이션 없이 일반 JVM 단위 테스트로

```kotlin
// src/test/java/ — Robolectric/JVM 단위 테스트
@Test
fun bench() {
    val start = System.nanoTime()
    repeat(100000) { myFunction() }
    println("${(System.nanoTime() - start) / 100000} ns")
}
```

```
함정:
  - JVM HotSpot ≠ Android ART
  - 인라이닝, 컴파일 임계, GC 전략 모두 다름
  - JVM에서 빠른 코드가 ART에서 느릴 수 있음 (반대도)
  - 특히 R/I cache 행위, JNI 비용, 배열 bounds check 등이 다름
  → Android 코드는 androidx.benchmark (instrumentation) 으로

  JMH는 JVM 라이브러리 벤치엔 정석이지만,
  Android 앱 코드 측정엔 androidx.benchmark가 맞다.
```

---

## ✨ 올바른 측정 방법

```
[1] androidx.benchmark.junit4 + BenchmarkRule 사용
    → 실기기 인스트루먼테이션 테스트 환경
    → 워밍업·반복·GC 통제 자동

[2] measureRepeated 블록 안에 측정 대상만
    → 워밍업 자동 → 메인 측정 자동 → JIT 안정화

[3] 반환값은 의도적으로 사용 (Blackhole)
    → state.measureRepeated 안에서 결과 누적 또는 명시적 사용

[4] 입력 패턴을 실 워크로드와 비슷하게
    → 다양한 키, 무작위 인덱스, 분기 분산

[5] 실기기에서 측정 (에뮬레이터 신뢰도 낮음)
    → 가능하면 thermal stable, 충전 분리, 비행기 모드

[6] benchmark.properties 설정
    → 측정 환경 sanity check 활성화
    → cpu lock, debugger detection 등
```

---

## 🔬 내부 동작 원리

### 1. BenchmarkRule의 measureRepeated 동작

```kotlin
@RunWith(AndroidJUnit4::class)
class MyBench {
    @get:Rule
    val benchmarkRule = BenchmarkRule()

    @Test
    fun example() {
        benchmarkRule.measureRepeated {
            // 이 블록이 자동으로 여러 번 실행됨
            doWork()
        }
    }
}
```

```
measureRepeated 내부:
  [Phase 1] Warmup
    - 측정 블록을 반복 실행하며 시간을 보지 않음
    - JIT가 핫메서드를 컴파일하도록 유도
    - 직전 N회의 측정값이 안정될 때까지 (variance 임계 이하)
    - 보통 수십~수백 회

  [Phase 2] Measure
    - 측정 블록을 다시 반복 실행, 각 실행 시간 기록
    - 측정 분포 산출
    - 보통 minimum 100회

  [Phase 3] Report
    - min / median / max / standard deviation 보고
    - 결과를 Studio에 표시 + .json으로 저장

자동 통제:
  - GC 발동 감지 → 그 iteration의 결과 제외
  - thermal throttle 감지 → 측정 일시 중지 + 경고
  - 디바이스 화면 켬, foreground 유지
  - sampling 모드 (perfetto trace도 같이 저장 가능)
```

### 2. Blackhole 패턴 — JIT의 DCE 회피

```kotlin
@Test
fun bad() {
    benchmarkRule.measureRepeated {
        myFunction(42)  // 반환값 안 씀 → JIT가 호출 자체를 제거할 수 있음
    }
}
```

```kotlin
@Test
fun good() {
    benchmarkRule.measureRepeated {
        val result = myFunction(42)
        // 명시적으로 결과를 "사용"
        BenchmarkState::class.java
            .getDeclaredField("sumOfHashCodes")
            .also { /* JIT가 제거 불가하게 만드는 트릭 */ }
    }
}

// 또는 androidx.benchmark의 명시 API (1.2+):
@Test
fun better() {
    benchmarkRule.measureRepeated {
        runWithTimingDisabled {
            // 워밍업·입력 준비 (측정에서 제외)
            val input = prepareInput()
            input
        }.let { input ->
            // 측정 대상
            val result = myFunction(input)
            // 결과 누적해 시드 변경 (DCE 방지)
            assertTrue(result != 0)
        }
    }
}
```

```
DCE (Dead Code Elimination)의 원리:
  JIT는 "결과가 사용되지 않는 표현은 제거"
  순수 함수 호출이 결과 무시 → 호출 자체 제거 (escape analysis)
  결과: 측정값 0ns

회피:
  - 결과를 누적 변수에 더하기
  - 결과를 assertEqual에 넣기
  - 결과를 sink 필드에 저장
  → JIT가 "결과가 관측됨"으로 판단해 호출 유지
```

### 3. JIT 워밍업의 단계

```
ART JIT 컴파일 단계:
  [Tier 0] Interpreter
    - 첫 호출, 매우 느림
    - 호출 카운터 증가

  [Tier 1] JIT (baseline compile)
    - 카운터가 임계 도달 → baseline 컴파일
    - 빠르지만 최적화 적음

  [Tier 2] JIT (optimizing compile)
    - 더 hot → optimizing compile
    - 인라이닝·escape analysis·loop opt 적용

  [Tier 3] AOT (background)
    - bg-dexopt-job → 영구 native 코드

워밍업이 부족하면 Tier 0/1 시간이 섞임
  → 실제 출시 환경(Tier 2 또는 AOT)과 다른 측정

BenchmarkRule이 워밍업을 통계적으로 판단:
  - 직전 N회의 표준편차가 threshold 이하가 될 때까지 워밍업
  - 즉 "측정이 안정 수렴"한 시점부터 본 측정
```

### 4. runWithTimingDisabled — 측정에서 제외할 코드

```kotlin
@Test
fun lookupBench() {
    val baseMap = HashMap<Int, String>().apply {
        repeat(1000) { put(it, "v$it") }
    }

    benchmarkRule.measureRepeated {
        // 측정 외 — 입력 준비
        val key = runWithTimingDisabled {
            Random.nextInt(1000)
        }
        // 측정 대상
        val v = baseMap[key]
        check(v != null)  // DCE 방지
    }
}
```

```
runWithTimingDisabled 블록 안의 시간은 측정에서 제외됨
  → 입력 무작위화, GC 트리거, 캐시 워밍업 등 셋업 코드를 측정에 안 섞기
```

### 5. 인스트루먼테이션 vs 순수 JVM (JMH 비교)

```
androidx.benchmark (instrumentation):
  - 실기기 Android Runtime (ART)
  - InstrumentationRegistry 통한 디바이스 통제
  - 실 환경에 가까운 결과
  - 안드로이드 specific (배열 bounds check, JNI 등 정확)

JMH (Java Microbenchmark Harness):
  - JVM HotSpot
  - 순수 라이브러리 벤치 표준 (OpenJDK 산출물)
  - DCE/inline/loop unroll 통제 도구 풍부 (Blackhole, @State, @Setup)
  - Android 코드 측정엔 부적합 (런타임 다름)

선택:
  Android 앱 코드 → androidx.benchmark
  라이브러리(JVM 다중 타겟) → JMH on JVM
  둘 다 측정해서 차이 분석 → 양쪽 도입 가치 있음
```

---

## 💻 실험으로 확인하기

### 실험 1: DCE 회피 전후

```kotlin
@Test
fun dceVuln() {
    benchmarkRule.measureRepeated {
        Math.sqrt(123.456)  // 결과 안 씀
    }
}
// 결과: 0.001 ns/op  ← JIT가 호출 제거함

@Test
fun dceSafe() {
    var sink = 0.0
    benchmarkRule.measureRepeated {
        sink += Math.sqrt(123.456)
    }
    println("sink: $sink")  // sink를 어딘가에 사용
}
// 결과: 4.2 ns/op  ← 실제 sqrt 비용
```

### 실험 2: 워밍업 안 됐을 때

```kotlin
// 일반 JUnit (워밍업 없음)
@Test
fun naive() {
    val start = System.nanoTime()
    var sink = 0
    repeat(100_000) { sink += compute(it) }
    println("avg: ${(System.nanoTime() - start) / 100_000} ns")
}
// 결과: 18 ns/op (인터프리트 + JIT 컴파일 시간 섞임)

// BenchmarkRule (워밍업 자동)
@Test
fun benched() {
    var sink = 0
    benchmarkRule.measureRepeated {
        sink += compute(42)
    }
    println("sink: $sink")
}
// 결과: 3.1 ns/op (JIT optimized 안정값)
```

### 실험 3: 캐시 패턴이 만드는 차이

```kotlin
val keys = (0..999).shuffled().toIntArray()

@Test
fun cacheHot() {
    val map = HashMap<Int, String>().apply {
        repeat(1000) { put(it, "v$it") }
    }
    benchmarkRule.measureRepeated {
        val v = map[500]  // 동일 키
        check(v != null)
    }
}
// 결과: 8 ns/op

@Test
fun cacheRealistic() {
    val map = HashMap<Int, String>().apply {
        repeat(1000) { put(it, "v$it") }
    }
    var i = 0
    benchmarkRule.measureRepeated {
        val key = keys[i++ % keys.size]
        val v = map[key]
        check(v != null)
    }
}
// 결과: 32 ns/op   ← 4x 차이
```

### 실험 4: 실 워크로드와 격차 확인

```kotlin
// 마이크로벤치: 함수 자체는 빠르다고 보고
// "fancyParse: 120 ns/op"

// 실 워크로드 (Macrobenchmark FrameTimingMetric):
// 파싱이 들어간 화면의 frame p50: 변화 없음
// → 마이크로벤치가 잡지 못한 효과: 캐시 워밍, GC, 호출 빈도
// → 함수 자체는 빨라졌으나 호출 빈도가 낮아 전체 영향 미미
// → "함수가 빠르다 ≠ 앱이 빠르다"
```

### 실험 5: Allocation Metric으로 GC 압박 함께 측정

```kotlin
@Test
fun listOps() {
    benchmarkRule.measureRepeated {
        // BenchmarkRule이 AllocationCountCapture로
        // 이 블록 동안 객체 할당 수도 보고
        val list = List(100) { it * 2 }
        list.sum()
    }
}

// 보고:
//   timeNs   median  4.8 µs
//   allocationCount  101   ← List + boxed Integer
//   → 줄이면 GC 압박 줄어듦
```

---

## ⚡ 성능 임팩트 / 측정 결과 해석

### 마이크로벤치가 답하는 것과 답하지 못하는 것

```
답하는 것:
  - "함수 A vs B 중 어느 게 빠른가" (안정 수렴 후)
  - "이 알고리즘 변경의 함수 단위 효과"
  - "캐시·메모리 패턴이 다른 두 자료구조 비교"
  - "할당 수 비교 (allocationCount)"

답하지 못하는 것:
  - "이 함수가 빨라지면 앱 frame이 좋아지는가" (호출 빈도·맥락 의존)
  - "실 사용자 환경의 절대값" (디바이스·thermal 다름)
  - "출시 빌드의 회귀 추세" (Macrobenchmark의 영역)
  - "어느 메서드가 핫스팟인가" (Perfetto/Profiler의 영역)

오해 패턴:
  마이크로벤치 -40% → 사용자가 -40% 빠르게 느끼지 않는다
  마이크로벤치 동일 → 사용자가 차이를 못 느낀다 (대부분 맞음)
  마이크로벤치 +20% → 일부 워크로드는 진짜 회귀일 수 있음

순서:
  [1] Macrobenchmark/Perfetto로 진짜 병목 식별
  [2] 그 병목 내부의 hot 함수를 마이크로벤치로 비교
  [3] 수정 후 Macrobenchmark로 사용자 영향 검증
  ← 단계 [1] 없이 마이크로벤치로 바로 시작하면
     "빨라졌는데 앱은 안 변한 함수"에 시간 낭비
```

### 측정 산출물 해석

```
BenchmarkRule 출력 예:
  fun lookupSparseArray    median 32.4 ns,  min 30.8,  max 45.1,  σ 1.2,  alloc 0
  fun lookupHashMap        median 28.1 ns,  min 26.4,  max 41.2,  σ 1.0,  alloc 1
  fun lookupArrayMap       median 18.6 ns,  min 17.5,  max 25.0,  σ 0.8,  alloc 0

판단:
  median 차이 ~10ns는 의미 있는가? — σ와 비교
  σ가 1.0~1.2 → 분포 안정 → median 차이 진짜
  alloc 1 → 박싱 한 번 (Integer key) → GC 압박

  그러나 lookup이 프레임당 100회 호출이라면
  10ns × 100 = 1µs → 16.6ms 예산의 0.006%
  → 마이크로벤치 차이가 실 앱에 거의 영향 없음
  → 같은 함수가 프레임당 10000회 호출되면 100µs = 0.6% → 그 때 의미

→ "차이를 측정값에 곱해 실 워크로드 영향 추정" 단계가 필수
```

---

## 🤔 트레이드오프

```
Microbenchmark:
  ✅ 함수 단위 정확 비교 (워밍업·통제 자동)
  ✅ 할당 수 동시 측정
  ✅ 통계적 안정 보장 (σ 보고)
  ✅ 빠른 PR-feedback (Macrobenchmark보다 짧음)
  ❌ DCE/캐시/분기 함정 — 잘못 쓰면 거짓말
  ❌ 함수 차이가 앱 차이를 보장하지 않음
  ❌ 인스트루먼테이션 환경 ≠ release 환경
  ❌ debuggable=false 강제하지만 R8 미적용

언제 마이크로벤치:
  - 두 자료구조/알고리즘 직접 비교
  - 핫 메서드의 미시 최적화 효과 검증
  - 라이브러리 코드 회귀 보호
  - 할당 수 줄이기 검증

언제 안 쓰나:
  - 시작 시간·스크롤 jank → Macrobenchmark
  - 실 사용자 분포 → JankStats
  - 어디가 비싼가 탐색 → Profiler/Perfetto

함정 체크리스트:
  □ 결과를 sink에 누적했나? (DCE)
  □ 입력이 다양한가? (캐시 효과)
  □ 워밍업이 충분한가? (σ가 작은가)
  □ 같은 함수가 실 워크로드에서 자주 호출되나? (영향도)
  □ release 환경에서 다르게 동작할 코드인가? (R8/inline)
  □ debuggable 환경의 측정값을 절대값으로 보고 있지 않나?
```

---

## 📌 핵심 정리

```
Microbenchmark = 함수 단위 정확 비교
  androidx.benchmark.junit4.BenchmarkRule
  measureRepeated 블록 자동 워밍업 + 측정 + GC 통제

함정과 대응
  DCE                → 결과를 sink에 누적
  캐시 hot           → 입력 다양화 / shuffle
  워밍업 부족        → BenchmarkRule이 자동 (σ로 검증)
  GC 발동            → 자동 감지·제외
  thermal throttle   → 경고
  observer effect    → runWithTimingDisabled 블록

JIT 단계
  Interpreter → JIT baseline → JIT optimizing → AOT
  워밍업 후 측정 = JIT optimizing 안정값 = 실 환경 근접

vs 다른 도구
  Profiler/Perfetto: "어디가 비싼가"
  Macrobenchmark:    "출시 빌드 회귀"
  Microbenchmark:    "두 함수 중 어느 게 빠른가"
  JankStats:         "실 사용자 분포"

운영
  [1] Macrobenchmark/Perfetto로 진짜 병목 식별
  [2] 그 안의 함수를 마이크로벤치로 비교
  [3] Macrobenchmark로 사용자 영향 검증
  ← 단계 [1] 없이는 "빨라졌는데 앱은 그대로"인 함수에 시간 낭비
```

---

## 🤔 생각해볼 문제

**Q1.** 마이크로벤치 결과가 "0.001 ns/op"로 나왔다. 이게 가능한 숫자인가? 어떤 함정의 신호인가?

**Q2.** 같은 함수의 마이크로벤치를 두 번 돌렸을 때 median이 4.2 ns와 6.8 ns로 다르다. σ는 각각 0.3, 1.5. 이 둘을 비교해도 되는가?

**Q3.** `parseJson`의 마이크로벤치를 120ns에서 80ns로 줄였다. 그러나 같은 변경이 들어간 빌드의 Macrobenchmark scroll 측정에서 frame p50/p95가 거의 변하지 않았다. 무엇이 문제일 가능성이 큰가?

> 💡 **해설**
>
> **Q1.** 단일 CPU 사이클조차 한 자릿수 ns이므로 0.001 ns/op는 물리적으로 불가능하다. 이는 거의 확실히 JIT의 dead code elimination(DCE) 결과다 — JIT가 측정 블록의 함수 호출 전체를 "결과가 관측되지 않는 표현"으로 분류해 제거했고, 빈 루프만 남아 측정됐다. 회피: 결과를 sink 변수에 누적하기, 결과를 검사문(assertTrue/check)에 넣기, 또는 androidx.benchmark의 명시적 패턴 사용하기. 추가로 비슷한 신호는 "워밍업 후에도 0~0.1ns" — 이건 인라이닝 + 상수 폴딩으로 컴파일러가 결과를 컴파일 타임에 계산해버린 경우다. 입력을 컴파일 타임에 고정하지 말고 외부에서 받는 변수로 만들거나, `kotlin.random.Random.nextInt`로 매번 다른 입력을 주입하는 식으로 막는다. 측정값이 직관에 안 맞을 정도로 작으면 의심부터 — 함수 본문을 디스어셈블해 확인하거나 입력/출력 패턴을 다시 점검하라.
>
> **Q2.** 단순 비교는 부적절하다. 두 σ가 다르기 때문에 측정 신뢰도가 다르다 — 첫 번째 측정은 σ=0.3으로 비교적 안정(median ± 7%), 두 번째는 σ=1.5로 노이즈가 큼(median ± 22%). 두 번째 측정의 신뢰구간 [5.3, 8.3]은 첫 번째 median 4.2를 거의 포함한다. 즉 통계적으로 같은 분포에서 뽑힌 두 표본일 수 있다. 대처: (a) σ가 큰 측정을 다시 실행해 노이즈 원인 제거. 흔한 원인은 디바이스 thermal/throttle, 백그라운드 작업, GC가 끼어든 iteration, 측정 도중 알림 팝업. (b) iteration 수를 늘려 신뢰구간을 좁힌다. (c) 두 측정을 같은 환경에서 N=10번씩 반복 후 평균과 σ를 다시 계산해 신뢰구간이 겹치는지 확인. 일반 가이드: σ가 median의 5% 이상이면 측정을 의심하고 환경을 통제·재실행하라. 측정값을 보고할 때는 항상 median, min/max, σ를 함께 적고, 절대값보다 분포 비교로 판단한다.
>
> **Q3.** 가장 가능성 큰 원인은 호출 빈도와 호출 맥락이다. parseJson이 40ns 빨라졌어도 한 frame에서 한 번만 호출된다면 16.6ms 예산의 약 0.0002% 변화로 측정 노이즈에 묻힌다. 한 frame에 1000번 호출되면 40µs로 의미 있는 0.24% 개선이지만 여전히 사용자 체감은 어렵다. 또 다른 가능성: scroll 동안 parseJson이 실제로 호출되지 않거나 background thread에서만 호출되어 메인 스레드 frame과 무관함. 또는 parseJson이 cache hit으로 대부분 short-circuit되어 마이크로벤치가 측정한 "full parse 경로"가 실제로는 거의 안 타고 있을 수도. 추적 절차: (a) Perfetto 트레이스에서 scroll 동안 parseJson 슬라이스의 출현 빈도/누적 시간 확인, (b) 메인 스레드와 worker thread 양쪽에서 어디 실행되는지 확인, (c) 절대 누적 시간이 frame 예산의 1% 미만이면 micro 개선이 macro에 안 보이는 게 정상. 교훈: 마이크로 최적화는 진짜 병목(Perfetto/Macro로 식별)을 먼저 찾은 후 그 안에서만 가치 있다. "함수가 빨라졌다 ≠ 앱이 빨라졌다" — 마이크로벤치 결과를 호출 빈도와 곱해 실 영향을 추정하는 단계를 거치면 시간 낭비를 줄일 수 있다.

---

<div align="center">

**[⬅️ 이전: Macrobenchmark](./03-macrobenchmark.md)** | **[다음: Frame metrics — JankStats ➡️](./05-frame-metrics-jankstats.md)**

</div>
