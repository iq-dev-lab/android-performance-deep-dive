# 리스트 성능 — RecyclerView와 LazyColumn

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 스크롤이 부드럽다 = 한 프레임에 *어디* 시간을 어떻게 나눠 써야 하는가?
- RecyclerView 의 RecycledViewPool · GapWorker(prefetch) · DiffUtil 은 각각 무엇을 막고 있나?
- DiffUtil 의 O(N+D) 비용은 큰 리스트에서 충분히 빠른가? 언제 ListAdapter 의 백그라운드 diff 가 필요한가?
- LazyColumn 의 measure 는 RecyclerView 의 measure 와 무엇이 다른가? `key` 와 `contentType` 의 의미는?
- 스크롤 jank 를 Perfetto 에서 어떤 트랙 패턴으로 식별하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 화면에 N개 항목이 보이면 한 프레임 예산이 16.6/N ms 가 된다

```
시나리오:
  RecyclerView, 화면에 보이는 항목 12개, 60Hz
  → 새 아이템 1개 inflate/bind 가 평균 5ms 라면
  → 12개 * 5 = 60ms → 6프레임 드롭

같은 화면을 부드럽게 굴리려면:
  방법 [1] 아이템 view 를 재사용 (= 새 inflate 회피) — RecyclerView 핵심
  방법 [2] 다음에 필요한 아이템을 미리 준비 — prefetch / GapWorker
  방법 [3] 데이터 변경 시 전체 갱신 회피 — DiffUtil
  방법 [4] 아이템 자체의 비용을 낮춤 — 평탄한 레이아웃, 안정성, 이미지 다운샘플링
```

```
숫자 감각:
  잘 만든 RecyclerView: 한 아이템 bind ~0.5ms, prefetch 가 다음 아이템을 다음 vsync 전에 준비
  → 60Hz 스크롤 풀 fps 유지

  나쁜 케이스: 아이템 layout 이 깊고, bind 안에서 큰 비트맵을 동기 디코드
  → 한 아이템 bind 8ms, prefetch 가 따라가지 못해 빈 슬롯 노출
  → 평균 FPS 32, jank rate 25%
```

---

## 😱 잘못된 이해

### Before: "RecyclerView 는 자동으로 빠르다"

```kotlin
// ❌ 잘못된 이해
// "어댑터만 만들면 된다, 나머지는 RecyclerView 가 알아서"

class MyAdapter(val data: List<Item>) : RecyclerView.Adapter<MyVH>() {
    override fun onBindViewHolder(holder: MyVH, position: Int) {
        val item = data[position]
        holder.image.setImageBitmap(
            BitmapFactory.decodeResource(holder.itemView.resources, item.imageRes)  // ❌
        )
        holder.title.text = item.title
    }
}

// ✅ 실제:
// onBindViewHolder 는 메인 스레드. 동기 디코드는 즉시 jank.
// Coil/Glide 같은 비동기 이미지 로더 필수.
// 또한 데이터 변경 시 notifyDataSetChanged() 는 모든 항목 재바인딩 → DiffUtil 필수.
```

### Before: "LazyColumn 은 RecyclerView 와 동일하다"

```kotlin
// ❌ 잘못된 이해
// "Compose 의 LazyColumn 은 RecyclerView 와 같은 메커니즘이다"

// ✅ 실제:
// 둘 다 lazy 합성이지만 메커니즘이 다르다.
// RecyclerView: View 객체를 풀에 보관 → 재사용 시 onBindViewHolder
// LazyColumn:  컴포저블을 호출 → 그 안의 RememberObserver/슬롯 테이블 재사용
//
// 차이점:
// - LazyColumn 은 별도 풀 객체 없음. 슬롯 테이블 자체가 재사용 기반.
// - key / contentType 가 핵심: 잘못 주면 매번 재합성 → RecyclerView 의 풀 미스와 비슷한 효과
// - measure 는 첫 표시 시 자식 컴포저블을 호출해 사이즈를 측정 → 첫 진입 비용
```

---

## ✨ 올바른 이해와 패턴

### After: RecyclerView 의 다섯 가지 핵심 기둥

