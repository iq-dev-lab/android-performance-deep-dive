# 병목 특정 — 증상에서 원인까지의 사이클

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "앱이 끊긴다"는 모호한 보고를 받았을 때 첫 번째로 캡처해야 하는 트레이스는 무엇인가?
- USE 방법론(Utilization, Saturation, Errors)을 안드로이드의 메인 스레드·GPU·메모리·네트워크에 어떻게 매핑하는가?
- Android Studio Profiler와 Perfetto는 무엇을 다르게 보는가 — 언제 어느 쪽을 선택하는가?
- "가설 → 검증" 사이클을 데이터로 닫는다는 것은 구체적으로 어떤 절차인가?
- 백엔드 SRE의 USE와 안드로이드의 USE는 어디가 같고 어디가 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: "끊긴다"는 증상은 원인이 아니다

```
사용자 보고:
  "스크롤할 때 끊겨요"
  "이 화면에서 자꾸 멈춰요"
  "느려요"

→ 다섯 가지가 모두 이렇게 보고됨
  [1] 메인 스레드에서 IO를 한다
  [2] 매 프레임 큰 비트맵을 디코드한다
  [3] GC가 16ms마다 9ms STW
  [4] measure 패스가 22ms (뷰 계층이 깊음)
  [5] RenderThread가 GPU 백프레셔로 막힘

증상은 같지만 원인이 다르고, 처방도 다르다.
"메인 스레드 IO 옮기기"로 [4][5]는 절대 안 고쳐진다.

→ 본 문서: "증상 → 측정 → 가설 → 검증" 사이클을 정형화
```

증상에서 곧장 처방으로 점프하면 90%의 시간을 잘못된 곳에 쓴다. Ch1-05 측정 우선 원칙에서 본 것처럼, 한 프레임 16.6ms의 어디서 깨지는지를 **숫자**로 특정한 다음에야 처방이 시작된다.

---

## 😱 잘못된 접근

### Before: 증상으로부터 원인을 추측한다

```
보고: "스크롤이 끊긴다"
추측: "리스트 항목이 많아서 그렇겠지" → RecyclerView를 LazyColumn으로 교체
결과: 1주일 작업, p95 frame 28ms → 27ms (변화 없음)
실제 원인: 항목 ImageView에서 onBindViewHolder가 메인 스레드 디코드를 트리거

비용:
  엔지니어 1주
  코드 리뷰 + QA + 배포
  실제 문제는 그대로
  → "최적화했는데 왜 사용자 보고가 줄지 않냐"는 PM 질문
```

### Before: 도구를 하나만 본다

```
"Profiler에서 CPU가 70%니까 CPU 바운드네"
→ 메인 스레드 색깔만 보면 70% 활성
→ 그러나 그 활성의 60%는 binder transaction 대기 (IPC)
→ 실제 CPU work는 28%
→ Profiler 단일 뷰는 "스레드가 깨어있다"와 "CPU를 쓴다"를 구분 못함

Perfetto의 sched 트랙을 같이 봐야:
  Running (실제 CPU)
  Runnable (대기)
  Sleeping (블록)
  를 색깔로 구분 가능
→ 도구 하나로 결론 내는 것이 진단의 가장 흔한 실수
```

---

## ✨ 올바른 사이클 / 방법론

### USE 방법론을 안드로이드에 매핑

리눅스 성능 분석의 USE(Brendan Gregg)는 모든 리소스에 대해 다음 세 가지를 본다.

```
Utilization  — 리소스가 일을 하고 있는 비율 (0~100%)
Saturation   — 일이 적체된 정도 (큐 길이, 대기 시간)
Errors       — 명시적 오류 (timeout, drop, dispatch fail)
```

안드로이드 4대 자원에 적용하면.

```
┌────────────────┬─────────────────────┬───────────────────────┬─────────────────────┐
│ 리소스          │ Utilization         │ Saturation            │ Errors              │
├────────────────┼─────────────────────┼───────────────────────┼─────────────────────┤
│ 메인 스레드     │ 프레임당 CPU 사용 ms │ MessageQueue depth    │ ANR, frame drop     │
│ GPU             │ RenderThread 점유율  │ GPU pending frames    │ 백프레셔, surface   │
│                │                     │ (composition queue)   │ 거부                │
│ 메모리          │ 힙 사용량 / max heap │ GC pause time/sec     │ OOM, LMK kill       │
│ 네트워크        │ 활성 동시 요청       │ 큐잉된 요청 + p95 RTT  │ timeout, 5xx        │
└────────────────┴─────────────────────┴───────────────────────┴─────────────────────┘
```

