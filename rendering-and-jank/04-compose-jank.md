# Compose jank — 과한 리컴포지션과 안정성

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Compose 의 jank 는 어디서 발생하는가? View 시스템과 다른 어떤 원인이 있는가?
- "불안정 파라미터(unstable)" 가 정확히 무엇이며, 왜 리컴포지션을 폭주시키는가?
- `@Stable` / `@Immutable` 어노테이션의 효과는 무엇이고, 거짓으로 붙이면 어떤 일이 일어나나?
- `derivedStateOf` 와 `remember(key)` 는 언제 어떤 비용을 막는가?
- Compose Compiler Metrics 의 `stability.txt` 와 Layout Inspector 의 Recomposition Counts 를 어떻게 읽나?

---

## 🔍 왜 이게 존재하는가

### 문제: 한 번 입력에 수백~수천 번 리컴포지션

```kotlin
// 흔한 케이스: 검색어 한 글자에 화면 전체 리컴포지션
@Composable
fun SearchScreen(viewModel: SearchViewModel) {
    val query by viewModel.query.collectAsState()
    val results by viewModel.results.collectAsState()  // List<Result>

    Column {
        SearchBar(
            query = query,
            onChange = viewModel::onQueryChanged
        )
        ResultList(items = results)   // ← List<Result> 는 기본적으로 unstable
    }
}

@Composable
fun ResultList(items: List<Result>) {
    LazyColumn {
        items(items) { item ->
            ResultRow(item)            // ← items 가 unstable → 모든 row 리컴포지션
        }
    }
}

// 결과:
//   query 한 글자 변경 → query State 갱신
//   → SearchScreen 리컴포지션 → ResultList 호출
//   → items 파라미터가 unstable 이면 "값이 같아도 변했을 수 있다" 로 간주
//   → LazyColumn 자식들 전부 리컴포지션
//   → 200 항목 화면에서 한 글자에 200+ 회 리컴포지션 → 메인 스레드 12~18ms
```

```
숫자 감각:
  안정적 파라미터로 적절히 끊으면:
    한 글자 입력 → 리컴포지션 ~5~10회 (변경된 컴포저블만)
    메인 스레드 부담 1~2ms
  불안정 파라미터가 전파되면:
    한 글자 입력 → 리컴포지션 ~1200회
    메인 스레드 부담 10~16ms (프레임 드롭 직전 또는 드롭)
```

Compose 의 jank 는 대부분 "리컴포지션이 멈춰야 할 곳에서 멈추지 못해서" 발생합니다. 측정과 안정성 표시가 핵심 도구입니다.

---

## 😱 잘못된 이해

### Before: "Compose 는 자동으로 변경된 것만 갱신한다"

```kotlin
// ❌ 잘못된 이해
// "Compose 는 React 처럼 알아서 변경된 부분만 다시 그린다"

// ✅ 실제:
// 컴파일러가 각 컴포저블 호출에 "이 파라미터가 변경되었는가?" 검사를 삽입한다.
// 그 검사는 == (equality) + "stable 한가?" 로 이루어진다.
// stable 하지 않은 타입의 파라미터는 "변했을 수도 있다" 로 간주 → 강제 리컴포지션
// 그래서 우리가 stable 을 보장해 줘야 비로소 끊어진다.
```

### Before: "모든 data class 는 stable 이다"

```kotlin
// ❌ 잘못된 이해
data class Item(val id: Long, val name: String, val tags: List<String>)
// "data class 니까 stable 이겠지"

// ✅ 실제:
// Compose 컴파일러는 모든 필드가 stable 이고 모든 필드가 val 일 때만 stable 로 판정.
// List<String> 의 List 인터페이스는 기본적으로 stable 이 아니다 (mutable 구현 가능성).
// → tags 때문에 Item 전체가 unstable.
// → Item 을 받는 모든 컴포저블이 끊기지 못함.

// 해결: ImmutableList (kotlinx.collections.immutable)
import kotlinx.collections.immutable.ImmutableList
data class Item(val id: Long, val name: String, val tags: ImmutableList<String>)
// 또는
@Immutable data class Item(val id: Long, val name: String, val tags: List<String>)
// (단, @Immutable 은 "내가 보장한다" 는 약속, 실제로 변하면 버그가 됨)
```

