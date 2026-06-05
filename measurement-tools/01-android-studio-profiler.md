# Android Studio Profiler — 실시간 CPU·메모리·할당

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Android Studio Profiler의 네 패널(CPU·Memory·Energy·Network)은 각각 *무엇을* 측정하고 무엇은 *측정하지 못하는가*?
- Sample(Java/Kotlin Method, Callstack Sample) · Instrumented · System Trace 세 모드의 측정 원리와 정확도 차이는?
- 왜 Profiler는 `debuggable=true` 빌드를 요구하며, 그 결과 어떤 측정 왜곡이 따라오는가?
- 할당 트래커(Allocation Tracker)와 hprof 덤프는 누수 분석에서 어떻게 결합되는가?
- 언제 Profiler를 쓰고, 언제 Perfetto / Macrobenchmark로 넘어가야 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "어느 메서드가 비싼가"를 빠르게 보고 싶다

```
실무에서 자주 부딪히는 상황:
  스크롤이 끊기는데 어디서 시간을 쓰는지 모르겠다
  메모리 사용량이 시간이 갈수록 늘어난다
  배터리가 빨리 닳는데 어떤 작업이 원인인지 모르겠다

이 질문에 답하려면 측정 도구가 필요하다:
  [1] 코드 어디서 CPU 시간을 쓰나        → CPU Profiler (메서드 트레이스)
  [2] 어떤 객체가 얼마나 할당되나          → Memory Profiler (할당 트래커)
  [3] 메모리는 누가 잡고 있나              → Heap Dump (hprof)
  [4] 네트워크 요청은 언제·얼마나          → Network Profiler
  [5] 화면이 켜진 시간·wakelock·CPU 사용  → Energy Profiler

Android Studio Profiler는 위 다섯을 하나의 타임라인에 정렬해
"같은 시점"에 무엇이 일어나는지 교차 확인할 수 있게 한다.
```

이것이 Profiler의 가치다. 단일 차트가 아니라 **시간이 정렬된 다섯 트랙**이라는 점.

---

## 😱 잘못된 측정

### Before: release 빌드처럼 동작한다고 가정

```kotlin
// debuggable 빌드의 Profiler에서 측정
class HeavyViewModel : ViewModel() {
    fun load() {
        val start = System.nanoTime()
        repeat(10000) { computeHash(it) }
        Log.d("perf", "took ${(System.nanoTime() - start)/1_000_000}ms")
    }
}
```

```
Profiler 측정 결과: 240ms
release 빌드 동일 코드: 65ms

이유 (왜곡 누적):
  [1] debuggable=true → ART가 JIT 최적화를 보수적으로 적용
  [2] Profiler 자체의 트레이싱 오버헤드 (Sample 5~15%, Instrumented 30~200%)
  [3] R8/ProGuard가 동작하지 않아 dead code elimination 없음
  [4] minifyEnabled=false → 인라이닝이 막힘

→ Profiler의 절대 시간을 그대로 출시 성능으로 보고하면 잘못된 판단
→ Profiler는 "어디가 비싼가"(상대 핫스팟)에는 유효
→ 절대 회귀 판단은 Macrobenchmark (release 빌드)로
```

### Before: Sample 모드 한 번 돌려서 "여기가 핫스팟"이라 결론

```
Sample(Java/Kotlin Method): 1ms 간격으로 메인 스레드 스택 캐치
  → 1ms보다 짧게 실행되는 메서드는 *전혀* 잡히지 않을 수 있음
  → JIT 인라인된 메서드는 부모 메서드로 합산되어 보임

흔한 오류:
  Sample에서 ArrayList.get(i)가 8%로 1위
  → 진짜 핫스팟은 ArrayList.get을 부르는 호출 측 메서드
  → 그러나 그 메서드가 짧으면 잘 안 잡힘
  → "ArrayList를 LinkedList로 바꿀까?" 같은 엉뚱한 결론

→ Sample은 분포가 명확할 때만 신뢰
→ 짧은 메서드 비중이 큰 워크로드는 Callstack Sample(C/C++ 포함) 또는 System Trace로
```

---

## ✨ 올바른 측정 방법

```
Profiler 사용 원칙:
  [1] debuggable 빌드의 측정값은 "상대 비교" 또는 "핫스팟 탐색"에만
  [2] 절대 시간 회귀 측정은 Macrobenchmark (release + AOT 컴파일)
  [3] Sample 모드는 ≥10초 캡처 (짧으면 통계 신뢰 부족)
  [4] Instrumented 모드는 짧은 구간 정밀 측정 + 오버헤드 인지
  [5] 메인 스레드 jank 추적은 System Trace 모드 (= mini Perfetto)
  [6] 메모리 누수 의심 시 Heap Dump 비교(두 시점) + LeakCanary 보조
```

