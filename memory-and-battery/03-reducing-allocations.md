# 할당 줄이기 — 풀, 재사용, 박싱 제거

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `android.util.Pools.SynchronizedPool` 같은 객체 풀은 언제 의미가 있고 언제 오버엔지니어링인가?
- `Map<Int, Int>` 대신 `SparseIntArray`를 써야 하는 이유는 박싱 비용 외에 무엇이 있는가?
- Kotlin의 `inline class` (=`@JvmInline value class`)가 박싱을 회피하는 정확한 메커니즘은?
- 람다가 외부 변수를 캡처할 때 어떤 할당이 일어나는가, 어떻게 피하는가?
- `sequence`와 `Iterable.map` 체이닝은 메모리 관점에서 정확히 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: "코드는 깔끔한데 GC가 폭주한다"

```kotlin
// 흔한 RecyclerView Adapter — 매 onBind마다 할당이 숨어있다
override fun onBindViewHolder(holder: VH, position: Int) {
    val item = items[position]

    // [1] 람다 캡처 → Function 객체 + 캡처 변수 보관 인스턴스
    holder.itemView.setOnClickListener {
        onItemClick(item)
    }

    // [2] 컬렉션 박싱 → Integer 객체 다수
    val priceMap: Map<Int, Int> = mapOf(0 to 100, 1 to 200)

    // [3] 체이닝 람다 → 중간 List + 람다 객체들
    val tags = item.tagIds
        .map { tagsCache[it] }
        .filter { it != null }
        .joinToString(", ")

    // [4] 문자열 연결 → StringBuilder + char[] 여러 번
    holder.title.text = "${item.title} (${item.subtitle}) — ${item.timestamp}"

    // [5] 매번 새 SimpleDateFormat → 거대한 내부 자료구조
    val date = SimpleDateFormat("yyyy-MM-dd").format(item.timestamp)
}

// 60fps 스크롤 시 onBind가 ~100회/s 호출 →
// 분당 약 24,000~30,000개의 객체 할당
// 힙 사용량 톱니 패턴 64MB → 180MB → GC → 64MB → ...
```

이 코드는 어디서도 "메모리를 낭비한다"고 명시하지 않는다. 그러나 측정하면 매 프레임 ~200KB가 할당되고 있다. 보이지 않는 할당이 GC를 부른다.

---

## 😱 잘못된 이해

### Before: "객체 풀은 옛날 자바 트릭, 이제 GC가 빠르니 필요 없다"

```kotlin
// ❌ "Kotlin이 알아서 최적화하니까 그냥 자연스럽게 쓰자"
fun drawFrame(rects: List<Bounds>) {
    rects.forEach { b ->
        canvas.drawRect(RectF(b.l, b.t, b.r, b.b), paint)
    }
}

// ✅ 실제: 매 프레임 N개의 RectF 할당 → 60fps × 100개 = 6000/s
//    → ART CC 라도 1초마다 Young GC, 5초마다 사용량 폭증
//    → 객체 풀은 "옛 트릭"이 아니라 "프레임 핫패스의 필수"
```

### Before: "박싱은 미세 최적화, 측정해도 차이 없다"

```kotlin
// ❌ 자주 듣는 말
// "Int 박싱 한두 번 가지고 성능 얘기하는 건 과해"

// ✅ 실제: Adapter, scroll callback, sensor listener 같은 핫패스에선
//    한 호출당 박싱 10개 × 초당 1000회 = 10,000개 Integer 할당
//    SparseIntArray vs HashMap<Int,Int> 메모리 측정:
//      엔트리 10,000개 기준
//      SparseIntArray: ~80KB (int[] 2개)
//      HashMap<Int,Int>: ~640KB (Integer × 20,000 + Node 객체들)
//    → 8배 차이, 그리고 캐시 친화성에서도 압도적
```

---

## ✨ 올바른 이해와 패턴

### After: 핫패스만 최적화, 그 외엔 자연스럽게

```kotlin
// 핫패스 식별: Choreographer 콜백, onBind, sensor, draw, gesture
// 콜드패스 식별: onCreate, 사용자 명시적 액션의 1회성 처리

// 핫패스 — 풀과 재사용
class FrameRenderer {
    private val rectPool = Pools.SimplePool<RectF>(32)
    private val sb = StringBuilder(128)

    fun drawFrame(items: List<Bounds>) {
        sb.setLength(0)
        for (i in items.indices) {  // forEach 아닌 indexed for
            val b = items[i]
            val r = rectPool.acquire() ?: RectF()
            r.set(b.l, b.t, b.r, b.b)
            canvas.drawRect(r, paint)
            rectPool.release(r)
        }
    }
}

// 콜드패스 — 가독성 우선
class SettingsScreen {
    fun applyTheme(themes: List<Theme>) {
        themes.filter { it.isDark }
              .map { it.copy(adjusted = true) }
              .forEach { applyOne(it) }
        // 사용자 1회 액션 → 할당 좀 있어도 OK
    }
}
```

