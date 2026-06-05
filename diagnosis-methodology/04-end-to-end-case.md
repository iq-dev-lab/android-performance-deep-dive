# 종합 진단 사례 — 끊기는 앱을 부드럽게 만들기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 실제 데모 앱에서 "끊긴다"는 보고를 받고 어떤 순서로 측정·진단·수정·검증을 반복하는가?
- 한 화면에 메인 스레드 IO + GC 폭주 + 큰 비트맵 세 가지 병목이 동시에 있을 때 어느 것부터 고치는가?
- 각 수정 후 어떤 도구로 효과를 정량 검증하는가?
- Perfetto 트레이스의 어느 트랙에서 무엇을 보고 다음 가설을 세우는가?
- 종합 결과를 Macrobenchmark before/after로 어떻게 보고하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 분리된 챕터 지식을 통합하는 사이클

```
앞 6개 챕터:
  Ch1 프레임 예산
  Ch2 렌더링과 jank
  Ch3 ANR과 메인 스레드
  Ch4 앱 시작 성능
  Ch5 메모리와 배터리
  Ch6 측정 도구
  Ch7-01~03 진단 사이클·ROI·회귀 방지

실전 질문:
  "위 모든 것이 한 화면에 섞여 있을 때 어떻게 풀어내는가?"
  "처음 트레이스를 열었을 때 무엇을 먼저 보고 가설을 세우는가?"
  "한 번에 다 고치지 말고 한 번에 한 가설씩 검증한다는 게 무슨 의미인가?"

→ 본 문서: 가상의 데모 앱을 끝까지 따라간다
            증상 → Perfetto → 첫 수정 → 측정 → 다음 가설 → ...
```

---

## 😱 잘못된 접근

### Before: "다 한 번에 고치자"

```
PM: "피드가 끊긴다. 한 번에 다 고쳐줘."
엔지니어:
  Compose 안정성 강화 + Coroutine 도입 + 비트맵 다운샘플링 + Coil 도입
  + RecyclerView → LazyColumn 마이그레이션 + ViewModel 리팩토링
  → 1주일 작업, 3000줄 diff, 12개 PR

결과:
  p95 frame 32ms → 18ms (개선은 됨)
  그러나 어떤 변경이 얼마나 기여했는지 모름
  → 한 변경을 되돌리면 어떻게 될지 예측 불가
  → 회귀 시 binary search 불가
  → 학습 안 됨, 다음에 같은 실수 반복

→ "측정 → 가설 → 단일 수정 → 측정" 사이클을 따라야
   각 수정의 ROI가 분리되어 보임
```

### Before: 도구 하나로 결론

```
"Profiler에 메인 스레드 70%라고 떴으니 CPU 바운드네"
→ 메인 스레드 활성의 60%는 사실 binder wait (IPC 블록)
→ 진짜 CPU work는 28%
→ "코드 최적화" 방향으로 잘못 출발

올바른 방법: Perfetto sched 트랙으로 Running/Runnable/Sleeping 분리
→ Sleeping이 많으면 "기다리는 중" → IO 문제 가능성
→ Running이 많으면 "실제 일" → 알고리즘/할당 문제
```

---

## ✨ 올바른 사이클 / 방법론

### 데모 앱 명세

```
앱: FeedDemo
기능: 무한 스크롤 피드 (이미지 + 텍스트)
화면: feed_list 단일

증상:
  스크롤하면 끊김
  PlayStore 리뷰: "스크롤 너무 끊겨요"

테스트 디바이스: Pixel 6a (mid-tier)
빌드: release, R8 활성

초기 측정:
  Macrobenchmark feedScroll:
    p50 frame: 18ms
    p95 frame: 32ms
    p99 frame: 58ms
    jank rate: 38%
  StartupBenchmark cold:
    TTID p95: 1200ms
  Crashlytics ANR rate: 0.8%
```

목표: p95 frame ≤ 14ms (안전 마진 포함), ANR rate ≤ 0.05%.

### 사이클 개요

```
Round 1: Perfetto 캡처 → 메인 스레드 IO 가설 → withContext(IO) → 측정
Round 2: 다시 Perfetto → GC 폭주 가설 → 할당 줄이기 → 측정
Round 3: 다시 Perfetto → 큰 비트맵 가설 → 다운샘플링/Coil → 측정
Round 4: 종합 검증 + 회귀 게이트 (Ch7-03) lock-in
```