performance-testing 레포에서 본 백엔드 USE와 정확히 같은 사고법이다. 다만 안드로이드는 "한 호스트의 한 사용자"라서 자원 풀이 매우 작고, 메인 스레드라는 **단일 스레드 병목**이 추가된다는 점이 다르다.

### 진단 사이클

```
[1] 증상 분류
    jank (프레임 드롭) / ANR / 느린 시작 / OOM / 발열·배터리
    → 각 증상별로 1차 트레이스 도구가 다르다

[2] 1차 트레이스 캡처 — "어느 자원의 USE가 비정상인가"
    jank        → Perfetto (Expected/Actual Timeline)
    ANR         → /data/anr/traces.txt + Perfetto
    느린 시작    → Macrobenchmark StartupBenchmark + Perfetto cold trace
    OOM         → Profiler 메모리 + heap dump
    발열         → Perfetto power / cpu freq 트랙

[3] 가설 형성
    "메인 스레드의 Saturation 비정상 (MessageQueue depth 80+)"
    "GPU Utilization 정상, RenderThread Saturation 비정상"
    "메모리 Errors (1초당 GC 12회)"
    → 한 문장으로 쓸 수 있어야 가설

[4] 가설 검증 — 작은 실험으로 분리
    Perfetto의 슬라이스 SQL 쿼리, 코드 일부 비활성화,
    A/B 비교, dummy 데이터로 대체 등

[5] 처방 + 회귀 측정
    Macrobenchmark before/after, Ch7-03의 회귀 알림
```

---

## 🔬 내부 동작 원리 — 도구 선택의 결정 트리

### 1. Profiler vs Perfetto — 무엇을 다르게 보는가

```
Android Studio Profiler:
  앱 프로세스 내부 시점 — 메서드 호출, 객체 할당, 네트워크 요청
  Sample/Instrumented method trace, allocation tracker, network inspector
  강점: 코드 라인까지 매핑, 개발 중 빠른 반복
  약점: 시스템 측 정보 부족 (sched, binder, GPU, 다른 프로세스)
        Instrumented는 overhead가 커서 절대 시간 왜곡

Perfetto / systrace:
  시스템 전체 시점 — 커널 스케줄러, binder, IRQ, GPU, 모든 프로세스
  Expected/Actual Timeline으로 jank 프레임 식별
  강점: 메인 스레드가 sleep인지 runnable인지 running인지 구분
        앱 외부(system_server, surfaceflinger)의 영향 가시화
  약점: 메서드 단위 호출까지는 안 보임 (custom Trace.beginSection 필요)

결정 기준:
  "내 앱의 코드가 어디서 시간을 쓰는가" → Profiler
  "내 앱이 왜 일을 못하고 있는가 (대기, 컨텍스트 스위치, 외부 의존)" → Perfetto
  → 보통 Perfetto로 시작 → 의심 영역을 Profiler로 줌인
```

### 2. 증상별 1차 도구 결정 트리

```
증상이 들어왔을 때 무엇을 먼저 캡처하는가.

┌─ jank (프레임 끊김)
│   ├─ 재현 가능 → Perfetto (10s, gfx + view + sched + dalvik)
│   │             → Expected/Actual Timeline 트랙
│   │             → 깨진 프레임 슬라이스를 클릭
│   │             → 메인 스레드 시간 분해 (Trace.beginSection 활용)
│   └─ 프로덕션만 → JankStats (Ch6-05) 분포 수집
│                  → 상위 화면/state 선정 후 사내 재현 시도
│
├─ ANR
│   ├─ 디바이스 보유 → /data/anr/traces.txt + Perfetto
│   │                  → 메인 스레드 스택 + sched 트랙
│   └─ 프로덕션만 → Play Console Android Vitals → ANR 스택
│                  → ANR rate 분포 → 화면별 분해
│
├─ 느린 시작 (cold)
│   ├─ Macrobenchmark StartupBenchmark (재현 가능)
│   ├─ Perfetto cold trace (Process.start ~ first frame)
│   └─ Ch4-01의 TTID/TTFD 단계로 비용 분해
│
├─ OOM / 메모리 누수
│   ├─ LeakCanary (자동 감지)
│   ├─ Profiler heap dump → dominator tree
│   └─ Perfetto의 process memory 트랙 (LMK 트리거)
│
└─ 발열 / 배터리
    └─ Battery Historian + Perfetto power 트랙
```