---

## 🔬 내부 동작 원리

### 1. CPU Profiler — 네 가지 트레이스 모드

```
모드                  원리                              오버헤드   정확도        용도
─────────────────────────────────────────────────────────────────────────────────────
Sample (Java/Kotlin)  1ms 간격 ART 스택 캐치           5~15%      통계적         핫스팟 탐색
Callstack Sample      simpleperf 기반 native+JVM      5~10%      통계적         JNI 섞인 코드
Instrumented (Java)   메서드 enter/exit 훅 삽입       30~200%    완전           짧은 메서드 분석
System Trace          ATrace + ftrace + perfetto      <2%        시스템 레벨    프레임/스레드 정렬

[Sample]
  ART의 SuspendAll → 모든 스레드 스택 캡처 → 통계 누적
  CPU 코어에 따라 캡처 간격이 흔들림(1ms ± 0.3ms)
  → 짧은 메서드가 "잡힌 횟수"에 통계적 분포로 나타남

[Instrumented]
  바이트코드 레벨에서 메서드 진입/종료에 trace 호출 삽입
  → 모든 호출의 정확한 시각/depth 캡처
  → 호출 횟수가 많으면 그 자체로 측정 대상 코드를 느리게 만듦 (observer effect)

[System Trace]
  Profiler 화면에서 "System Trace" 선택 → 내부적으로 perfetto 호출
  → ftrace 카테고리(sched/freq/idle/am/wm/view/gfx/binder)로 캡처
  → Ch6-02 Perfetto와 동일한 데이터, UI만 Profiler 내장 뷰
```

### 2. Memory Profiler — 할당 추적의 두 축

```
[Live Allocations 트래커]
  ART의 AllocationListener를 켜고 각 객체 할당 시점에 스택 캡처
  → 어떤 클래스가 / 어디서 호출되어 / 몇 개 만들어졌는지
  → 켜는 즉시 ~2x 느려짐 (오버헤드 큼)
  → "Sampled allocation tracking" 옵션으로 N개당 1개 캡처 (오버헤드 1/N)

[Heap Dump (.hprof)]
  ART에 SIGUSR1 유사 신호 → 현재 힙 전체를 직렬화
  → Class Histogram, Dominator Tree, Retained Size 분석
  → 누수 분석의 진실: "GC 이후에도 살아남은 객체가 있다면 누구의 reference 때문인가"
  → Profiler가 자동으로 GC 트리거 후 덤프 → "Reachable" 객체만 잡힘
```

### 3. Energy / Network — 추정과 가시화

```
[Energy Profiler]
  실제 mAh 측정이 아님 — CPU 사용·wakelock·GPS·네트워크 호출 빈도를
  파워 모델 가중치로 합산한 "Low/Medium/High" 추정값
  → 실 측정은 Battery Historian / `dumpsys batterystats`
  → Profiler의 Energy는 "패턴 발견"에 적합

[Network Profiler]
  HttpURLConnection / OkHttp의 호출을 후킹 (Java 레이어)
  → Java 외에서 호출되는 네트워크(예: native 코드)는 안 잡힘
  → HTTPS 본문은 SSL 처리 후라 평문 확인 가능 (debug 한정)
```

### 4. 트레이스 파일 포맷과 호환성

```
*.trace        Android Studio 자체 포맷 (legacy)
*.perfetto-trace  System Trace 모드 결과 — ui.perfetto.dev에서도 열림
*.hprof        Android 변형 hprof — Eclipse MAT에서 열려면 hprof-conv 변환 필요

→ System Trace로 저장하면 Perfetto 워크플로와 자연스럽게 이어짐
→ 동일 트레이스를 Profiler에서 빠르게 훑고, 깊은 분석은 ui.perfetto.dev로
```

### 5. Profiler가 보지 못하는 영역

```
[1] release 빌드의 실제 동작 (debuggable 강제)
[2] RenderThread의 GPU 명령 단계별 시간 (Perfetto의 gpu 트랙은 더 자세)
[3] 다른 프로세스(system_server, surfaceflinger)와의 상호작용
    → ANR 분석 시 system_server를 봐야 하는데 Profiler는 앱 프로세스만
[4] JNI 너머의 native 메모리 (malloc/free)
    → heapprofd, malloc_debug 필요
[5] kernel 스케줄링 결정 (ftrace sched 카테고리 필요 → System Trace에서만)
```

