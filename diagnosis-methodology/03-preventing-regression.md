# 회귀 방지 — 성능 예산과 CI 알림

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "성능 예산(performance budget)"은 무엇이며 어떻게 정의하는가? SLO/SLI와는 어떻게 다른가?
- Macrobenchmark를 CI에 통합해 "이 PR이 성능을 5% 떨어뜨림"을 어떻게 자동 감지하는가?
- JankStats 프로덕션 데이터와 CI 측정 데이터를 어떻게 연결하는가?
- 회귀 알림에서 "노이즈 vs 실제 회귀"를 어떻게 구분하는가?
- performance-testing 레포의 SLO 사고가 안드로이드에 어떻게 적용되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 한 번 고친 jank는 6개월 후 다시 들어온다

```
Q1: 엔지니어 3명이 4주 작업 → feed 화면 p95 32ms → 12ms
Q2: 출시, 사용자 보고 90% 감소
Q3: 새 feature 추가 (라이브 알림, 광고 SDK 통합)
Q4: 같은 화면 p95 다시 24ms — 사용자 보고 재증가

원인 추적:
  분기 사이에 50+ PR이 머지됨
  각 PR은 functional test 통과
  그러나 누구도 "이 PR이 feed의 frame time을 4ms 늘렸다"를 보지 못함
  → 4ms × 6 PR = 24ms 증가, 한 번에 들어오면 보였을 것
  → 점진적 회귀(creeping regression)는 사후 발견 시 책임자 찾기도 불가

→ 본 문서: 회귀를 PR 단위로 차단하는 자동 게이트
```

Ch7-02의 ROI로 고친 것을 Ch7-03이 지킨다. 한 번 작업한 화면의 성능 예산을 CI가 매 PR마다 검증한다.

---

## 😱 잘못된 접근

### Before: "QA가 잡아주겠지"

```
회귀 방지 = 출시 전 수동 QA
  엔지니어가 새 빌드를 만들면
  → QA가 주요 시나리오 손으로 실행
  → "느린 것 같다"는 주관 보고

문제:
  [1] 사람 눈으로 4ms 차이를 못 본다 (>20ms는 감지 가능)
  [2] QA 디바이스와 일반 사용자 디바이스가 다름
  [3] 매 PR 단위 측정 불가 → 분기 말 빌드에 회귀 누적
  [4] "느린 것 같다"는 재현 불가, 책임자 추적 불가

→ 4ms 회귀가 5개 누적되어 출시 → 사용자 보고 폭증 → 핫픽스
→ 이미 늦었다.
```

### Before: 단발 측정으로 회귀 판단

```
PR 머지 후 한 번 Macrobenchmark 돌림:
  before: p95 12ms
  after:  p95 13.5ms
  → "12.5% 회귀!" → revert

다음 PR도 같은 방법:
  before: p95 13.5ms (그대로? revert 안 됐나?)
  after:  p95 11ms
  → "8% 개선!"

실제로는 단발 측정의 노이즈 ±15%
  → 11ms도 13.5ms도 모두 같은 분포 (p95 ~12 ± 2)
  → 노이즈를 회귀로 오인 → 잘못된 revert → 다음에 진짜 회귀 무시

올바른 방법:
  N회 반복 (보통 5~10회)
  중간값 또는 평균 ± 표준편차
  통계적 유의성 검정 (t-test 등)
  → "유의한 회귀" 임계 정의 (예: p<0.05 & Δ>5%)
```

### Before: 성능 예산을 "안 정한다"

```
"우리 앱은 빠르게 만들자" — 막연한 목표
→ 어디가 빠른지, 얼마나 빨라야 하는지 합의 없음
→ PR 리뷰: "이 정도면 괜찮지?" "음 조금 느린 듯" → 주관 충돌

성능 예산이 필요한 이유:
  [1] 합의된 임계값이 있어야 자동화 가능
  [2] 임계 초과 시 PR 차단의 정당성
  [3] 점진적 회귀를 절대 기준으로 막음
```

---

## ✨ 올바른 사이클 / 방법론

### 성능 예산의 3계층

```
계층 1: SLO (Service Level Objective)
  비즈니스 약속, 사용자에게 보장하는 수준
  예: "p95 cold start ≤ 1500ms in 95% of sessions"
  변경 빈도: 분기, OKR 단위
  소유자: 프로덕트 + 엔지니어링 리더십

계층 2: 성능 예산 (Performance Budget)
  화면/시나리오별 CI 임계값
  예: feed_list p95 frame ≤ 14ms (Macrobenchmark)
       cold TTID ≤ 800ms (StartupBenchmark)
       allocations per scroll ≤ 5MB
  변경 빈도: 월, 새 화면 추가 시
  소유자: 안드로이드 팀

계층 3: 마이크로 가드 (Micro Guards)
  핵심 메서드/path의 단위 임계
  예: onBindViewHolder ≤ 2ms (Microbenchmark)
       bitmap decode ≤ 8ms
  변경 빈도: 주, PR 단위
  소유자: 해당 코드 owner
```

