# 레이아웃 비용 — 깊은 뷰 계층의 measure/layout 패스

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- View 트리의 measure 와 layout 은 무엇을 어떻게 계산하나? 왜 두 패스인가?
- `LinearLayout(weight=1)` 이 자식을 두 번 measure 한다는 말은 정확히 무엇을 뜻하나?
- `RelativeLayout` 의 비용이 왜 자식 수 N 에 대해 O(N^2) 에 가까워질 수 있나?
- `ConstraintLayout` 은 평탄화 외에 어떤 알고리즘으로 비용을 낮추나?
- Layout Inspector 의 "Layout depth"·"Render time" 을 어떻게 읽고 사용하나?

---

## 🔍 왜 이게 존재하는가

### 문제: 깊고 복잡한 뷰 계층은 한 프레임 안에 measure·layout 을 못 끝낸다

```kotlin
// 흔한 깊은 트리 예 (오래된 화면 리뉴얼 전)
// FrameLayout
//   LinearLayout (vertical)
//     LinearLayout (horizontal)
//       LinearLayout (vertical, weight=1)
//         RelativeLayout
//           TextView
//           ImageView
//           LinearLayout (horizontal, weight 사용)
//             TextView
//             TextView
//       LinearLayout (vertical, weight=2)
//         ...
//     LinearLayout (horizontal)
//       ...
//   ScrollView
//     LinearLayout
//       (반복 30개 항목)
//
// → 깊이 12, 노드 수 200+, weight 가 곳곳에 있는 LinearLayout 다수
// → measure 호출 횟수 합계가 노드 수보다 훨씬 많아진다 (재진입)
// → 메인 스레드 measure/layout 단계 합계 12~18ms (전체 16.6ms 예산 침범)
```

```
숫자 감각:
  단순 평탄 트리 (깊이 3, 노드 50):
    measure 호출 합계 ≈ 50회 → ~0.5ms
  중첩 LinearLayout(weight)이 5단:
    각 단에서 자식 2배 measure → 50회가 2^5 = 32배까지 폭증 가능
    measure 호출 합계 ≈ 800~1600회 → 6~12ms
  → 같은 화면을 ConstraintLayout 으로 평탄화: 노드 30, 깊이 3, ~1.2ms
```

measure/layout 은 메인 스레드 일이며, jank 의 가장 흔한 원인 중 하나입니다. 이 문서는 비용이 어디서 어떻게 폭증하는지와 평탄화·알고리즘이 어떻게 줄이는지를 다룹니다.

---

## 😱 잘못된 이해

### Before: "View 가 많을수록 느리다, 깊이는 상관없다"

```kotlin
// ❌ 잘못된 이해
// "총 View 개수만 줄이면 된다. 트리 깊이는 영향 작다."

// ✅ 실제:
// measure는 부모 → 자식으로 재귀 호출.
// LinearLayout(weight 사용) 은 자식을 두 번 measure → 깊이 N 에서 자식 수 D 면
// 최악 O(2^N * D) 까지도 갈 수 있다.
// 같은 노드 수라도 깊이가 깊고 weight 가 섞여 있으면 측정 호출 횟수가 폭증한다.
// → 노드 수보다 "measure 호출 합계" 가 더 정확한 척도.
```

### Before: "RelativeLayout 은 항상 LinearLayout 보다 비싸다"

```xml
<!-- ❌ 잘못된 이해
"RelativeLayout 무조건 LinearLayout 으로 바꿔라"

✅ 실제:
- LinearLayout (no weight) 은 measure 1회 → 가장 싸다
- LinearLayout (weight 있음) 은 measure 2회 → 비싸진다
- RelativeLayout 은 자식 의존성 그래프를 풀기 위해 2-pass (horizontal pass + vertical pass)
  → 의존성이 단순하면 자식 수 N 만큼만 호출하지만,
  → 의존성이 얽히면 자식이 서로를 기다리며 추가 measure 가 발생할 수 있음
- 결론: 의존성 적은 평탄 RelativeLayout < weight 가득한 LinearLayout 트리
        의존성 많은 복잡 RelativeLayout > 평탄한 LinearLayout
-->
```

