# Perfetto / systrace — system trace의 모든 트랙

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Perfetto는 *왜* Profiler가 보지 못하는 영역을 보는가? ftrace/atrace/heapprofd의 차이는?
- `adb shell perfetto -c ... -o`로 캡처할 때 어떤 데이터 소스(`gfx view binder am wm sched freq idle`)가 무엇을 의미하는가?
- Expected Timeline · Actual Timeline 트랙은 어떻게 jank 프레임을 자동 식별하는가?
- 메인 스레드 · RenderThread · GC · sched · CPU freq 트랙을 *교차*해서 본다는 게 실제로 무엇인가?
- Perfetto SQL로 "p95 frame duration"이나 "GC interleaved 프레임"을 어떻게 추출하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 한 앱의 트레이스만으로는 jank 원인을 못 본다

```
앱 프로세스 메인 스레드만 본 트레이스:
  doFrame 슬라이스가 28ms로 길다 → "측정/레이아웃이 비싸다"?

system_server / surfaceflinger / kernel을 함께 본 트레이스:
  doFrame이 18ms 동안 실제로 작업했고
  나머지 10ms는 sched 트랙에서 "Runnable" 상태였다 (= CPU 자원을 못 받음)
  CPU freq 트랙을 보니 빅 코어가 300MHz로 throttle 되어 있었다
  → 진짜 원인은 *온도 / 전력 거버너의 throttle*
  → 코드 최적화로 해결 안 됨, 워밍업 패턴/Sustained Performance API가 답

이런 진단은 시스템 전반 트레이스 없이는 불가능
→ Perfetto가 등장한 이유
```

`systrace`는 같은 컨셉의 구세대 도구다. 안드로이드 10+에서 `perfetto`가 표준이 되었고, `systrace.py`는 내부적으로 perfetto를 호출한다. ui.perfetto.dev는 두 포맷을 모두 연다.

---

## 😱 잘못된 측정

### Before: tag 없이 캡처하고 "데이터가 부족하다"

```bash
# 잘못된 캡처
adb shell perfetto -o /data/misc/perfetto-traces/p.trace -t 10s sched
```

```
sched만 켜면:
  CPU 코어별 스레드 스케줄링 슬라이스만 보임
  → 어느 스레드가 무슨 작업을 하는지 모름 (이름만)
  → app 내부 함수 슬라이스 없음
  → Choreographer / Frame 트랙 없음
  → Binder 호출 없음
  → 사실상 디버깅 불가

올바른 카테고리:
  sched      스케줄러 (스레드가 CPU에 올라간 시각)
  freq       CPU 주파수 변화 (DVFS · throttle)
  idle       CPU idle 진입/탈출
  am         ActivityManager (Activity 라이프사이클)
  wm         WindowManager (윈도우 생성·갱신)
  gfx        graphics (Choreographer, frame, SurfaceFlinger)
  view       View 시스템 (measure/layout/draw 슬라이스)
  binder_driver  binder IPC
  hal        HAL 호출
  dalvik     ART (GC, JIT, class load)
  camera     카메라 파이프라인
  power      wakelock, suspend
```

### Before: jank 한 번만 보고 결론

```
한 번의 캡처에서 28ms 프레임 하나 발견
  → "이게 원인이다, 고치자"
  → 알고 보니 캡처 시작 직후 cold path가 우연히 잡힌 것
  → 다른 시간대에는 그 코드 경로가 호출되지 않음

올바른 접근:
  - 같은 시나리오를 5~10회 캡처 (각 10s)
  - SQL로 frame duration 분포 추출 → p50/p95/p99 확인
  - p95가 항상 같은 슬라이스에서 부풀어 오르면 그게 진짜 원인
```

---

## ✨ 올바른 측정 방법

```
[1] 시나리오를 정의 (예: "list 화면 5초 스크롤")
[2] 풀 카테고리로 10초 캡처
[3] ui.perfetto.dev에서 Actual Timeline 트랙으로 jank 프레임 자동 식별
[4] jank 프레임 클릭 → 메인 스레드 슬라이스 트리 확인
[5] 동일 시각의 RenderThread / GC / sched / freq 교차 확인
[6] SQL 쿼리로 p95 분포 / 핫 함수 추출
[7] 코드 수정 후 같은 시나리오 재캡처 → 분포 비교
```