각 라운드는 "측정 → 한 가설 → 한 수정 → 측정"의 닫힌 루프. 한 라운드 평균 2~4시간.

---

## 🔬 내부 동작 원리 — 라운드별 deep-dive

### Round 1: 메인 스레드 IO 가설

#### 1-1. Perfetto 캡처 (10초, 스크롤 중)

```bash
adb shell perfetto -o /data/misc/perfetto-traces/r1.pftrace -t 10s \
    sched freq idle am wm gfx view binder_driver hal dalvik input
adb pull /data/misc/perfetto-traces/r1.pftrace
# ui.perfetto.dev 에 드래그
```

#### 1-2. Expected/Actual Timeline 트랙 확인

```
트랙 상단: Expected Frames (회색) / Actual Frames (색깔)
  녹색 = 정상 (≤ 16.6ms)
  노랑 = 약간 늦음
  빨강 = jank

스크롤 10초 = ~600 프레임:
  녹색 220개
  노랑 150개
  빨강 230개  ← 38% jank rate와 일치

빨강 슬라이스 하나를 클릭 → 우측 패널:
  Duration: 48ms
  Janky reason: "App took too long on the UI thread"
  → 메인 스레드가 한 번 길어졌다는 신호
```

#### 1-3. 메인 스레드 트랙 줌인

```
빨간 프레임 시간대 (예: 1.234s ~ 1.282s)를 줌인.
메인 스레드 트랙에 슬라이스들이 보임:

  Choreographer#doFrame             0~48ms 전체
    ├ input                        2ms
    ├ animation                    1ms
    ├ traversal                    45ms      ← 길다!
    │   ├ measure                  6ms
    │   ├ layout                   3ms
    │   └ draw                     36ms      ← 더 길다
    │       └ Recyclerview.draw    34ms
    │           └ ??? 모름 (추가 trace 필요)
```

draw 내부가 안 보임 → 의심 함수에 `Trace.beginSection`.

#### 1-4. 코드에 Trace 박기

```kotlin
// 의심: onBindViewHolder가 IO/디코드?
class FeedAdapter(...) : RecyclerView.Adapter<VH>() {
    override fun onBindViewHolder(holder: VH, position: Int) {
        Trace.beginSection("FeedAdapter.onBind")
        try {
            val item = items[position]
            Trace.beginSection("FeedAdapter.loadImage")
            try {
                // 의심 라인
                val bitmap = BitmapFactory.decodeFile(item.imagePath)
                holder.imageView.setImageBitmap(bitmap)
            } finally { Trace.endSection() }

            Trace.beginSection("FeedAdapter.loadStats")
            try {
                // 의심 라인 2
                val stats = readStatsFromDisk(item.id)
                holder.statsView.text = stats.toString()
            } finally { Trace.endSection() }

            holder.titleView.text = item.title
        } finally { Trace.endSection() }
    }
}
```

빌드 → 다시 Perfetto 캡처.

#### 1-5. 새 트레이스에서 확인

```
빨간 프레임의 traversal → draw → onBind 슬라이스:

FeedAdapter.onBind                28ms
  ├ FeedAdapter.loadImage         18ms   ← BitmapFactory.decodeFile 동기 디스크 IO + 디코드
  └ FeedAdapter.loadStats          9ms   ← readStatsFromDisk 동기 IO
```

sched 트랙으로 메인 스레드 상태 확인.

```
loadImage 동안 메인 스레드:
  Sleeping 14ms (디스크 IO 대기)
  Running 4ms (디코드 CPU)
loadStats 동안:
  Sleeping 7ms
  Running 2ms

→ 명백한 메인 스레드 동기 IO. Ch3-03 흔한 ANR 원인의 교과서 사례.
```

#### 1-6. 가설을 한 문장으로 (Ch7-01 형식)

```
"메인 스레드 Saturation이 ScrollState=Dragging에서 비정상이다.
 원인은 onBindViewHolder의 동기 BitmapFactory.decodeFile + readStatsFromDisk이고,
 두 호출을 비동기로 옮기면 onBind 28ms → 2ms로 줄어들 것이다."
```

#### 1-7. 수정