---

## ✨ 올바른 이해와 패턴

### After: 두 패스의 정확한 정의

```
measure 패스:
  부모가 자식에게 MeasureSpec(부모 제약) 전달
  자식이 자기 측정된 크기 (measuredWidth, measuredHeight) 결정
  부모는 자식 측정 결과를 모아 자기 크기 결정
  → 트리 깊이만큼 재귀, 자식이 여러 번 측정될 수 있다

layout 패스:
  부모가 measure 결과를 가지고 자식의 left/top/right/bottom 을 결정
  자식의 onLayout 이 호출됨
  → 일반적으로 한 번씩만 호출

왜 두 패스인가:
  measure: "각자 얼마나 클까" (사이즈 협상)
  layout: "어디에 놓을까" (위치 배치)
  → 사이즈가 정해진 뒤에야 위치를 결정할 수 있기 때문
```

### After: weight 가 만드는 2-pass

```xml
<!-- weight 사용 시 LinearLayout 이 자식을 두 번 measure -->
<LinearLayout android:orientation="horizontal">
    <View android:layout_weight="1" android:layout_width="0dp" />
    <View android:layout_weight="2" android:layout_width="0dp" />
</LinearLayout>
```

```
LinearLayout(horizontal, weight 자식 포함)의 measure:

[Pass 1] 모든 자식을 WRAP_CONTENT 로 측정
  → 각 자식의 "기본 폭" 수집
  → weight 가중치로 남은 공간 분배 계산
[Pass 2] weight 자식들을 정확한 폭(EXACTLY) 으로 다시 measure
  → 자식이 자기도 weight 가 있는 LinearLayout 이라면 또 2-pass
  → 재귀적으로 곱해진다

깊이 N 의 weight 중첩 LinearLayout 에서:
  measure 호출 횟수 ≈ 2^N × 자식수
  N=5 면 32배, N=8 이면 256배
  → 메인 스레드 measure 시간이 즉시 위험
```

### After: ConstraintLayout 의 효과

```
ConstraintLayout 의 알고리즘 (Cassowary 의 단순화 버전):
  자식 간 제약(constraint) 그래프를 선형 시스템으로 풀이
  → 단일 패스로 모든 자식의 위치/크기 결정 (이상적 케이스)
  → weight 와 비슷한 효과를 chain bias / chain style 로 표현, 추가 measure 없이

평탄화 + 알고리즘:
  - 부모-자식 깊이를 줄여 재귀 비용 절감
  - 의존성을 명시적 제약으로 표현 → 풀이 도중 자식을 여러 번 측정할 필요 감소
  - Optimizer (`app:layout_optimizationLevel`) 로 일부 케이스 캐싱
```

```xml
<!-- 같은 화면을 ConstraintLayout 으로 -->
<androidx.constraintlayout.widget.ConstraintLayout
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <ImageView android:id="@+id/avatar"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

    <TextView android:id="@+id/title"
        app:layout_constraintTop_toTopOf="@id/avatar"
        app:layout_constraintStart_toEndOf="@id/avatar" />

    <TextView android:id="@+id/subtitle"
        app:layout_constraintTop_toBottomOf="@id/title"
        app:layout_constraintStart_toStartOf="@id/title" />
    <!-- ... -->
</androidx.constraintlayout.widget.ConstraintLayout>

<!-- 깊이 1, 의존성 그래프로 단일 패스 가능 -->
```

---

## 🔬 내부 동작 원리

### 1. MeasureSpec — 부모 → 자식 제약 전달

```
MeasureSpec 은 32비트 정수:
  상위 2비트: 모드 (UNSPECIFIED / EXACTLY / AT_MOST)
  하위 30비트: 크기

  EXACTLY:   "정확히 이 크기"  (예: layout_width=100dp 또는 match_parent)
  AT_MOST:   "이 크기 이하"   (예: layout_width=wrap_content 의 자식)
  UNSPECIFIED: "원하는 만큼"   (ScrollView 안 자식, RecyclerView)

부모는 자기 크기와 자식의 LayoutParams 를 가지고 자식의 MeasureSpec 을 만들어 넘긴다.
자식은 자기 measure() 안에서 setMeasuredDimension(w, h) 으로 결과 보고.
```

