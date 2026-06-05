# 흔한 원인 — 메인 스레드를 막는 것들

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 프로덕션에서 실제로 ANR을 만드는 메인 스레드 작업 유형은 어떻게 분류되는가?
- `SharedPreferences.commit()` 과 `apply()` 의 ANR 위험은 왜 다른가?
- 락 경합이 ANR을 만들 때, 락을 잡고 있는 스레드는 어디서 무엇을 하고 있는가?
- ContentProvider 의 첫 접근이 콜드 스타트에서 어떻게 ANR로 이어지는가?
- 잘못된 동기화·무한 루프·재진입 deadlock 같은 *논리적 원인*은 IO와 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: ANR 원인의 80%는 "메인 스레드에서 일어나면 안 되는 일이 일어났다"

Play Console의 ANR 카테고리 분석은 매년 비슷한 분포를 보인다:

```
약 50%  메인 스레드 IO (디스크/네트워크/DB)
약 20%  락 경합 (메인 스레드가 다른 스레드의 작업을 기다림)
약 15%  무거운 계산 / 잘못된 동기화
약 10%  콜드 스타트 ContentProvider / DI / 클래스 로딩
약  5%  논리 버그 (무한 루프, 재진입 deadlock)
```

이 챕터의 목적은 *카테고리별로 발견·진단·수정 방법을 분리*하는 것이다. 같은 5초 ANR이라도 락 경합과 IO는 traces 패턴이 다르고 수정 전략도 다르다.

---

## 😱 잘못된 이해

### Before: "백그라운드 스레드를 쓰면 다 해결된다"

```kotlin
// ❌ 잘못된 이해
Thread {
    val data = repository.fetchAll()  // 백그라운드 OK
    runOnUiThread {
        // 메인 스레드로 다시 돌아옴
        adapter.setData(data)         // ← 여기가 500ms 걸리면 여전히 ANR 위험
    }
}.start()

// ✅ 실제:
// 백그라운드는 *데이터 가져오기*를 해결할 뿐.
// 가져온 데이터를 메인에서 *너무 많이 가공*하면 똑같이 ANR.
// adapter.setData가 DiffUtil을 메인에서 돌리면 위험.
// → 가공도 백그라운드, 메인은 단순 submitList(list)만.
```

### Before: "apply()는 안전하다"

```kotlin
// ❌ 잘못된 이해
prefs.edit().putString("key", value).apply()
// "비동기니까 메인 안전"

// ✅ 실제:
// apply()는 메모리 캐시는 즉시 갱신, 디스크 쓰기는 백그라운드.
// 그러나 Activity.onStop / onPause / ContentProvider 종료 시점에
// SharedPreferencesImpl의 awaitFinished() 가 메인 스레드에서 호출됨
// → 백그라운드 쓰기가 끝날 때까지 메인 차단
// → 디스크 sync가 느린 기기에서 ANR로 누적됨
// (Android 8+의 known issue, 대안: DataStore)
```

### Before: "synchronized는 짧으니까 안전하다"

```kotlin
// ❌ 잘못된 이해
class Cache {
    private val map = HashMap<String, Bitmap>()
    @Synchronized fun get(key: String) = map[key]
    @Synchronized fun put(key: String, bmp: Bitmap) { map[key] = bmp }
}

// ✅ 실제:
// 메서드 자체는 마이크로초.
// 문제는 *put 안에서 호출되는 코드*가 무거울 때:
@Synchronized fun put(key: String, bmp: Bitmap) {
    val resized = Bitmap.createScaledBitmap(bmp, 1024, 1024, true) // 80ms
    val compressed = ByteArrayOutputStream().also { bmp.compress(JPEG, 80, it) } // 120ms
    map[key] = resized
}
// → 락 보유 시간 200ms.
// 메인 스레드가 동시에 get을 호출하면 200ms 락 대기 → ANR 적체 시작.
```

---

## ✨ 올바른 이해와 패턴

### After: 원인 유형 분류 — 진단의 시작