### Before: "remember 만 잘 쓰면 다 해결"

```kotlin
// ❌ 잘못된 이해
val expensiveValue = remember { computeHeavy() }
// → 매 리컴포지션마다 computeHeavy 호출은 안 되지만,
//   부모가 어차피 리컴포지션 되고 이 컴포저블이 한 번 더 호출되는 비용은 그대로.

// ✅ 실제:
// remember 는 "값의 재계산" 만 막는다.
// 컴포저블 호출 자체와 자식 호출의 invalidation 검사는 여전히 발생.
// → 자식이 stable 이면 컴파일러가 자식 호출 단계에서 skip 한다.
//   그래서 자식의 안정성이 핵심, remember 만으로는 절반의 해결.
```

---

## ✨ 올바른 이해와 패턴

### After: 안정성 판정 규칙

```
Compose 컴파일러가 stable 로 판정하는 타입:
  1. 모든 원시 타입 (Int, Long, Boolean, ...)
  2. String, KFunction 같은 표준 stable
  3. @Stable / @Immutable 로 표시된 타입
  4. 모든 필드가 stable 이고 모든 필드가 val 인 class/data class
  5. 위 조건을 만족하는 sealed class / enum

unstable 로 판정하는 흔한 케이스:
  - List<T>, Map<K,V>, Set<T> 인터페이스 (구현이 mutable일 수 있어 보수적 판정)
  - var 필드 하나라도 있는 class
  - 외부 라이브러리의 타입 중 안정성 불명
  - 람다(non-restartable) — 매 리컴포지션 새 인스턴스
```

### After: 안정성 보장 패턴 4가지

```kotlin
// [1] kotlinx.collections.immutable 사용
import kotlinx.collections.immutable.ImmutableList
import kotlinx.collections.immutable.persistentListOf

data class UiState(
    val items: ImmutableList<Item> = persistentListOf(),  // ← stable
    val isLoading: Boolean = false,
)
```

```kotlin
// [2] @Immutable / @Stable 약속
@Immutable
data class Filter(val type: FilterType, val keyword: String)
// "이 객체는 절대 변하지 않는다" 를 보증, 컴파일러는 == 비교만으로 충분 판정
```

```kotlin
// [3] State<T> 분리 — UiState 통째 대신 잘게
// ❌ 단일 UiState
@Composable
fun Screen(state: UiState) {            // 한 필드만 바뀌어도 모든 자식이 영향
    Header(state)                       //
    Body(state)                         //
    Footer(state)                       //
}

// ✅ 잘게 쪼개 stable 파라미터로
@Composable
fun Screen(viewModel: ScreenViewModel) {
    val title by viewModel.title.collectAsState()        // String
    val items by viewModel.items.collectAsState()        // ImmutableList<Item>
    val isLoading by viewModel.isLoading.collectAsState()// Boolean
    Header(title = title)
    Body(items = items)
    Footer(isLoading = isLoading)
}
```

```kotlin
// [4] derivedStateOf — 파생 값의 빈도 줄이기
@Composable
fun ScrollIndicator(listState: LazyListState) {
    // ❌ 매 스크롤마다 리컴포지션
    val showButton = listState.firstVisibleItemIndex > 10

    // ✅ index 가 10 을 넘는 시점에만 State 변경 → 리컴포지션
    val showButton by remember {
        derivedStateOf { listState.firstVisibleItemIndex > 10 }
    }
    if (showButton) ScrollToTopButton()
}
// derivedStateOf 는 입력 State 들이 변해도 결과가 같으면 invalidation 을 막는다.
```

---

## 🔬 내부 동작 원리

### 1. Compose 컴파일러가 삽입하는 invalidation 검사

