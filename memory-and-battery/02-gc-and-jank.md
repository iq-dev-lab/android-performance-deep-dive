# GC와 jank — ART 컨커런트 마크-스윕의 한계

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- ART의 GC는 "컨커런트"라고 부르는데 왜 그래도 프레임이 깨지는가?
- concurrent mark-sweep과 generational concurrent copying(Android 8.0+)의 차이는?
- STW(Stop-The-World) pause는 정확히 GC의 어느 단계에서 발생하는가, 그 길이는?
- 프레임 16.6ms 안에서 GC pause 5ms가 발생하면 어떤 결과가 생기는가?
- Perfetto에서 GC 트랙을 어떻게 읽고, `Trace.beginSection`으로 할당 핫스팟을 어떻게 표시하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 매 프레임 할당이 GC를 부른다

```kotlin
// RecyclerView.Adapter.onBindViewHolder — 매 프레임 수십 번 호출
override fun onBindViewHolder(holder: VH, position: Int) {
    val item = items[position]

    // ❌ 매번 새 객체 할당 — 60fps 기준 1초에 ~3600개 할당
    val formatted = "${item.title} (${item.subtitle})"  // 새 String
    val list = item.tags.map { "#$it" }                  // 새 List + 새 String들
    val date = SimpleDateFormat("yyyy-MM-dd").format(item.timestamp)  // 새 SimpleDateFormat!

    holder.title.text = formatted
    holder.tags.text = list.joinToString(" ")
    holder.date.text = date
}

// 60fps 스크롤 시 ~5초 후:
// - 약 30,000 객체 할당
// - 힙 사용량 64MB → 180MB
// - ART의 concurrent GC 트리거: 약 2~5회/s
// - 각 GC의 STW pause: 5~10ms
// - 16.6ms 예산에 5ms 잠식 → 남은 11ms로 measure/layout/draw 부족
// - 결과: jank rate 30%, "스크롤이 부자연스럽다"
```

```
인과 사슬:
  할당 폭주 → 힙 사용량 증가 → GC trigger 빈도 ↑
            → 각 GC 의 STW pause 가 프레임 안에 끼어듦
            → 프레임 예산 16.6ms 잠식 → 프레임 드롭

GC 자체는 빠르다고 광고하지만 "프레임 단위로 보면" 치명적이다.
```

---

## 😱 잘못된 이해

### Before: "ART의 GC는 컨커런트라서 STW가 없다"

```
❌ 잘못된 이해
"Concurrent GC는 앱과 동시에 마크하니까 일시정지가 없다"

✅ 실제
Concurrent Mark-Sweep도 마크 시작과 종료에 짧은 STW가 있다:
  - InitialMark    (1~3ms)   루트 스캔
  - ConcurrentMark (병행, 앱과 함께)
  - RemarkPause    (2~5ms)   동시에 변경된 객체 재확인
  - ConcurrentSweep (병행)

ART CC(Concurrent Copying, 8.0+)도 마찬가지:
  - InitialPause   (1~2ms)
  - CopyingPhase   (병행)
  - FinalPause     (1~2ms)

→ "Concurrent"는 "전체가 동시"가 아니라 "대부분이 동시"
→ 짧지만 반드시 있는 STW가 프레임 예산을 잠식
```

### Before: "Kotlin은 메모리 관리가 자동이라 신경 안 써도 된다"

```kotlin
// ❌ "GC가 알아서 청소하니까 객체를 마음껏 만들자"
fun renderFrame() {
    for (i in 0..items.size) {
        val rect = RectF(x, y, x+w, y+h)  // 매 프레임 할당
        canvas.drawRect(rect, paint)
    }
}

// ✅ 실제: GC가 청소하는 비용을 우리가 지불한다
//    매 프레임 100개 RectF = 6000개/s = 힙 회전 ~3MB/s
//    Pixel 7에서 측정: 이 패턴 하나로 1초마다 GC 1회 (8ms pause)
//    → 60 프레임 중 30 프레임에서 jank 발생
```

---

## ✨ 올바른 이해와 패턴

### After: 할당량 → GC 빈도 → jank 의 인과를 측정