```
[1] ViewHolder 패턴
    각 row 의 View 참조를 한 번 inflate 후 캐싱
    → 재사용 시 findViewById 비용 0

[2] RecycledViewPool
    스크롤로 화면 밖으로 나간 ViewHolder 를 풀에 보관
    같은 viewType 의 새 아이템에 재사용
    → 새 inflate 회피 (인플레이션은 수 ms 비용)

[3] GapWorker (prefetch)
    다음에 필요할 아이템을 다음 vsync 전 여유 시간에 미리 inflate/bind
    → 본격 표시 시점에는 풀에서 그대로 꺼냄

[4] DiffUtil + ListAdapter
    이전 리스트와 새 리스트의 차이를 계산해 최소 변경만 알림
    → 200 항목 중 5개만 바뀌면 5개만 rebind

[5] StableIds + viewType
    같은 id 의 아이템은 같은 ViewHolder 에 매핑
    → 화면에 보이는 아이템의 이동/갱신을 효율적으로 표현
```

### After: 올바른 어댑터 + 이미지 로더 패턴

```kotlin
class ItemAdapter : ListAdapter<Item, ItemVH>(ItemDiff) {

    object ItemDiff : DiffUtil.ItemCallback<Item>() {
        override fun areItemsTheSame(o: Item, n: Item) = o.id == n.id
        override fun areContentsTheSame(o: Item, n: Item) = o == n   // data class equals
    }

    override fun getItemViewType(position: Int): Int = getItem(position).layoutType

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): ItemVH {
        val v = LayoutInflater.from(parent.context)
            .inflate(R.layout.item_row, parent, false)
        return ItemVH(v)
    }

    override fun onBindViewHolder(holder: ItemVH, position: Int) {
        val item = getItem(position)
        holder.title.text = item.title
        // 비동기 이미지 로더 — 메인 스레드 디코드 회피
        holder.image.load(item.imageUrl) {
            crossfade(true)
            placeholder(R.drawable.placeholder)
        }
    }

    override fun onViewRecycled(holder: ItemVH) {
        // 이미지 로딩 취소 → 풀에 들어간 ViewHolder 가 다른 아이템에 재사용될 때 깜빡임 방지
        holder.image.dispose()
    }
}
```

### After: LazyColumn 의 올바른 사용

```kotlin
@Composable
fun ResultList(items: ImmutableList<Item>) {
    LazyColumn(
        contentPadding = PaddingValues(vertical = 8.dp)
    ) {
        items(
            items = items,
            key = { it.id },                          // ← 안정 key (재합성/이동 추적)
            contentType = { it.layoutType }           // ← 같은 type 끼리 슬롯 재사용
        ) { item ->
            ItemRow(item)
        }
    }
}

@Composable
fun ItemRow(item: Item) {
    Row(modifier = Modifier.fillMaxWidth()) {
        AsyncImage(
            model = item.imageUrl,
            contentDescription = null,
            modifier = Modifier.size(64.dp),
        )
        Text(item.title)
    }
}
```

---

## 🔬 내부 동작 원리

### 1. RecycledViewPool — 풀의 정확한 모델

```
RecycledViewPool 의 구조 (단순화):
  Map<viewType: Int, ArrayList<ViewHolder>>
  기본 capacity 5 per type (setMaxRecycledViews 로 조정)

스크롤 이벤트:
  화면 밖으로 나간 ViewHolder → 풀로 이동
  새 아이템 표시 필요 시:
    같은 viewType 풀에 있으면 → 꺼내서 rebind (재사용)
    없으면 → onCreateViewHolder + onBindViewHolder (새 생성)

비용 비교:
  새 생성: 인플레이션 1.5~5ms + bind 0.3~2ms
  재사용: bind 0.3~2ms (인플레이션 0)
  → 재사용 비율이 핵심
```

### 2. GapWorker — vsync 사이의 자투리 시간