```kotlin
// Before
class FeedAdapter(...) {
    override fun onBindViewHolder(holder: VH, position: Int) {
        val item = items[position]
        val bitmap = BitmapFactory.decodeFile(item.imagePath)  // 메인 IO
        holder.imageView.setImageBitmap(bitmap)
        val stats = readStatsFromDisk(item.id)                // 메인 IO
        holder.statsView.text = stats.toString()
    }
}

// After: Coroutine + LifecycleOwner로 안전한 비동기
class FeedAdapter(
    private val scope: CoroutineScope,
    private val imageLoader: ImageLoader,    // 큰 비트맵은 Round 3에서 해결
    private val statsRepo: StatsRepository,
) {
    override fun onBindViewHolder(holder: VH, position: Int) {
        val item = items[position]
        holder.titleView.text = item.title
        holder.imageView.setImageDrawable(null)             // placeholder
        holder.statsView.text = ""

        // 이미지: ImageLoader가 내부에서 IO Dispatcher 사용
        imageLoader.load(item.imagePath, into = holder.imageView)

        // stats: 메인 스레드 진입 시점에 비동기 시작
        holder.statsJob?.cancel()
        holder.statsJob = scope.launch {
            val stats = withContext(Dispatchers.IO) {
                statsRepo.read(item.id)
            }
            holder.statsView.text = stats.toString()
        }
    }

    override fun onViewRecycled(holder: VH) {
        holder.statsJob?.cancel()
    }
}
```

#### 1-8. Round 1 측정

```
Macrobenchmark feedScroll (5회 반복):
  Before:  p50 18ms, p95 32ms, p99 58ms, jank 38%
  After:   p50 12ms, p95 22ms, p99 42ms, jank 18%

Perfetto 재캡처:
  Expected/Actual: 빨강 230 → 110개
  onBind 슬라이스: 28ms → 1.5ms (메인은 launch만)
  메인 스레드 Sleeping: 14ms → 0.2ms
```

분명 개선됐다. 하지만 p95 22ms는 여전히 16.6ms 예산 초과. 다음 가설로.

---

### Round 2: GC 폭주 가설

#### 2-1. 새 Perfetto 트레이스 분석

```
Expected/Actual Timeline:
  여전히 빨강 18%

메인 스레드 트랙:
  onBind 슬라이스는 짧음 (1.5ms)
  그러나 빨간 프레임의 다른 부분이 길어짐
  
  Choreographer#doFrame 24ms 중:
    traversal              4ms
    GC 슬라이스 (Dalvik)   9ms   ← 새로운 의심!
    기타                   11ms (rendering, paint)
```

`dalvik` 트랙(Perfetto에서 별도 행)을 확인.

```
1초 트레이스 안에서 GC 발생:
  Concurrent partial GC: 8회
  각 STW pause: 6~12ms
  총 GC 시간: 1초 중 약 80ms (8%)

스크롤 1초 = 60 프레임이라면 GC가 평균 8회 = 7.5 프레임마다 1회 GC
한 프레임에 GC 9ms STW가 끼면 그 프레임은 즉시 jank
```

#### 2-2. 할당 추적 (Profiler)

Perfetto는 "GC가 일어났다"는 보여주지만 "왜 할당이 폭주하는지"는 안 보여준다. Profiler의 Memory → Live Allocation으로 전환.

```
Sample 모드로 스크롤 10초 측정:

Top allocators by bytes:
  [1] ArrayList$Itr               (FeedAdapter line 142)   8.2 MB
  [2] StringBuilder               (FeedItem.toString)      6.4 MB
  [3] android.graphics.Rect       (RecyclerView itemDeco)  3.1 MB
  [4] kotlin.coroutines.Continuation                       2.8 MB
  [5] Pair<String, String>        (line 156)               1.9 MB
```

코드 라인을 본다.

```kotlin
// 의심 라인 142
override fun onBindViewHolder(holder: VH, position: Int) {
    // ...
    val tags = item.tags.filter { it.isVisible }       // line 142 ArrayList 생성
                       .map { Pair(it.key, it.value) } // line 156 Pair 생성
                       .joinToString { it.first }      // StringBuilder 생성
    holder.tagsView.text = tags
}
```

한 항목당 4~6개 객체. 스크롤 중 초당 60항목 바인드 시 초당 ~300 객체. 작아 보여도 합치면 초당 6MB.