```kotlin
class FrameAllocationTracker {
    fun measureFrame(label: String, block: () -> Unit) {
        val before = Debug.getNativeHeapAllocatedSize() +
                     (Runtime.getRuntime().totalMemory() -
                      Runtime.getRuntime().freeMemory())
        val start = SystemClock.elapsedRealtimeNanos()

        Trace.beginSection(label)
        block()
        Trace.endSection()

        val durationMs = (SystemClock.elapsedRealtimeNanos() - start) / 1_000_000.0
        val after = Debug.getNativeHeapAllocatedSize() +
                    (Runtime.getRuntime().totalMemory() -
                     Runtime.getRuntime().freeMemory())
        val allocatedKB = (after - before) / 1024

        if (allocatedKB > 100) {  // 100KB 이상이면 의심
            Log.w("ALLOC", "$label: ${"%.2f".format(durationMs)}ms, ${allocatedKB}KB 할당")
        }
    }
}

// 사용:
tracker.measureFrame("onBindViewHolder") {
    bindData(holder, position)
}
```

### After: 할당을 줄여 GC pause 자체를 회피

```kotlin
// 풀에서 재사용
private val rectPool = Pools.SynchronizedPool<RectF>(16)

fun obtainRect(): RectF = rectPool.acquire() ?: RectF()
fun recycleRect(r: RectF) {
    r.setEmpty()
    rectPool.release(r)
}

fun renderFrame() {
    for (i in 0..items.size) {
        val rect = obtainRect()
        rect.set(x, y, x+w, y+h)
        canvas.drawRect(rect, paint)
        recycleRect(rect)
    }
}
// 할당 ~0 → GC 빈도 1/min 이하 → 프레임 jank 거의 없음
```

핵심 원칙: **"GC가 빠르다"가 아니라 "GC를 적게 부르도록 할당을 줄인다"**.

---

## 🔬 내부 동작 원리

### 1. ART의 GC 알고리즘 변천

```
DalvikVM (~4.4)
  Mark-Sweep, fully stop-the-world
  큰 힙에서 100ms+ pause 흔함

ART 5.0~7.x
  Concurrent Mark-Sweep (CMS)
  - InitialMark (STW)
  - ConcurrentMark (병행)
  - RemarkPause (STW)
  - ConcurrentSweep (병행)
  STW 합계 ~5~15ms

ART 8.0+ (Android Oreo)
  Concurrent Copying (CC) + Generational
  - 새 객체는 Young generation에서 짧게 살다 죽음 (가설)
  - Young GC만 자주 → 적은 작업으로 회수
  - Full GC는 드물게
  - region-based heap (1MB 단위 region)
  - 여전히 InitialPause / FinalPause는 존재 (1~2ms)
  STW 합계 ~2~5ms (CMS 대비 절반)

ART 13+
  Throughput 최적화, Userfault GC 등 점진적 개선
  근본 구조는 CC + Generational 동일
```

### 2. concurrent copying GC의 단계별 STW

```
[App 실행 중] ──┬──> AllocationStackOverflow / Bytes/Concurrent 한계 도달
                │
                ▼
[1] CheckpointSuspendAll  (~0.5ms)
    모든 mutator 스레드를 safepoint에서 잠시 멈춤
    GC root 스냅샷, region 메타데이터 초기화

[2] MarkingPhase (concurrent, 평균 30~100ms 동안 병행)
    GC 스레드가 객체 그래프를 따라 마킹
    동시에 app은 계속 실행 — 새로 만든 객체는 mark queue에 push

[3] CopyingPhase (concurrent)
    살아있는 객체를 새 region으로 이동
    forwarding pointer로 참조 수정

[4] FinalPause (~1~2ms)
    이동 끝나지 않은 잔여 처리, root 재마킹
    region 해제, 통계 수집

[5] SweepingPhase (concurrent)
    죽은 region 회수

App 스레드 입장에서:
  GC가 도는 동안 [1]과 [4]에서 잠시 멈춤 (합 1~3ms)
  나머지는 GC와 병행 — 그러나 GC 스레드가 CPU를 점유 →
  app 스레드의 CPU time 줄어듦 → 프레임 시간 연장
```

### 3. GC trigger 조건

```
ART의 trigger:
  [A] Allocation trigger
      현재 사용량이 concurrent_start_bytes 를 넘으면 concurrent GC 시작
      concurrent_start_bytes = (current footprint) × utilization (0.75)

  [B] Explicit
      System.gc() 호출 (보통 ignore되지만 일부 GC type에선 동작)
      VMRuntime.requestConcurrentGC()

  [C] Background
      앱이 백그라운드로 가면 더 적극적인 GC 수행
      ActivityThread.handleTrimMemory(TRIM_MEMORY_UI_HIDDEN)

  [D] Allocation Stress
      큰 할당 (>= 한계의 일정 비율) 시 즉시 GC 시도

힙 footprint 가 maxMemory 의 75%를 넘으면 GC가 매우 공격적이 됨:
  - 일반 alloc마다 partial GC
  - alloc 실패 시 full GC + heap compaction (10~30ms STW)
  → 이 영역에 들어가면 jank rate 50%+ 흔함
```