```
스크롤 중 한 프레임의 일:
  [입력 디스패치 → 애니메이션 → measure/layout/draw] 합계 8~12ms
  남는 시간 4~8ms 동안 RecyclerView 의 GapWorker 가:
    다음 방향으로 보일 아이템 1~2개를 미리 inflate + bind 해서 풀에 넣음
    → 실제 표시 시 풀 hit → 비용 0

GapWorker 가 잘 작동하지 않는 경우:
  메인 스레드가 이미 16.6ms 꽉 차서 여유 없음
  bind 안에서 동기 IO/디코드 → prefetch 자체가 끊김
  여러 RecyclerView 가 동시에 prefetch 경쟁
```

### 3. DiffUtil — O(N+D) 의 의미

```
DiffUtil 알고리즘 = Eugene W. Myers 의 difference algorithm
  N = 두 리스트 길이 합
  D = 두 리스트 간 차이 횟수 (insert/remove/move)
  비용 ≈ O(N + D^2) 최악, 보통 O(N+D)

200 항목 + 5개 변경: 거의 즉시 (<1ms)
2000 항목 + 100개 변경: 10~30ms (메인 스레드에서 위험)
10000 항목 + 200개 변경: 100ms 이상 → 메인 스레드면 ANR 위험

→ ListAdapter 는 내부적으로 백그라운드 스레드(기본 AsyncDifferConfig 의 IO 풀) 에서 diff 계산
→ 결과만 메인 스레드에 적용 (작은 비용)

대안:
  PagingDataAdapter: 페이지 단위 diff
  더 큰 데이터: 매 변경마다 전체 비교 대신 changeSet 으로 직접 notifyItem* 호출
```

### 4. LazyColumn 의 measure 와 슬롯 테이블

```
LazyColumn 의 한 프레임:

[A] visible item range 결정 (viewport + overscroll)
[B] 각 visible index 에 대해 itemContent 컴포저블 호출
    → 처음 보이는 index 면 slot 새로 할당
    → 같은 key 의 항목이 다시 보이면 슬롯 재사용 (RememberObserver, State 보존)
[C] 각 아이템 measure → 사이즈 결정
[D] 가시 외부 항목은 자동 disposed (필요 시 다시 호출)

key 의 효과:
  key 가 없거나 position 기반 → 항목 위치가 바뀌면 다른 항목으로 인식 → 재합성
  key = id → 같은 id 의 항목은 항상 같은 슬롯 → 상태 보존, 재합성 회피

contentType 의 효과:
  같은 contentType 의 슬롯은 자유롭게 재사용 가능
  서로 다른 contentType 끼리는 슬롯 호환 불가 → 새 합성
  → RecyclerView 의 viewType 과 유사한 역할

LazyColumn 의 첫 진입 비용:
  첫 화면 분의 아이템들을 처음 합성 + measure
  → 첫 프레임 한 번은 RecyclerView 첫 진입과 비슷한 비용
  → 두 번째 이후는 measure 가 캐시되어 매우 빠름
```

### 5. 아이템 자체의 비용 — 안정성 + 평탄성

```
아이템당 16.6/N 예산을 지키려면 아이템이 단순해야 한다:

RecyclerView 측:
  ConstraintLayout 또는 평탄한 LinearLayout (Ch2-03 레이아웃 비용)
  이미지: 비동기 로더 + 화면 크기에 맞춰 다운샘플링
  텍스트: PrecomputedText 로 measureText 사전 계산
  배경: 오버드로 줄이기 (Ch2-02)

LazyColumn 측:
  아이템에 전달되는 파라미터를 stable 로 (Ch2-04 Compose jank)
  AsyncImage 사용
  큰 텍스트는 BasicText 또는 paragraph 캐싱
```

> Compose 의 더 깊은 LazyList 내부는 `jetpack-compose-internals-deep-dive` 의 LazyList 문서로 이어집니다.

---

## 💻 실험으로 확인하기

### 실험 1: ViewHolder 재사용률 측정