---

## 💻 실험으로 확인하기

### 실험 1: Sample vs Instrumented vs System Trace 비교

```kotlin
// 측정 대상: 1000번 호출되는 짧은 메서드
class Repo {
    fun parseLine(line: String): Int {
        return line.split(",").sumOf { it.trim().toInt() }
    }

    fun load() {
        val lines = List(1000) { "1, 2, 3, 4, 5" }
        repeat(1000) {
            lines.forEach { parseLine(it) }
        }
    }
}
```

```
Sample (1ms 간격, 10초 캡처):
  parseLine     31%  (잡힌 표본 비율)
  String.split  24%
  Integer.parseInt 12%
  → "분포"로만 의미 있음

Instrumented:
  parseLine     호출 1,000,000회, 평균 0.018ms, 총 18s
  String.split  호출 1,000,000회, 평균 0.012ms, 총 12s
  → 측정 자체가 코드를 2~3배 느리게 만듦
  → 절대값은 release보다 훨씬 큼

System Trace:
  parseLine은 ATrace로 표시 안 됨 (소스에 Trace.beginSection 없음)
  → System Trace는 시스템 이벤트와 명시 마커만 표시
  → 메서드별 정밀 측정은 Sample/Instrumented가 맞음
```

### 실험 2: 할당 트래커로 GC 압박 원인 찾기

```kotlin
// 의도적으로 프레임마다 객체 할당
@Composable
fun BadList(items: List<Item>) {
    LazyColumn {
        items(items) { item ->
            // 매 리컴포지션마다 새 람다·새 Modifier 인스턴스 할당
            Row(modifier = Modifier.fillMaxWidth().padding(8.dp)) {
                Text(text = "${item.id}: ${item.name}")
            }
        }
    }
}
```

```
Memory Profiler → "Record" → 5초 스크롤 → "Stop":
  Modifier$Companion$padding$$inlined$...   12,400개 할당, 78KB
  ComposableLambda                          8,200개, 130KB
  String                                    14,000개, 220KB
  → 5초 동안 ~30,000개 임시 객체
  → "Allocations" 컬럼 클릭 → 호출 스택 확인
  → BadList$invoke 의 Row 호출 라인이 핫스팟

수정 후:
  remember { Modifier.fillMaxWidth().padding(8.dp) }
  → Modifier 할당 12,400 → 1
  → 동일 워크로드에서 총 할당 220KB → 38KB
```

### 실험 3: Heap Dump 두 시점 비교로 누수 추적

```
[Step 1] 앱 시작 직후 → Memory Profiler → "Dump Java heap" → snapshot1.hprof
[Step 2] 의심 화면을 5회 enter/leave → "Dump Java heap" → snapshot2.hprof
[Step 3] snapshot2 - snapshot1 차이 분석

snapshot1: MainActivity 인스턴스 1
snapshot2: MainActivity 인스턴스 6  ← 누수!
  → Profiler "Activity Leaks" 검사 자동 표시
  → Reference Tree → 어떤 객체가 reference를 잡고 있는지

흔한 원인:
  - static field가 Activity context 보유
  - Handler/Runnable이 outer Activity 캡처
  - listener 등록 후 unregister 누락
  - Coroutine scope가 viewModelScope/lifecycleScope가 아닌 GlobalScope
```

### 실험 4: System Trace로 jank 위치 특정

```bash
# Profiler에서 "System Trace" 모드로 5초 캡처
# 또는 동등하게:
adb shell perfetto -o /data/misc/perfetto-traces/p.trace -t 5s \
    sched freq idle am wm gfx view binder hal dalvik

# 캡처 후 Profiler 또는 ui.perfetto.dev에서 분석:
#   - 메인 스레드 트랙에서 Choreographer#doFrame 슬라이스 찾기
#   - 22ms를 넘는 doFrame 클릭 → 하위 슬라이스 확인
#   - "Layout" / "Draw" / "View#draw" 중 어느 단계가 부풀었는지
#   - RenderThread 트랙에서 DrawFrame이 sync에 막혔는지 확인
```

---

## ⚡ 성능 임팩트 / 측정 결과 해석

### 같은 jank를 두고 Profiler가 답하는 것