#### 2-3. 가설

```
"메모리 Saturation이 ScrollState=Dragging에서 비정상이다 (GC 8회/초).
 원인은 onBindViewHolder의 chain (filter/map/joinToString)이 항목마다
 6개의 중간 객체 생성이고, 한 번에 처리하거나 캐시하면
 GC 발생 빈도가 8회/초 → 1회/초 미만으로 줄어들 것이다."
```

#### 2-4. 수정

```kotlin
// Before: 매 onBind마다 chain 호출
override fun onBindViewHolder(holder: VH, position: Int) {
    val item = items[position]
    val tags = item.tags.filter { it.isVisible }
                       .map { Pair(it.key, it.value) }
                       .joinToString { it.first }
    holder.tagsView.text = tags
}

// After 1: 미리 계산해서 캐시
data class FeedItem(
    val id: String,
    val title: String,
    val imagePath: String,
    val tags: List<Tag>,
    // 데이터 layer에서 미리 계산
    val visibleTagsText: String = tags.filter { it.isVisible }
                                      .joinToString { it.key },
)

override fun onBindViewHolder(holder: VH, position: Int) {
    val item = items[position]
    holder.tagsView.text = item.visibleTagsText  // 객체 0개 생성
}

// After 2: StringBuilder 재사용 (대량 처리 시)
private val tagBuilder = StringBuilder(64)

private fun renderTags(tags: List<Tag>): String {
    tagBuilder.setLength(0)
    var first = true
    for (i in tags.indices) {
        val tag = tags[i]
        if (!tag.isVisible) continue
        if (!first) tagBuilder.append(", ")
        tagBuilder.append(tag.key)
        first = false
    }
    return tagBuilder.toString()
}
```

이미지 디코드 자체에서도 큰 비트맵이 할당 압박을 만든다(Round 3에서 다룸).

#### 2-5. Round 2 측정

```
Macrobenchmark feedScroll:
  Before R2: p50 12ms, p95 22ms, p99 42ms, jank 18%
  After  R2: p50 10ms, p95 18ms, p99 28ms, jank 9%

Perfetto:
  GC 횟수: 8회/초 → 1.2회/초
  GC 시간 합: 80ms/s → 8ms/s
  Expected/Actual 빨강: 110 → 54개

Profiler 메모리:
  Allocations/s: 6.2 MB → 1.1 MB
  Old gen growth: 2.4 MB/min → 0.3 MB/min
```

p95 18ms는 여전히 약간 초과. 마지막 라운드.

---

### Round 3: 큰 비트맵 가설

#### 3-1. 새 트레이스 검토

```
Expected/Actual: 빨강 9%

남은 빨간 프레임의 메인 스레드:
  Choreographer#doFrame 20ms 중:
    traversal       4ms
    draw             14ms  ← 여전히 길다
      RecyclerView.draw  13ms
        Item.draw × N
          ImageView.draw   ~2ms × 6개 = 12ms  ← 합쳐서 이게 대부분
```

ImageView의 draw가 2ms씩 걸린다. 이상하다. 화면 표시되는 비트맵 크기를 확인.

```kotlin
holder.imageView.drawable?.let {
    Log.d("Img", "intrinsic: ${it.intrinsicWidth} x ${it.intrinsicHeight}")
}
// 출력: intrinsic: 4032 x 3024  (12 megapixel 원본)
// 화면 표시 크기: 320 x 240
```

ImageLoader는 원본 4032×3024 비트맵을 메모리에 올리고 화면에 320×240으로 축소 그리고 있다. 메모리 = 4032×3024×4 = 49MB(ARGB_8888). RecyclerView가 6개 항목을 보유 → ~294MB의 비트맵 풋프린트가 잠재. 다행히 OS가 페이지 폴트로 어느 정도 관리하지만 ImageView.draw마다 큰 텍스처 업로드가 GPU에 압박.

#### 3-2. 가설

```
"GPU Saturation이 일정 화면에서 비정상이다 (큰 비트맵 GPU 업로드 12ms/frame).
 원인은 ImageLoader가 원본 4032×3024를 메모리에 올린 채 화면에 축소 표시이고,
 디코드 시점에 화면 크기(320×240)로 다운샘플링하면
 draw 13ms → 2ms로 줄어들 것이다."
```