---

## 🔬 내부 동작 원리

### 1. 데이터 소스 — 세 가지 출처

```
[ftrace]    kernel의 트레이싱 인프라
            sched/freq/idle/binder_driver 등이 여기서 옴
            kernel 빌드 옵션 CONFIG_FTRACE 필요 (양산 디바이스는 켜져 있음)

[atrace]    userspace 트레이스 마커
            Trace.beginSection / Trace.endSection 호출이 ATRACE 매크로로 변환
            → trace_marker 파일에 기록 → ftrace가 픽업
            view/gfx/am/wm 같은 카테고리는 framework가 이미 마킹해둠

[heapprofd] native 메모리 프로파일러 (Android 10+)
            malloc/free를 후킹해 콜스택과 함께 기록
            → 별도 데이터 소스, perfetto config에 명시

이 세 출처가 하나의 .perfetto-trace 파일에 통합되어 ui.perfetto.dev가 트랙별로 표시한다.
```

### 2. perfetto 캡처 명령

```bash
# 간단형 (--time + tag list)
adb shell perfetto -o /data/misc/perfetto-traces/trace -t 10s \
    sched freq idle am wm gfx view binder_driver hal dalvik

# 결과를 PC로 받기
adb pull /data/misc/perfetto-traces/trace ./trace.perfetto-trace

# ui.perfetto.dev 열고 "Open trace file"로 업로드
```

```bash
# 정밀형 (config 파일)
cat > /tmp/cfg.txt <<EOF
buffers: { size_kb: 65536, fill_policy: RING_BUFFER }
data_sources: {
  config {
    name: "linux.ftrace"
    ftrace_config {
      ftrace_events: "sched/sched_switch"
      ftrace_events: "power/cpu_frequency"
      ftrace_events: "power/cpu_idle"
      atrace_categories: "gfx"
      atrace_categories: "view"
      atrace_categories: "am"
      atrace_categories: "wm"
      atrace_categories: "binder_driver"
      atrace_categories: "dalvik"
      atrace_apps: "com.example.app"   # 앱 내부 슬라이스 포함
      buffer_size_kb: 16384
    }
  }
}
duration_ms: 10000
EOF

adb push /tmp/cfg.txt /data/local/tmp/cfg.txt
adb shell "cat /data/local/tmp/cfg.txt | perfetto --txt -c - -o /data/misc/perfetto-traces/p.trace"
```

### 3. ui.perfetto.dev 트랙 구조

```
┌─────────────────────────────────────────────────────────────┐
│ Expected Timeline  ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ▓▓        │  ← vsync 간격
│ Actual Timeline    ▓▓ ▓▓ ▓▓ ▓▓ ████ ▓▓ ▓▓ ▓▓ ▓▓ ▓▓        │  ← 실제 프레임, 빨강=jank
├─────────────────────────────────────────────────────────────┤
│ com.example.app                                              │
│   main thread                                                │
│     Choreographer#doFrame  ─── ─── ───────█████─── ───      │
│       input              ─                                   │
│       animation          ─                                   │
│       traversal          ──                                  │
│         measure          ──                                  │
│         layout           ─                                   │
│         draw             ──                                  │
│   RenderThread                                               │
│     DrawFrame            ──── ──── ─────────── ──── ────    │
│       syncFrameState     ─                                   │
│       eglSwapBuffers     ─                                   │
│   GC                                                         │
│     ConcurrentMarkSweep        ███                          │
├─────────────────────────────────────────────────────────────┤
│ surfaceflinger (시스템 프로세스)                             │
│   handleMessageInvalidate                                    │
│   handleMessageRefresh                                       │
├─────────────────────────────────────────────────────────────┤
│ CPU 0  ▓App▓ ▓syssrv▓ ▓idle▓ ▓App▓ ...                      │
│ CPU 1  ▓idle▓ ▓App▓ ...                                      │
│ freq   1.8GHz ─ 2.4GHz ─ 300MHz ─ 1.8GHz                    │
└─────────────────────────────────────────────────────────────┘

핵심 — 같은 시각(세로 라인)으로 정렬되어 있다는 점:
  Actual Timeline의 jank 프레임에 세로선을 긋고
  같은 세로선이 메인 스레드의 어느 슬라이스에 닿는지,
  RenderThread는 무엇 하고 있는지,
  GC가 동시에 진행 중인지,
  CPU freq가 throttle 됐는지 — 한 화면에서 확인
```