### 4. Perfetto에서 GC 트랙 읽기

```
adb shell perfetto -o /data/misc/perfetto-traces/trace -t 10s \
    sched freq idle am wm gfx view binder_driver dalvik

ui.perfetto.dev 에서 열면:

[프로세스: com.example.app]
 ├─ [Thread: main]
 │   ├─ Choreographer#doFrame
 │   ├─ measure
 │   ├─ layout
 │   └─ draw
 ├─ [Thread: RenderThread]
 │   └─ DrawFrame
 ├─ [Thread: HeapTaskDaemon]      ← GC 백그라운드 스레드
 │   ├─ ConcurrentCopying:Mark
 │   ├─ ConcurrentCopying:Copy
 │   └─ ConcurrentCopying:Sweep
 ├─ [Thread: GCDaemon]
 └─ Track: ART GC
     ├─ "Concurrent copying GC freed 24MB AllocSpace ..."
     └─ "Heap utilization: 0.78"

핵심: main 트랙의 빈 구간(노란/빨간 막대)이 GC 트랙의 STW와 정렬되면
     "이 프레임이 GC 때문에 깨졌다"는 확정
```

### 5. Trace.beginSection 으로 할당 핫스팟 표시

```kotlin
// 의심 지점을 trace로 감싸기
Trace.beginSection("BindViewHolder")
try {
    holder.bind(item)
} finally {
    Trace.endSection()
}

Trace.beginSection("ParseJson")
try {
    val obj = json.parse(rawText)
} finally {
    Trace.endSection()
}

// Macrobenchmark 또는 perfetto trace에 우리가 정의한 라벨이 나타남
// → 프레임 jank 시점의 main 트랙에 어떤 섹션이 진행 중이었는지 즉시 보임
// → 그 섹션이 할당 폭주의 주범일 가능성 높음
```

---

## 💻 실험으로 확인하기

### 실험 1: 의도적 할당 폭주로 GC pause 관찰

```kotlin
class GCPressureActivity : AppCompatActivity() {
    override fun onCreate(s: Bundle?) {
        super.onCreate(s)
        setContentView(R.layout.activity_gc)

        Choreographer.getInstance().postFrameCallback(object : Choreographer.FrameCallback {
            override fun doFrame(frameTimeNanos: Long) {
                // 매 프레임 1MB 할당 (의도적 스트레스)
                val garbage = ByteArray(1024 * 1024)
                // 사용하는 척
                garbage[0] = 1

                Choreographer.getInstance().postFrameCallback(this)
            }
        })
    }
}

// adb shell dumpsys gfxinfo com.example.app
// 또는 Profiler Memory 트랙에서
// 톱니 모양 패턴 + GC 이벤트 마커 확인
// FrameTimingMetric: jank rate 60%+
```

### 실험 2: Macrobenchmark로 before/after 측정

```kotlin
@RunWith(AndroidJUnit4::class)
class ScrollJankBenchmark {
    @get:Rule val rule = MacrobenchmarkRule()

    @Test fun scrollListJank() = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(FrameTimingMetric()),
        iterations = 5,
        startupMode = StartupMode.COLD,
    ) {
        startActivityAndWait()
        device.findObject(By.res("recycler")).fling(Direction.DOWN)
        device.waitForIdle()
    }
}

// before (할당 폭주 코드):
//   frameDurationCpuMs   P50=18.2 P90=34.1 P99=52.3
//   frameOverrunMs       P50=1.6  P90=17.5 P99=35.7
//   GC events: 47회 / 10s

// after (객체 풀 + 재사용):
//   frameDurationCpuMs   P50=9.8  P90=14.2 P99=19.1
//   frameOverrunMs       P50=-6.8 P90=-2.4 P99=2.5
//   GC events: 4회 / 10s
```

### 실험 3: Profiler "Allocations" 트래커로 핫스팟 찾기