#### 3-3. 수정 — Coil 도입 + 다운샘플링

```kotlin
// Before: 자작 ImageLoader (원본 그대로)
class NaiveImageLoader {
    suspend fun load(path: String): Bitmap = withContext(Dispatchers.IO) {
        BitmapFactory.decodeFile(path)  // 원본 크기
    }
}

// After: Coil + size 지정
// build.gradle: implementation("io.coil-kt:coil:2.5.0")

class FeedAdapter(...) {
    override fun onBindViewHolder(holder: VH, position: Int) {
        val item = items[position]
        holder.titleView.text = item.title
        holder.tagsView.text = item.visibleTagsText
        holder.imageView.load(item.imagePath) {
            size(320, 240)               // 다운샘플링 핵심
            scale(Scale.FILL)
            placeholder(R.drawable.feed_ph)
            memoryCachePolicy(CachePolicy.ENABLED)
            diskCachePolicy(CachePolicy.ENABLED)
            crossfade(100)
        }

        holder.statsJob?.cancel()
        holder.statsJob = scope.launch {
            val stats = withContext(Dispatchers.IO) { statsRepo.read(item.id) }
            holder.statsView.text = stats.toString()
        }
    }
}
```

추가로 `Bitmap.Config.RGB_565` 옵션을 검토(Ch5-06). 대부분 사진이 알파 채널이 필요 없으니 픽셀당 4바이트 → 2바이트로 즉시 50% 메모리 절약.

```kotlin
holder.imageView.load(item.imagePath) {
    size(320, 240)
    bitmapConfig(Bitmap.Config.RGB_565)  // 알파 없는 사진에 유효
    // ...
}
```

#### 3-4. Round 3 측정

```
Macrobenchmark feedScroll:
  Before R3: p50 10ms, p95 18ms, p99 28ms, jank 9%
  After  R3: p50 8ms,  p95 12ms, p99 18ms, jank 2%

Perfetto:
  draw 슬라이스: 13ms → 3ms
  GPU 텍스처 업로드: 12MB/s → 0.8MB/s
  Expected/Actual 빨강: 54 → 11개

전체 메모리:
  Profiler java heap peak: 180MB → 62MB
  대형 비트맵 풋프린트: ~300MB → ~3MB
```

목표 p95 ≤ 14ms 달성. 안전 마진까지 들어옴.

---

### Round 4: 종합 검증 + 회귀 게이트

#### 4-1. 종합 Before/After

| 지표 | 시작점 | R1 후 | R2 후 | R3 후 | 개선 폭 |
|------|--------|-------|-------|-------|---------|
| frame p50 | 18ms | 12ms | 10ms | 8ms | -56% |
| frame p95 | 32ms | 22ms | 18ms | 12ms | -63% |
| frame p99 | 58ms | 42ms | 28ms | 18ms | -69% |
| jank rate | 38% | 18% | 9% | 2% | -95% |
| GC 횟수/초 | 8 | 8 | 1.2 | 0.9 | -89% |
| Java heap peak | 180MB | 175MB | 130MB | 62MB | -66% |
| TTID p95 (cold) | 1200ms | 1180ms | 1100ms | 480ms* | -60% |
| ANR rate | 0.8% | 0.18% | 0.07% | 0.05% | -94% |

*TTID는 별도로 큰 비트맵 사전 디코드 + 메인 스레드 IO를 제거한 부수 효과.

#### 4-2. PlayStore + Crashlytics 검증 (출시 후 2주)

```
사용자 보고 ("끊김" 키워드): 평균 110건/주 → 6건/주 (-94%)
PlayStore 별점: 3.4 → 4.2
Crashlytics 충돌-free 사용자: 99.2% → 99.78%
Firebase Performance:
  feed_list TTI p95: 1.6s → 0.7s
  cold start p95: 1.2s → 0.48s
```

#### 4-3. 회귀 게이트 잠금 (Ch7-03)

```yaml
# perf-budget.yaml
budgets:
  feedScroll:
    p95: 14ms        # 새 SLO 약속
    regression_threshold_pct: 5
  coldStartup:
    p95: 600ms
    regression_threshold_pct: 5
  feedScroll_gc_count:
    max_per_sec: 2
    regression_threshold_pct: 50  # 큰 폭만 차단
```