### After: 박싱 제거를 데이터 구조로 표현

```kotlin
// Int → Int 매핑
val counts = SparseIntArray()              // 박싱 없음
counts.put(itemId, counts.get(itemId, 0) + 1)

// 대신 안 좋은 패턴:
// val counts = mutableMapOf<Int, Int>()    // 매 키, 값 박싱

// Int → Object
val views = SparseArray<View>()            // 키만 박싱 없음

// Long → Object
val sessions = LongSparseArray<Session>()

// Boolean 플래그 묶음
val flags = SparseBooleanArray()
```

### After: 캡처 없는 람다 / 재사용 가능한 콜백

```kotlin
// ❌ 캡처 람다 → 매 onBind마다 새 Function1 인스턴스 + Item 참조
holder.itemView.setOnClickListener {
    onItemClick(item)
}

// ✅ 위치를 ViewHolder가 알고 있고, 핸들러는 ViewHolder가 보유
class VH(view: View) : RecyclerView.ViewHolder(view) {
    private var currentItem: Item? = null
    init {
        // 한 번만 할당 — 매 bind마다 새로 만들지 않음
        view.setOnClickListener {
            currentItem?.let { onItemClick(it) }
        }
    }
    fun bind(item: Item) {
        currentItem = item
        // ...
    }
}
```

---

## 🔬 내부 동작 원리

### 1. android.util.Pools 의 구현

```java
// 단순화된 구조
public static class SimplePool<T> implements Pool<T> {
    private final Object[] mPool;
    private int mPoolSize;

    public SimplePool(int maxPoolSize) {
        mPool = new Object[maxPoolSize];
    }

    @Override public T acquire() {
        if (mPoolSize > 0) {
            T instance = (T) mPool[--mPoolSize];
            mPool[mPoolSize] = null;
            return instance;
        }
        return null;  // 없으면 호출자가 new
    }

    @Override public boolean release(T instance) {
        if (mPoolSize < mPool.length) {
            mPool[mPoolSize++] = instance;
            return true;
        }
        return false;  // 풀이 가득 → GC에 맡김
    }
}

// SynchronizedPool: 위에 synchronized 추가
// SimplePool: 단일 스레드 전용 — 메인 스레드에서만 쓰면 이게 낫다
```

활용 예 (프레임워크 내부):

```
MotionEvent.obtain()      → MotionEvent 풀에서 재사용
Message.obtain()          → Looper Message 풀
Bundle 의 일부 내부 객체
RecyclerView.RecycledViewPool → ViewHolder 재사용의 본체
```

### 2. SparseIntArray vs HashMap<Int,Int>

```java
// SparseIntArray (단순화)
public class SparseIntArray {
    private int[] mKeys;
    private int[] mValues;
    private int mSize;
    // 키는 정렬된 상태로 유지 → binary search 로 lookup
    // 메모리: int[N] 2개 = 8 * N bytes (대략)
}

// HashMap<Integer,Integer>
//   Integer key   - 16 bytes (헤더 12 + int 4)
//   Integer value - 16 bytes
//   Node          - 32 bytes (next, hash, key ref, value ref)
//   table 배열     - 평균 2N entry (load factor 0.75)
// 메모리: ~64 bytes per entry → SparseIntArray의 8배

성능:
  SparseIntArray.get  - O(log N), 캐시 친화적 (배열 1개 순회)
  HashMap.get         - O(1) 이상적, 캐시 미스 다발 (Node 흩어짐)
  실측: N=1000, lookup 100만 회
    SparseIntArray: ~12ms
    HashMap        : ~28ms (박싱 비용 포함)
```

### 3. Kotlin inline class (value class)의 박싱

```kotlin
@JvmInline
value class UserId(val value: Long)

fun isValid(id: UserId): Boolean { return id.value > 0 }

// 컴파일러가 다음과 같이 변환:
//   fun isValid_HashCode_impl(id: long): Boolean { return id > 0 }
//   → JVM 입장에선 그냥 long 파라미터 — 박싱 없음

// 그러나 다음 경우엔 박싱이 발생:
val ids: List<UserId> = listOf(UserId(1), UserId(2))
// → List<UserId> 는 List<Object> 로 erasure → UserId 박싱
val nullable: UserId? = UserId(1)
// → Nullable → 박싱 필요
val asAny: Any = UserId(1)
// → upcasting → 박싱 필요

// 즉 inline class는
// "단순 함수 파라미터/반환값" 에서만 박싱이 없다
// 컬렉션, nullable, Any로의 cast에선 일반 객체와 동일
```