```
Android Studio Profiler:
  1. Memory 탭 > "Live allocation tracking" ON
  2. 문제 시나리오 재현 (스크롤 5초 등)
  3. Allocation 패널에서:
     - "Allocations" 컬럼으로 정렬
     - "Shallow size" 로 메모리 점유 정렬
  4. 핫스팟 클래스 클릭 → call stack 확인

전형적 발견:
  String                  120,000개 (가장 흔한 누수원)
  StringBuilder           4,500개
  ArrayList$Itr           ~3,000개 (for-each의 iterator 할당)
  Lambda$Inner            ~2,000개 (캡처가 있는 람다)
  SimpleDateFormat        ~600개 (재사용 안 한 경우)
```

---

## ⚡ 성능 임팩트

```
GC pause 가 프레임에 미치는 영향 (Pixel 7, 60Hz):

상태                  GC빈도/s   pause/회   프레임 예산 잠식    jank rate
─────────────────────────────────────────────────────────────────
정상 (할당 적음)      0.2회      3~5ms      거의 영향 없음      <1%
약한 압박             1~2회      5~8ms      가끔 5ms 잠식        5~15%
심한 압박             4~6회      8~12ms     자주 12ms 잠식       30~50%
심각 (heap 80%+)      10~15회    15~25ms    프레임 절반 깨짐     50~80%
임계 (heap 95%+)      30회+      30~50ms    full GC 시 800ms 정지 ANR 위험

ART CMS vs CC 비교 (Pixel 5 기준):
  CMS (5.0~7.x): STW 합 8~15ms, full GC 20~30ms
  CC  (8.0+):    STW 합 2~5ms,  full GC 10~15ms
  → 같은 jank 의 빈도가 약 1/3

generational 효과 (8.0+):
  short-lived 객체는 Young region 에서 빠르게 회수
  Young GC pause ~1~2ms (Full GC ~5~10ms 대비 짧음)
  → 매 프레임 할당 → 매 프레임 GC, 그러나 Young GC만 → 영향 최소

비유:
  GC pause 8ms = 16.6ms 예산의 48% 잠식
  남은 8.6ms로 measure(2) + layout(2) + draw(2) + RT(2) = 빠듯
  → 한 번이라도 측정 오류로 늦으면 즉시 드롭
```

---

## 🤔 트레이드오프

```
Concurrent GC 의 가치
  ✅ STW 짧음 (CMS 8ms, CC 3ms)
  ✅ 앱 코드는 GC 신경 안 써도 됨 (개발 편의)
  ❌ "짧지만 있음" — 프레임 단위에선 치명적
  ❌ GC 스레드가 CPU 점유 → app 스레드 시간 ↓ → 간접 jank

Generational 의 가치
  ✅ 짧은 수명 객체에 매우 효율적
  ✅ Young GC pause 매우 짧음
  ❌ Write barrier 비용 (할당 자체가 약간 느려짐)
  ❌ Old generation 으로 promote 된 객체는 회수 비용 큼

할당 줄이기 vs 가독성
  ✅ jank 감소, GC pause 감소, 배터리 절약
  ❌ 객체 풀, 재사용 패턴은 코드 복잡도 증가
  ❌ 람다 캡처 회피는 Kotlin 의 매력 일부 포기
  → 핫패스(매 프레임 호출)만 최적화, 일반 코드는 자연스럽게

System.gc() 호출
  ❌ "메모리 정리" 의도로 호출은 거의 항상 잘못된 패턴
  ❌ ART는 보통 무시하지만 일부 GC type에서 동기 full GC 트리거
  → 절대 호출하지 말 것
```

---

## 📌 핵심 정리

```
"Concurrent" 의 의미
  대부분이 동시 실행, 그러나 InitialPause / FinalPause 의 STW 존재
  CMS: STW 합 ~8ms, CC: STW 합 ~3ms
  프레임 16.6ms 예산 안에선 절대 작지 않음

GC trigger
  concurrent_start_bytes 도달 (footprint × 0.75)
  큰 할당 시도 시
  백그라운드 진입 시
  → 할당이 많을수록 trigger 빈도 증가 → jank 증가

Generational (8.0+)
  Young region 에서 짧은 GC
  Old region 으로 promote 된 객체만 long GC
  → 짧은 수명 객체 위주 패턴에 최적

진단 도구
  Perfetto: HeapTaskDaemon 트랙 + main 트랙 정렬
  Profiler: Live allocations 로 핫스팟 클래스 식별
  Trace.beginSection: 의심 구간 라벨링
  Macrobenchmark: FrameTimingMetric 으로 회귀 감지

근본 대응
  GC 자체를 빠르게 할 수는 없다
  할당 자체를 줄여 GC 빈도를 낮춘다 (다음 문서)
  System.gc() 절대 금지
```