CI에 Macrobenchmark 워크플로 추가, PR마다 실행. 다음 분기에 새 feature가 들어와도 이 임계 안에서만 작업 가능.

#### 4-4. JankStats 프로덕션 모니터링 추가

```kotlin
JankStats.createAndTrack(window) { frameData ->
    if (frameData.isJank) {
        analytics.log("jank_v2",
            "screen" to currentScreen,
            "state" to currentState,
            "duration_ms" to frameData.frameDurationUiNanos / 1_000_000,
            "device_tier" to deviceTier,
        )
    }
}
```

매주 자동 분포 리포트 → 새 jank 핫스팟 자동 감지. 다음 분기 ROI 분석 (Ch7-02)의 입력이 됨.

---

## 💻 실험으로 확인하기 / 진단 절차

### 핵심 명령어 모음 (Round 1~3 공통)

```bash
# Perfetto 캡처
adb shell perfetto -o /data/misc/perfetto-traces/round_N.pftrace -t 10s \
    sched freq idle am wm gfx view binder_driver hal dalvik input

adb pull /data/misc/perfetto-traces/round_N.pftrace
# ui.perfetto.dev 에 드래그앤드롭

# Macrobenchmark 실행
./gradlew :benchmark:connectedReleaseAndroidTest \
    -Pandroid.testInstrumentationRunnerArguments.iterations=5

# 결과 분석
cat benchmark/build/outputs/connected_android_test_additional_output/.../*.json | jq

# Profiler는 Android Studio에서 직접
```

### Perfetto에서 보는 순서 (체크리스트)

```
[ ] Expected/Actual Timeline — jank 프레임 비율 확인
[ ] 빨간 슬라이스 클릭 → Janky reason 읽기
[ ] 메인 스레드 트랙 줌인 → 어느 슬라이스가 긴가
[ ] sched 트랙 → Running/Runnable/Sleeping 비율
[ ] dalvik 트랙 → GC 발생 횟수 + STW 시간
[ ] gfx (RenderThread) 트랙 → GPU 백프레셔
[ ] binder_driver 트랙 → IPC 대기
[ ] 의심 영역에 Trace.beginSection 추가 → 재캡처
```

### Profiler에서 보는 순서

```
[ ] CPU Profiler Sample → 메서드별 시간 (Self/Total)
[ ] CPU Profiler Trace System Calls → 시스템 호출 핫스팟
[ ] Memory → Live Allocations → byte 큰 순 정렬
[ ] Memory → Heap Dump → Dominator tree (누수 검증, Round 4 추가)
[ ] Energy → 비정상 wakelock 패턴
```

---

## ⚡ 성능 임팩트 / Before-After 비교

종합 정리 그래프.

```
프레임 시간 분포 (5초 스크롤, 300 프레임):

Before (시작점):
  ms |        █
  60 |        █
  50 |     █  ██  █
  40 |  █  █████  █  █
  30 |  ████████  █  ███
  20 | ████████████ ████████
  10 ████████████████████████████
   0 +───────────────────────────→ time
     38% jank, p95 32ms

After (R3 완료):
  ms |
  60 |
  50 |
  40 |
  30 |
  20 |  ▌                              ▌
  10 ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒
   0 +───────────────────────────→ time
     2% jank, p95 12ms
```

대시보드 추적 (출시 후 4주).

```
주차    p95 frame  jank rate  cold TTID  ANR rate
W0      32ms       38%        1200ms     0.80%   ← 시작
W1      22ms       18%        1180ms     0.18%   ← R1 출시
W2      18ms        9%        1100ms     0.07%   ← R2 출시
W3      12ms        2%         480ms     0.05%   ← R3 출시
W4      12ms        2%         480ms     0.05%   ← 안정화
```

비용/효과.

```
엔지니어 시간:
  R1 (Coroutine 도입): 12시간
  R2 (할당 정리): 8시간
  R3 (Coil + 다운샘플링): 14시간
  R4 (CI 게이트, 모니터링): 16시간
  합계: 50시간 = 1.25 엔지니어-주

비교: "한 번에 다 고치자" 추정치
  Compose 마이그레이션 시도: 4 엔지니어-주
  결과: p95 32ms → 24ms (R1 단독 효과 정도)
  → 점진적 측정 기반 사이클이 결과 5배, 시간 1/3

사용자 영향:
  PlayStore 별점 3.4 → 4.2
  사용자 보고 90% 감소
  Vitals "Slow rendering" 경고 해제
  Crashlytics ANR rate 16배 개선
```