### 2. measureChildWithMargins 의 재귀

```java
// ViewGroup.measureChildWithMargins (단순화)
protected void measureChildWithMargins(View child, int parentWMS, ...) {
    final MarginLayoutParams lp = (MarginLayoutParams) child.getLayoutParams();

    final int childWMS = getChildMeasureSpec(parentWMS, padding + lp.margin, lp.width);
    final int childHMS = getChildMeasureSpec(...);

    child.measure(childWMS, childHMS);   // ← 재귀
}

// View.measure 안:
//   onMeasure(widthMeasureSpec, heightMeasureSpec) 호출
//   ViewGroup.onMeasure 는 자식들을 다시 measureChild...
// → 트리 깊이만큼 스택 깊이로 재귀
```

### 3. RelativeLayout 의 2-pass

```
RelativeLayout.onMeasure 의 핵심:

[Pass 1] horizontal axis
  자식들을 의존성 순으로 정렬 (sortChildren)
  각 자식을 그 자식이 참조하는 형제가 측정된 뒤에 측정
  → DAG 위상 정렬
  → 각 자식의 measured width / x 좌표 결정

[Pass 2] vertical axis
  같은 작업을 세로축으로 반복
  자식의 measured height / y 좌표 결정

비용:
  의존성이 단순(예: 모두 부모에만 의존) → O(N)
  의존성이 복잡(서로를 참조) → 정렬 + 추가 패스 → O(N log N) ~ O(N^2)

자식이 weight 있는 LinearLayout 이면 그 자식 안에서 또 2-pass
→ 전체 호출 횟수 곱셈 효과
```

### 4. ConstraintLayout 의 그래프 풀이

```
ConstraintLayout 의 BasicMeasure (요약):

1. 모든 자식의 "고정 가능한 차원" 을 먼저 측정 (match_parent, 고정 dp, wrap_content of leaf)
2. 의존 그래프를 LinearSystem 에 등록 (Cassowary 의 단순화)
3. 시스템 풀이 → 자식의 left/top/right/bottom 좌표를 한 번에 산출
4. 필요시 그래프 dirty 부분만 재풀이 (캐시)

장점:
  자식이 평탄하게 한 부모 아래 있으므로 재귀 깊이 1
  weight 같은 효과는 chain 으로, 추가 measure 없이 풀이 안에서 결정
  match_constraint(0dp) + ratio + bias 등도 풀이에 통합

한계:
  자식 수가 매우 많고 의존성이 복잡한 경우 풀이 자체 비용 (수 ms)
  → 그 경우는 ConstraintHelper 또는 Flow 로 그룹화 권장
```

### 5. `<merge>` 와 `<include>` — 깊이를 줄이는 두 가지 도구

```xml
<!-- include 된 파일에서 -->
<!-- ❌ Before: 불필요한 LinearLayout 래퍼 -->
<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content">
    <TextView ... />
    <Button ... />
</LinearLayout>

<!-- ✅ After: <merge> 로 깊이 1단계 줄임 -->
<merge xmlns:android="http://schemas.android.com/apk/res/android">
    <TextView ... />
    <Button ... />
</merge>

<!-- 사용 측: -->
<LinearLayout android:orientation="vertical" ...>
    <include layout="@layout/header" />   <!-- merge가 LinearLayout 의 자식으로 풀린다 -->
</LinearLayout>
<!-- 트리 깊이 -1, measure 호출 -1 -->
```

> Compose 의 레이아웃 비용은 `jetpack-compose-internals-deep-dive` 의 Layout/Measure 문서로 이어집니다. View 와는 다른 단일 패스 모델이지만 자식 수에 따른 비용은 비슷한 패턴.