```
┌─────────────────────────────────────────────────┐
│ 분류 1: 직접 메인 스레드 IO                     │
│   디스크 read/write, 네트워크 호출, DB 쿼리      │
│   traces: Runnable + native syscall            │
│   처방: 해당 호출을 Dispatchers.IO로 오프로딩    │
├─────────────────────────────────────────────────┤
│ 분류 2: 간접 메인 스레드 IO                     │
│   SharedPreferences.commit, awaitFinished       │
│   Context.getSharedPreferences 의 디스크 로드   │
│   리소스 로드 (큰 JSON, 큰 이미지)              │
│   처방: 라이브러리 변경(DataStore), 지연 초기화 │
├─────────────────────────────────────────────────┤
│ 분류 3: 락 경합                                  │
│   다른 스레드가 점유한 락을 메인이 대기          │
│   traces: Blocked + locked by tid X            │
│   처방: 락 분할, 락 free 자료구조, 락 보유 단축 │
├─────────────────────────────────────────────────┤
│ 분류 4: 콜드 스타트 ContentProvider             │
│   Application.onCreate 전에 모든 CP가 init      │
│   네트워크 라이브러리, 분석 SDK가 동기 초기화    │
│   처방: App Startup, 지연 초기화                │
├─────────────────────────────────────────────────┤
│ 분류 5: 논리 버그                                │
│   무한 루프, 재진입 deadlock, 잘못된 wait/notify│
│   traces: 100% CPU 또는 영구 Blocked            │
│   처방: 코드 수정 (라이브러리/패턴 문제 없음)   │
└─────────────────────────────────────────────────┘
```

---

## 🔬 내부 동작 원리

### 1. 직접 IO — 메인 스레드 디스크/네트워크

```kotlin
// ❌ ANR 위험 코드
class ProfileActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // SharedPreferences 첫 접근 — 디스크에서 XML 파싱
        val name = getSharedPreferences("profile", MODE_PRIVATE)
            .getString("name", "")  // 1차 접근: ~80ms 디스크 read
        // 네트워크 동기 호출
        val avatar = URL("https://cdn.example.com/avatar.png").openStream()
            .readBytes()             // ~300~3000ms 네트워크
        // DB 쿼리
        val posts = db.postDao().getAll()  // ~120ms
        bindUi(name, avatar, posts)
    }
}

// 누적: 500~3500ms (네트워크 가변)
// 콜드 시작에서는 디스크 read가 더 느림 → ANR 가능
```

```bash
# Perfetto에서 확인되는 패턴:
#   Main Thread 트랙: 큰 슬랩
#     - JNI: __open_2
#     - JNI: read
#     - JNI: SSL_connect
#   같은 시점 Choreographer "input" callback 큐에 적체
```

### 2. SharedPreferences의 awaitFinished — apply의 함정

```java
// android.app.SharedPreferencesImpl (의미 단순화)
private void commitToMemory() {
    // 메모리 변경은 즉시
}

void apply() {
    final long writeCount = mcr.diskWriteCounter;
    commitToMemory();
    // 쓰기 작업을 백그라운드 큐에 던짐
    QueuedWork.queue(new Runnable() {
        public void run() {
            writeToDiskNow();  // 디스크 sync
        }
    });
}

// 문제 지점:
// ActivityThread.handleStopActivity / handlePauseActivity 가
// QueuedWork.waitToFinish() 를 호출.
// 이 안에서 모든 pending apply 작업이 끝날 때까지 메인 스레드 대기.
```

```kotlin
// 사용자 시나리오:
// 사용자가 매 입력마다 apply
editText.doOnTextChanged { text, _, _, _ ->
    prefs.edit().putString("draft", text.toString()).apply()
}
// → QueuedWork 큐에 N개 쌓임
// → 사용자가 Back 키 → Activity.onStop
// → waitToFinish가 디스크 sync 완료 대기 (느린 기기에서 2~6초)
// → ANR
```

```kotlin
// ✅ 처방
// 옵션 1: 디바운스
private val draftFlow = MutableStateFlow("")
init {
    lifecycleScope.launch {
        draftFlow.debounce(500).collect { text ->
            withContext(Dispatchers.IO) {
                prefs.edit().putString("draft", text).apply()
            }
        }
    }
}
// 옵션 2: Jetpack DataStore — 메인 스레드 안전이 본질 설계
```

### 3. 락 경합 — 메인 스레드가 다른 스레드를 기다림