---

## 🤔 트레이드오프

```
점진적 사이클의 비용:
  매 라운드 측정·분석·수정·재측정에 평균 2~4시간
  → 4라운드 = 12~16시간 (그나마 동시에 다 하는 것보다 빠름이 입증됨)
  → 작은 문제는 한 번에 처리해도 OK, 큰/복합 문제만 사이클

도구 선택의 결정:
  Perfetto만으로는 메서드 라인까지 안 보임 → Trace.beginSection 사전 작업
  Profiler만으로는 시스템 컨텍스트 X → Perfetto와 병용
  → "Perfetto 먼저, 의심 영역만 Profiler 줌인"이 정석

라이브러리 도입의 부수효과:
  R3에서 Coil 도입 → 메모리/속도 좋지만 APK +200KB
  Coroutine 광범위 도입 → 학습 곡선, 비동기 디버깅 난이도
  → 단일 라이브러리는 항상 ROI 표(Ch7-02)로 정당화

다운샘플링의 트레이드오프:
  RGB_565는 그라데이션에 밴딩 발생 (대부분 사진 OK, UI 아이콘은 ARGB_8888 유지)
  size(320, 240) 고정은 디바이스 px 밀도 무시 → 실제로는 ViewPort 크기 기반
  → "사진은 RGB_565 + 화면 크기", "UI는 ARGB_8888 + 원본"

회귀 게이트의 lock-in:
  R3까지 만든 p95 ≤ 14ms 임계는 새 feature 추가에 마찰
  예: 새 광고 슬롯 추가하면 자연스럽게 +1ms
  → 임계 조정 protocol을 명확히 (Ch7-03)
  → "feature 추가용 예산 증액"과 "회귀"를 명시 분리

진단의 일반화:
  본 사례는 "메인 IO + 할당 + 비트맵"의 교과서 조합
  실제는 더 복잡한 상호작용 (예: GC가 RenderThread도 STW → GPU 대기)
  → 사이클의 형식은 같지만 가설 후보가 더 다양
  → 한 번 한 사이클을 끝까지 따라가 본 경험이 가장 큰 자산
```

---

## 📌 핵심 정리

```
4라운드 사이클 (총 50시간)
  R1  메인 스레드 IO       p95 32→22ms (-31%)
  R2  GC 폭주              p95 22→18ms (-18%)
  R3  큰 비트맵            p95 18→12ms (-33%)
  R4  CI 게이트 + 모니터링

각 라운드의 형식
  Perfetto 캡처 → 트랙 분석 → Trace.beginSection
  가설 한 문장 (자원 + USE축 + 수치 + 원인 + 예측)
  단일 수정 → Macrobenchmark before/after
  결과 측정 → 다음 가설

도구 역할 분담
  Perfetto      — "왜 일을 못 하나" (시스템 시점)
  Profiler      — "어디서 시간을 쓰나" (코드 시점)
  Macrobenchmark — 회귀 측정 (재현 가능)
  JankStats     — 프로덕션 분포 (실 사용자)

종합 결과
  p95 frame    32ms → 12ms     (-63%)
  jank rate    38% → 2%        (-95%)
  cold TTID    1200ms → 480ms  (-60%)
  ANR rate     0.8% → 0.05%    (-94%)
  사용자 보고  110/주 → 6/주    (-94%)

마무리
  "한 번에 다 고치자"는 시간 5배 결과 1/3
  "측정 → 가설 → 단일 수정 → 측정"이 정석
  사이클을 닫는 마지막 단계는 CI 게이트로 lock-in (Ch7-03)
  다음 분기 ROI 분석 (Ch7-02)으로 다음 핫스팟 자동 발견

이 레포의 결론
  성능 팁 적용 ≠ 측정 기반 진단
  16.6ms 예산을 어디서 깨는지 데이터로 특정
  추측 금지 — Perfetto · Profiler · Macrobenchmark · JankStats
  USE 매트릭스 + ROI + 회귀 게이트의 세 가지가 시스템을 만든다
```

---

## 🤔 생각해볼 문제