---

## 💻 실험으로 확인하기

### 실험 1: weight 중첩 LinearLayout 의 측정 호출 횟수 카운트

```kotlin
class CountingLinearLayout @JvmOverloads constructor(
    ctx: Context, attrs: AttributeSet? = null
) : LinearLayout(ctx, attrs) {
    companion object { var measureCount = 0; var resetCount = 0 }
    override fun onMeasure(wms: Int, hms: Int) {
        measureCount++
        super.onMeasure(wms, hms)
    }
}

// 테스트: 5단 중첩, 각 단마다 weight=1 자식 2개
// onCreate 후:
Log.d("Layout", "measureCount=${CountingLinearLayout.measureCount}")
// 결과 예:
//   평탄 5개 (weight 없음): 5
//   중첩 5단 + weight: 95 ~ 130 (정확한 값은 자식 패턴에 따라)
//   → 같은 자식 수 대비 measure 호출이 20배 이상
```

### 실험 2: 같은 화면을 LinearLayout / RelativeLayout / ConstraintLayout 로 비교

```kotlin
// FrameMetrics 로 measure/layout 시간 측정
window.addOnFrameMetricsAvailableListener({ _, m, _ ->
    val measureLayout = m.getMetric(FrameMetrics.LAYOUT_MEASURE_DURATION) / 1_000_000.0
    Log.d("MeasureCost", "measureLayout=$measureLayout")
}, Handler(Looper.getMainLooper()))

// 같은 카드 화면 (200 항목 RecyclerView):
//   LinearLayout (weight 중첩 4단):   평균 8.3ms (피크 14ms 드롭)
//   RelativeLayout (의존성 보통):    평균 5.1ms
//   ConstraintLayout (평탄, chain):  평균 1.9ms
```

### 실험 3: Layout Inspector 로 깊이/노드 수 확인

```bash
# Android Studio → View → Tool Windows → Layout Inspector
# 실행 중인 앱 선택 → Live updates 또는 Snapshot
#
# 화면 우측 Component Tree:
#   - 각 노드의 measured size, position
#   - 노드의 "Layout depth" 깊이 표시
#   - 각 노드의 render time 추정치 (Live updates 시)
#
# 분석:
#   깊이 > 8 이면 평탄화 후보
#   weight 가 두 단 이상 겹치면 위험
#   같은 부모 아래 자식이 50개 넘으면 ViewStub/RecyclerView 후보
```

### 측정: Perfetto 의 메인 스레드 트랙에서 보기

```
Perfetto trace 에서 메인 스레드:
  Choreographer#doFrame
    → traversal
      → performMeasure  ← 여기 막대 길이가 measure 패스 합계
      → performLayout
      → performDraw

performMeasure 가 10ms 넘는다면:
  - 깊은 weight LinearLayout 또는 복잡한 RelativeLayout 의심
  - 자식 onMeasure 안에서 객체 할당, 문자열 측정(Paint.measureText) 의심
  - measureText 캐싱 부재
```

---

## ⚡ 성능 임팩트

```
사례 1 — 깊이 12 의 weight 중첩 LinearLayout 트리
  Before:
    노드 200, 깊이 12, weight 중첩 4단
    performMeasure 평균 11ms, 피크 18ms
    스크롤 진입 시 첫 5프레임 연속 드롭
  After:
    ConstraintLayout 평탄화, 의존성 chain 으로 표현
    노드 90, 깊이 3
    performMeasure 평균 1.8ms
    스크롤 첫 진입 jank 사라짐
  분석: 노드 수는 55% 감소했지만 measure 호출 횟수는 95% 감소.

사례 2 — RecyclerView 아이템의 measure 비용
  Before:
    아이템 layout 이 LinearLayout(vertical) 안 LinearLayout(horizontal, weight)
    → 아이템당 measure 호출 ~14회
    → 스크롤 시 prefetch 가 따라가지 못해 빈 아이템 노출
  After:
    ConstraintLayout 으로 평탄화
    → 아이템당 measure 호출 ~4회
    → prefetch 가 한 프레임 내 따라잡음

사례 3 — 같은 노드 수, 같은 깊이지만 measureText 가 핫
  measure 자체는 빠른데 자식 TextView 가 매 measure 마다 긴 문자열 폭 계산
  → Paint.measureText 가 measure 단계의 60% 차지
  → spannable 캐싱 + PrecomputedText 도입
  → measure 단계 5.2ms → 1.4ms
  분석: 깊이/노드 수만이 아니라 측정 안의 일도 본다.
```

