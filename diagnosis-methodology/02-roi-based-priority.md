# 우선순위 — ROI 기반 최적화 순서

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 전체 jank의 80%를 만드는 20%를 어떻게 데이터로 찾아내는가?
- p50, p95, p99 frame duration은 각각 무엇을 말하는가 — 왜 평균을 보면 안 되는가?
- "체감 개선 × 사용자 비중 / 작업 비용"이라는 ROI를 어떻게 정량화하는가?
- 마이크로 최적화에 한 주 쓰는 것의 기회비용은 얼마인가?
- "측정 없이 최적화"하지 않으려면 어떤 데이터 파이프라인이 필요한가?

---

## 🔍 왜 이게 존재하는가

### 문제: 시간은 유한하고, 후보는 무한하다

```
앱에서 끊김이 일어나는 곳:
  [1] 피드 스크롤 (사용자의 70%가 매일 봄)
  [2] 알림 화면 (사용자의 30%가 가끔 봄)
  [3] 설정 화면 (사용자의 5%가 한 번 봄)
  [4] 프로필 편집 (사용자의 2%가 가끔)
  [5] 인앱 결제 (사용자의 1%가 분기 1회)

엔지니어 시간:
  스프린트 2주, 한 사람당 60시간 가용

후보:
  [1] 피드의 onBindViewHolder 최적화 — 8시간, p95 28→11ms
  [2] 알림의 이미지 디코드 비동기 — 16시간, p95 22→9ms
  [3] 설정의 ListView → RecyclerView — 40시간, p95 18→10ms
  [4] 프로필의 폼 validate 디바운스 — 4시간, p95 14→10ms
  [5] 결제의 SDK 초기화 지연 — 24시간, TTID 1500→900ms

질문: 어느 순서로?
  → 코드 양으로? 후보 [3]
  → 개선폭으로? 후보 [3] (18→10 = 8ms)
  → 둘 다 틀렸다. 사용자 비중 × 빈도 × 체감 × 비용이 답.
  → 본 문서: ROI 분석으로 우선순위 데이터화
```

Ch7-01에서 USE 매트릭스로 "어느 자원의 어디"까지 좁혔다면, 본 문서는 "여러 후보 중 어느 것을 먼저"를 푼다.

---

## 😱 잘못된 접근

### Before: 평균 frame time을 본다

```
대시보드:
  "이번 주 평균 frame time 14.2ms — 16.6ms 예산 안! 정상!"
  → 다음 주: 사용자 보고 "끊겨요" 300건

원인:
  평균 14.2ms = 80%의 프레임은 6ms, 20%의 프레임은 40ms
  사용자가 체감하는 것은 후자
  → 평균이 아니라 분포 꼬리를 봐야 한다.

올바른 지표:
  p50  — 중간값, "보통 프레임"
  p95  — 100 프레임 중 5번째로 나쁜 프레임 (체감 jank 임계)
  p99  — 100 프레임 중 1번째로 나쁜 (심한 jank, ANR 직전)
  max  — 단발성 극단치 (덜 중요)

스크롤 1초 = 60 프레임이면 p95 = 3 프레임이 나쁘다는 뜻.
3개 끊기면 사람은 "끊긴다"고 인식.
```

### Before: 코드 라인 수로 우선순위를 정한다

```
PR 리뷰에서: "후보 [3]이 코드 변경이 가장 많으니까 임팩트도 클 것"
→ 후보 [3]: 설정 화면, 사용자 5%가 한 번 봄
→ 8ms 개선 × 5% 사용자 × 1회/년 = 거의 0의 임팩트
→ 40시간 일했는데 jank rate 변화 0.0001%

같은 40시간을 후보 [1]+[2]+[4]에 쓰면:
  jank rate 18% → 2% (피드+알림+프로필 커버)
  사용자 70%의 매일 경험 개선
  → ROI 차이 수백 배
```

### Before: "내가 보기에 거슬리는 것"을 최적화한다

```
엔지니어의 디바이스: Galaxy S24, RAM 12GB, 120Hz
일반 사용자: Galaxy A12, RAM 4GB, 60Hz

엔지니어가 체감하는 끊김 ≠ 사용자가 체감하는 끊김
→ 엔지니어가 "이 애니메이션이 살짝 끊긴다"고 느끼면 60Hz 사용자는 6배 끊김
→ 또는 반대: 엔지니어는 잘 굴러가는데 저사양 4코어에선 GC가 frame을 부숨

→ 항상 "실 사용자 분포"의 p95 디바이스로 측정
   Play Console의 device 분포 → 하위 30% 모델 1대를 테스트 디바이스로
```