### 4. Expected / Actual Timeline 트랙

```
Android 12+ (S) 부터 framework가 ATRACE_INT 매크로로 각 프레임의
  expected end time / actual end time을 보고한다.

Expected Timeline:
  vsync 기반으로 "이 프레임은 16.6ms 안에 끝나야 한다" 의 막대
  60Hz면 16.6ms 폭, 90Hz면 11.1ms, 120Hz면 8.3ms

Actual Timeline:
  실제 측정된 프레임 시간 막대
  - 초록: 예산 안에 끝남
  - 빨강: jank (예산 초과)
  - 파랑: dropped buffer
  - 노랑: app-side만 늦었는데 합쳐서는 ok

자동 식별:
  Actual 막대 클릭 → "Jank Type" 표시
  - "App Deadline Missed": 앱 코드가 예산 초과
  - "SurfaceFlinger CPU Deadline Missed": SF 측 늦음
  - "Buffer Stuffing": 버퍼 큐 적체
```

### 5. Perfetto SQL — 트레이스를 데이터베이스처럼 쿼리

```sql
-- ui.perfetto.dev 우측 패널 "Query (SQL)" 또는 trace_processor

-- p50/p95/p99 frame duration 추출
SELECT
  PERCENTILE(dur, 50) / 1e6 AS p50_ms,
  PERCENTILE(dur, 95) / 1e6 AS p95_ms,
  PERCENTILE(dur, 99) / 1e6 AS p99_ms,
  COUNT(*) AS frame_count
FROM actual_frame_timeline_slice
WHERE upid IN (SELECT upid FROM process WHERE name = 'com.example.app');
```

```sql
-- jank 프레임 시각 + 그 시각의 GC 발생 여부
WITH janks AS (
  SELECT ts, dur, jank_type
  FROM actual_frame_timeline_slice
  WHERE jank_type IS NOT NULL
)
SELECT
  janks.ts,
  janks.dur / 1e6 AS frame_ms,
  janks.jank_type,
  EXISTS (
    SELECT 1 FROM slice gc
    WHERE gc.name LIKE '%ConcurrentMarkSweep%'
      AND gc.ts BETWEEN janks.ts AND janks.ts + janks.dur
  ) AS gc_overlapped
FROM janks;
```

```sql
-- 메인 스레드에서 시간 가장 많이 쓴 슬라이스 top 10
SELECT name, SUM(dur) / 1e6 AS total_ms, COUNT(*) AS cnt
FROM slice
WHERE thread_id IN (
  SELECT utid FROM thread WHERE name = 'main' AND upid IN (
    SELECT upid FROM process WHERE name = 'com.example.app'
  )
)
GROUP BY name
ORDER BY total_ms DESC
LIMIT 10;
```

---

## 💻 실험으로 확인하기

### 실험 1: 풀 캡처 → ui.perfetto.dev 로딩

```bash
# 디바이스에서 풀 캡처
adb shell perfetto -o /data/misc/perfetto-traces/scroll.trace -t 10s \
    sched freq idle am wm gfx view binder_driver hal dalvik power

# (캡처 중에는 디바이스에서 시나리오 실행 — 예: 무거운 리스트 5초 스크롤)

# PC로 받기
adb pull /data/misc/perfetto-traces/scroll.trace ./scroll.trace

# 브라우저에서 ui.perfetto.dev → Open trace file → scroll.trace
```

### 실험 2: jank 프레임 인과 추적