### 3. USE 측정값을 Perfetto SQL로 직접 쿼리

Perfetto는 트레이스를 SQL로 질의할 수 있다. 메인 스레드 Saturation을 구하는 한 가지 방법.

```sql
-- 메인 스레드의 frame당 sleep/running 시간 분포
-- (Trace Processor SQL — ui.perfetto.dev → Query)

SELECT
  thread.name,
  state,
  COUNT(*) AS slices,
  SUM(dur) / 1e6 AS total_ms
FROM thread_state
JOIN thread USING (utid)
WHERE thread.name = 'main' AND ts > 100000000  -- 트레이스 시작 100ms 이후
GROUP BY state
ORDER BY total_ms DESC;

-- 결과 예시 (정상):
--  Sleeping   1820 ms
--  Running     180 ms
--  Runnable     20 ms

-- 결과 예시 (병목):
--  Running    1400 ms      ← Utilization 70% (정상 30~50%)
--  Runnable    400 ms      ← Saturation 비정상 (코어 부족)
--  Sleeping    200 ms
```

### 4. 가설을 가설로 만드는 한 문장

가설은 다음 형식으로 적어야 검증 가능하다.

```
"[리소스]의 [Utilization/Saturation/Errors]가 [화면/state]에서 [정량값] 비정상이다.
 원인 후보는 [코드 경로]이고, 비활성화하면 [정량값]이 정상으로 돌아올 것이다."

예:
"메인 스레드 Utilization이 ScrollState=Dragging에서 92% 비정상이다.
 원인 후보는 onBindViewHolder의 동기 비트맵 디코드이고,
 디코드를 비동기로 옮기면 Utilization이 35%로 돌아올 것이다."

→ 이 문장이 안 써지면 아직 진단 단계가 아니다.
```

---

## 💻 실험으로 확인하기 / 진단 절차

### 1. 환경 세팅

```bash
# Perfetto 캡처 (실기기, 재현 시나리오 실행 중)
adb shell perfetto -o /data/misc/perfetto-traces/trace.pftrace -t 15s \
    sched freq idle am wm gfx view binder_driver hal dalvik input

# pull
adb pull /data/misc/perfetto-traces/trace.pftrace

# ui.perfetto.dev 에 드래그앤드롭
```

### 2. 5분 트리아지 (어디서 무엇을 보나)

```
[0~30s] Expected/Actual Timeline 트랙
  → 빨간 슬라이스 (jank 프레임) 위치 확인
  → 클릭하면 우측 패널에 "Janky reason" 표시

[30s~2분] 깨진 프레임의 시간대를 줌인 (W/A/S/D 키)
  → 메인 스레드 트랙: 어떤 슬라이스가 길어졌나
  → RenderThread 트랙: GPU 작업이 적체됐나
  → sched 트랙: Running/Runnable/Sleeping 색깔

[2~4분] 가설 형성
  메인 스레드 슬라이스가 길다 → measure/layout/IO/디코드 중 무엇인가
  Trace.beginSection으로 코드에 마크를 더 박는다 (다음 캡처에 보임)

[4~5분] USE 매트릭스 채우기
  | 자원        | Utilization | Saturation | Errors |
  | 메인 스레드  | 92%        | depth 85   | 4 drop |
  | GPU         | 60%        | 0          | 0      |
  | 메모리       | 78% / max   | 8 GC/s    | 0      |
  | 네트워크     | 1 active   | 0          | 0      |
  → 메인 스레드가 명백한 1차 병목
```

### 3. 가설 분리 — A/B 코드 패치

가설이 두 개 이상이면 코드를 부분적으로 끄면서 분리한다.

```kotlin
// 의심 영역에 feature flag
class FeedAdapter(
    private val skipDecodeOnBind: Boolean = BuildConfig.DEBUG_SKIP_DECODE,
) {
    override fun onBindViewHolder(holder: VH, position: Int) {
        bindText(holder, items[position])
        if (!skipDecodeOnBind) {
            bindImage(holder, items[position])
        }
    }
}
```

이 플래그를 켜고 끄며 Macrobenchmark로 p95 frame을 비교한다. 18ms → 9ms가 되면 디코드가 진범. 둘 다 18ms 근처면 다른 가설로 이동.

### 4. Perfetto에 우리 트레이스 박기