performance-testing 레포의 SLO/SLI/Error Budget과 정확히 같은 구조. 안드로이드는 추가로 "디바이스 segment"가 변수로 들어간다.

### CI 통합 — Macrobenchmark가 게이트

```yaml
# .github/workflows/perf.yml
name: Performance Check
on: pull_request

jobs:
  macrobenchmark:
    runs-on: [self-hosted, android-perf-pixel-6a]  # 고정 디바이스
    steps:
      - uses: actions/checkout@v4
      - name: Build benchmark
        run: ./gradlew :benchmark:assembleRelease
      - name: Run benchmark (5 iterations)
        run: ./gradlew :benchmark:connectedReleaseAndroidTest \
             -Pandroid.testInstrumentationRunnerArguments.iterations=5
      - name: Compare with baseline
        run: ./scripts/compare-benchmark.py \
             --baseline=main \
             --current=HEAD \
             --threshold-pct=5
        # exit 1 if any metric regressed > 5%
      - name: Comment on PR
        if: failure()
        uses: actions/github-script@v7
        # ...
```

비교 스크립트는 다음과 같이 동작.

```python
# scripts/compare-benchmark.py 의 핵심 로직
def compare(baseline_runs, current_runs, threshold_pct=5):
    """
    baseline_runs: List[float]  # main 브랜치 5회 측정
    current_runs:  List[float]  # PR 브랜치 5회 측정
    """
    import statistics
    from scipy import stats

    base_p95 = statistics.quantiles(baseline_runs, n=20)[18]  # p95
    curr_p95 = statistics.quantiles(current_runs, n=20)[18]

    delta_pct = (curr_p95 - base_p95) / base_p95 * 100

    # 통계 유의성: Mann-Whitney U (분포 가정 없음)
    _, p_value = stats.mannwhitneyu(baseline_runs, current_runs)

    is_regression = delta_pct > threshold_pct and p_value < 0.05

    return {
        "base_p95": base_p95,
        "curr_p95": curr_p95,
        "delta_pct": delta_pct,
        "p_value": p_value,
        "is_regression": is_regression,
    }
```

---

## 🔬 내부 동작 원리 — 자동화 파이프라인

### 1. PR 단위 측정 — 노이즈를 이기는 통계

```
디바이스 노이즈 원인:
  - 다른 프로세스 (system_server, surfaceflinger 변동)
  - CPU governor의 frequency scaling
  - 발열에 의한 throttling
  - 백그라운드 GC

저감 기법:
  [1] 고정 디바이스 (CI runner) — VM/공유 자원 X
  [2] Airplane mode + WiFi off (네트워크 변동 제거)
  [3] CPU governor을 performance로 고정 (Macrobenchmark가 자동 처리)
  [4] 매 측정 전 1분 idle (발열 안정화)
  [5] N회 반복, 중간값 또는 median absolute deviation

이래도 ±5% 노이즈는 남음 → 임계를 5%로 잡는 이유.
점진적 1%, 2% 회귀는 한 PR에선 못 잡지만 7일 trend에서 잡힘.
```

### 2. Trend 모니터링 — PR 게이트 + 일일 trend

```
PR 게이트 (즉시):
  단일 PR에서 5% 이상 + p<0.05 → 차단
  → 큰 회귀 차단

일일 trend (사후):
  main 브랜치에서 매일 1회 benchmark
  7일 이동평균 vs 14일 이동평균
  → 점진적 1~2% 회귀 누적 감지
  → 알림: "지난 2주간 p95가 12ms → 14ms 누적 증가"
  → 담당자가 git log 분석으로 원인 PR 추적

두 단계 모두 필요:
  PR 게이트만으로는 "5% 미만의 작은 회귀가 6개 누적" 못 막음
  Trend만으로는 큰 회귀가 출시 후 발견됨
```

### 3. JankStats 프로덕션 연동 — 현실 검증