### 4. 람다 캡처의 할당

```kotlin
// 캡처 없는 람다 — 싱글톤
val callback: () -> Unit = { Log.d("X", "hi") }
// → 컴파일 시 정적 인스턴스 1개 생성, 매 호출에서 재사용

// 외부 변수 캡처 — 매번 새 객체
fun outer(name: String) {
    val callback: () -> Unit = { Log.d("X", name) }
    // → 매 outer 호출마다 새 Function0 인스턴스
    //   필드 "name" 을 갖는 클래스로 컴파일됨
}

// suspend 람다, 클로저는 더 복잡 — Continuation도 함께 할당

// inline 함수 + crossinline 없는 lambda
inline fun forEachItem(action: (Int) -> Unit) {
    for (i in 0..10) action(i)
}
// → 호출 site에 인라인됨, 람다 객체 할당 없음
// → 핫패스의 람다는 inline 으로 감싸면 0 할당
```

### 5. Sequence vs Iterable.map 체이닝

```kotlin
// Iterable - eager, 단계마다 새 List 생성
items.map { it * 2 }       // → 새 ArrayList (size N)
     .filter { it > 100 }  // → 새 ArrayList
     .take(5)              // → 새 ArrayList (size 5)
// 총 3개 ArrayList + N개 람다 캡처

// Sequence - lazy, 한 요소가 끝까지 흐름
items.asSequence()
     .map { it * 2 }
     .filter { it > 100 }
     .take(5)
     .toList()  // 마지막에만 1개 ArrayList (size 5)
// 1개 ArrayList만 — 그러나 매 단계에 람다 캡처는 동일

// 그러나 sequence는 fixed cost가 있음:
//   SequenceBuilder + Iterator 할당
//   매 요소마다 hasNext()/next() 호출 오버헤드
// 결론:
//   N >= 1000 이고 중간 단계가 많으면 sequence 이득
//   N < 100 이면 그냥 indexed for-loop 가 가장 빠르고 0 할당
```

---

## 💻 실험으로 확인하기

### 실험 1: Profiler "Live Allocations" 로 핫스팟 식별

```
Android Studio Profiler:
  1. Memory 탭 > Allocations > "Record" 시작
  2. 문제 시나리오 재현 (스크롤 5초)
  3. Stop → 결과 확인
  4. "Count" 컬럼으로 정렬 — 가장 많이 할당된 클래스
  5. 클래스 클릭 → call stack 확인

전형적 결과:
  java.lang.String           34,521  (포맷팅 / concat)
  kotlin.jvm.functions.Function1  12,043  (람다)
  java.util.ArrayList         5,820  (map/filter 체이닝)
  java.lang.Integer           4,932  (박싱)
  android.graphics.RectF      1,200  (그래픽 객체 — 풀로 해결 가능)
```

### 실험 2: SparseIntArray vs HashMap 마이크로벤치

```kotlin
@RunWith(AndroidJUnit4::class)
class IntMapBenchmark {
    @get:Rule val rule = BenchmarkRule()

    @Test fun sparseGet() {
        val arr = SparseIntArray()
        repeat(10_000) { arr.put(it, it * 2) }
        rule.measureRepeated {
            var sum = 0
            for (i in 0..9_999) sum += arr.get(i)
        }
    }

    @Test fun hashMapGet() {
        val map = HashMap<Int, Int>(20_000)
        repeat(10_000) { map[it] = it * 2 }
        rule.measureRepeated {
            var sum = 0
            for (i in 0..9_999) sum += map[i] ?: 0
        }
    }
}

// 결과 (Pixel 7):
// sparseGet  : median 142 us
// hashMapGet : median 287 us
// → ~2배 차이 (lookup만), 메모리는 ~8배 차이
```

### 실험 3: Trace.beginSection 으로 할당 구간 라벨링

```kotlin
override fun onBindViewHolder(holder: VH, position: Int) {
    Trace.beginSection("bind:$position")
    try {
        bindData(holder, items[position])
    } finally {
        Trace.endSection()
    }
}

// Perfetto trace에서:
// main 트랙에 "bind:0", "bind:1" ... 섹션들이 나타남
// HeapTaskDaemon 트랙의 GC 이벤트와 정렬 보기
// → 어느 onBind 직후 GC가 발생했는지 시각적으로 확인 가능
```