```
시나리오: 60fps 화면에서 가끔 28ms 프레임 발생 (jank rate 8%)

Profiler CPU(Sample):
  → "어떤 메서드가 표본 비중을 많이 차지하나"
  → ImageDecoder.decodeBitmap이 22% → 이미지 디코드가 비싼 시점
  → 그러나 *언제* 그 28ms 프레임에서 실행됐는지는 단편적

Profiler Memory:
  → 트레이스 구간에서 8회 GC 발동, 각 4~8ms
  → "GC 직후에 큰 할당 → 또 GC" 패턴 보임
  → 한 프레임에 ~1.2MB 할당

Profiler System Trace:
  → 28ms 프레임의 doFrame 슬라이스를 클릭
  → 내부 breakdown: input 1ms / animation 0ms / measure 9ms / layout 2ms /
                    draw 11ms / sync 2ms / GC interleaved 3ms
  → "draw가 11ms인데 그 안에서 Canvas.drawBitmap이 8ms"
  → 비싼 비트맵 그리기 + 디코드 + GC가 합쳐진 결과로 확정

결론:
  CPU만 보면 "decodeBitmap이 비싸다"
  Memory만 보면 "GC가 자주 일어난다"
  System Trace만 보면 "draw 단계가 비싸다"
  세 트랙을 같은 시점으로 정렬해야 비로소 "디코드 → 큰 할당 → GC → 다음 프레임 측정 지연"이라는 인과가 드러난다.
```

### p50 / p95 / 분포 해석

```
Profiler의 CPU 트랙에서 한 시나리오를 여러 번 실행한 결과:

  실행 1   measure 8ms   layout 2ms   draw 5ms
  실행 2   measure 9ms   layout 2ms   draw 6ms
  실행 3   measure 31ms  layout 2ms   draw 5ms  ← outlier (GC 동시 발생)
  실행 4   measure 8ms   layout 2ms   draw 5ms
  실행 5   measure 10ms  layout 2ms   draw 22ms ← outlier (이미지 디코드)

p50 measure ≈ 9ms      → 정상 케이스
p95 measure ≈ 28ms     → tail 사례
→ "평균 12ms"는 거짓말, 분포를 봐야 진짜 사용자 체감 이해

→ 절대 p95 추적은 Macrobenchmark/JankStats가 더 적합 (Ch6-03, Ch6-05)
→ Profiler는 "왜 그 outlier가 나왔는지" 단일 사례 분석에 강함
```

---

## 🤔 트레이드오프

```
Profiler 사용:
  ✅ 실시간 시각화 — 시나리오 도중 바로 보임
  ✅ 다섯 트랙을 시간 정렬 — 인과 추적
  ✅ Heap Dump · Allocation Tracker가 한 곳에
  ❌ debuggable 강제 → 절대 시간 신뢰 못함
  ❌ Sample 모드는 짧은 메서드를 못 잡음
  ❌ Instrumented 모드는 측정 자체가 코드를 왜곡
  ❌ release/AOT 환경의 동작은 안 보임

언제 Profiler:
  - 개발 중 핫스팟 빠르게 찾기
  - 누수 분석 (Heap Dump 비교)
  - 할당 폭주 원인 찾기
  - 단일 시나리오의 인과 추적

언제 Perfetto:
  - 시스템 레벨 트레이스 (다른 프로세스 포함)
  - SQL로 분포 추출
  - 더 가벼운 오버헤드의 정밀 캡처
  - 프로덕션 빌드에서 캡처

언제 Macrobenchmark:
  - 절대 시간의 회귀 측정
  - release 빌드 + AOT 컴파일 효과 측정
  - CI에서 자동 회귀 알림
  - cold/warm/hot 시작 측정

언제 JankStats:
  - 실 사용자 환경의 jank 분포
  - 화면별 / 사용자 집단별 비교
  - 프로덕션 대시보드
```

---

## 📌 핵심 정리

```
Profiler = "개발 중 실시간 시각화 도구"
  CPU / Memory / Energy / Network 네 트랙을 시간 정렬
  + 내장 System Trace 모드 (= mini Perfetto)

CPU 모드 선택
  Sample (Java/Kotlin Method): 핫스팟 탐색, 통계적
  Callstack Sample:            JNI 섞인 코드
  Instrumented:                짧은 메서드 정확 측정, 오버헤드 큼
  System Trace:                프레임/스레드 정렬, 시스템 레벨

Memory 분석
  Live Allocations:  객체 할당 시점·스택 (오버헤드 큼)
  Heap Dump (hprof): 두 시점 비교로 누수 추적

한계
  debuggable 강제 → 절대 시간 신뢰 X
  release/AOT 환경의 동작은 안 보임
  Sample 모드는 짧은 메서드 못 잡음 (1ms 간격)

다음 단계
  분포/회귀: Macrobenchmark (Ch6-03)
  시스템 트레이스: Perfetto (Ch6-02)
  프로덕션 분포: JankStats (Ch6-05)
```