```
CI 측정 (synthetic):
  고정 디바이스, 고정 시나리오, 5회 반복
  강점: 재현 가능, 노이즈 작음
  약점: 실 사용자 환경과 다름

JankStats (real user monitoring):
  실제 디바이스, 실제 사용 패턴, 무한 표본
  강점: 사용자 체감 직접 측정
  약점: 노이즈 크고, 회귀 인지가 출시 후

이 둘을 연결:
  [1] CI는 PR 차단 (5% 이상 즉시)
  [2] 매 릴리스 빌드는 JankStats 분포로 검증
       Crashlytics/Firebase Performance + 자체 대시보드
       v1.0 → v1.1: feed_list p95 12ms → 13ms (정상)
       v1.1 → v1.2: feed_list p95 13ms → 19ms (회귀!)
  [3] 회귀 감지 시 Bisect — v1.2의 PR들을 binary search로 원인 격리
```

### 4. 알림 시스템 — 누가 무엇을 받는가

```
[CI 게이트 실패]
  → PR comment (담당 reviewer + author)
  → 차단됨, 명시적 override 필요 (perf-team 승인)
  → Slack #android-perf 알림

[일일 trend 회귀]
  → Slack #android-perf
  → 자동 Jira ticket (assignee = 코드 area owner)
  → 1주 안에 분석 + 해결 또는 SLO 재조정

[프로덕션 회귀 (JankStats / Vitals)]
  → PagerDuty (심각도에 따라)
  → SLO 위반 시 release 차단 또는 rollback 검토
  → 매주 perf review에서 검토

가짜 알림 vs 진짜 알림:
  노이즈로 인한 가짜 알림이 30% 넘으면 사람이 무시하기 시작
  → CI runner를 더 안정화, threshold 조정
  → 알림 정확도가 곧 시스템 신뢰도
```

---

## 💻 실험으로 확인하기 / 진단 절차

### 1. 첫 Macrobenchmark 모듈 추가

```kotlin
// :benchmark/src/androidTest/.../StartupBenchmark.kt
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {

    @get:Rule
    val rule = MacrobenchmarkRule()

    @Test
    fun coldStartup() = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(StartupTimingMetric()),
        iterations = 10,
        startupMode = StartupMode.COLD,
    ) {
        startActivityAndWait()
    }

    @Test
    fun feedScrollJank() = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(FrameTimingMetric()),
        iterations = 5,
        startupMode = StartupMode.WARM,
    ) {
        startActivityAndWait()
        val list = device.findObject(By.res("feed_list"))
        list.fling(Direction.DOWN)
        device.waitForIdle()
    }
}
```

### 2. 베이스라인 캡처 + 임계 정의

```bash
# main 브랜치에서 베이스라인 측정
./gradlew :benchmark:connectedReleaseAndroidTest

# 결과를 baseline.json으로 커밋
# {
#   "coldStartup":      { "p50": 720,  "p95": 880,  "p99": 1020 },
#   "feedScrollJank":   { "p50": 8.2,  "p95": 12.4, "p99": 18.6 }
# }
```

각 메트릭에 임계 정의.

```yaml
# perf-budget.yaml
budgets:
  coldStartup:
    p95: 950ms    # 베이스라인 880ms + 8% 여유
    regression_threshold_pct: 5
  feedScrollJank:
    p95: 14ms     # 60Hz 16.6ms - 안전 마진
    regression_threshold_pct: 5
```

### 3. GitHub Actions 워크플로

```yaml
on:
  pull_request:
    paths:
      - 'app/**'
      - 'feature/**'

jobs:
  perf-check:
    runs-on: [self-hosted, pixel-6a-perf]
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }

      - name: Measure HEAD
        run: ./gradlew :benchmark:connectedReleaseAndroidTest
      - run: mv benchmark/build/outputs/benchmark.json head.json

      - name: Checkout base
        run: git checkout origin/${{ github.base_ref }}
      - name: Measure base
        run: ./gradlew :benchmark:connectedReleaseAndroidTest
      - run: mv benchmark/build/outputs/benchmark.json base.json

      - name: Compare
        run: python scripts/compare-benchmark.py base.json head.json \
             --budget perf-budget.yaml
        # exit 1 on regression

      - name: PR comment
        if: always()
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const report = fs.readFileSync('compare-report.md', 'utf8');
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: report,
            });
```

### 4. PR comment 예시

```
## Performance Check

| Metric          | Base      | HEAD      | Δ       | Threshold | Status |
|-----------------|-----------|-----------|---------|-----------|--------|
| coldStartup p95 | 880ms     | 905ms     | +2.8%   | 5%        | PASS   |
| feedScroll p95  | 12.4ms    | 13.9ms    | +12.1%  | 5%        | FAIL   |

### feedScroll regression detected

5 iterations of base: [12.1, 12.4, 12.6, 12.4, 12.3]
5 iterations of HEAD: [13.5, 14.0, 14.2, 13.8, 13.9]
p-value (Mann-Whitney): 0.008

[View benchmark trace](https://...)
[How to debug perf regressions](...)

cc @perf-team
```