---

## ✨ 올바른 사이클 / 방법론

### 분포 분석 — JankStats로 화면별 누적 jank 시간

JankStats(Ch6-05)는 프로덕션의 모든 프레임을 수집해 분포를 준다.

```kotlin
JankStats.createAndTrack(window) { frameData ->
    val screen = currentScreen()
    val isJank = frameData.isJank
    val durationMs = frameData.frameDurationUiNanos / 1_000_000

    analytics.log(
        "frame",
        "screen" to screen,
        "duration_ms" to durationMs,
        "is_jank" to isJank,
        "user_segment" to userTier,  // 디바이스 등급
    )
}
```

이걸 한 주 모으면 다음과 같은 분포가 나온다.

```
화면별 누적 jank 시간 (1주, 100만 사용자):

screen          frames(M)  jank%  p95(ms)  jank_total(s)
─────────────────────────────────────────────────────────
feed_list         420       4.2%   32       176,400        ← 압도적 1위
home_tab          180       2.1%   24        37,800
notifications     60        3.8%   28        22,800
profile_edit      8         1.9%   18         1,520
settings          12        1.2%   16         1,440
payment           2         0.8%   14           160

→ feed_list 한 화면이 전체 jank 시간의 73%
→ feed + home + notifications = 91%
→ 나머지 모든 화면 = 9%

파레토 80/20:
  3개 화면 (전체의 10%)이 jank 시간의 91% 생성
  → 이 3개를 고치면 전체 jank rate 91% 감소
```

### ROI 공식

```
ROI = (체감 개선 × 사용자 비중 × 빈도) / 작업 비용

체감 개선:
  Δ jank rate × 사용자 인지 함수
  jank rate 18% → 2% = 16%p 감소
  사용자 인지 임계 (≥3 연속 frame drop) 기준으로 정규화

사용자 비중:
  이 화면을 보는 MAU 비율
  feed: 95%, settings: 30%, payment: 8%

빈도:
  화면당 일간 평균 view 수
  feed: 12 views/일, settings: 0.05 views/일

작업 비용:
  엔지니어-시간 + 리스크 (코드 변경 라인, 테스트 표면, 롤백 비용)
```

이 공식으로 후보 5개를 정량화하면.

```
후보             체감Δ   사용자%  빈도/일  비용(h)  ROI
──────────────────────────────────────────────────────────
[1] feed         16%     95%      12      8        2.28
[2] noti decode  13%     30%      0.6      16       0.15
[3] settings RV   8%     30%      0.05     40       0.003
[4] profile debounce  4%  10%     0.02     4        0.0002
[5] payment SDK  TTID   8%       0.003   24       0.000001

→ 우선순위: [1] >> [2] >> 나머지
→ 같은 60시간을 [1]에 8h + [2]에 16h + 회귀방지(Ch7-03)에 36h가 최적
→ [3][4][5]는 다음 분기까지 보류
```

---

## 🔬 내부 동작 원리 — 분포가 알려주는 것

### 1. p50 vs p95 vs p99의 의미

```
60Hz 화면에서 1초 = 60 프레임.

평균이 14ms라는 말은 거의 무의미하다. 분포 형태에 따라:

분포 A (안정):
  p50 = 14ms, p95 = 16ms, p99 = 17ms
  → 거의 모든 프레임이 균일, 끊김 안 보임

분포 B (꼬리 두꺼움):
  p50 = 10ms, p95 = 32ms, p99 = 80ms
  → 평균은 더 좋지만 100 frame 중 5개가 끊김, 1개는 심함
  → 사용자 체감 매우 나쁨

같은 평균이라도 분포 B는 "롤러코스터" — 가장 거슬리는 패턴.
p95/p99를 SLI로 삼는 이유.
```

p95 16ms = 60Hz 예산 정확히 = "방금 턱걸이로 통과". 우리 SLO는 보통 p95 14ms (10% 안전 마진), p99 24ms (1.5 frame). performance-testing 레포의 SLO 설계와 동일한 사고.

### 2. 화면 × 상태 × 디바이스 segment