```kotlin
// 시나리오: 백그라운드 DB write가 락 점유, 메인이 read 요청
class UnsafeDb {
    private val lock = Any()
    fun writeAll(records: List<Record>) = synchronized(lock) {
        records.forEach { /* per-record disk write ~30ms */ }
        // 1000개 record → 30s 락 점유
    }
    fun read(key: String): Record? = synchronized(lock) {
        cache[key]
    }
}

// 백그라운드 스레드가 writeAll 시작 → 락 30초 점유
// 메인 스레드가 read("user") 호출 → 락 대기 → 5초 후 ANR
```

```
traces 패턴:
  "main" tid=1 Blocked
    - waiting to lock <0x0000a0b0> (UnsafeDb$Lock) held by tid=42
  "DB-Writer" tid=42 Runnable
    - at UnsafeDb.writeAll
    - locked <0x0000a0b0> ← 락 소유자
```

```kotlin
// ✅ 처방
// (a) 락 보유 시간 단축
fun writeAll(records: List<Record>) {
    // 락 밖에서 디스크 write
    records.forEach { writeToDisk(it) }
    // 메모리 인덱스만 락 안에서 짧게 업데이트
    synchronized(lock) {
        records.forEach { cache[it.key] = it }
    }
}
// (b) 락 분할 — ConcurrentHashMap, ReadWriteLock
// (c) actor 패턴 — 모든 mutation을 단일 스레드 큐에 시리얼라이즈
```

### 4. ContentProvider 동기 초기화 — 콜드 스타트 ANR

```
ContentProvider의 특수성:
  AndroidManifest에 등록된 모든 ContentProvider는
  Application.onCreate *이전에* attachInfo/onCreate 호출.
  즉 앱 프로세스 시작 직후 메인 스레드에서 *모두 동기 실행*.

  Firebase, AppsFlyer, AndroidX-Startup, WorkManager-Initializer 등
  많은 SDK가 ContentProvider로 자기 자신을 초기화.
  10개 SDK × 50ms = 500ms 의 시작 지연.
  네트워크 호출까지 하는 SDK가 있으면 콜드 스타트 ANR.
```

```kotlin
// ❌ 위험: ContentProvider가 동기 네트워크 호출
class AnalyticsProvider : ContentProvider() {
    override fun onCreate(): Boolean {
        val config = URL("https://api.analytics.com/config")
            .openStream().bufferedReader().readText()  // 500~3000ms 네트워크
        return true
    }
    // ... 다른 CP 메서드는 사실상 안 씀, 초기화 트리거용
}
```

```kotlin
// ✅ 처방: App Startup으로 통합 + 비동기 위임
class AnalyticsInitializer : Initializer<Analytics> {
    override fun create(context: Context): Analytics {
        return Analytics.also {
            // 메인 스레드에서는 가벼운 객체 생성만
            // 네트워크 init은 백그라운드 코루틴으로 위임
            CoroutineScope(SupervisorJob() + Dispatchers.IO).launch {
                it.fetchConfig()
            }
        }
    }
    override fun dependencies() = emptyList<Class<out Initializer<*>>>()
}
```

### 5. 잘못된 동기화 — 재진입 deadlock

```kotlin
// 패턴 1: 동일 락 재진입은 OK, 그러나 락 순서 역전은 deadlock
class A {
    val lock = Any()
    fun method1(b: B) = synchronized(lock) {
        b.method2()  // ← B의 락을 잡으려 시도
    }
}
class B {
    val lock = Any()
    fun method2() = synchronized(lock) {
        // ...
    }
    fun method3(a: A) = synchronized(lock) {
        a.method1Helper()  // ← A의 락을 잡으려 시도
    }
}

// 스레드 T1: A.lock → 잡음 → B.lock 대기
// 스레드 T2: B.lock → 잡음 → A.lock 대기
// → deadlock. 메인 스레드가 둘 중 하나면 즉시 ANR.
```

```kotlin
// 패턴 2: 콜백 안에서 락 재획득
class EventBus {
    val lock = Any()
    val listeners = mutableListOf<(Event) -> Unit>()
    fun post(e: Event) = synchronized(lock) {
        listeners.forEach { it(e) }   // ← 콜백 안에서 register 호출하면 재진입
    }
    fun register(l: (Event) -> Unit) = synchronized(lock) {
        listeners.add(l)
    }
}
// register와 post가 같은 락이라 재진입 OK (Java monitor는 재진입 가능)
// 그러나 콜백이 *다른 객체의 락*을 잡고 그게 또 post를 호출하면 deadlock 가능.
```