---

## 🤔 생각해볼 문제

**Q1.** Profiler의 Sample(Java/Kotlin Method) 모드에서 어떤 메서드의 시간 비중이 0%로 나왔다. 이 메서드는 정말로 호출되지 않은 것일까? 다른 가능성 두 가지는?

**Q2.** Instrumented 모드로 측정한 한 메서드의 평균 실행 시간이 0.05ms로 나왔다. 같은 코드의 release 빌드는 0.008ms로 측정된다. 이 6배 격차는 어디서 올까?

**Q3.** Heap Dump 두 개를 비교해 MainActivity 인스턴스가 5개 잔존하는 것을 확인했다. 다음에 어떤 추적을 해야 누수의 근본 원인을 찾을 수 있나?

> 💡 **해설**
>
> **Q1.** 가능성 (a): 메서드가 너무 짧아서 1ms Sample 간격 사이에 끝났다. Sample은 1ms마다 스택을 캡처하므로 0.1ms짜리 메서드는 100번 호출돼도 우연히 한 번도 안 잡힐 수 있다. 가능성 (b): JIT 인라인됐다. ART의 OAT/JIT 컴파일은 hot한 짧은 메서드를 호출 측에 inline하는데, 그러면 스택 캡처에 그 프레임이 안 보이고 호출 측 메서드의 시간으로 합산된다. 정확한 측정이 필요하면 Instrumented 모드로 모든 enter/exit를 강제로 추적하거나, `Trace.beginSection("methodName")`을 코드에 명시 삽입한 후 System Trace로 본다. Sample은 분포가 명확한 핫스팟 탐색에만 신뢰해야지, "X가 호출되지 않았다"는 강한 결론에는 부적합하다.
>
> **Q2.** 세 축으로 분해된다. 첫째, Instrumented는 메서드 enter/exit에 trace 호출을 삽입하므로 짧은 메서드일수록 트레이스 오버헤드 비율이 압도적이다 — 0.008ms 메서드에 0.04ms 트레이스 비용이 붙으면 0.05ms로 측정된다(측정 자체가 결과를 왜곡하는 observer effect). 둘째, debuggable=true 빌드는 ART의 일부 최적화(특정 inlining, profile-guided 결정 일부)를 보수적으로 적용한다 — release+AOT는 baseline profile로 핫메서드가 미리 native 코드로 컴파일돼 호출 자체가 더 싸다. 셋째, Profiler가 켜진 동안 ART는 추가 동기화·이벤트 디스패치를 하므로 호스트 프로세스 전체가 느려진다. 결론: Instrumented의 절대값으로 출시 성능을 판단하면 안 된다. release 빌드의 회귀 측정은 Macrobenchmark로, Profiler는 "어느 메서드가 상대적으로 비중이 큰가"를 찾는 데만 쓴다.
>
> **Q3.** [1] Profiler가 자동 분석한 "Activity Leaks" 패널을 먼저 열어 GC root까지의 reference chain을 본다. 어떤 정적 필드나 살아있는 객체가 leak된 Activity를 잡고 있는지 표시된다. [2] Reference Tree에서 leak된 Activity의 incoming reference를 root까지 따라 올라가 클래스·필드 이름을 확인한다. 흔한 패턴은 static Handler → MessageQueue → Runnable 익명 클래스 → outer Activity, 또는 listener 컬렉션에 등록된 inner class가 unregister 안 된 경우, 또는 GlobalScope coroutine이 Activity context를 캡처한 경우다. [3] 같은 시나리오에 LeakCanary를 붙여 weak reference 기반 자동 추적과 교차 확인한다. LeakCanary는 GC 트리거 후 retained 객체를 자동으로 골라 라이브러리 정의 leak 패턴(Handler·CursorAdapter 등)과 매칭해 알려주므로 원인 식별 속도가 빠르다. [4] 수정 후 같은 절차를 반복해 인스턴스 수가 1로 돌아오는지(혹은 GC 후 사라지는지) 확인하는 검증 단계까지 가야 누수 fix가 완료됐다고 할 수 있다.

---

<div align="center">

**[⬅️ 이전: 비트맵과 리소스](../memory-and-battery/06-bitmap-and-resources.md)** | **[다음: Perfetto / systrace ➡️](./02-perfetto-systrace.md)**

</div>