```
[Step 1] Actual Timeline에서 빨간 막대 찾기
[Step 2] 막대 클릭 → 우측 패널에서 jank_type 확인
         "App Deadline Missed: 28.4ms"
[Step 3] 시간 W/A/S/D 키로 좌측 메인 스레드로 줌인
[Step 4] 메인 스레드 트랙에 정렬된 doFrame 슬라이스 클릭
[Step 5] 슬라이스 트리 expand: input/animation/traversal/draw
         어느 child가 가장 긴지 확인
[Step 6] 동시각 RenderThread / GC 트랙 확인
[Step 7] CPU freq 트랙 확인 — throttle인지
[Step 8] sched 트랙 확인 — 메인 스레드가 Runnable 대기였는지
```

### 실험 3: SQL로 분포 자동 추출

```bash
# trace_processor CLI 사용
pip install perfetto
python -m perfetto.trace_processor scroll.trace

# 또는 web UI 우측 "Query (SQL)" 패널 활용
# 위 §5의 쿼리 입력 → 실행 → 결과 표 확인
```

```
샘플 결과 (위 분포 쿼리):
  p50_ms     8.3
  p95_ms    28.1   ← 1초당 한 번꼴 jank
  p99_ms    47.6   ← 더 드물게 큰 jank
  frame_count  600  (10s × 60fps)

→ p95 28ms는 일부 사용자가 "가끔 끊긴다"고 말하는 정도
→ 같은 코드의 수정 전후 분포를 SQL로 자동 비교 가능
```

### 실험 4: 카테고리별 비교 캡처

```bash
# 가벼운 캡처 (오버헤드 최소)
adb shell perfetto -o /data/misc/perfetto-traces/light.trace -t 5s \
    sched view gfx

# 풀 캡처 (분석 위주)
adb shell perfetto -o /data/misc/perfetto-traces/full.trace -t 10s \
    sched freq idle am wm gfx view binder_driver hal dalvik

# 메모리 캡처 (heapprofd)
# 사전 조건: 디바이스가 native heap profiling 지원
adb shell perfetto -o /data/misc/perfetto-traces/heap.trace -t 30s \
    --txt -c - <<EOF
data_sources: {
  config {
    name: "android.heapprofd"
    heapprofd_config {
      sampling_interval_bytes: 4096
      process_cmdline: "com.example.app"
    }
  }
}
duration_ms: 30000
EOF
```

---

## ⚡ 성능 임팩트 / 측정 결과 해석

### Profiler / Perfetto / Macrobenchmark가 같은 jank를 다르게 보여준다

```
시나리오: 90Hz 디바이스 (11.1ms 예산), 무거운 RecyclerView 스크롤

Profiler CPU(Sample):
  → "RecyclerView.dispatchDraw가 표본 비중 18%"
  → 어느 프레임이 깨졌는지는 알기 어려움 (절대 시간 정렬 약함)

Profiler System Trace 모드:
  → 실제로는 내부적으로 Perfetto 호출
  → ui.perfetto.dev와 같은 데이터, UI만 Profiler 내장

Perfetto:
  → Actual Timeline에서 jank 프레임 자동 식별 (jank rate 4%)
  → 빨간 막대 5개 시각 모두 sched 트랙에서 메인 스레드 Runnable 대기
  → CPU freq 트랙에서 그 시각 300MHz throttle 발견
  → 진짜 원인: 디바이스 발열로 인한 throttle
  → 코드 수정으로는 해결 안 됨

Macrobenchmark:
  → 같은 시나리오 30회 반복 평균
  → p50 frame 9ms, p95 frame 22ms, jank rate 4.2%
  → 회귀 추적용 절대 메트릭
  → 그러나 *왜* 깨지는지는 모름

종합:
  Perfetto는 "어디서 / 왜"
  Macrobenchmark는 "얼마나 / 회귀 여부"
  Profiler는 "개발 중 빠른 탐색"
```

### Expected vs Actual Timeline 해석 패턴