---

## ⚡ 성능 임팩트 / Before-After 비교

```
회귀 방지 시스템 도입 전후 (앱 MAU 200만, 안드 팀 6명):

Before (수동 QA + 분기 말 측정):
  분기당 회귀 발견: 평균 8건 (사후)
  회귀 → 사용자 보고 → 분석 → 핫픽스: 평균 14일
  분기말 jank rate 변동: ±8%p (예측 불가)
  엔지니어 시간 소비: 회귀 fire-fighting 분기당 12 엔지니어-주
  사용자 보고: 분기당 평균 800건 ("끊김" 키워드)

After (CI 게이트 + 일일 trend + JankStats 모니터링):
  분기당 회귀 발견: 평균 22건 (사전, PR 단계에서 차단)
  PR 단계 차단으로 머지된 회귀: 분기당 1~2건
  분기말 jank rate 변동: ±0.5%p (예측 가능)
  엔지니어 시간 소비:
    인프라 유지 분기당 2 엔지니어-주
    PR 차단 대응 평균 30분/건 × 22건 = 11시간
  사용자 보고: 분기당 평균 60건 (92% 감소)

투자 회수:
  초기 셋업: 1 엔지니어-주 (CI runner, Macrobenchmark, 비교 스크립트)
  유지: 2 엔지니어-주/분기
  절약: 12 엔지니어-주/분기 (fire-fighting 시간)
  → 5:1 ROI, 매 분기 누적
```

추가로 release confidence가 올라간다. 출시 직전에 "이번 릴리스가 성능 회귀가 없다"는 게 데이터로 보장되니, PM/마케팅과의 일정 조율이 훨씬 수월해진다.

---

## 🤔 트레이드오프

```
CI 비용 vs 정확도:
  PR마다 10회 반복 측정 = 30~60분/PR
  팀이 크면 빌드 큐 적체
  → 핫패스 화면만 측정 (4~5개), 나머지는 일일 trend
  → CI runner를 분기 단위로 늘림

False positive 관리:
  threshold 5%는 안전하지만 작은 진짜 회귀를 놓침
  threshold 3%는 진짜 회귀 더 잡지만 노이즈 false positive 증가
  → 시작은 5%로, 시스템 안정화 후 3%로 단계적 조정
  → 화면별 다른 threshold도 가능 (핫패스는 엄격)

성능 예산의 "동결" 문제:
  한번 정한 임계가 영구화되면 새 feature 추가에 마찰
  예: 새 인터랙션 추가 시 p95 12ms → 14ms는 "예산 내 정상 증가"인데 차단됨
  → 임계 변경 protocol 명확화 (PR + perf-team review)
  → "feature 추가 명목"의 예산 증액과 "회귀"를 명시 분리

SLO와 PR 게이트의 분리:
  SLO는 사용자 약속, 변경 신중
  PR 게이트는 엔지니어링 도구, 자주 조정 가능
  → 둘을 같은 숫자로 잡으면 CI 노이즈 때문에 SLO 자주 흔들림
  → 게이트 임계 < SLO 임계 (예: 게이트 14ms, SLO 16ms)

자동화의 한계:
  Macrobenchmark는 시나리오 기반 — 새 화면은 매번 새 benchmark 추가
  실 사용자 jank의 long tail은 CI에서 못 잡힘 (특정 디바이스 X 특정 데이터)
  → JankStats real user monitoring과 병행 필수
  → CI는 "회귀 안 들어옴" 보장, JankStats는 "사용자가 실제로 어떻게 겪나"

가짜 경보의 누적 비용:
  noise로 인한 차단이 잦으면 엔지니어가 "override 먼저" 패턴화
  → override 횟수 자체를 모니터링
  → 월 override > 10건이면 시스템 신뢰도 점검 시그널
```

---

## 📌 핵심 정리

```
3계층 성능 예산
  SLO        — 사용자 약속 (cold start p95 ≤ 1.5s)
  Budget     — CI 임계 (feed_list p95 frame ≤ 14ms)
  Micro      — 메서드 가드 (onBind ≤ 2ms)

CI 게이트
  Macrobenchmark + PR 단위 5회 반복
  통계 검정 (p<0.05) + threshold (>5%) 조합
  PR comment + Slack 알림 + 명시적 override 프로토콜

일일 trend
  main 브랜치 매일 1회
  7일 vs 14일 이동평균
  점진적 회귀 (1~2% × N PR) 감지

프로덕션 연동
  JankStats → 대시보드 → release별 검증
  Crashlytics ANR rate, Vitals → SLO 모니터링
  Bisect로 회귀 PR 격리

노이즈 관리
  고정 디바이스, airplane mode, performance governor
  N회 반복 + 통계 검정
  threshold 5% 시작, 안정화 후 3%

연결
  Ch6-03 Macrobenchmark — 측정 엔진
  Ch6-05 JankStats — 프로덕션 데이터
  Ch7-02 ROI — 어디부터 budget 잡을지
  performance-testing-deep-dive: SLO/Error Budget 사고
```