```kotlin
class ProfilingAdapter(...) : ListAdapter<Item, ItemVH>(ItemDiff) {
    companion object {
        var createCount = 0
        var bindCount = 0
    }
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): ItemVH {
        createCount++
        Log.d("Adapter", "create=$createCount bind=$bindCount")
        return ItemVH(...)
    }
    override fun onBindViewHolder(holder: ItemVH, position: Int) {
        bindCount++
        ...
    }
}

// 화면에 처음 12개 표시 후 100개를 스크롤:
//   잘 만든 어댑터: create ~14 (12 + 2 prefetch), bind ~112
//   재사용률 = 1 - 14/112 = 87%

// 재사용률 50% 미만이면:
//   - viewType 이 너무 많이 갈라져 풀이 작아짐
//   - 풀 사이즈가 부족 → setRecycledViewPool 로 capacity 늘림
//   - viewType 가 자주 섞이는 데이터 패턴 → contentType 그루핑 검토
```

### 실험 2: notifyDataSetChanged vs DiffUtil 비교

```kotlin
// Before — 전체 갱신
adapter.data = newList
adapter.notifyDataSetChanged()
// 결과: 화면 보이는 12개 모두 rebind + 이미지 다시 로드 → 깜빡임 + 14ms 끊김

// After — ListAdapter
listAdapter.submitList(newList)
// 결과: 백그라운드 diff, 변경된 항목만 rebind → 깜빡임 0, 1ms 미만
```

### 실험 3: LazyColumn 의 key 영향

```kotlin
// Before — key 없음 (position 기본)
items(items = data) { item ->
    ItemRow(item)
}
// 데이터 첫 위치에 새 항목 추가:
//   → 모든 항목의 position 이 바뀜 → 모든 항목 새 슬롯 → 재합성 + State 손실
//   → 메인 스레드 12ms

// After — key = id
items(items = data, key = { it.id }) { item ->
    ItemRow(item)
}
// 같은 시나리오:
//   → 새 항목 하나만 새 슬롯, 나머지는 그대로
//   → 메인 스레드 1.5ms, 스크롤 상태 보존
```

### 측정: Perfetto 에서 스크롤 jank 식별 패턴

```
시스템 트레이스 캡처 후 스크롤 중 구간:

좋은 스크롤:
  메인 스레드:    ▮▮▮ ▮▮▮ ▮▮▮ ▮▮▮ ▮▮▮ ▮▮▮ ...  (5~8ms 균일)
  RenderThread:    ▮▮ ▮▮ ▮▮ ▮▮ ▮▮ ▮▮ ...        (3~5ms 균일)
  Actual Timeline: ▰▰▰ ▰▰▰ ▰▰▰ ▰▰▰ ▰▰▰ ▰▰▰      (모두 on-time)

나쁜 스크롤 (메인 jank):
  메인 스레드:    ▮▮▮ ▮▮▮▮▮▮▮▮▮▮ ▮▮▮ ▮▮▮▮▮▮▮▮▮▮  (가끔 18~22ms)
                              ↑ onBindViewHolder 안 IO 의심
  Actual Timeline: ▰▰▰ ▰▱▰▱ ▰▰▰ ▰▱▰▱                (드롭)

나쁜 스크롤 (이미지 로드 동기화):
  메인 스레드:    ▮▮▮ ▮▮▮▮▮ ...
  RenderThread:    ▮▮ ▮▮▮▮▮▮▮▮▮▮▮▮ ...
                            ↑ 큰 텍스처 업로드
```

---

## ⚡ 성능 임팩트

```
사례 1 — notifyDataSetChanged 제거, ListAdapter 도입
  Before:
    데이터 갱신 시 화면 깜빡 + 12개 항목 rebind + 이미지 재로드
    메인 스레드 14ms, 화면 한 번 회색으로 깜빡임
  After:
    submitList → 백그라운드 diff → 변경된 3개 항목만 rebind
    메인 스레드 1.2ms, 깜빡임 없음

사례 2 — onBindViewHolder 동기 이미지 디코드 제거
  Before:
    BitmapFactory.decodeResource 메인 스레드 호출
    아이템당 bind 8ms
    스크롤 평균 FPS 32, jank rate 25%
  After:
    Coil 비동기 로더 + memory cache
    아이템당 bind 0.4ms
    스크롤 평균 FPS 59, jank rate 0.8%

사례 3 — LazyColumn key 도입
  Before:
    items(data) { Row(it) }
    리스트 맨 앞 항목 추가 시 모든 행 재합성, 스크롤 상태 손실
    메인 스레드 13ms
  After:
    items(data, key = { it.id }) { Row(it) }
    새 항목만 재합성, 나머지 그대로
    메인 스레드 1.5ms

사례 4 — 아이템 레이아웃 평탄화
  Before: 깊이 6, weight 중첩 → bind 측정 단계 4ms
  After: ConstraintLayout 평탄 → bind 측정 단계 0.8ms
  분석: Ch2-03 레이아웃 비용이 아이템 N 배로 누적되는 곳이 리스트.
```