```kotlin
// androidx.tracing:tracing-perfetto
import androidx.tracing.Trace

fun bindImage(holder: VH, item: FeedItem) {
    Trace.beginSection("FeedAdapter.bindImage")
    try {
        // 실제 작업
        decodeBitmap(item.imageUrl)
    } finally {
        Trace.endSection()
    }
}
```

다음 Perfetto 캡처에 "FeedAdapter.bindImage" 슬라이스가 메인 스레드 트랙에 직접 보인다. 슬라이스 길이로 비용을 즉시 정량화 가능.

---

## ⚡ 성능 임팩트 / Before-After 비교

다음은 실제로 "추측 진단"과 "USE 기반 진단"을 같은 앱에 적용했을 때 차이.

```
앱: 약 200화면 규모 미디어 앱, 사용자 보고 "피드 스크롤 끊김"

추측 진단 (Before):
  가설: "리스트 항목 수가 많아서" → 페이지 크기 50→20
  결과: p95 frame 28ms → 27ms (변화 없음)
  작업 시간: 1주
  실제 원인: 그대로 잠복

USE 기반 진단 (After):
  Step 1  Perfetto 캡처 (10분)
  Step 2  USE 매트릭스: 메인 스레드 Util 92%, depth 85
  Step 3  Trace.beginSection 추가 → onBindViewHolder 22ms
  Step 4  가설: 메인 스레드의 비트맵 디코드
  Step 5  플래그로 디코드 끔 → 22ms → 4ms 확인
  Step 6  Coil의 비동기 로딩 + placeholder 적용
  결과: p95 frame 28ms → 11ms, jank rate 18% → 0.6%
  작업 시간: 2일

ROI:
  "측정 없는 1주" vs "측정 기반 2일"
  → 시간 1/3, 결과 17배 개선
```

---

## 🤔 트레이드오프

```
Perfetto vs Profiler:
  Perfetto는 시스템 시점이라 메서드 라인이 직접 안 보인다
    → Trace.beginSection을 코드에 박아야 한다 (사전 작업 필요)
  Profiler는 instrumentation overhead로 절대 시간 왜곡
    → "Sample" 모드로 시작하고, 후보가 좁아진 후 "Instrumented"

USE 매트릭스의 한계:
  네 자원 외에 "스레드 풀의 풀 자체"는 별도 모델링 필요
    예: Dispatchers.IO의 동시 한계 64개를 넘는 경우
  안드로이드에서는 메인 스레드 단일 자원이 지나치게 지배적이라
  네트워크/GPU의 USE는 종종 "정상이지만 메인이 못 받음" 상태

가설 검증의 함정:
  플래그로 기능을 끄면 다른 코드 경로도 같이 비활성화될 수 있다
    예: 디코드를 끄니 placeholder만 보이지만 onBindViewHolder 자체도 짧아짐
  → 가능한 한 "디코드만 더미로 대체" 같은 정밀 분리

도구별 학습 곡선:
  Profiler: 1일이면 익힘
  Perfetto: 1주 이상, SQL 쿼리까지 1개월
  → 팀 차원의 진단 가이드 문서 + 페어 트리아지 권장 (Ch7-03)

백엔드 USE와의 차이:
  백엔드는 "수평 확장"이 1차 처방 (스케일 아웃)
  안드로이드는 한 디바이스라 "줄이거나 옮기거나"가 유일 처방
  → 같은 USE 사고법, 다른 처방 카탈로그
```

---

## 📌 핵심 정리

```
증상 → 원인 사이클
  [1] 증상 분류 (jank/ANR/시작/OOM/발열)
  [2] 1차 트레이스 도구 선택
  [3] USE 매트릭스 채우기 → 어느 자원이 비정상인가
  [4] 가설을 한 문장으로 (자원 + USE 축 + 정량값 + 코드 후보)
  [5] 작은 실험으로 가설 분리
  [6] 처방 + 회귀 측정 (Ch6-03 Macrobenchmark)

USE를 안드로이드에 매핑
  메인 스레드: Util(CPU ms/frame) · Sat(MQ depth) · Err(ANR/drop)
  GPU:        Util(RT 점유) · Sat(pending frames) · Err(백프레셔)
  메모리:      Util(heap/max) · Sat(GC s/s) · Err(OOM/LMK)
  네트워크:    Util(active) · Sat(queue+p95 RTT) · Err(timeout)

Profiler vs Perfetto
  Profiler  → "내 코드 어디서 시간을 쓰나"
  Perfetto  → "내 앱이 왜 일을 못하나 (대기/외부)"
  → Perfetto로 시작, 의심 영역만 Profiler로 줌인

가설은 한 문장으로
  "[자원]의 [USE축]이 [화면]에서 [수치] 비정상,
   원인은 [코드], 끄면 [수치]로 복귀할 것"
  → 안 써지면 아직 측정 부족

연결
  Ch1-05 측정 우선 원칙
  Ch6-02 Perfetto / systrace
  Ch6-03 Macrobenchmark
  Ch7-02 ROI 우선순위
  Ch7-03 회귀 방지 (CI)
  performance-testing-deep-dive: 백엔드 USE 사고법
```