---

## 🤔 생각해볼 문제

**Q1.** CI 게이트가 PR을 차단했는데, 5회 반복 측정 결과가 [12, 12.5, 14, 12.3, 12.4]ms로 한 번만 튀었다. revert해야 하는가?

**Q2.** JankStats 프로덕션 데이터에서는 회귀가 보이는데 CI Macrobenchmark는 통과한다. 무엇을 의심해야 하는가?

**Q3.** 성능 예산을 처음 도입하는 팀에 단 하나의 임계만 자동화한다면 무엇을 골라야 하는가?

> 💡 **해설**
>
> **Q1.** 보통 revert 안 한다. 한 outlier(14ms)는 시스템 노이즈(예: 백그라운드 GC, system 작업 한 번)일 가능성이 높다. 중간값(median)을 보면 12.4ms로 베이스와 차이 없다. 통계 검정(Mann-Whitney나 t-test)을 돌리면 p-value가 > 0.05로 유의하지 않을 것이다. 비교 스크립트가 "단순 max" 또는 "단순 mean"만 본다면 false positive를 만든다. 올바른 비교는 (a) 중간값 또는 trimmed mean(상하위 10% 제거), (b) 통계 유의성 검정, (c) 같은 베이스에 대한 베이스라인 변동 폭과 비교(만약 베이스가 ±2ms 변동이면 +1.5ms는 noise). 다만 이게 자주 일어나면 CI runner 자체 안정화 점검 — 다른 프로세스 격리, 디바이스 reboot 주기, thermal 안정화 시간 늘리기. 노이즈 폭이 작아져야 시스템 신뢰도가 유지된다.
>
> **Q2.** 여러 원인 후보. (a) 디바이스 segment 차이 — CI는 Pixel 6a 하나, 프로덕션은 저가형 5종 포함. 회귀가 저가형에서만 발현되는 코드(예: GC 압박, 큰 메모리). 처방: CI에 low-tier 디바이스 runner 추가. (b) 데이터 의존 회귀 — CI는 synthetic 데이터(10개 항목), 프로덕션은 실 사용자 데이터(1000+ 항목, 다양한 형태). 처방: CI 시나리오에 큰 데이터 케이스 추가. (c) 시나리오 누락 — feed_scroll만 측정 중인데 회귀는 feed_detail에서 발생. 처방: 화면별 benchmark 확장. (d) 환경 차이 — CI는 airplane mode, 프로덕션은 백그라운드 sync/push 통지가 메인 스레드 메시지 큐를 점유. 처방: Perfetto 트레이스를 양쪽에서 비교. (e) 시간 분포 — CI는 5회 평균이라 short-burst 회귀(특정 시간대만)를 못 잡음. 항상 "CI는 baseline, JankStats가 ground truth"로 두고 불일치 시 CI 갭을 메우는 방향.
>
> **Q3.** 하나만 고른다면 **cold start TTID p95** 임계를 권장한다. 이유는 (a) 측정이 가장 안정적 — StartupBenchmark는 노이즈가 작고 ±3% 수준, (b) 비즈니스 영향 직결 — TTID 1초 증가 = 신규 가입 전환율 7% 감소 같은 직접 상관, (c) 회귀 원인 추적 쉬움 — Application.onCreate 안의 새 초기화 코드, 새 ContentProvider, 새 DI 모듈이 보통 원인이라 PR 단위 추적 명확, (d) 모든 사용자가 매일 1회 이상 경험 — ROI 단위 최고, (e) 한 번 셋업하면 모든 새 PR을 자동 가드. 다음으로 추가한다면 핵심 화면(MAU 상위 1~3개)의 frame p95. jank rate나 ANR rate는 노이즈 크고 PR 단위 변동 측정이 어렵다 — 일일/주간 trend 모니터링으로 두고 PR 게이트는 startup + 핵심 화면 frame부터 시작.

---

<div align="center">

**[⬅️ 이전: 우선순위 — ROI](./02-roi-based-priority.md)** | **[다음: 종합 진단 사례 ➡️](./04-end-to-end-case.md)**

</div>