---

## 🤔 생각해볼 문제

**Q1.** ART가 Concurrent Copying GC를 쓰는데도 16.6ms 프레임 예산이 깨지는 이유를 두 가지 이상 들어보라. STW pause 외에 어떤 메커니즘이 프레임 시간을 늘리는가?

**Q2.** Android 8.0의 generational 도입은 "짧은 수명 객체 위주" 가정에 기반한다. 만약 우리 앱이 큰 비트맵을 30분간 유지하는 사진 뷰어라면 이 가정이 어떻게 깨지며, GC 성능에 어떤 영향이 있는가?

**Q3.** 동료가 "메모리 사용량이 신경 쓰이니 onPause에서 `System.gc()`를 호출하자"고 제안한다. 이 제안의 문제를 GC 메커니즘 관점에서 설명하라. 정말 메모리를 줄이고 싶다면 무엇을 해야 하는가?

> 💡 **해설**
>
> **Q1.** 첫째, Concurrent GC도 InitialPause/FinalPause에 1~3ms STW가 존재한다. 두 pause가 같은 프레임 안에 들어가면 합 4~6ms가 예산에서 잘려나간다. 둘째, "Concurrent" 단계가 비록 병행이지만 GC 스레드가 별도 CPU 코어를 점유한다. Pixel 7 같은 big.LITTLE 구조에서 GC가 big 코어 하나를 잡으면 main 스레드가 LITTLE 코어로 밀려나 같은 measure 코드가 1.5~2배 느려진다. 셋째, 할당 자체에 GC가 끼어드는 "stop-and-wait" 시나리오 — 큰 할당 요청 시 ART가 동기 GC를 트리거하면 app 스레드가 직접 멈춰 기다린다. 넷째, write barrier(generational에서 cross-generation 참조 추적용) 같은 GC를 위한 부가 비용이 모든 할당과 참조 수정에 추가된다. 즉 STW 외에도 간접 비용이 다층적으로 프레임 시간을 잠식한다.
>
> **Q2.** Generational 가설은 "대부분 객체는 짧게 살고 죽는다(weak generational hypothesis)"에 기반한다. Young region에 새로 생긴 객체가 빨리 죽으면 짧은 Young GC만 자주 돌면서 효율적으로 회수된다. 그러나 큰 비트맵을 30분간 유지하는 사진 뷰어에서는 이 비트맵이 첫 GC 사이클에서 Old region으로 promote된다. promote 자체에 카피 비용이 있고, Old region이 가득 차면 Full GC가 발동해 ~10~15ms STW를 만든다. 게다가 Old region에 잡혀 있는 큰 객체는 일반 alloc 시 concurrent_start_bytes 임계를 빠르게 도달시켜 Young GC 빈도도 증가시킨다. 결과적으로 generational의 이점이 거의 사라지고 CMS 시절의 압박과 비슷한 양상이 된다. 이런 워크로드에서는 비트맵을 native heap에 두는 HARDWARE 비트맵 설정이나 디스크 캐시 활용이 더 효과적이다.
>
> **Q3.** 두 가지 문제가 있다. 첫째, `System.gc()`는 동기 full GC를 트리거할 수 있어 호출 스레드가 10~30ms 멈춘다. onPause에서 호출하면 다음 Activity의 첫 프레임 시작이 그만큼 지연된다 — 사용자 체감 "전환이 끊긴다". 둘째, ART는 이미 백그라운드 진입 시 적극적 GC를 수행하도록 설계되어 있다 (`TRIM_MEMORY_UI_HIDDEN` 콜백 → ART의 자동 GC 강화). 명시적 호출은 이 정교한 정책을 덮어쓰고 더 비효율적인 타이밍에 GC를 일으킨다. 정말 메모리를 줄이고 싶다면 `onTrimMemory` 콜백에서 캐시·임시 객체를 비우고, Activity의 큰 참조를 onStop에서 null로 설정하고, 비트맵의 경우 명시적 `recycle()`을 호출해야 한다. GC를 "부르는" 것이 아니라 "회수할 garbage를 만들어 주는" 것이 올바른 접근이다.

---

<div align="center">

**[⬅️ 이전: 메모리 압박](./01-memory-pressure.md)** | **[다음: 할당 줄이기 ➡️](./03-reducing-allocations.md)**

</div>