```
같은 feed_list 화면이라도:

state            p95 frame   비중
────────────────────────────────
Idle             8ms         60%
Scrolling        24ms        25%
Loading          18ms        10%
Refresh          32ms        5%

→ Scrolling state가 jank의 65% 기여 (24ms × 25%)
→ "feed 최적화" 중에서도 "scroll path 최적화"로 좁혀짐

디바이스 segment:
  high-end (≥8GB RAM, 90Hz+)  p95 12ms, 50% 사용자
  mid (4~8GB)                  p95 22ms, 40%
  low (<4GB)                   p95 38ms, 10%

→ mid+low가 사용자의 50%, jank의 80%
→ p95 디바이스는 mid 등급의 frame budget으로 잡아야
```

### 3. 영향력 점수의 누적

```
파레토 도표를 작성:
  x축: 화면 (jank 시간 큰 순)
  y축: 누적 jank 시간 %

100% ┤                                ╭─────────
     │                          ╭────╯
     │                    ╭────╯
 80% ┤            ╭──────╯
     │        ╭──╯              ← 여기까지 = 화면 3개
     │   ╭───╯
 50% ┤───╯
     │
   0%└┬────┬────┬────┬────┬────┬─────────
     feed home noti prof set  pay

→ 가시화하면 "어디서 멈춰야 하는지" 명확
→ 누적 90%까지가 1차 대상, 나머지는 다음 분기
```

### 4. "측정 없는 최적화"의 기회비용

```
시나리오:
  엔지니어 A: 측정 없이 "Compose 안정성 강화"에 1주 작업
              화면별 영향 분포 모름, 일단 코드 다 수정
              jank rate 변화: 18% → 17.4% (마이너스 0.6%p)

  엔지니어 B: JankStats 분포 분석에 4시간
              feed_list ScrollState=Dragging이 73% 차지 확인
              해당 path만 수정에 12시간
              jank rate 변화: 18% → 4% (마이너스 14%p)

  같은 1주 시간, ROI 23배 차이.
  + B는 "왜 좋아졌는가"를 데이터로 설명 가능 → PM 보고 가능
  + A는 "체감으로 좋아진 것 같음" → 회귀 발생 시 추적 불가
```

---

## 💻 실험으로 확인하기 / 진단 절차

### 1. JankStats → BigQuery → 대시보드

```kotlin
// 앱 측: 모든 frame 수집
class FrameLogger(
    private val analytics: Analytics,
) : JankStats.OnFrameListener {
    override fun onFrame(frameData: FrameData) {
        analytics.batch(
            "frame_v2",
            "screen" to currentScreen(),
            "state" to currentInteractionState(),  // Idle/Scrolling/Loading
            "duration_ms" to frameData.frameDurationUiNanos / 1_000_000,
            "is_jank" to frameData.isJank,
            "device_tier" to deviceTier(),  // high/mid/low
            "refresh_rate" to display.refreshRate.toInt(),
        )
    }
}
```

대시보드 쿼리(SQL 예시).

```sql
-- 화면별 jank 시간 분포 (일주일)
SELECT
  screen,
  COUNT(*) AS total_frames,
  COUNTIF(is_jank) AS jank_frames,
  COUNTIF(is_jank) / COUNT(*) * 100 AS jank_pct,
  APPROX_QUANTILES(duration_ms, 100)[OFFSET(50)] AS p50,
  APPROX_QUANTILES(duration_ms, 100)[OFFSET(95)] AS p95,
  APPROX_QUANTILES(duration_ms, 100)[OFFSET(99)] AS p99,
  SUM(IF(is_jank, duration_ms, 0)) / 1000 AS jank_total_sec,
FROM frames
WHERE _PARTITIONDATE >= DATE_SUB(CURRENT_DATE(), INTERVAL 7 DAY)
GROUP BY screen
ORDER BY jank_total_sec DESC
LIMIT 10;
```

이걸 매주 자동으로 돌리고 상위 5개 화면을 스프린트 후보 리스트에 자동 입력.

### 2. ROI 스프레드시트 템플릿

```
| 후보            | 화면          | state      | p95 현재 | p95 목표 | 사용자% | 빈도/일 | 비용(h) | ROI   |
|----------------|--------------|-----------|---------|---------|---------|---------|---------|-------|
| feed scroll    | feed_list    | Scrolling | 32      | 12      | 95%     | 12      | 8       | 2.28  |
| home tab       | home         | Idle      | 24      | 14      | 80%     | 8       | 6       | 1.78  |
| noti decode    | notifications| Loading   | 28      | 10      | 30%     | 0.6     | 16      | 0.15  |

ROI = ((p95현재 - p95목표) × 사용자% × 빈도) / 비용
     = ((32 - 12) × 0.95 × 12) / 8 = 28.5 → 정규화 후 2.28
```