```
컴파일러는 @Composable 함수를 변환하면서 각 파라미터에 대해 검사를 삽입한다:

  fun MyComposable(name: String, items: List<Item>) { ... }

  ↓ (단순화된 컴파일 결과)

  fun MyComposable($composer: Composer, name: String, items: List<Item>, $changed: Int) {
      val $changed_name  = ($changed and 0xE != 0) || $composer.changed(name)
      val $changed_items = ($changed and 0x70 != 0) || $composer.changed(items)
      // items 가 unstable 이면 changed(items) 가 항상 true 로 처리됨

      if ($changed_name or $changed_items or $composer.skipping == false) {
          // body 실행 (실제 리컴포지션)
          Text(name)
          Items(items)
      } else {
          $composer.skipToGroupEnd()    // ← 끊기 성공: 자기 body 와 자식 호출 skip
      }
  }
```

```
핵심:
  - stable 파라미터: == 비교로 변경 없으면 skip
  - unstable 파라미터: 항상 변경된 것으로 간주 → 항상 body 실행 → 자식 호출
  - 자식들도 같은 규칙으로 자기 안에서 skip 가능
  → 한 군데 unstable 이 트리 아래로 무한 전파될 수 있다
```

### 2. positional memoization — 호출 위치가 ID

```
remember / State 는 컴포저블 호출 위치(call site) + invocation index 로 식별.
같은 위치의 같은 슬롯에 있어야 같은 객체가 유지.

람다도 마찬가지:
  @Composable fun Parent() {
      Child(onClick = { /* ... */ })   // ← 매 리컴포지션마다 새 람다 인스턴스
  }
  → Child 의 onClick 파라미터가 변경된 것으로 보임 → Child 도 리컴포지션

대응:
  - 람다를 remember 로 캐싱
  - 컴파일러가 "non-restartable" 람다는 자동 캐싱 (Compose 1.4+ 의 기본 동작)
    → 그래서 보통은 신경 안 써도 되지만, 람다가 외부 State 를 캡처하면 캐시 무효화
```

### 3. Compose Compiler Metrics — stability.txt

```bash
# build.gradle (앱 모듈)
android {
    composeOptions {
        // 또는 freeCompilerArgs 에 추가
    }
}

# 또는 (Compose Compiler Gradle Plugin)
composeCompiler {
    metricsDestination = layout.buildDirectory.dir("compose_metrics")
    reportsDestination = layout.buildDirectory.dir("compose_reports")
}

# 빌드 후 결과:
# build/compose_reports/com.example.app_release-classes.txt
# build/compose_reports/com.example.app_release-composables.txt
# build/compose_reports/com.example.app_release-module.json
```

```
stability.txt 의 한 줄 예시:
  unstable class UiState {
    unstable val items: List<Item>     // ← 원인
    stable   val isLoading: Boolean
    <runtime stability> = Unstable
  }

  stable class Item {
    stable val id: Long
    stable val name: String
  }

→ UiState 가 unstable 인 원인이 items: List<Item> 임을 명확히 알 수 있다.
→ ImmutableList<Item> 또는 @Immutable 로 해결.
```

### 4. Layout Inspector — Recomposition Counts

```
Android Studio → Tool Windows → Layout Inspector
실행 중인 Compose 앱 선택 → Live updates ON

각 컴포저블 옆에 표시되는 두 숫자:
  Recomposition count: 누적 리컴포지션 횟수
  Skip count: 이 컴포저블이 skip 된 횟수

진단 패턴:
  count 가 비정상적으로 높은 컴포저블 → 안정성 검토
  Recomposition count 만 늘고 skip 은 0 → 거의 항상 리컴포지션 (unstable 의심)
  Recomposition + skip 비율 합리적 → 정상
```

### 5. derivedStateOf 의 내부

```kotlin
// derivedStateOf 는 자신의 람다가 읽은 State 들을 추적
val derived = remember {
    derivedStateOf {
        listState.firstVisibleItemIndex > 10   // ← 이 State 읽기를 의존성으로 등록
    }
}

// 동작:
// listState.firstVisibleItemIndex 가 5 → 7 로 바뀌어도
// 결과 (true/false) 가 같으면 derived 의 value 는 변경되지 않은 것으로 알림
// → 이 derived 를 읽는 컴포저블만 리컴포지션 안 됨
// → 비싼 파생 계산 + 잦은 입력 State 변화의 결합에 효과적
```