---

## 🤔 트레이드오프

```
RecyclerView 풀 capacity 늘리기:
  ✅ 재사용률 향상
  ❌ 메모리 사용 증가 (capacity × ViewHolder 크기)
  → 보통 type 당 10~20 정도까지 안전

DiffUtil:
  ✅ 변경 항목만 갱신 → CPU + UX 모두 이득
  ❌ 큰 리스트는 diff 자체가 비싸짐 → ListAdapter (백그라운드)
  ❌ areContentsTheSame 이 false 자주 나면 효과 작음

prefetch (GapWorker):
  ✅ 자투리 시간 활용
  ❌ 항상 켜져 있어 약간의 베이스라인 CPU 사용
  → 모바일에서는 거의 항상 켜두는 게 이득

LazyColumn vs RecyclerView:
  ✅ LazyColumn: 코드 짧음, Compose 와 자연스러움, State 보존 자동
  ❌ RecyclerView: 풀 메커니즘이 더 성숙, 거대 리스트에서 더 검증됨
  → 새 화면은 LazyColumn, 기존 안정 RecyclerView 는 유지하는 것이 일반적

빠진 ViewHolder 풀 미스의 원인:
  too many viewType → 각 type 풀이 너무 작음
  → contentType 그룹화 검토 (예: same row template, different data → 같은 type)

언제 단순 List 컴포저블이 더 나은가:
  아이템 수가 작고 (< 20) 화면에 모두 보이는 경우
  Column 으로 충분, LazyColumn 의 measure 오버헤드만 손해
```

---

## 📌 핵심 정리

```
스크롤 부드러움 = 한 프레임에 한 항목만 새로 비싸진 작업
  나머지는 풀/슬롯 재사용 + 비동기 로드로 비용 0 에 가깝게

RecyclerView 다섯 기둥
  ViewHolder 캐싱
  RecycledViewPool 재사용
  GapWorker prefetch
  DiffUtil + ListAdapter 백그라운드 diff
  stableIds + viewType

LazyColumn 핵심
  key = 안정 식별자 (id) → 슬롯 재사용 + State 보존
  contentType = 같은 타입끼리 슬롯 호환
  파라미터는 stable (ImmutableList, @Immutable)
  AsyncImage 등 비동기 로더

아이템 자체의 비용 관리
  평탄한 레이아웃 (Ch2-03)
  안정성 (Ch2-04)
  이미지 다운샘플링 + 비동기 로드
  PrecomputedText / 캐시된 measureText
  오버드로 최소화 (Ch2-02)

측정
  ViewHolder create/bind 카운트로 재사용률
  FrameMetrics 로 프레임 시간
  Perfetto 에서 스크롤 구간의 메인+RenderThread 트랙
  Macrobenchmark 의 FrameTimingMetric 으로 회귀 자동 측정

연결
  Ch2-03: 아이템 레이아웃 비용
  Ch2-04: Compose 안정성
  Ch5-03: 비트맵 / 이미지 메모리
  performance-testing-deep-dive: USE 방법론
```

---

## 🤔 생각해볼 문제

**Q1.** `notifyDataSetChanged()` 를 호출하면 화면에 보이는 12개 아이템이 모두 rebind 된다. 그런데 RecyclerView 의 RecycledViewPool 은 *비워지지 않는다*. 그래도 왜 비싼가? DiffUtil 이 막는 비용을 정확히 명명하라.