```
패턴 A — App Deadline Missed
  메인 스레드 작업이 16.6ms 초과
  → 원인은 앱 코드 측 (measure/layout/draw 등)
  → 코드 수정으로 해결

패턴 B — GPU Deadline Missed
  RenderThread/GPU 측이 늦음
  → GPU 명령이 복잡, 셰이더 무거움, 오버드로
  → Ch2-02 오버드로 참조

패턴 C — Buffer Stuffing
  앱은 빨리 끝났는데 버퍼 큐가 가득 차서 다음 vsync에서 못 빠짐
  → triple buffering의 한계, SF 측 늦음

패턴 D — Unknown Jank
  jank로 잡혔으나 명확한 단일 원인 없음
  → 시스템 부하, 다른 프로세스, throttle 가능성
  → sched / freq / 다른 앱 트랙 교차 확인
```

---

## 🤔 트레이드오프

```
Perfetto:
  ✅ 시스템 전반 (앱+SF+system_server+kernel)
  ✅ 오버헤드 <2% (ring buffer, batched ftrace)
  ✅ 풀 SQL 쿼리 가능
  ✅ release 빌드에서도 캡처 가능
  ✅ ATrace 마커가 framework에 이미 풍부
  ❌ 데이터 양 많음 (10s 풀 캡처 = 수십 MB)
  ❌ UI 학습 곡선 (트랙 종류·SQL 등)
  ❌ Java 메서드 단위 핫스팟은 Profiler가 더 적합

언제 Perfetto:
  - jank 인과 추적 (시스템 레벨)
  - 시작 경로 단계별 분석
  - 다른 프로세스(SF)와의 상호작용
  - release 빌드 트레이스
  - SQL로 분포·핫리스트 자동 추출

언제 안 쓰나:
  - 단순 메서드 핫스팟 → Profiler Sample
  - 절대 시간 회귀 → Macrobenchmark
  - 누수 → Heap Dump

오버헤드 최소화 팁:
  - 카테고리 줄이기 (필요한 것만)
  - duration 짧게 (5~10s로 충분한 경우 많음)
  - atrace_apps에 자기 앱만 명시
  - ring buffer로 최근 N초만 유지
```

---

## 📌 핵심 정리

```
Perfetto = 시스템 전반 트레이스 + 분석 UI
  ftrace (kernel) + atrace (userspace marker) + heapprofd (native heap)
  ui.perfetto.dev에서 트랙별 시각화

캡처
  adb shell perfetto -o /data/misc/perfetto-traces/trace -t 10s \
      sched freq idle am wm gfx view binder_driver hal dalvik

핵심 트랙
  Expected/Actual Timeline — jank 자동 식별
  메인 스레드 + RenderThread — Choreographer/DrawFrame
  GC — ConcurrentMarkSweep 슬라이스
  sched — 스레드가 CPU 차지한 구간
  freq — DVFS, throttle 식별
  surfaceflinger — handleMessageInvalidate/Refresh

분석 패턴
  1. Actual Timeline에서 jank 클릭
  2. 같은 세로선의 메인 스레드 슬라이스 확인
  3. 동시각 RenderThread/GC/sched/freq 교차
  4. SQL로 p95 분포·핫리스트 추출
  5. 수정 후 재캡처 → 분포 비교

다음
  분포 자동화 → Macrobenchmark (Ch6-03)
  프로덕션 분포 → JankStats (Ch6-05)
```

---

## 🤔 생각해볼 문제

**Q1.** `perfetto -t 10s sched`만으로 캡처했더니 ui.perfetto.dev에서 메인 스레드 트랙에 슬라이스가 전혀 안 보인다. 원인과 해결책은?

**Q2.** Actual Timeline에서 jank로 표시된 프레임을 클릭했는데 jank_type이 "Buffer Stuffing"이다. 이 jank는 메인 스레드 코드 최적화로 고칠 수 있는가? 다음에 어떤 트랙을 봐야 하는가?

**Q3.** Perfetto SQL로 `actual_frame_timeline_slice` 테이블에서 p95를 추출했더니 28ms가 나왔다. 같은 코드를 같은 디바이스에서 30분 후 재캡처했더니 p95가 18ms로 줄었다. 코드를 안 바꿨는데 왜 바뀌었을까?