> Recomposer 의 work queue / scope invalidation 내부는 `jetpack-compose-internals-deep-dive` 의 Recomposer 문서로 이어집니다.

---

## 💻 실험으로 확인하기

### 실험 1: stability.txt 로 unstable 원인 찾기

```kotlin
// build.gradle.kts
plugins {
    id("org.jetbrains.kotlin.plugin.compose")
}
composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_reports")
    metricsDestination = layout.buildDirectory.dir("compose_metrics")
}
```

```bash
./gradlew :app:assembleRelease
ls app/build/compose_reports/
# *-classes.txt   ← @Stable / @Immutable 판정 결과
# *-composables.txt ← 각 컴포저블의 restartable / skippable 여부
# *-composables.csv ← 같은 내용 CSV

# 핵심 컬럼:
# skippable=true  restartable=true  → 안정성으로 끊을 수 있는 컴포저블
# skippable=false → 이유 확인 필요 (보통 inline 또는 unstable 파라미터)
```

### 실험 2: Recomposition Count 카운터 직접 삽입

```kotlin
@Composable
fun ResultRow(item: Item) {
    val recompositionCount = remember { mutableStateOf(0) }
    SideEffect { recompositionCount.value++ }

    Row {
        Text(item.name)
        Text("recomp: ${recompositionCount.value}")
    }
}

// 화면에서 직접 카운트를 본다.
// query 한 글자 → 모든 row 의 카운트가 +1 이면 unstable 폭주 확정
```

### 실험 3: ImmutableList 도입 전후 비교

```kotlin
// Before
data class UiState(
    val items: List<Item> = emptyList(),
    val query: String = "",
)

// After
import kotlinx.collections.immutable.ImmutableList
import kotlinx.collections.immutable.persistentListOf

data class UiState(
    val items: ImmutableList<Item> = persistentListOf(),
    val query: String = "",
)
```

```kotlin
// 측정 (FrameMetrics)
window.addOnFrameMetricsAvailableListener({ _, m, _ ->
    Log.d("Compose",
        "total=${m.getMetric(FrameMetrics.TOTAL_DURATION) / 1_000_000.0}")
}, Handler(Looper.getMainLooper()))

// 200 항목 화면, 검색어 한 글자 변경:
//   Before: 총 1200 회 리컴포지션, 메인 스레드 14ms (드롭)
//   After:  총 80 회 리컴포지션, 메인 스레드 2.1ms (on-time)
```

### 측정: Perfetto + Compose 트랙

```bash
# 시스템 트레이스 + Compose 트랙
adb shell perfetto -o /data/misc/perfetto-traces/trace.perfetto-trace -t 10s \
    sched freq idle am wm gfx view binder_driver hal dalvik
adb pull /data/misc/perfetto-traces/trace.perfetto-trace

# ui.perfetto.dev 에서 메인 스레드 트랙 펼치면:
# Choreographer#doFrame
#   Recomposer:apply
#     RecomposeScope.invalidate  ← 많이 보이면 invalidation 폭주
#     Composable: SearchScreen
#       Composable: ResultList
#         Composable: ResultRow (×200)  ← 한 프레임에 200개면 unstable 의심
```

---

## ⚡ 성능 임팩트