### 6. JNI 블로킹 호출 — 자바 레벨에서 안 보임

```kotlin
external fun nativeProcessImage(path: String): ByteArray
// JNI 함수가 내부적으로 디스크 read + 디코드 → 800ms 소요

onClick {
    val data = nativeProcessImage("/sdcard/big.png")  // 메인에서 800ms
    imageView.setImageBitmap(BitmapFactory.decodeByteArray(data, 0, data.size))
}

// traces 패턴:
//   "main" Native
//     - at com.example.MainActivity.nativeProcessImage(Native method)
//   → 자바 스택만 보면 한 줄, native unwind 없이는 원인 불명
```

```bash
# 대안 진단:
# Perfetto의 callstack 샘플링(stackrec=true)으로 native 함수 캡처
# 또는 NDK simpleperf로 메인 스레드 callgraph
adb shell simpleperf record -p <pid> -g sleep 5
```

---

## 💻 실험으로 확인하기

### 실험 1: SharedPreferences apply 의 awaitFinished 재현

```kotlin
class SpAnrLab : ComponentActivity() {
    private val prefs by lazy { getSharedPreferences("test", MODE_PRIVATE) }
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            Button(onClick = ::burst) { Text("Burst 500 apply") }
        }
    }
    private fun burst() {
        repeat(500) { i ->
            prefs.edit().putString("k$i", "v$i".repeat(100)).apply()
        }
        // 곧바로 Back 키를 누르면 onStop → waitToFinish
        // 느린 기기에서는 2~5초 메인 차단 관찰 가능
    }
}

// 측정:
// adb shell am force-stop com.example.app  # 콜드 시작 초기화
// 앱 실행 → 버튼 → Back → Perfetto trace
// → main 스레드 트랙 끝에 QueuedWork.waitToFinish 슬래브 관찰
```

### 실험 2: 락 경합 시뮬레이션 + traces 캡처

```kotlin
class LockContentionLab {
    private val lock = Any()
    fun heavyWrite() = synchronized(lock) {
        Thread.sleep(8_000)  // 백그라운드에서 8초 점유
    }
    fun read(): Int = synchronized(lock) { 42 }
}

class LockAnrActivity : ComponentActivity() {
    private val lab = LockContentionLab()
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // 백그라운드에서 락 점유 시작
        Thread { lab.heavyWrite() }.start()
        setContent {
            Button(onClick = { lab.read() }) { Text("Read") }
        }
    }
}
// 버튼 탭 → 메인이 lock 대기 → 5초 후 ANR
// traces.txt에 "waiting to lock ... held by tid=N" 라인 확인
```

### 실험 3: StrictMode로 사전 탐지

```kotlin
// Application.onCreate
if (BuildConfig.DEBUG) {
    StrictMode.setThreadPolicy(
        StrictMode.ThreadPolicy.Builder()
            .detectDiskReads()
            .detectDiskWrites()
            .detectNetwork()
            .detectCustomSlowCalls()
            .penaltyLog()
            .penaltyDeath()  // 즉시 크래시 — 개발 중 발견 강제
            .build()
    )
}

// 메인 스레드 IO를 코드 작성 시점에 발견
// 프로덕션이 아니라 *개발* 단계에서 잡는 것이 핵심
```

### 실험 4: ContentProvider 시작 지연 측정

```bash
# AndroidManifest에 등록된 CP 목록 확인
adb shell dumpsys package com.example.app | grep -A 2 "Provider"

# 콜드 스타트에서 각 CP onCreate 측정
# → systrace 또는 Perfetto 의 "ActivityThread.handleBindApplication"
#   섹션 안의 installContentProviders 슬래브
adb shell perfetto -o /data/misc/perfetto-traces/cs.pftrace -t 10s \
    sched freq am wm gfx view dalvik
# 앱 콜드 시작
# trace에서 installContentProviders 안의 각 ContentProvider.attachInfo 슬래브 확인
```

---

## ⚡ 성능 임팩트