> 💡 **해설**
>
> **Q1.** `sched` 카테고리는 kernel의 sched_switch 이벤트만 캡처하는데 이는 "어느 스레드가 어느 CPU에 언제 올라갔는가"만 보여준다. 메인 스레드 트랙의 Choreographer#doFrame / measure / layout / draw 같은 슬라이스는 userspace ATrace 마커(`gfx`, `view`, `am`, `wm` 카테고리)에서 온다. framework가 이미 `Trace.beginSection("Choreographer#doFrame")` 같은 마킹을 코드에 심어두었기 때문에 atrace 카테고리만 켜면 자동으로 잡힌다. 해결: `perfetto -t 10s sched freq idle am wm gfx view binder_driver hal dalvik` 처럼 풀 카테고리 켜기, 또는 정밀하게는 perfetto config의 `atrace_categories`에 "gfx" "view" "am" "wm"을 명시하고 자기 앱은 `atrace_apps`에 패키지명을 넣어야 앱 내부 `Trace.beginSection` 호출도 보인다. 일반 가이드: 처음에는 풀 카테고리로 캡처해 데이터 부족을 피하고, 회귀 측정용 자동 캡처에서는 필요한 카테고리만 켜 오버헤드를 줄인다.
>
> **Q2.** 일부만 그렇다. Buffer Stuffing은 "앱이 프레임을 제출했지만 SurfaceFlinger의 버퍼 큐가 가득 차서 다음 vsync에 표시되지 못함"을 의미한다. 직전 프레임들에서 누적된 지연이 다음 프레임의 표시를 밀어내는 경우다. 따라서 단일 프레임만 봐서는 안 되고, 직전 N개 프레임을 함께 확인해야 한다. 다음에 봐야 할 것: (a) SurfaceFlinger 트랙의 handleMessageInvalidate / handleMessageRefresh 슬라이스가 vsync 간격 안에 끝났는지, (b) 앱 측 doFrame 슬라이스 자체는 짧은데도 actual end time이 늦게 보고됐는지, (c) RenderThread의 eglSwapBuffers가 GPU 측에서 막혔는지(`gpu` 트랙), (d) 직전 몇 프레임이 연속으로 살짝씩 예산을 초과해 누적된 결과인지. 만약 메인 스레드 doFrame이 정말 짧고 SF가 늦은 거라면 GPU 부하·다른 surface(예: SystemUI)의 간섭일 수 있고, 코드 수정으로 풀기 어렵다. 반면 직전 N프레임이 모두 18~19ms로 예산을 살짝씩 넘는 누적 결과라면 그 N프레임의 최적화가 답이다.
>
> **Q3.** 디바이스 환경 변수가 바뀐 것이다. 가장 흔한 세 원인: 첫째, CPU 거버너의 thermal throttle. 첫 캡처 시 디바이스가 데워져 빅 코어 주파수가 300MHz로 제한됐다가 30분 식은 후 2.4GHz로 복원됐다면 모든 메인 스레드 작업이 그만큼 빨라진다. freq 트랙을 두 캡처에 걸쳐 비교하면 확인 가능하다. 둘째, ART의 profile-guided 컴파일. 첫 실행 후 ART는 hot 메서드를 식별해 백그라운드 dexopt(`bg-dexopt-job`)로 AOT 컴파일한다. 30분 뒤 그 컴파일이 완료됐으면 같은 코드가 JIT보다 빠른 native 코드로 실행된다. 셋째, 페이지 캐시. 코드/리소스가 처음에는 디스크 읽기였다가 두 번째는 page cache hit로 거의 0ms. 일반 가이드: 측정 환경을 고정해야 한다 — 디바이스 식히기, 비행기 모드, 충전 케이블 분리 후 일정 SoC 유지, 같은 백그라운드 앱 상태, 그리고 측정 전 워밍업 N회 실행(`StartupBenchmark`의 `iterations`처럼). Macrobenchmark가 이 모든 통제 변수를 표준화하는 이유다(Ch6-03).

---

<div align="center">

**[⬅️ 이전: Android Studio Profiler](./01-android-studio-profiler.md)** | **[다음: Macrobenchmark ➡️](./03-macrobenchmark.md)**

</div>