```
사례 1 — UiState 단일 통째 → State 분리
  Before:
    val state by viewModel.state.collectAsState() // UiState 통째
    → 한 필드만 바뀌어도 화면 전체 리컴포지션
    → 한 글자 입력 800회 리컴포지션, 메인 13ms
  After:
    각 필드를 별도 StateFlow 로 노출, collectAsState
    → 변경된 필드 영향 범위만
    → 한 글자 입력 60회 리컴포지션, 메인 2ms

사례 2 — List<T> → ImmutableList<T>
  Before:
    items: List<Item> 전달
    → ResultList 가 항상 리컴포지션 → 자식 row 200개 항상 리컴포지션
    → 메인 14ms, 스크롤 시 jank
  After:
    items: ImmutableList<Item>
    → ResultList 가 items reference 같으면 skip
    → 자식 row 도 모두 skip
    → 메인 2ms

사례 3 — derivedStateOf 도입
  Before:
    스크롤마다 showButton 조건 재평가 → ScrollIndicator 리컴포지션 60회/초
  After:
    derivedStateOf 로 임계값 통과 시점에만 변경
    → ScrollIndicator 리컴포지션 1~2회/초
    → 스크롤 평균 FPS 56 → 59

사례 4 — 잘못된 @Immutable 부착의 함정
  data class 에 @Immutable 부착했지만 내부 List 가 실제로 mutable
  → 컴파일러는 skip 하지만 실제 변경이 화면에 반영 안 됨
  → 사용자 보고 "데이터 갱신 안 됨" 버그
  → @Immutable 은 진짜 불변일 때만!
```

---

## 🤔 트레이드오프

```
@Stable / @Immutable:
  ✅ skip 가능성 확보, 리컴포지션 감소
  ❌ 거짓 약속 시 화면이 갱신 안 되는 버그
  → 정말로 불변일 때만, 의심스러우면 ImmutableList 사용

ImmutableList:
  ✅ 컴파일러가 자동 stable 판정
  ❌ Kotlinx Immutable Collections 의존성 추가
  ❌ 일부 API 가 표준 List 와 다름 (mutate 시 새 인스턴스)

State 잘게 쪼개기:
  ✅ 변경 영향 범위 정확히 분리
  ❌ ViewModel 코드 길어짐, 동기화 책임 분산
  → 영향이 큰 핵심 State 부터 분리, 나머지는 통합 유지

derivedStateOf:
  ✅ 잦은 입력 State 변화 + 드문 결과 변화 케이스에서 강력
  ❌ 람다가 매우 무거우면 매번 실행되는 비용
  → 람다는 가벼워야 의미 있음

Compose Compiler Metrics:
  ✅ 안정성 문제를 코드로 추적 가능
  ❌ 리포트 파일이 길고 빌드 시간 증가
  → 정기적으로(주간 빌드) 만 보는 것이 일반적

언제 안정성 작업을 미루나:
  화면이 작고 리컴포지션 수가 측정상 문제 없을 때 (Layout Inspector 로 확인)
  → 측정으로 문제가 보일 때만 손대라
```

---

## 📌 핵심 정리

```
Compose jank 의 핵심 원인
  unstable 파라미터 → 강제 리컴포지션 → 자식으로 전파 → 폭주
  주된 unstable: List/Map/Set 인터페이스, var 필드, 외부 타입

안정성 보장 4가지
  [1] ImmutableList / ImmutableSet (kotlinx.collections.immutable)
  [2] @Immutable / @Stable (진짜 불변일 때만)
  [3] UiState 잘게 쪼개기
  [4] derivedStateOf / remember(key) 로 파생 값/계산 제한

측정 도구
  Compose Compiler Metrics 의 stability.txt — unstable 원인 파악
  Layout Inspector 의 Recomposition Counts — 어디서 폭주하는지
  컴포저블 내부 SideEffect 카운터 — 로컬 확인
  FrameMetrics — 프레임 전체 영향
  Perfetto + Compose 트랙 — 시스템 수준 검증

처방
  도구로 핫스팟 찾기 → 안정성 표시 또는 ImmutableList → 다시 측정
  단일 통째 State 를 잘게 쪼개기
  파생 값 derivedStateOf
  잦은 입력에 무거운 결과는 snapshotFlow + collectAsState

연결
  jetpack-compose-internals: Recomposer 의 work queue, RecomposeScope
  Ch2-05 리스트 성능: LazyColumn 의 contentType/key + 안정성
  Ch1-03 프레임 생명주기: 메인 스레드의 어디서 Composer.apply 가 일어나는지
```

---

## 🤔 생각해볼 문제