---

## 🤔 트레이드오프

```
평탄화 (ConstraintLayout):
  ✅ measure 호출 폭증 회피
  ✅ Layout Inspector 가독성 향상
  ❌ XML 이 길어지고 제약 표현이 복잡해질 수 있음
  ❌ 자식 수가 매우 많을 때 풀이 비용 자체가 ms 단위로 커질 수 있음
     → ConstraintHelper / Flow 로 그룹화

weight 의 trade-off:
  ✅ 동적 비율 분배가 표현 쉬움
  ❌ 2-pass measure 강제 → 깊이마다 곱셈 효과
  → 평탄 1단의 weight 는 OK, 중첩 2단 이상은 위험

RelativeLayout 의 trade-off:
  ✅ 정렬 표현이 직관적 (시각적 의존성)
  ❌ 의존성 복잡할수록 정렬 비용 증가
  → 정렬이 단순하면 ConstraintLayout 으로 옮길 이유 약함

merge / include / ViewStub:
  ✅ 깊이/노드 수 줄이는 직접적 도구
  ❌ XML 가독성 다소 떨어질 수 있음
  → 컴포넌트 재사용성과 깊이의 균형

언제 평탄화하지 말아야 하나:
  뷰가 적고 (< 30) measure 시간이 1ms 미만일 때
  → 측정으로 비용이 보이지 않으면 그대로 두는 것이 유지보수에 유리
```

---

## 📌 핵심 정리

```
measure 와 layout 은 두 패스
  measure: 부모-자식 사이즈 협상 (재귀)
  layout: 위치 결정 (대개 한 번)

핵심 비용 발생 패턴
  [1] LinearLayout + weight 의 2-pass 가 깊이마다 곱해짐
  [2] RelativeLayout 의 의존성 복잡 시 정렬 비용 + 2-pass
  [3] 깊은 트리에서 measure 호출 합계가 폭증
  [4] onMeasure 안의 measureText / 객체 할당

해결 도구
  ConstraintLayout 으로 평탄화 + 의존성 풀이 단일 패스
  <merge> / <include> 로 불필요 래퍼 제거
  ViewStub 으로 초기 미사용 노드 지연
  자식 수 매우 많으면 RecyclerView/LazyColumn

측정
  FrameMetrics.LAYOUT_MEASURE_DURATION
  Perfetto 의 performMeasure / performLayout 슬라이스
  Layout Inspector 의 depth + render time
  필요시 onMeasure 카운터 직접 삽입

연결
  Ch1-03 프레임 생명주기: measure/layout 이 프레임 안 어디인지
  Ch2-04 Compose jank: Compose 는 단일 패스, 그러나 비용 패턴은 유사
  Ch2-05 리스트 성능: 아이템 measure 의 누적 효과
```

---

## 🤔 생각해볼 문제

**Q1.** LinearLayout 의 `weight` 가 자식을 두 번 측정하는 이유를 "남은 공간 분배" 알고리즘으로 설명하라. 만약 한 번에 끝내려면 어떤 정보가 더 필요한가?

**Q2.** 같은 화면을 RelativeLayout 으로 짰을 때와 ConstraintLayout 으로 짰을 때 평균 measure 시간이 거의 같다(둘 다 1.5ms). 그래도 ConstraintLayout 으로 옮길 만한 이유가 있을까?