**Q2.** LazyColumn 에서 `key = { it.id }` 를 주는 것과 RecyclerView 의 `setHasStableIds(true) + getItemId(position)` 의 효과를 비교하라. 두 시스템에서 "안정 ID" 가 막는 비용이 같은가?

**Q3.** 스크롤 중 가끔(3~5초 한 번) 한 프레임이 30ms 로 튀는 패턴이 보인다. 어떤 후보 원인들이 있으며 Perfetto 의 어떤 트랙으로 좁히는가?

> 💡 **해설**
>
> **Q1.** `notifyDataSetChanged()` 는 풀을 비우지 않지만 모든 보이는 ViewHolder 에 대해 `onBindViewHolder` 를 다시 호출한다. 비용은 (1) 12 × bind 호출 = 텍스트 갱신, 이미지 재로드(같은 URL 이면 캐시 hit 이지만 그래도 비교 + 콜백 비용), 데이터 모델에서 값 추출, (2) 변경이 없는 항목까지 rebind 되어 깜빡임 발생, (3) 애니메이션(아이템 추가/제거 페이드)이 비활성화 — 시스템은 "전부 변했다" 로 해석. DiffUtil 이 막는 비용은 변경 없는 N-M 항목의 rebind 호출, 이미지 콜백, 그리고 changeAnimation 활성화로 UX 자연스러움까지. 결국 "변하지 않은 것에 대한 일을 안 한다" 의 정확한 비용이 화면에 보이는 12개 × bind 시간 + 시각 깜빡임이다.
>
> **Q2.** 둘 다 "같은 id 의 아이템은 같은 슬롯/ViewHolder 에 매핑" 을 목표로 하지만 막는 비용이 다르다. RecyclerView 의 stableIds 는 주로 (1) 같은 ID 의 ViewHolder 를 우선 재사용해 깜빡임 감소, (2) 위치 이동이 있을 때 같은 ID 의 항목을 찾아 changeAnimation 정확히 적용. LazyColumn 의 key 는 그것에 더해 (3) Composable 안의 `remember` 와 State 보존 — 같은 id 의 아이템에 들어 있던 카운터, 입력 텍스트, 애니메이션 상태가 유지된다. RecyclerView 에서는 View 의 내부 상태 (입력 폼) 가 자연스럽게 ViewHolder 인스턴스에 묶여 따라가지만, Compose 는 슬롯 테이블이 ID 로 식별되어야 같은 상태가 보존된다. 결론: key/stableIds 둘 다 중요하지만 LazyColumn 에서는 State 보존이라는 추가 효과로 더 결정적이다.
>
> **Q3.** 주기적 큰 스파이크의 후보: (1) GC — STW 형 부분 GC 또는 마크-스윕 큰 패스(Ch5-02), (2) 백그라운드 작업의 메인 스레드 콜백 — 코루틴 collect, EventBus, LiveData observer 가 큰 작업을 메인에서 실행, (3) IO — SharedPreferences.commit, DB 쿼리 동기 호출, (4) 메모리 압박으로 Low Memory Killer 가 다른 프로세스를 정리하며 시스템 부하, (5) thermal throttling — 일정 시간 부하 후 CPU 주파수 하락. Perfetto 좁히기: 스파이크 프레임 슬라이스에서 메인 스레드 트랙 안 sub-slice 라벨 확인 → GC 트랙(`dalvik`) 에 동시에 마크/스윕 슬라이스가 있으면 (1), `binder_driver` 에 큰 트랜잭션이 있으면 IPC, `sched` 트랙에서 메인 스레드가 R(running) 이 아니라 D(uninterruptible sleep) 면 IO 또는 락 대기, `freq` 트랙의 CPU 주파수가 떨어지는 시점이면 (5). 가장 흔한 원인은 GC. ListAdapter + Coil 의 정상 사용에서는 마이크로 할당이 줄어 큰 GC 가 거의 안 일어남.

---

<div align="center">

**[⬅️ 이전: Compose jank](./04-compose-jank.md)** | **[다음: 애니메이션과 프레임 정렬 ➡️](./06-animation-frame-alignment.md)**

</div>