**Q1.** `data class UiState(val items: List<Item>)` 가 unstable 인 이유를 컴파일러 관점에서 정확히 설명하라. `Item` 자체가 stable 이면 왜 부족한가?

**Q2.** 어떤 컴포저블 함수의 첫 줄에서 `SideEffect { count++ }` 카운터를 보니 화면이 정적인데도 카운터가 매 프레임 증가한다. 어떤 원인들이 가능하며 어떻게 좁히는가?

**Q3.** `derivedStateOf` 가 잘 어울리는 케이스와 어울리지 않는 케이스를 각각 들어 설명하라. "그냥 remember 만으로 충분한 경우" 는 언제인가?

> 💡 **해설**
>
> **Q1.** Compose 컴파일러는 정적 분석으로 stable 을 판정한다. `List<T>` 는 인터페이스이고, 런타임에 들어오는 구현이 `MutableList` 일 수도 있다. 컴파일 시점에는 그 사실을 알 수 없으니 "변할 수 있다" 로 보수적 판정 → unstable. Item 자체가 stable 이어도 UiState 의 필드 `items: List<Item>` 가 unstable 이면 UiState 가 unstable 이 된다 (필드 하나라도 unstable 이면 컨테이너 unstable). 해결은 (1) `ImmutableList<Item>` 으로 타입을 바꿔 컴파일러에게 불변임을 알리거나, (2) `@Immutable data class UiState(...)` 로 "내가 보장한다" 라고 약속하는 것. 후자는 실제로 컬렉션이 변하면 화면이 갱신 안 되는 버그를 일으키므로 ImmutableList 가 더 안전.
>
> **Q2.** 화면이 정적인데 매 프레임 컴포지션이 일어난다면 누군가 매 프레임 State 를 변경하고 있다는 뜻. 후보들: (1) Animation/Transition 이 실행 중이며 컴포저블이 그 결과 State 를 읽고 있다, (2) `produceState` / `LaunchedEffect` 안에서 매 프레임 State 갱신, (3) `Modifier.onGloballyPositioned` 등이 측정 결과를 State 로 쓰고 있어 측정 → 갱신 → 재측정 루프, (4) 부모가 unstable 파라미터로 자식을 호출하고 있다(부모 자체가 매 프레임 변경되는 State 를 읽음). 좁히는 절차: Layout Inspector 의 Recomposition Counts 로 어느 컴포저블이 핫인지 → 그 컴포저블이 어떤 State 를 읽는지 → 그 State 를 변경하는 코드 추적 (Snapshot.observe / debug 로그). 종종 progress indicator 의 무한 회전 애니메이션이 부모 컴포저블이 그 progress State 를 직접 읽어 발생한다. 해결은 애니메이션 State 읽기를 가장 leaf 컴포저블로 격리.
>
> **Q3.** `derivedStateOf` 의 가치는 "입력 State 가 자주 변하지만 결과는 드물게 변한다" 일 때다. 예: `firstVisibleItemIndex > 10` (스크롤마다 index 가 변하지만 결과 true/false 는 그 임계값 통과 시점에만 변경), `text.length > 100`, 큰 리스트에서 first/last 인덱스 기반 헤더 표시 등. 어울리지 않는 케이스는 "입력이 변하면 결과도 거의 항상 변하는" 경우 — derivedStateOf 의 비용(스냅샷 추적)만 추가되고 이득 없음. 단순 매핑(`val name = user.firstName + user.lastName`)은 `remember(user) { ... }` 로 충분하다(입력이 변할 때만 재계산, 결과는 invalidation 표시 없음). 핵심 차이: `remember(key)` 는 "재계산 회피", `derivedStateOf` 는 "재계산 결과가 같으면 구독자에게 알리지 않음". 후자가 추가로 막는 것은 "구독자(다른 컴포저블)의 리컴포지션" 이다.

---

<div align="center">

**[⬅️ 이전: 레이아웃 비용](./03-layout-cost.md)** | **[다음: 리스트 성능 ➡️](./05-list-performance.md)**

</div>