엑셀/시트 하나면 충분. 매 스프린트 plannign에 이 표를 띄우고 위에서부터 선택.

### 3. 디바이스 segment별 분포 확인

```
Play Console → Vitals → Slow rendering
  → 디바이스별 jank 비율 자동 segment
  → 하위 30% 디바이스 모델 5개 확인

테스트 디바이스 풀:
  high-end: Pixel 8 Pro, Galaxy S24 (개발용)
  mid: Pixel 6a, Galaxy A54 (회귀 측정 기준)
  low: Galaxy A14, 저가형 1대 (최종 검증)

→ Macrobenchmark는 항상 mid 디바이스에서 (Ch6-03)
→ p95 SLO는 mid 디바이스의 16.6ms 기준
```

---

## ⚡ 성능 임팩트 / Before-After 비교

```
한 분기(12주) 결과 비교:

추측 기반 우선순위 (이전 분기):
  작업한 화면: 8개 (눈에 띄는 순)
  전체 jank rate: 18% → 14% (4%p 감소)
  엔지니어-주: 24주 투입
  분기당 jank 감소 효율: 0.17%p per 엔지니어-주

ROI 기반 우선순위 (이번 분기):
  작업한 화면: 3개 (상위 91% 차지)
  전체 jank rate: 18% → 3% (15%p 감소)
  엔지니어-주: 12주 투입
  분기당 jank 감소 효율: 1.25%p per 엔지니어-주

→ 효율 7.4배
→ 사용자 보고 (PlayStore 1성 리뷰 중 "끊김" 키워드): 분기당 1100건 → 80건
→ Crashlytics ANR rate: 0.8% → 0.05%

Ch6-03 Macrobenchmark의 회귀 게이트도 ROI 표에 따라 가장 비싼 3화면에만 정밀하게 적용 — 나머지는 일반 회귀 가드.

비용 측면:
  ROI 분석 자체 비용: 분기당 8시간 (대시보드 운영 + planning)
  절약 시간: 12 엔지니어-주
  → 분석 비용 vs 효과 = 1:60
```

---

## 🤔 트레이드오프

```
ROI 우선순위의 한계:
  단기 최적화에 치우침
    저빈도지만 중요한 경험(결제, 회원가입)이 후순위
    → "최소 기준 미달은 무조건 수정" 임계를 별도로
      예: 결제 화면 p95 frame > 22ms = 빈도 무관 P0

  네트워크 효과
    여러 화면이 공통 컴포넌트를 쓰면 한 곳 수정이 다 효과
    ROI 표는 화면별이라 이걸 못 잡음
    → 컴포넌트 단위 분석도 별도 (예: ImageLoader 1개 수정 → 8화면 개선)

  탐색(exploration)과의 균형
    ROI 표는 "지금 보이는 분포" 기반
    → 새 화면, 새 feature는 자동으로 우선순위 낮음
    → 신기능은 "출시 후 N주" 별도 트래킹 룰

  측정 자체의 오버헤드
    JankStats + 분석 파이프라인 = 인프라 비용 + 약간의 앱 부하
    → 작은 앱에선 ROI 표 운영이 과할 수 있음 (스프레드시트 수동도 OK)

p95 vs p99 선택:
  p95를 SLO로 쓰면 1% 사용자의 극단 경험 무시
  p99 SLO는 노이즈에 민감 (한 디바이스의 한 번 GC도 trigger)
  → 보통 p95 SLO + p99 모니터링 알람 분리

엔지니어 동기와의 충돌:
  "재미있는 작업"과 "ROI 높은 작업"이 다를 수 있음
  → ROI 80%, 탐색 20% 같은 시간 할당 가이드
  → 모든 PR을 ROI로 정당화 강요는 burnout
```

---

## 📌 핵심 정리