---

## ⚡ 성능 임팩트

```
실측: RecyclerView 1000 아이템 스크롤 5초 (Pixel 7)

[Before — 자연스러운 Kotlin 코드]
  할당 총량      48 MB / 5s
  Object 수      ~320,000
  GC events      24회 (Young 21 + Full 3)
  GC pause 합   ~98 ms
  frame P50      14.2 ms
  frame P99      38.7 ms
  jank rate      28%

[After — 핫패스 최적화]
  할당 총량      4.1 MB / 5s     (12배 감소)
  Object 수      ~24,000          (13배 감소)
  GC events      3회 (Young만)    (8배 감소)
  GC pause 합   ~9 ms            (10배 감소)
  frame P50      8.4 ms           (40% 단축)
  frame P99      14.8 ms          (60% 단축)
  jank rate      1.2%             (23배 감소)

개별 최적화의 기여:
  ViewHolder 클릭 리스너 init에 한 번만 설치  : -1.8M 할당
  SimpleDateFormat 인스턴스 재사용             : -0.9M 할당
  StringBuilder 재사용 + sb.setLength(0)       : -2.1M 할당
  SparseIntArray로 priceMap 교체               : -3.4M 할당
  forEach → indexed for                         : -0.4M 할당 (매 호출 1 iterator)
  map/filter 체이닝 → 단일 루프                : -1.2M 할당

→ 어느 하나만으로는 미미하지만 핫패스의 모든 할당이 누적되면 GC 빈도가 결정됨
```

---

## 🤔 트레이드오프

```
객체 풀
  ✅ 매 프레임 호출되는 핫패스에서 압도적
  ✅ MotionEvent, Message, RectF 등은 프레임워크가 이미 풀 사용
  ❌ 풀 관리 코드 복잡도
  ❌ 잘못 쓰면 leak (release 안 하면 풀 빈 채로 GC만 더 부담)
  ❌ 멀티스레드 풀은 lock 비용 — 단일 스레드 풀 권장

박싱 회피 (SparseArray 계열)
  ✅ 메모리 절반 이하, 캐시 친화적
  ✅ 박싱 객체 GC 압박 제거
  ❌ N이 매우 크면 binary search가 HashMap 보다 느림 (~10,000+)
  ❌ Kotlin 친화 API 부족 (operator []= 없음)
  → 작은~중간 크기 Int-key map은 무조건 SparseIntArray

inline class
  ✅ 단순 함수 호출에서 박싱 0
  ✅ 타입 안전성 향상
  ❌ List, Set, nullable 등에서는 박싱
  ❌ 디버깅 가독성 약간 떨어짐
  → 도메인 ID, 단위(unit) 표현에 적합

람다 캡처 회피
  ✅ 핫패스에서 할당 직접 감소
  ❌ 코드 패턴이 강제됨 (멤버 변수 사용, init 블록)
  ❌ 가독성 trade
  → Adapter onBind 같은 곳에선 필수, 일반 코드에선 무리하지 말 것

Sequence vs Iterable
  ✅ 큰 컬렉션 + 다단계 체이닝에서 sequence 이득
  ❌ 작은 컬렉션에선 fixed cost로 오히려 손해
  → 가장 좋은 건 둘 다 아니고 indexed for-loop (0 할당)
```

---

## 📌 핵심 정리

```
핫패스만 최적화하라
  Choreographer 콜백, onBind, draw, sensor, gesture
  콜드패스는 가독성 우선
  → 80/20 규칙

객체 풀의 표준 도구
  android.util.Pools.SimplePool (단일 스레드)
  android.util.Pools.SynchronizedPool (멀티 스레드)
  MotionEvent.obtain, Message.obtain — 프레임워크 풀 활용
  RecyclerView.RecycledViewPool — 뷰 자체의 풀

박싱 제거의 표준 도구
  SparseIntArray  (Int → int)
  SparseArray<T>  (Int → T)
  SparseBooleanArray (Int → boolean)
  LongSparseArray<T> (Long → T)

람다 / 클로저 비용
  캡처 없는 람다는 싱글톤 — 비용 0
  외부 변수 캡처 → 매 호출 새 Function 객체
  inline 함수는 람다 객체 자체 인라인 → 0
  핫패스의 람다는 inline / 캡처 제거 / 재사용 가능 핸들러로

문자열 / 컬렉션
  StringBuilder 재사용 + setLength(0)
  SimpleDateFormat / NumberFormat 은 비싼 객체 — 반드시 재사용
  매 프레임의 map/filter 체이닝은 단일 indexed for로 변환
```