**Q1.** Round 1에서 메인 스레드 IO를 비동기로 옮겼더니 p95가 32ms → 22ms로 줄었지만 16.6ms 예산 아래로는 못 내려갔다. 만약 "R1만 하고 종료"했다면 사용자 경험은 어떻게 평가되는가?

**Q2.** Round 3에서 비트맵 다운샘플링과 RGB_565 둘을 동시에 적용했다. 만약 다음 분기에 "RGB_565 때문에 그라데이션이 깨진다"는 보고가 들어오면 두 변경 중 무엇이 원인인지 어떻게 격리하는가?

**Q3.** 데모 앱과 달리 실제 프로덕션 앱은 화면이 50개고 jank는 분산되어 있다. 한 화면에 4라운드 사이클을 끝까지 돌리는 것과, 여러 화면에 각 1라운드씩 적용하는 것 중 어느 전략이 ROI가 높은가?

> 💡 **해설**
>
> **Q1.** R1만으로도 큰 개선이지만 사용자 체감은 여전히 "끊긴다". jank rate 38% → 18%는 여전히 5 프레임 중 1번 끊김으로 인간이 명확히 감지하는 수준이다. 60Hz에서 p95 22ms = 모든 100 프레임 중 5개가 1.3 프레임 지연인데 스크롤처럼 연속 인터랙션에서는 이 정도도 거슬린다. PlayStore 보고는 줄긴 하지만 절반 정도, 별점은 0.3 정도 오를 것이다. 그래서 "어디서 멈출 것인가"가 ROI(Ch7-02) 판단인데, R2와 R3의 추가 22시간이 jank rate 18% → 2%를 만들어내므로 ROI는 R1보다 더 높다. 일반적으로 "예산 절반 정도 초과까지 줄였다면 1라운드 더"가 좋은 휴리스틱. p95 ≤ 14ms를 SLO로 두면 R3까지 가야 합격선.
>
> **Q2.** 두 변경을 PR 단위로 분리해서 적용하는 것이 정석이다. 한 PR에 다운샘플링, 다음 PR에 RGB_565를 분리 머지하면 git bisect로 원인 PR을 즉시 찾는다. 이미 합쳐서 출시했다면 (a) 토글 플래그를 추가해 RGB_565만 끌 수 있게 한다 — 한 빌드에서 두 옵션을 토글하며 비교, (b) 코드 search로 어떤 화면이 grad가 깨지는지 좁히고 그 화면만 ARGB_8888로 예외 — 사진 화면은 RGB_565 유지, UI/그라데이션 화면만 ARGB_8888로 분리, (c) 사용자 보고를 받은 케이스의 이미지를 직접 검사 — 정말 RGB_565의 밴딩인지 아니면 다운샘플링의 aliasing인지 시각 검증. 일반화하면 "한 PR에 한 변경"이 디버그 가능성을 비싸게 산다 — 처음엔 귀찮지만 사후 격리 비용이 훨씬 크다는 게 본 사례의 핵심 교훈이다.
>
> **Q3.** ROI 표(Ch7-02)가 답한다. 한 화면을 끝까지 가는 게 좋은 경우: (a) 그 화면이 jank 시간의 70%+ 차지 (본 데모처럼), (b) 사용자 비중 높은 핫패스, (c) 같은 패턴 문제가 다른 화면에도 있어서 사이클이 학습 자산이 됨. 반대로 여러 화면에 1라운드씩 좋은 경우: (a) jank가 골고루 분산 (상위 5화면이 각 15% 씩), (b) 각 화면이 다른 원인 (한 곳은 메인 IO, 다른 곳은 비트맵), (c) 팀에 진단 경험자가 여러 명. 보통은 "ROI 1위 화면에 R1~R2까지 → 2위 화면에 R1 → 3위 화면에 R1" 패턴. R1(메인 스레드 IO 분리)이 가장 ROI 높고 일반화 가능하므로 가장 먼저 여러 화면에 횡전개. R2(할당), R3(비트맵)는 화면별 특수성이 강하니 ROI 큰 화면에만 적용. 한 화면을 4라운드 끝까지 가는 것은 그 화면이 명백한 1위거나, 그 사이클 자체가 팀 학습 자산일 때 정당화된다.

---

<div align="center">

**[⬅️ 이전: 회귀 방지](./03-preventing-regression.md)** | **[홈으로 🏠](../README.md)**

</div>