```
원인별 ANR 빈도 (Play Console 평균):
  메인 스레드 IO          50% — DataStore/coroutine 으로 대부분 해결 가능
  락 경합                 20% — 가장 어려움, 설계 변경 필요
  무거운 계산              15% — 백그라운드 코루틴
  CP 초기화                10% — App Startup + 지연
  논리 버그                 5% — 케이스별 수정

원인별 수정 ROI:
  apply/commit              ★★★★★ — DataStore 마이그레이션으로 즉시 해결
  메인 DB 쿼리              ★★★★★ — Room의 suspend / Flow API
  락 보유 시간 단축          ★★★★☆ — 효과 크지만 분석 비용 큼
  ContentProvider 통합     ★★★★☆ — 콜드 스타트 동시 개선
  네트워크 동기 호출         ★★★★★ — 거의 항상 코루틴화 가능
  재진입 deadlock          ★★★☆☆ — 발견 어려움, 수정은 단순
```

```
실측 예: 메인 스레드 IO 제거 효과
  Before: getSharedPreferences 첫 호출 80ms + DB 쿼리 120ms + 네트워크 1200ms
          = 1.4s 메인 점유 → 콜드 스타트마다 입력 1.4s 차단
          → Play ANR rate 0.58%
  After:  withContext(Dispatchers.IO)로 모두 오프로딩
          = 메인 점유 < 50ms
          → ANR rate 0.07%
          → Play vitals 임계(0.47%) 통과
```

---

## 🤔 트레이드오프

```
"무조건 코루틴 IO로 빼기"의 함정:
  ✅ 메인 스레드 보호
  ❌ 백그라운드에서 가져온 데이터가 메인 스레드 가공에서 무거우면 여전히 ANR
  ❌ 코루틴 컨텍스트 스위치 자체 비용 ~50μs × 빈도
  → 측정으로 결정: 메인 스레드 jank가 가공 단계인지 IO 단계인지

apply() vs commit() 선택:
  apply: 메모리 즉시, 디스크 비동기 — 메인 안전 *대부분의 경우*
  commit: 메인에서 디스크 sync 완료 대기 — 결과를 즉시 알아야 할 때
  → 사용량 누적 시 apply도 위험. DataStore 권장.

락 분할의 트레이드오프:
  ✅ 경합 감소
  ❌ 락이 많아질수록 deadlock 위험 증가
  ❌ 코드 복잡도 상승
  → ConcurrentHashMap, AtomicReference, MVCC 같은 lock-free 우선

ContentProvider로 SDK 자동 초기화:
  ✅ 개발자 코드 zero — 라이브러리 입장에서 편함
  ❌ 콜드 스타트마다 동기 호출 누적
  ❌ 사용 안 하는 SDK도 초기화 비용
  → App Startup 라이브러리로 통합, 지연 초기화 권장
```

---

## 📌 핵심 정리

```
원인 분류 5가지
  직접 IO    → withContext(Dispatchers.IO)
  간접 IO    → DataStore, 지연 로드
  락 경합   → 락 분할, lock-free, actor
  CP 초기화 → App Startup, 지연
  논리 버그 → 케이스별 수정

apply() 의 함정
  메모리 즉시 + 디스크 비동기지만
  Activity.onStop/onPause 의 awaitFinished 가 메인 차단
  → 누적 시 ANR. DataStore 권장.

락 경합 traces 패턴
  "waiting to lock <0x...> held by tid=N"
  → tid=N 의 스택을 같은 traces에서 찾기
  → 락 보유 시간 단축이 1순위 처방

ContentProvider 콜드 스타트
  Application.onCreate 이전 모두 동기 실행
  10개 SDK × 50ms = 0.5s, 네트워크 호출 시 ANR
  → App Startup로 통합 + Initializer 안에서 비동기

논리 버그
  재진입 deadlock — 락 순서 역전, 콜백 안 락 재획득
  무한 루프 — 자동 복구 불가, 코드 수정 필수

진단 우선순위
  StrictMode → 개발 단계 사전 탐지
  Perfetto/traces → 프로덕션 사후 진단
  Macrobenchmark → 수정 후 회귀 측정
```

---

## 🤔 생각해볼 문제

**Q1.** 어떤 앱에서 `prefs.edit().putString(...).apply()` 만 사용하고 commit은 사용하지 않는데도 Play Console에서 SharedPreferences 관련 ANR이 보고된다. 어떻게 이게 가능한가? 진단과 처방은?

