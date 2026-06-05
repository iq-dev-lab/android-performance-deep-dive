<div align="center">

# 🤖 Android Performance Deep Dive

**"성능 팁을 적용하는 것과, 프레임이 16.6ms 예산의 어디서 깨지는지 측정으로 특정하는 것은 다르다"**

<br/>

> *"jank, ANR, 콜드 스타트가 왜 일어나는지 — Choreographer·vsync·메인 스레드 예산·메모리 압박 관점에서 끝까지 파헤친다"*

Choreographer가 정한 16.6ms 프레임 예산부터 메인 스레드의 신성함, ANR traces, 콜드 스타트 경로, GC 압박까지
**"느린 것 같다"를 "이 프레임의 측정 패스가 12ms"로 바꾸는 측정 우선 사고**로 Android 성능을 끝까지 파헤칩니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-dev--book--lab-181717?style=flat-square&logo=github)](https://github.com/dev-book-lab)
[![Android](https://img.shields.io/badge/Android-14%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Perfetto](https://img.shields.io/badge/Perfetto-trace-blueviolet?style=flat-square)](https://perfetto.dev)
[![Docs](https://img.shields.io/badge/Docs-36개-blue?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

Android 성능 자료는 넘쳐납니다. 하지만 대부분은 **"이런 팁을 적용하세요"** 에서 멈춥니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "메인 스레드에서 무거운 작업을 하지 마세요" | Choreographer 콜백 → 입력·애니메이션·measure/layout/draw가 *한 스레드에서 경쟁*하는 구조, 어디서 16.6ms를 넘는지 Perfetto 트랙으로 특정 |
| "ANR이 나면 IO를 코루틴으로 옮기세요" | ANR traces 덤프에서 메인 스레드 스택을 읽어 *어떤 락·어떤 syscall*이 원인인지 특정, MessageQueue 적체가 입력 디스패치를 막는 경로 |
| "객체 할당을 줄이면 좋습니다" | 프레임마다 할당 폭주 → 힙 압박 → GC STW → 프레임 드롭의 인과 사슬, ART의 컨커런트 마크-스윕이 *왜 그래도* jank를 만드는지 |
| "콜드 스타트를 빠르게 하세요" | Zygote fork → Application.onCreate → 첫 Activity → 첫 프레임의 단계별 비용, Baseline Profile이 정확히 어디서 효과를 내는지 |
| "RecyclerView를 쓰세요" | 뷰 재활용·prefetch·아이템 뷰 비용을 Profiler 메서드 트레이스로 분해, LazyColumn의 리컴포지션 비용과의 비교 |
| "오버드로를 줄이세요" | RenderThread → GPU 파이프라인에서 오버드로가 어떤 단계의 비용으로 환산되는지, 개발자 옵션 시각화 + 실측 |
| 팁 나열 | Perfetto 트레이스 + Macrobenchmark 회귀 측정 + **프레임 예산의 어느 단계 초과인지 데이터로 특정** |

> **선행 학습 권장**: [Android Framework Internals](https://github.com/dev-book-lab/android-framework-internals-deep-dive) — 메인 스레드·Choreographer·ANR의 토대. [Android Runtime](https://github.com/dev-book-lab/android-runtime-deep-dive) — GC·시작 경로·Baseline Profile. [Computer Architecture](https://github.com/dev-book-lab/computer-architecture-deep-dive) — 캐시·메모리 접근 비용이 결국 프레임 시간이 됩니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Frame](https://img.shields.io/badge/🔹_Ch1-성능과_프레임_예산-3DDC84?style=for-the-badge&logo=android&logoColor=white)](./frame-and-budget/01-perceived-performance.md)
[![Jank](https://img.shields.io/badge/🔹_Ch2-렌더링과_jank-FF6B35?style=for-the-badge)](./rendering-and-jank/01-main-thread-vs-render-thread.md)
[![ANR](https://img.shields.io/badge/🔹_Ch3-ANR과_메인_스레드-DC143C?style=for-the-badge)](./anr-and-main-thread/01-what-is-anr.md)
[![Startup](https://img.shields.io/badge/🔹_Ch4-앱_시작_성능-764ABC?style=for-the-badge)](./startup-performance/01-startup-stages.md)
[![Memory](https://img.shields.io/badge/🔹_Ch5-메모리와_배터리-0052CC?style=for-the-badge)](./memory-and-battery/01-memory-pressure.md)
[![Tools](https://img.shields.io/badge/🔹_Ch6-측정_도구-F7B500?style=for-the-badge)](./measurement-tools/01-android-studio-profiler.md)
[![Diagnose](https://img.shields.io/badge/🔹_Ch7-진단_방법론-181717?style=for-the-badge&logo=android&logoColor=white)](./diagnosis-methodology/01-bottleneck-isolation.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🔹 Chapter 1: 성능의 정의와 프레임 예산

> **핵심 질문:** "느리다"를 어떻게 *측정 가능한 숫자*로 환원하는가? 한 프레임의 16.6ms 안에서 무엇이 일어나는가?

<details>
<summary><b>체감 성능, vsync·Choreographer, 프레임 생명주기, jank의 정의, 측정 우선 원칙 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 사용자 체감 성능](./frame-and-budget/01-perceived-performance.md) | 부드러움·응답성·시작·안정성 — 사용자가 "느리다"고 말할 때 실제로 가리키는 네 가지 축, 무엇을 어떤 지표(INP·jank rate·TTID)로 측정하나 |
| [02. vsync와 Choreographer](./frame-and-budget/02-vsync-and-choreographer.md) | 디스플레이 주사율이 정한 vsync 신호, Choreographer가 프레임 콜백을 줄 세우는 방식, 60Hz=16.6ms / 90Hz=11.1ms / 120Hz=8.3ms의 의미 |
| [03. 프레임 생명주기](./frame-and-budget/03-frame-lifecycle.md) | 한 프레임의 일 — 입력 → 애니메이션 → measure/layout/draw → RenderThread → GPU 제출, 각 단계가 16.6ms 예산을 나눠 쓰는 구조 |
| [04. jank의 정의](./frame-and-budget/04-what-is-jank.md) | "프레임 예산 초과 = 프레임 드롭" — 인지되는 끊김의 정확한 정의, Expected/Actual Timeline으로 드롭 프레임 식별, jank rate 메트릭 |
| [05. 측정 우선 원칙](./frame-and-budget/05-measure-first.md) | "느린 것 같다" → "이 프레임의 measure 패스가 12ms" — 추측 금지, Perfetto·Profiler·Macrobenchmark로 병목을 *데이터로* 특정하는 사고법 (performance-testing 공유) |

</details>

<br/>

### 🔹 Chapter 2: 렌더링 성능과 jank

> **핵심 질문:** 프레임이 깨질 때 *정확히 어느 단계*가 예산을 초과했는가? 메인 스레드와 RenderThread는 어떻게 분업하는가?

<details>
<summary><b>메인 스레드와 RenderThread, 오버드로, 레이아웃 비용, Compose jank, 리스트 성능, 애니메이션 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 메인 스레드 vs RenderThread](./rendering-and-jank/01-main-thread-vs-render-thread.md) | UI 준비(메인)와 GPU 명령 제출(Render)의 분업 구조, DisplayList 전달 메커니즘, 어느 한쪽만 막혀도 프레임이 깨지는 이유 |
| [02. 오버드로](./rendering-and-jank/02-overdraw.md) | 같은 픽셀을 여러 번 그리는 비용이 GPU 파이프라인의 어느 단계에서 발생하는지, 개발자 옵션 "Debug GPU overdraw" 시각화 + 실측으로 줄이기 (gpu-graphics 연결) |
| [03. 레이아웃 비용](./rendering-and-jank/03-layout-cost.md) | 깊고 복잡한 뷰 계층의 measure/layout 패스가 *왜* O(n)으로 커지는지, ConstraintLayout vs LinearLayout 비용 비교, Layout Inspector 활용 |
| [04. Compose jank](./rendering-and-jank/04-compose-jank.md) | 과한 리컴포지션·불안정 파라미터(`@Stable`·`@Immutable` 누락)가 만드는 jank, Compose Compiler Metrics로 추적, derivedStateOf로 끊기 (compose 연결) |
| [05. 리스트 성능](./rendering-and-jank/05-list-performance.md) | RecyclerView의 뷰 재활용·prefetch·DiffUtil 비용, LazyColumn의 measure 패스 비용, 아이템당 16.6/N ms 예산 분배 |
| [06. 애니메이션과 프레임 정렬](./rendering-and-jank/06-animation-frame-alignment.md) | 메인 스레드 애니메이션이 위험한 이유, ValueAnimator vs RenderThread Animator, Choreographer 콜백에 정렬된 애니메이션의 의미 |

</details>

<br/>

### 🔹 Chapter 3: ANR과 메인 스레드

> **핵심 질문:** 5초 임계값이 왜 그 값인가? ANR traces는 어떻게 읽고 *근본*을 어떻게 찾는가?

<details>
<summary><b>ANR 정의·메커니즘, 흔한 원인, traces 분석, 해결 패턴 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. ANR이란 무엇인가](./anr-and-main-thread/01-what-is-anr.md) | 입력 5초·서비스 BroadcastReceiver의 다른 임계값, 메인 스레드 블로킹이 어떻게 시스템에 의해 감지되는지, ApplicationNotResponding의 정확한 의미 |
| [02. ANR 메커니즘](./anr-and-main-thread/02-anr-mechanism.md) | MessageQueue 적체 → InputDispatcher의 입력 처리 지연 → system_server의 워치독 → ANR 다이얼로그까지의 경로 (framework 연결) |
| [03. 흔한 원인](./anr-and-main-thread/03-common-causes.md) | 메인 스레드 IO·DB 쿼리·네트워크·SharedPreferences.commit, 락 경합, 무한 루프, 잘못된 동기화 — 실제 프로덕션 사례로 분류 |
| [04. traces 분석](./anr-and-main-thread/04-reading-traces.md) | /data/anr/traces.txt 덤프 구조, 메인 스레드 스택에서 blocked·waiting 상태 읽기, 락 소유자 추적, StrictMode 위반과 교차 검증 |
| [05. 해결 패턴](./anr-and-main-thread/05-fixing-patterns.md) | `withContext(Dispatchers.IO)`로 오프로딩, StrictMode로 사전 탐지, ANR-Watchdog 라이브러리로 프로덕션 추적, 메인 스레드 보호 코드 패턴 |

</details>

<br/>

### 🔹 Chapter 4: 앱 시작 성능

> **핵심 질문:** "콜드 스타트가 느리다"를 어느 단계의 비용으로 분해할 수 있는가? Baseline Profile은 정확히 어디서 효과를 내는가?

<details>
<summary><b>시작 단계, 콜드/웜/핫, 시작 최적화, Baseline Profile, 스플래시 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 시작 단계](./startup-performance/01-startup-stages.md) | 프로세스 fork(Zygote) → Application.onCreate → 첫 Activity.onCreate → 첫 프레임(TTID/TTFD)의 단계별 비용 (runtime·framework 연결) |
| [02. 콜드 / 웜 / 핫 스타트](./startup-performance/02-cold-warm-hot.md) | 세 가지 시작 유형의 정확한 차이, 무엇이 콜드를 *지배*하는가(클래스 로딩·JIT·DI 초기화), Macrobenchmark의 StartupBenchmark로 분해 측정 |
| [03. 시작 최적화](./startup-performance/03-startup-optimization.md) | App Startup 라이브러리로 ContentProvider 초기화 통합, 지연 초기화·필요 시 초기화, 불필요 작업을 *어떻게 찾아 제거*하는지 |
| [04. Baseline Profile](./startup-performance/04-baseline-profile.md) | 시작 경로의 핫 메서드를 사전 AOT 컴파일 — JIT 부담 회피, ART의 profile-guided 컴파일과의 결합, 효과를 Macrobenchmark로 측정 (runtime 연결) |
| [05. 스플래시와 인지 시간](./startup-performance/05-splash-and-perception.md) | SplashScreen API의 시스템 통합, 빈 화면 방지로 인지 시작 시간 단축, 실제 첫 프레임(TTID)과 인지 시간(TTFD)의 분리 |

</details>

<br/>

### 🔹 Chapter 5: 메모리와 배터리

> **핵심 질문:** GC가 왜 jank를 만드는가? 누수는 어디서 시작되어 어디서 발견되는가?

<details>
<summary><b>메모리 압박, GC와 jank, 할당 줄이기, 누수, 배터리, 비트맵 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 메모리 압박](./memory-and-battery/01-memory-pressure.md) | 앱별 힙 제한(`largeHeap`의 진짜 의미), Low Memory Killer의 우선순위(oom_adj), OOM이 발생하는 정확한 시점과 prelude |
| [02. GC와 jank](./memory-and-battery/02-gc-and-jank.md) | 프레임마다 할당 폭주 → 힙 압박 → GC 발동의 인과, ART의 컨커런트 마크-스윕이 *왜 그래도* STW 구간을 만드는지, Perfetto GC 트랙 (runtime 연결) |
| [03. 할당 줄이기](./memory-and-battery/03-reducing-allocations.md) | 객체 풀·재사용·불필요 박싱 제거, 코틀린 인라인 클래스의 효과, Profiler의 할당 추적으로 핫스팟 찾기 |
| [04. 메모리 누수](./memory-and-battery/04-memory-leaks.md) | Context·리스너·핸들러·코루틴 누수의 패턴, LeakCanary가 weak reference로 GC 후 잔존 객체를 추적하는 원리, 누수 그래프 읽기 |
| [05. 배터리](./memory-and-battery/05-battery.md) | wakelock·잦은 깨움·백그라운드 작업의 비용, Doze 모드·앱 대기 모드의 제약, WorkManager로 배터리 친화적 스케줄링 |
| [06. 비트맵과 리소스](./memory-and-battery/06-bitmap-and-resources.md) | 이미지 메모리(`width × height × bytesPerPixel`)의 함정, 다운샘플링 전략, Coil/Glide의 메모리·디스크 캐시, RGB_565 vs ARGB_8888 트레이드오프 |

</details>

<br/>

### 🔹 Chapter 6: 측정 도구

> **핵심 질문:** 같은 jank를 두고 Profiler·Perfetto·Macrobenchmark는 *무엇을 다르게* 보여주는가?

<details>
<summary><b>Profiler, Perfetto/systrace, Macrobenchmark, Microbenchmark, Frame metrics (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. Android Studio Profiler](./measurement-tools/01-android-studio-profiler.md) | CPU·메모리·에너지·네트워크 실시간, 메서드 트레이스(Sample vs Instrumented), 할당 트래커, 한계와 적정 사용 시나리오 |
| [02. Perfetto / systrace](./measurement-tools/02-perfetto-systrace.md) | 시스템 전반 트레이스, Expected/Actual Timeline 트랙으로 jank 프레임 식별, 메인 스레드·RenderThread·GC·sched 트랙 교차 분석, SQL로 트레이스 쿼리 |
| [03. Macrobenchmark](./measurement-tools/03-macrobenchmark.md) | StartupBenchmark로 cold/warm/hot 시작 시간 재현 가능 측정, FrameTimingMetric으로 jank 프레임 비율, CI 통합으로 회귀 자동 감지 |
| [04. Microbenchmark](./measurement-tools/04-microbenchmark.md) | 코드 조각 벤치마크, JIT 워밍업·캐시 효과의 함정, BenchmarkRule로 안정적 측정, *언제 마이크로 벤치는 거짓말을 하는가* |
| [05. Frame metrics — JankStats](./measurement-tools/05-frame-metrics-jankstats.md) | JankStats 라이브러리로 프로덕션 jank 수집, FrameTimingMetric의 OnFrameMetricsAvailableListener 활용, 실 사용자 환경의 jank 분포 |

</details>

<br/>

### 🔹 Chapter 7: 진단 방법론

> **핵심 질문:** 끊기는 앱을 받았을 때, *무엇부터* 측정하고 *무엇을 먼저* 고치는가?

<details>
<summary><b>병목 특정, 우선순위, 회귀 방지, 종합 진단 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 병목 특정 — 증상에서 원인까지](./diagnosis-methodology/01-bottleneck-isolation.md) | 증상(jank·ANR·느린 시작) → 트레이스 캡처 → 원인 가설 → 검증 사이클, USE 방법론(Utilization·Saturation·Errors)을 안드로이드에 적용 (performance-testing 공유) |
| [02. 우선순위 — ROI 기반 최적화](./diagnosis-methodology/02-roi-based-priority.md) | "전체 jank의 80%를 만드는 20%"를 찾는 분포 분석, 영향 큰 것부터, *측정 없는 최적화의 기회비용* |
| [03. 회귀 방지](./diagnosis-methodology/03-preventing-regression.md) | 성능 예산(performance budget) 정의, CI에서 Macrobenchmark 회귀 알림, JankStats 프로덕션 대시보드, "안 느려졌다"를 데이터로 보장 |
| [04. 종합 진단 사례](./diagnosis-methodology/04-end-to-end-case.md) | 끊기는 데모 앱을 Perfetto로 진단 → 메인 스레드 IO·과한 measure·GC 폭주 식별 → 근본 수정 → Macrobenchmark before/after로 검증 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "jank가 왜 일어나는지" 정확히 알고 싶다 — 면접/실무 의문 해소 (2주)</b></summary>

<br/>

**Week 1 — 프레임 예산과 메인 스레드**
```
Ch1-02  vsync와 Choreographer
Ch1-03  프레임 생명주기
Ch1-04  jank의 정의
Ch2-01  메인 스레드 vs RenderThread
```

**Week 2 — 깨지는 지점 분해**
```
Ch2-03  레이아웃 비용
Ch5-02  GC와 jank
Ch6-02  Perfetto / systrace (Expected/Actual Timeline 읽기)
Ch7-01  병목 특정
```

</details>

<details>
<summary><b>🔵 Android 성능을 원리부터 종합하고 싶은 개발자 (6주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 성능의 정의와 프레임 예산
Week 2  Chapter 2 전체 — 렌더링 성능과 jank
Week 3  Chapter 3 전체 — ANR과 메인 스레드
Week 4  Chapter 4 전체 — 앱 시작 성능
Week 5  Chapter 5 전체 — 메모리와 배터리
Week 6  Chapter 6 + Chapter 7 — 측정 도구 + 진단 방법론
```

</details>

<details>
<summary><b>🔴 "끊기는 앱"을 당장 고쳐야 하는 개발자 (집중 코스)</b></summary>

<br/>

```
실측 → 진단 → 수정 → 검증 사이클

Step 1  Ch6-02  Perfetto로 system trace 캡처 → 드롭 프레임 식별
Step 2  Ch7-01  병목 특정 — 메인 스레드·GC·measure 중 어디인가
Step 3  Ch5-02  GC 압박이라면 → Ch5-03 할당 줄이기
        Ch2-03  measure 비용이라면 → 뷰 계층 평탄화 / Compose 안정성
        Ch3-04  ANR 직전이라면 → traces 분석 → Ch3-05 오프로딩
Step 4  Ch6-03  Macrobenchmark로 before/after 회귀 측정
Step 5  Ch7-03  CI에 회귀 알림 통합 — 같은 jank가 다시 못 들어오게
Step 6  Ch7-04  종합 진단 사례를 처음부터 따라가며 사이클 체화

각 문서의 "⚡ 성능 임팩트" 섹션에서 Before/After 프레임 시간·시작 시간·jank rate·메모리 수치를 확인하세요.
```

</details>

<details>
<summary><b>🟡 콜드 스타트만 집중 — 출시 직전 시작 시간 단축 (1주)</b></summary>

<br/>

```
Day 1   Ch4-01  시작 단계 — TTID/TTFD가 무엇을 측정하는지 정확히 이해
Day 2   Ch4-02  콜드/웜/핫 분해 — 무엇이 콜드를 지배하는가
Day 3   Ch6-03  Macrobenchmark StartupBenchmark로 현황 캡처
Day 4   Ch4-03  시작 최적화 — App Startup·지연 초기화·불필요 작업 제거
Day 5   Ch4-04  Baseline Profile 생성 + 효과 측정
Day 6   Ch4-05  스플래시·인지 시간 단축
Day 7   Macrobenchmark before/after 비교, CI 회귀 알림 설정
```

</details>

---

## 📖 각 문서 구성 방식

모든 문서는 동일한 구조로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서를 읽고 나면 답할 수 있는 질문 |
| 🔍 **왜 이게 존재하는가** | 문제 상황과 설계 배경 |
| 😱 **흔한 오해 또는 잘못된 사용** | Before — 많은 개발자가 추측으로 적용하는 방식 |
| ✨ **올바른 이해와 사용** | After — 측정으로 특정한 후의 올바른 접근 |
| 🔬 **내부 동작 원리** | Choreographer·프레임 생명주기·ART GC 메커니즘 + 다이어그램 |
| 💻 **실전 실험** | 실행 가능한 코드 + Perfetto 트레이스 + Profiler 화면 |
| ⚡ **성능 임팩트** | Before/After 프레임 시간·시작 시간·jank rate·메모리 측정 |
| 🤔 **트레이드오프** | 이 최적화의 장단점, 언제 다른 방법을 택할 것인가 |
| 📌 **핵심 정리** | 한 화면 요약 |
| 🤔 **생각해볼 문제** | 개념을 더 깊이 이해하기 위한 질문 + 해설 |

---

## 🔬 검증 환경

> Docker 불필요. **Profiler + Perfetto + Macrobenchmark**가 검증 도구입니다.

```bash
# 환경: Android Studio + 실기기 권장 (에뮬은 GPU·스케줄링이 다름)
# Kotlin 2.x / AGP 8.x / minSdk 26 권장

# [1] Android Studio Profiler — CPU·메모리·에너지·네트워크 실시간
#     메서드 트레이스(Sample/Instrumented), 할당 추적

# [2] Perfetto — system trace 캡처 + ui.perfetto.dev 분석
adb shell perfetto -o /data/misc/perfetto-traces/trace -t 10s \
    sched freq idle am wm gfx view binder_driver hal dalvik camera

# 분석 포인트:
# - "Expected/Actual Timeline" 트랙으로 jank 프레임 식별
# - 메인 스레드 · RenderThread · GC · sched 트랙 교차 분석
# - SQL 쿼리로 frame duration 분포 추출

# [3] Macrobenchmark (별도 모듈)
#     StartupBenchmark: cold / warm / hot 시작 측정
#     FrameTimingMetric: jank 프레임 비율 측정
#     CI에 통합 → 회귀 자동 감지

# [4] JankStats — 프로덕션 jank 수집
#     실 사용자 환경의 jank 분포를 대시보드로

# [5] 개발자 옵션
#     "Debug GPU overdraw" — 오버드로 시각화
#     "Profile GPU rendering" — 프레임 바 차트
#     "Show layout bounds" — 뷰 계층 시각화

# [6] StrictMode — 메인 스레드 디스크/네트워크 위반 사전 탐지
#     ThreadPolicy.Builder().detectAll().penaltyLog().build()
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  android-framework-internals-deep-dive   → 메인 스레드·Choreographer·ANR의 토대
  android-runtime-deep-dive               → GC·시작 경로·Baseline Profile
  computer-architecture-deep-dive         → 캐시·메모리 접근 비용

🤝 시너지
  jetpack-compose-internals-deep-dive     → 리컴포지션 jank, Compose 안정성
  gpu-graphics-deep-dive                  → RenderThread·GPU 파이프라인 단계
  performance-testing-deep-dive           → USE 방법론·병목 사고는 백엔드와 공통

🧬 수렴 (다른 플랫폼과의 비교)
  rendering-pipelines-compared            → 프레임 예산은 모든 UI 플랫폼 공통 (Android · iOS · Web)
```

---

## 🙏 Reference

- [Android App 성능 가이드](https://developer.android.com/topic/performance)
- [Perfetto 공식 문서](https://perfetto.dev/docs/)
- [Macrobenchmark Overview](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview)
- [App startup time — Android Developers](https://developer.android.com/topic/performance/vitals/launch-time)
- [Slow rendering — Android Developers](https://developer.android.com/topic/performance/vitals/render)
- [ANRs — Android Developers](https://developer.android.com/topic/performance/vitals/anr)
- [Android Performance Patterns (Google 시리즈)](https://www.youtube.com/playlist?list=PLWz5rJ2EKKc9CBxr3BVjPTPoDPLdPIFCE)
- [JankStats 라이브러리](https://developer.android.com/topic/performance/jankstats)

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with ❤️ by [Dev Book Lab](https://github.com/dev-book-lab)

<br/>

**"성능 팁을 적용하는 것과, 프레임이 16.6ms 예산의 어디서 깨지는지 측정으로 특정하는 것은 다르다"**

</div>