---

## 🤔 생각해볼 문제

**Q1.** Perfetto의 sched 트랙에서 메인 스레드가 80%의 시간 동안 "Runnable" 상태였다. 어떻게 해석해야 하는가? "Running"이 아니라 "Runnable"이라는 사실이 의미하는 바는?

**Q2.** USE 매트릭스를 채웠더니 메인 스레드 Utilization은 30%, 네트워크 Errors는 0인데 사용자는 "느리다"고 한다. 어디를 더 봐야 하는가?

**Q3.** 같은 jank 증상에 대해 Profiler는 "메서드 A가 12ms"라고 보여주고, Perfetto는 "메서드 A 슬라이스가 4ms"라고 보여준다. 어느 쪽을 믿어야 하는가?

> 💡 **해설**
>
> **Q1.** Runnable은 "실행할 준비는 됐는데 CPU를 못 잡았다"는 뜻이다. 즉 메인 스레드의 일이 많아서가 아니라, 다른 스레드/프로세스가 CPU를 점유했거나 코어 수가 부족해 스케줄러가 못 내려보낸 상태다. 처방은 다르다. (1) 큰 코어 부족이면 빅코어 친화 작업(메인)이 리틀코어로 밀려난 경우가 있다 — Perfetto cpu freq 트랙에서 메인이 어느 코어에서 도는지 확인. (2) 같은 앱 내 다른 스레드(예: 무거운 default Dispatcher 작업)가 메인보다 우선순위가 비슷해 경합 — `Thread.currentThread().priority` 조정, Dispatchers.IO 사용. (3) 시스템 전체가 무거운 시점(GC, system_server 작업)이면 우리 앱 차원에서 손쓸 게 적음. 결국 "메인 스레드를 더 빠르게 만든다"가 아니라 "메인 스레드가 CPU를 더 잘 잡게 한다"가 처방이다.
>
> **Q2.** Utilization과 Errors만으로는 절반의 그림이다. Saturation을 봐야 한다. 메인 스레드가 30%만 일해도 MessageQueue depth가 50이면 입력 이벤트가 50번째 자리에서 대기 중이라 INP가 1000ms+ 나올 수 있다. 또 GPU Utilization과 Saturation을 봐야 한다 — RenderThread가 GPU 백프레셔로 막혀 있으면 메인은 한가한데도 프레임이 못 나간다. 추가로 메모리의 GC saturation (초당 횟수)을 확인하면 한 프레임이 9ms GC pause로 깨지는 케이스도 잡힌다. USE 매트릭스를 부분만 보고 결론 내는 것이 가장 흔한 트리아지 실수다. 채우는 게 30초인데도 빼먹으면 진단 방향 전체가 틀어진다.
>
> **Q3.** Perfetto를 믿는다. Profiler의 Instrumented 모드는 매 메서드 진입/종료에 코드를 삽입하므로 측정 자체가 메서드를 느리게 만든다. 작은 메서드는 2~5배 부풀려진다. 반면 Perfetto는 시스템 ftrace + 명시적 Trace.beginSection을 쓰므로 측정 오버헤드가 거의 없다(슬라이스당 수십 ns). 단 Profiler Sample 모드는 통계적 샘플링이라 절대 시간은 비교적 정확하지만 짧고 자주 호출되는 메서드는 잡히지 않을 수 있다. 결론: 절대 시간은 Perfetto, 호출 경로 디테일은 Profiler Sample. Instrumented는 "어느 메서드가 호출 횟수가 폭주하는가" 같은 정성 분석에만 사용. 절대 시간을 비교할 때 두 도구의 숫자가 다르면 항상 도구 특성을 먼저 의심해야 한다.

---

<div align="center">

**[⬅️ 이전: Frame metrics — JankStats](../measurement-tools/05-frame-metrics-jankstats.md)** | **[다음: 우선순위 — ROI ➡️](./02-roi-based-priority.md)**

</div>