**Q2.** 한 ANR traces에서 메인 스레드는 `Object.wait()` 에서 멈춰 있고, 다른 워커 스레드 두 개가 모두 Runnable 상태로 무거운 계산 중이다. 메인이 기다리는 *조건*과 워커들의 *책임*을 추적하려면 traces에서 무엇을 더 봐야 하는가?

**Q3.** AndroidManifest에 등록된 ContentProvider 10개 중 9개는 더 이상 쓰지 않는 SDK들이라고 가정하자. 그러나 단순히 manifest에서 지우는 것은 불가능(라이브러리 의존성이 자동 머지). 콜드 스타트 ANR을 줄이기 위한 현실적 전략 두 가지 이상을 제시하라.

> 💡 **해설**
>
> **Q1.** apply()는 메모리 갱신은 즉시이고 디스크 쓰기는 백그라운드 큐로 위임하지만, `ActivityThread.handleStopActivity` 와 `handlePauseActivity` 가 `QueuedWork.waitToFinish()` 를 호출해 *모든 pending apply의 디스크 sync 완료*를 메인 스레드에서 기다린다. 사용자가 입력 한 글자마다 apply를 하는 텍스트 입력 화면에서 빠르게 Back을 누르면 수백 개의 pending 쓰기가 sync 되기를 기다려 2~6초 메인 차단이 일어난다. 진단: traces에 `QueuedWork.waitToFinish` 또는 `SharedPreferencesImpl.writeToDisk` 가 보임. 처방: (a) 단기 — Flow의 debounce(500ms)로 apply 빈도 자체 감소, (b) 장기 — DataStore로 마이그레이션해 본질적으로 메인 스레드 안전한 키-값 저장으로 전환. Android 8+에서는 commit() 도 일부 ANR이 보고되므로 apply만 안전하다고 가정해서는 안 된다.
>
> **Q2.** 메인 스레드가 `Object.wait()` 에 있다면 그 객체의 monitor를 다른 스레드가 `notify`/`notifyAll` 해주어야 깨어난다. traces에서 다음을 본다: (1) 메인의 wait 스택 바로 위 프레임 — *어떤 객체에서 wait 중인가*. 보통 `waiting on <0x...>` 라인이 동반됨. (2) 두 워커의 락 정보 — 동일한 객체를 `locked <0x...>` 로 잡고 있다면 그 워커가 notify를 약속한 주체. (3) 워커들의 현재 스택 깊이 — 그들이 무엇을 하느라 notify를 못 하는가. 만약 워커가 또 다른 락을 기다리고 있다면 *간접 chain*; Runnable이면 *계산이 너무 오래 걸려서 notify 도달 못 함*. 처방은: 워커 작업을 더 작게 쪼개거나, wait 대신 timeout 있는 wait(`wait(2000)`)로 회복 경로 부여, 또는 `BlockingQueue`/`Channel` 같은 상위 추상화로 패턴 자체를 바꿈. 메인이 wait에 있다는 사실 자체가 설계 냄새 — 메인 스레드는 절대 다른 스레드를 기다려서는 안 된다.
>
> **Q3.** (a) AndroidX App Startup 라이브러리로 통합: 각 라이브러리의 자동 ContentProvider를 *비활성화*하는 `<provider tools:node="remove">` 를 manifest merge로 지정하고, 대신 단일 `androidx.startup.InitializationProvider` 가 각 SDK의 Initializer를 순서대로 호출. 같은 메인 스레드 점유지만 *오버헤드 단일화* + *Initializer 안에서 비동기 위임 가능*. (b) `tools:node="remove"` 로 사용 안 하는 SDK의 CP를 명시적으로 제거 — manifest merge 우선순위. (c) ProGuard/R8로 deadcode strip — CP 클래스가 아예 안 포함되도록 하지만 manifest 등록은 별도 처리 필요. (d) WorkManager initializer 같은 일부는 `WorkManagerInitializer` 를 비활성화하고 `Configuration.Provider` 로 lazy init. (e) 측정: Perfetto의 `installContentProviders` 슬래브로 각 CP의 onCreate 시간을 분리해 *진짜 무거운 것*만 우선 제거 — Pareto 효과로 상위 2~3개만 처리해도 콜드 스타트 IO ANR이 크게 감소한다.

---

<div align="center">

**[⬅️ 이전: ANR 메커니즘](./02-anr-mechanism.md)** | **[다음: traces 분석 ➡️](./04-reading-traces.md)**

</div>