```
분포가 답이다
  평균 X, p50/p95/p99 O
  화면 × state × device segment 분해
  파레토 80/20: 상위 20%가 jank의 80%

ROI 공식
  ROI = (체감Δ × 사용자% × 빈도) / 비용
  체감Δ = Δp95 frame ms 또는 Δjank rate
  사용자% = 화면 도달 MAU 비율
  빈도 = 화면당 일간 view 수
  비용 = 엔지니어-시간 + 리스크

데이터 파이프라인
  JankStats → analytics → BigQuery → 대시보드
  화면별 누적 jank 시간 주간 자동 집계
  상위 5화면 = 다음 스프린트 후보

함정 회피
  평균만 보기 X → 분포로
  엔지니어 디바이스 X → p95 디바이스
  코드 라인 수 X → 사용자 영향
  눈에 띄는 것 X → 데이터의 상위

연결
  Ch6-05 JankStats — 데이터 수집
  Ch7-01 USE — 화면 안에서 자원 분해
  Ch7-03 회귀 방지 — 작업 후 lock-in
  performance-testing-deep-dive: SLO/SLI 정의
```

---

## 🤔 생각해볼 문제

**Q1.** p95 frame time이 16ms인데 사용자 NPS의 "끊긴다" 보고가 늘었다. 어떤 추가 지표를 봐야 하는가?

**Q2.** ROI 1위 후보가 "비용 80시간 / 개선 큼", 2위가 "비용 4시간 / 개선 중간"이다. 어느 것부터 시작해야 하는가?

**Q3.** 작은 앱(MAU 5000)이라 JankStats 데이터 양이 부족해 분포가 노이즈에 묻힌다. ROI 우선순위는 어떻게 정해야 하는가?

> 💡 **해설**
>
> **Q1.** p95가 16ms로 보이는데 보고는 늘었다면 (a) p99/max를 본다 — p99가 80ms를 넘는다면 "보통은 멀쩡한데 1%의 순간이 극단적으로 나쁜" 패턴이고 사람은 그 1%를 기억한다. (b) 분포를 화면별/state별로 쪼갠다 — 전체 평균은 정상인데 특정 화면(결제, 검색)의 p95가 40ms일 수 있다. (c) 사용자 segment를 확인한다 — high-end 디바이스의 p95는 좋고 low-end의 p95는 40ms이면 보고는 후자에서 온다. (d) 동시에 ANR rate, Crashlytics, INP를 본다 — frame은 정상인데 입력 지연(INP)이 길어진 경우(예: MessageQueue 적체). 단일 지표로 결론 내지 말고 항상 분포 + segment + 다른 신호를 교차 검증한다.
>
> **Q2.** 2위부터 시작해야 한다. 이유는 (a) 빠른 release cycle — 4시간 작업은 같은 스프린트에서 출시되고 회귀 측정이 1주 안에 가능, 80시간은 다음 분기까지 데이터 확인 불가, (b) 위험 분산 — 4시간 후보 5개를 먼저 하면 1개가 실패해도 전체 영향 작음, 80시간 단일 후보가 회귀를 만들면 분기 전체 손실, (c) 학습 효과 — 4시간 작업으로 진단 사이클을 익힌 다음 80시간 후보에 들어가야 실수가 적음, (d) ROI 자체가 "비용 분모"를 가지므로 동일 ROI라도 절대 비용이 작은 것이 risk-adjusted ROI는 더 높다. 다만 80시간 후보가 "다음 분기 핵심 OKR"라면 병렬로 시작 — 한 사람은 4시간 후보들로 quick win, 다른 사람은 80시간 후보 분해 작업 시작. 우선순위는 진공의 ROI 숫자가 아니라 일정·인력·리스크를 함께 본다.
>
> **Q3.** (a) Synthetic 측정 비중을 늘린다 — Macrobenchmark(Ch6-03)는 MAU와 무관하게 재현 가능한 숫자를 준다. 화면별 5회 반복 측정으로 분포 추정. (b) 사용자 segment를 거시 카테고리로 묶는다 — 디바이스 5개 등급 대신 high/low 2개로, 화면 30개 대신 핫패스 5개로. 표본이 작을 땐 차원을 줄여야 노이즈에서 신호가 보인다. (c) 정성적 신호 활용 — PlayStore 리뷰, 사용자 지원 티켓의 키워드 분석으로 "어느 화면이 자주 언급되는가". (d) 가장 큰 사용자 segment의 p95 하나만 SLO로 — 작은 앱은 SLO 1개로 충분, segment 분리는 성장 후. (e) ROI 표보다 "절대 기준" 우선 — 모든 화면의 p95 ≤ 18ms를 목표로 하고 미달한 화면 순서대로 작업. MAU가 커지면 ROI 분포 분석으로 자연 진화.

---

<div align="center">

**[⬅️ 이전: 병목 특정](./01-bottleneck-isolation.md)** | **[다음: 회귀 방지 ➡️](./03-preventing-regression.md)**

</div>