**Q3.** 깊이 8, 노드 100인 화면이 있는데 performMeasure 가 0.8ms 로 충분히 빠르다. 그런데 같은 화면이 다른 기기에서 동일 측정 시 4ms 가 나온다. 어떤 요인들이 기기별 차이를 만들 수 있는가?

> 💡 **해설**
>
> **Q1.** `weight`는 자식들이 "wrap_content로 차지하는 기본 크기" 를 제외한 나머지 공간을 weight 비율로 분배한다. 그래서 알고리즘은 다음과 같다: (1) 모든 weight 자식의 기본 크기를 알아야 → 첫 measure 패스에서 wrap_content로 측정해 각 자식의 "기본 폭"을 수집한다, (2) 부모 폭에서 기본 폭의 합과 margin·padding을 뺀 "남은 공간"을 weight 비율대로 분배해 각 자식의 최종 폭을 계산, (3) 그 최종 폭을 EXACTLY 모드의 MeasureSpec으로 자식에 다시 measure 호출(두 번째 패스). 한 번에 끝내려면 자식의 "기본 크기"를 사전에 알아야 하는데, 그건 자식 안의 콘텐츠(텍스트, 이미지 크기 등)에 의존하므로 자식을 한 번도 측정하지 않고는 알 수 없다. 자식이 항상 0dp(weight만으로 크기 결정)라면 사실 첫 패스를 건너뛸 수 있고, LinearLayout은 그런 케이스에 약간의 최적화를 한다(`useLargestChild=false`이고 모든 weight 자식이 0dp일 때). 그래서 "weight 쓸 거면 자식 폭을 0dp로 하라"는 조언이 성능 측면에서도 의미가 있다.
>
> **Q2.** 의미가 약하다. 측정 비용이 비슷하면 굳이 옮길 동력이 없다. 다만 다음을 고려할 수 있다: (1) 추후 화면이 복잡해질 가능성(노드 추가, 의존성 추가) — ConstraintLayout이 확장에 더 잘 견딘다, (2) 화면 회전·접이식 폴드폼 팩터·다양한 dp — ConstraintLayout의 chain·bias·guideline이 표현이 더 명확하다, (3) 팀의 일관성 — 한 가지 패턴으로 통일하면 리뷰 비용이 줄어든다. 그러나 이 모두는 "측정 우선" 원칙(Ch1-05)이 말하는 "데이터가 말하지 않으면 옮기지 마라"의 반례에 가깝다. 측정으로 차이가 없다면 다른 우선순위(GC 줄이기, 메인 스레드 IO 제거 등)가 ROI 가 높다.
>
> **Q3.** 기기별 차이를 만드는 요인은 여러 가지다. (1) CPU 주파수와 코어 — 저가형 칩셋은 BIG 코어가 없거나 governor 가 스로틀링한다. measure는 단일 스레드라 단일 코어 성능이 결정적, (2) 메모리/캐시 — View 트리의 객체들이 L2/L3 캐시 적중률에 따라 5~10배까지 차이가 날 수 있다, (3) JIT 상태 — 첫 측정 시 메서드가 인터프리터로 실행되면 수 ms, JIT 후 µs로 떨어진다(Baseline Profile이 있으면 첫 측정부터 AOT로 빠름), (4) 폰트와 텍스트 — measureText는 폰트 캐시/하이팅 캐시에 영향받음, 시스템 폰트가 다르면 측정 다름, (5) 화면 해상도/밀도 — 같은 dp라도 px 변환 후 텍스트 측정 등 비용 차이, (6) 메모리 압박 → GC 발동 → measure 중간에 STW. 진단 절차는 두 기기에서 동일 Perfetto trace를 떠 측정 호출 횟수가 같은지부터 본다(같다면 코어 성능/JIT/GC 문제, 다르다면 자식 LayoutParams 가 기기 dp에 따라 갈렸을 수도). Baseline Profile 적용 후 첫 측정이 빨라지는지가 JIT 영향의 척도가 된다.

---

<div align="center">

**[⬅️ 이전: 오버드로](./02-overdraw.md)** | **[다음: Compose jank ➡️](./04-compose-jank.md)**

</div>