---

## 🤔 생각해볼 문제

**Q1.** `RecyclerView.RecycledViewPool`은 객체 풀의 대표적 예시다. 이 풀이 왜 ViewHolder를 "스코프 사이"에서도 공유 가능하게 설계되었는가? 단일 RecyclerView 내부 풀이었다면 어떤 시나리오에서 불리한가?

**Q2.** `@JvmInline value class UserId(val value: Long)` 를 `List<UserId>` 에 넣으면 박싱이 발생한다. 그렇다면 inline class를 도입한 의미는 무엇인가? 어느 사용 패턴에서 진짜 이득을 보는지 구체적으로 설명하라.

**Q3.** "매 onBind에서 람다를 등록하는 패턴"이 핫패스에서 문제가 되는 이유를 캡처와 컴파일러 변환의 관점에서 설명하라. ViewHolder의 init 블록에 한 번만 등록하는 패턴은 왜 0 할당을 달성할 수 있는가?

> 💡 **해설**
>
> **Q1.** `RecycledViewPool`은 같은 viewType의 ViewHolder를 여러 RecyclerView가 공유할 수 있도록 의도적으로 설계되었다. 예를 들어 ViewPager2 + RecyclerView 탭 구조에서 각 탭의 RecyclerView가 동일한 아이템 레이아웃을 쓴다면, 탭 전환 시 이전 탭에서 쓰던 ViewHolder를 다음 탭이 즉시 재사용할 수 있어 onCreateViewHolder의 inflate 비용(~3~10ms per 뷰)을 회피한다. 만약 풀이 RecyclerView 내부였다면 탭 전환마다 새 ViewHolder를 inflate해야 하고, 첫 스크롤 프레임에 측정·레이아웃 비용이 몰려 명확한 jank가 발생한다. 또한 메모리 측면에서도 동일 레이아웃의 ViewHolder가 두 곳에 따로 존재해 낭비된다. 공유 풀은 "여러 컴포넌트가 같은 타입을 다룬다면 객체 재활용 범위도 그만큼 넓혀라"는 일반화된 원칙의 사례다.
>
> **Q2.** inline class의 진짜 이득은 "단순 값을 자주 주고받는 함수 시그니처"에서 나온다. 예를 들어 `fun process(id: UserId, sessionId: SessionId): Result` 같은 함수는 컴파일 시 `fun process_impl(id: long, sessionId: long): Result`로 변환되어 JVM 입장에선 그냥 두 개의 long 파라미터다. 박싱이 없고 일반 long과 동일한 성능이면서 타입 시스템에서는 UserId와 SessionId를 완전히 구분해준다 — 인자 순서 실수를 컴파일 타임에 잡는다. 그러나 `List<UserId>`, `UserId?`, `Any`로 캐스팅하는 순간 박싱이 일어나므로 컬렉션에 담거나 nullable을 자주 쓰면 일반 data class와 비용 차이가 사라진다. 핵심 이득은 "함수 경계에서의 zero-cost type safety"이며, 데이터 보관은 일반 클래스와 다를 게 없다는 점을 이해하고 써야 한다.
>
> **Q3.** Kotlin 람다는 외부 변수를 캡처하지 않으면 컴파일 시 싱글톤 인스턴스로 변환되지만, 외부 변수를 캡처하면 매 호출마다 그 변수를 필드로 갖는 `Function1` 객체가 새로 생성된다. `holder.setOnClickListener { onItemClick(item) }` 코드는 `item` 참조와 `this`(`onItemClick`을 찾기 위해) 두 가지를 캡처하므로, 매 onBind마다 약 32바이트짜리 Function 객체가 할당된다. 60fps 스크롤에서 ~100회/s 호출 = ~3KB/s = 분당 ~180KB 할당으로 자체로는 작지만, 다른 할당과 합쳐져 GC 빈도를 결정한다. ViewHolder init에서 한 번만 리스너를 등록하고 `currentItem` 필드를 통해 데이터에 접근하면, 람다는 ViewHolder 생성 시 한 번만 만들어지고 그 후 bind에서는 필드 값만 갱신된다 — 즉 할당 0. 이는 "캡처 객체의 라이프사이클을 람다 등록과 동기화하라"는 더 일반적인 원칙의 적용이다.

---

<div align="center">

**[⬅️ 이전: GC와 jank](./02-gc-and-jank.md)** | **[다음: 메모리 누수 ➡️](./04-memory-leaks.md)**

</div>
