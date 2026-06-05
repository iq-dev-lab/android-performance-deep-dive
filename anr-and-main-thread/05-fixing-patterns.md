# 해결 패턴 — 오프로딩과 메인 스레드 보호

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `Dispatchers.IO`·`Default`·`Main` 중 어떤 작업에 무엇을 써야 하는가?
- `withContext(Dispatchers.IO)` 의 *경계*를 잘못 그으면 어떤 ANR이 남는가?
- StrictMode를 프로덕션이 아닌 *개발* 단계에서 어떻게 강하게 활용하는가?
- ANR-Watchdog 같은 라이브러리가 잡아내는 것과 시스템 ANR의 차이는?
- `viewModelScope`·`lifecycleScope`로 캔슬 안전을 어떻게 보장하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: ANR 원인을 찾아도 *어디까지* 옮겨야 하는지 모호하다

```
"IO를 백그라운드로 옮기세요" — 어느 라인까지?
"무거운 계산을 백그라운드로" — 무거움의 기준은?
"메인은 짧게" — 짧음의 기준은?

추측의 결과:
  너무 적게 옮김 → ANR 잔존
  너무 많이 옮김 → 메인 ↔ 백그라운드 컨텍스트 스위치 폭증 → jank
  잘못 옮김 → race condition, callback hell
```

해결 패턴은 *체크리스트*가 아니라 *경계 그리기 원칙*이다. 어디까지가 메인의 책임이고, 어디부터 백그라운드인가. 이 챕터는 그 경계를 *측정 가능한 규칙*으로 환원한다.

---

## 😱 잘못된 이해

### Before: `Dispatchers.IO` 하나면 다 된다

```kotlin
// ❌ 잘못된 이해
viewLifecycleOwner.lifecycleScope.launch(Dispatchers.IO) {
    val data = fetchAll()         // IO OK
    adapter.submitList(data)      // ← 메인 스레드 작업을 IO에서!
    // CalledFromWrongThreadException 또는 silent race
}

// ✅ 실제: 경계는 명확해야 한다
viewLifecycleOwner.lifecycleScope.launch {
    val data = withContext(Dispatchers.IO) { fetchAll() }
    // 여기는 다시 Main
    adapter.submitList(data)
}
```

### Before: StrictMode는 프로덕션에 켜두면 안전성 보장

```kotlin
// ❌ 잘못된 이해
// "StrictMode를 release 빌드에서도 켜서 디스크 read를 막자"
StrictMode.setThreadPolicy(... .penaltyDeath() ...)

// ✅ 실제:
// StrictMode는 *개발 단계 발견 도구*.
// 프로덕션에서 penaltyDeath 켜면 정당한 SDK 동작에서도 크래시.
// → 디버그 빌드에서만 strict, release는 logging 정도로 완화.
//   또는 BuildConfig.DEBUG 분기.
```

### Before: ANR-Watchdog가 ANR을 막아준다

```kotlin
// ❌ 잘못된 이해
// "ANR-Watchdog 라이브러리를 넣으면 ANR이 안 난다"

// ✅ 실제:
// 라이브러리는 *감지*만 한다.
// 메인이 N초 멈추면 Throwable을 생성해 콜백으로 전달 → 원격 로깅에 사용
// 시스템 ANR 자체는 OS 차원이라 막을 수 없음.
// 라이브러리의 가치는 traces에 안 잡히는 *프리 ANR 상태*를 잡는 것.
```

---

## ✨ 올바른 이해와 패턴

### After: 작업 → Dispatcher 매핑 규칙

```
Dispatchers.Main
  UI 갱신, ViewModel 상태 수신, LiveData/Flow의 종단 collect
  → 그 외엔 들어가지 않는다

Dispatchers.IO
  디스크, DB, 네트워크, SharedPreferences/DataStore
  → 블로킹 syscall이 있는 모든 작업
  → 기본 스레드 풀 사이즈는 64 (Coroutines 1.6+)

Dispatchers.Default
  CPU 바운드 계산: 큰 리스트 정렬·필터·맵, JSON 파싱, Diff 계산, 이미지 디코드/리사이즈
  → CPU 코어 수에 맞춘 풀

Dispatchers.Unconfined / immediate
  보통 쓰지 말 것. 테스트에서 동기 실행 강제할 때만.
```

### After: 코드의 *모양*으로 보는 경계

```kotlin
// 패턴 A: ViewModel — suspend로 백그라운드 위임을 외부에 숨김
class ProfileViewModel(
    private val repo: ProfileRepository
) : ViewModel() {
    private val _state = MutableStateFlow<ProfileState>(Loading)
    val state: StateFlow<ProfileState> = _state.asStateFlow()

    fun load() = viewModelScope.launch {
        _state.value = Loading
        // repo.fetch가 내부적으로 withContext(Dispatchers.IO) 사용
        val result = runCatching { repo.fetch() }
        _state.value = result.fold(::Loaded, ::Error)
    }
}

// 패턴 B: Repository — 경계가 여기에
class ProfileRepository(
    private val api: ApiService,
    private val db: ProfileDao,
) {
    suspend fun fetch(): Profile = withContext(Dispatchers.IO) {
        val cached = db.find()
        val fresh = api.profile()        // Retrofit suspend fun
        db.upsert(fresh)
        fresh
    }
}

// 패턴 C: UI — 종단에서 메인 안전
class ProfileFragment : Fragment() {
    private val vm: ProfileViewModel by viewModels()
    override fun onViewCreated(view: View, b: Bundle?) {
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                vm.state.collect { render(it) }   // collect는 Main
            }
        }
    }
}
```

### After: 메인 스레드 작업의 *예산 룰*

```
하나의 Handler 메시지가 16ms를 넘지 않게.
Choreographer 한 프레임 안에서 다음 단계들이 모두 끝나야:
  - 입력 처리
  - 애니메이션 진행
  - measure / layout / draw
이 모두 합쳐 16ms.
→ 개별 callback은 4ms 이하 권장.

예외:
  콜드 시작 첫 프레임은 더 길어도 OK
  명시적 transition 동안 일시적 jank 허용
  → 그러나 *5초*에 절대 가까이 가지 않게.
```

---

## 🔬 내부 동작 원리

### 1. withContext의 비용

```kotlin
// kotlinx-coroutines 의 withContext 단순화
public suspend fun <T> withContext(
    context: CoroutineContext,
    block: suspend CoroutineScope.() -> T
): T {
    // [1] 현재 컨텍스트와 새 컨텍스트 비교
    val newContext = coroutineContext + context
    val oldContext = coroutineContext
    // [2] 디스패처가 같으면 단순 호출 (cheap)
    if (newContext[ContinuationInterceptor] == oldContext[ContinuationInterceptor]) {
        return block(...)
    }
    // [3] 다르면 새 dispatcher에서 재개 — 큐잉 + 컨텍스트 스위치
    //     ~10~50μs 비용
    return suspendCoroutineUninterceptedOrReturn { uCont ->
        // ...
    }
}
```

```
비용 가이드:
  메인 → IO 1회 전환: ~20μs
  메인 → IO → 메인 1 라운드: ~50μs
  → 이 정도 비용으로 100ms+ IO를 메인에서 분리할 수 있으니 매우 유리

그러나 미세 작업 1000번 × 50μs = 50ms → 메인 jank
  → 한 번에 큰 작업으로 묶기. for-each 안에서 withContext 반복 금지.
```

### 2. Dispatchers.IO 의 풀

```kotlin
// kotlinx-coroutines internal
internal object DefaultIoScheduler : ExecutorCoroutineDispatcher() {
    // 기본 64개 스레드 풀
    // 시스템 프로퍼티 io.parallelism 으로 조정 가능
    // → 디스크 + 네트워크 동시성 보장
}
```

```
실수: IO 풀에 CPU 바운드 작업 던지기
  → CPU 풀(Default, 코어 수 = 8)이 놀고
     IO 풀이 CPU 100% → 다른 IO 작업 막힘
  → CPU 바운드는 Dispatchers.Default
```

### 3. StrictMode의 BlockGuardOs

```java
// libcore.io.BlockGuardOs
public void access(String path, int mode) throws ErrnoException {
    BlockGuard.getThreadPolicy().onReadFromDisk();  // ← StrictMode hook
    os.access(path, mode);
}

// BlockGuard.getThreadPolicy() 는 thread-local
// StrictMode는 이걸 가로채 위반 시 로그/크래시
```

```kotlin
// 잘 쓰는 StrictMode 셋업
fun setupStrictMode() {
    if (!BuildConfig.DEBUG) return
    StrictMode.setThreadPolicy(
        StrictMode.ThreadPolicy.Builder()
            .detectDiskReads()
            .detectDiskWrites()
            .detectNetwork()
            .detectCustomSlowCalls()
            .detectResourceMismatches()
            .penaltyLog()
            // penaltyDeath는 특정 SDK 호환성에 따라 신중히
            .build()
    )
    StrictMode.setVmPolicy(
        StrictMode.VmPolicy.Builder()
            .detectLeakedSqlLiteObjects()
            .detectLeakedClosableObjects()
            .detectActivityLeaks()
            .penaltyLog()
            .build()
    )
}
```

### 4. ANR-Watchdog 라이브러리 작동 원리

```kotlin
// github.com/SalomonBrys/ANR-WatchDog 의 유사 구현
class AnrWatchDog(private val timeout: Long = 5_000) : Thread() {
    private val mainHandler = Handler(Looper.getMainLooper())
    @Volatile private var tick = 0L

    private val ticker = Runnable { tick = 0L }

    override fun run() {
        while (!isInterrupted) {
            val expected = tick + 100
            mainHandler.post(ticker)
            try { sleep(100) } catch (e: InterruptedException) { return }
            if (tick != 0L) {
                tick = SystemClock.uptimeMillis()
            }
            if (tick != 0L && SystemClock.uptimeMillis() - tick >= timeout) {
                val mainStack = Looper.getMainLooper().thread.stackTrace
                val anr = AnrError("Main thread stuck > ${timeout}ms", mainStack)
                listener.onAppNotResponding(anr)
                // 이후 다시 회복할 때까지 대기
                while (tick != 0L && SystemClock.uptimeMillis() - tick >= timeout) {
                    sleep(100)
                }
            }
        }
    }
}
```

```
시스템 ANR과의 차이:
  시스템 ANR — InputDispatcher 5초, 사용자 다이얼로그
  ANR-Watchdog — 임의의 임계(3초 등), 사용자 다이얼로그 없음, 백그라운드 보고

가치:
  - 임계를 더 짧게(3초) 잡아 ANR 직전 상태를 잡음
  - 사용자가 dismiss 했거나 silent ANR로 시스템 다이얼로그 안 뜬 경우도 추적
  - 원격 로깅(Crashlytics, Sentry) 으로 traces 모음
  → "ANR이 나기 전에 자주 끊긴다"는 신호를 잡는 도구
```

### 5. viewModelScope·lifecycleScope의 캔슬 안전

```kotlin
// viewModelScope는 ViewModel.onCleared()에서 자동 cancel
// lifecycleScope는 Lifecycle.DESTROYED에서 자동 cancel

class MainViewModel : ViewModel() {
    init {
        viewModelScope.launch {
            while (isActive) {
                delay(1000)
                // ViewModel이 클리어되면 자동 종료
            }
        }
    }
}

// 잘못된 패턴: GlobalScope
class BadViewModel : ViewModel() {
    fun load() = GlobalScope.launch {
        // ViewModel이 죽어도 코루틴은 살아남음
        // → 메인 스레드 잡고 있으면 좀비 ANR 위험
    }
}

// 또 다른 안전 패턴: SupervisorJob
class SafeRepository {
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
    fun fireAndForget() = scope.launch {
        // 자식 코루틴 하나 실패해도 다른 자식 살아남음
    }
}
```

### 6. ContentProvider 지연 초기화

```kotlin
// AndroidX App Startup 사용
class AnalyticsInitializer : Initializer<Analytics> {
    override fun create(context: Context): Analytics {
        // 메인 스레드에서는 가벼운 객체만
        val analytics = Analytics(context)
        // 무거운 초기화는 비동기
        CoroutineScope(SupervisorJob() + Dispatchers.IO).launch {
            analytics.bootstrap()  // 네트워크 fetch 등
        }
        return analytics
    }
    override fun dependencies() = emptyList<Class<out Initializer<*>>>()
}

// AndroidManifest.xml — 라이브러리 자체 CP는 제거, AppStartup만 남김
// <provider
//     android:name="com.google.firebase.provider.FirebaseInitProvider"
//     tools:node="remove" />
```

---

## 💻 실험으로 확인하기

### 실험 1: withContext 경계의 *세 가지 패턴* 비교

```kotlin
// 패턴 1: 함수 전체를 withContext로 감쌈
suspend fun loadAll(): List<Item> = withContext(Dispatchers.IO) {
    val raw = api.fetch()
    val parsed = parseJson(raw)        // ← CPU 작업이지만 IO에서
    val saved = db.upsertAll(parsed)
    saved
}

// 패턴 2: 단계별 디스패처
suspend fun loadAll(): List<Item> {
    val raw = withContext(Dispatchers.IO) { api.fetch() }
    val parsed = withContext(Dispatchers.Default) { parseJson(raw) }
    val saved = withContext(Dispatchers.IO) { db.upsertAll(parsed) }
    return saved
}

// 패턴 3: 메인에서 호출, 내부는 자동 분기
class ItemRepository(
    private val io: CoroutineDispatcher = Dispatchers.IO,
    private val cpu: CoroutineDispatcher = Dispatchers.Default,
) {
    suspend fun loadAll(): List<Item> {
        val raw = withContext(io) { api.fetch() }
        val parsed = withContext(cpu) { parseJson(raw) }
        return withContext(io) { db.upsertAll(parsed) }
    }
}

// 측정:
// Macrobenchmark로 loadAll 호출 시 메인 점유 비교
// 패턴 1: IO 풀이 parseJson 점유 → 동시 IO 작업 줄어듦
// 패턴 2/3: 컨텍스트 스위치 비용 vs 풀 분리 이득의 균형
// → 일반적으로 패턴 3(테스트 가능 + 디스패처 분리)이 최선
```

### 실험 2: StrictMode penaltyDeath의 효과

```kotlin
// MyApp.kt
override fun onCreate() {
    super.onCreate()
    if (BuildConfig.DEBUG) {
        StrictMode.setThreadPolicy(
            StrictMode.ThreadPolicy.Builder()
                .detectAll()
                .penaltyLog()
                .penaltyDeath()  // 위반 시 즉시 RuntimeException
                .build()
        )
    }
    // 메인에서 디스크 read 하는 코드를 일부러 남김
    val file = File(filesDir, "test.txt").readText()
    // → 디버그 빌드 실행 시 즉시 크래시
    // → 개발자가 release 전에 발견
}
```

### 실험 3: ANR-Watchdog 통합 + Crashlytics 보고

```kotlin
// build.gradle: implementation("com.github.anrwatchdog:anrwatchdog:1.4.0")

class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        ANRWatchDog(3_000)  // 3초 임계
            .setReportMainThreadOnly()
            .setANRListener { anr ->
                // 시스템 ANR(5초)보다 짧은 임계로 *직전 상태* 캡쳐
                FirebaseCrashlytics.getInstance().recordException(anr)
            }
            .start()
    }
}

// 측정:
// - 프로덕션 1주 후 Crashlytics 대시보드에서 "Main thread stuck" 보고 분석
// - 같은 시그니처가 반복되는지, 어떤 화면에서 자주 나는지
// - 시스템 ANR rate와 비교: 직전 신호가 실제 ANR보다 N배 더 많이 관찰됨
```

### 실험 4: 코루틴 캔슬 안전 확인

```kotlin
class LeakyViewModel : ViewModel() {
    fun loadUnsafe() = GlobalScope.launch {
        delay(60_000)
        Log.d("Leak", "이게 찍히면 ViewModel이 죽어도 살아있음")
    }
    fun loadSafe() = viewModelScope.launch {
        delay(60_000)
        Log.d("Safe", "이게 찍히면 vm이 안 죽음")
    }
}

// Activity rotate를 빠르게 반복하며 ViewModel 갱신.
// loadUnsafe는 Crashlytics에 "이미 dead activity에서 UI 갱신 시도" 로그.
// loadSafe는 자동 cancel — 로그 없음.
```

### 실험 5: 메인 스레드 보호 코드 컨벤션 — Lint 규칙

```kotlin
// .editorconfig 와 함께 — main에서 호출 금지 패턴을 lint로
// 자체 LintIssue로 다음 패턴 감지:
//   - SharedPreferences.commit
//   - File.readText / writeText (메인 컨텍스트에서)
//   - HttpURLConnection / OkHttpClient.newCall().execute()
//   - DatabaseUtils.* (SQLite 동기)

// Annotation 기반 경계:
@AnyThread fun safe() {}
@WorkerThread fun heavy() {}     // 메인에서 호출하면 lint warning
@MainThread fun uiOnly() {}      // 백그라운드에서 호출하면 warning

// 함수에 명시적 @WorkerThread 를 붙이면
// 호출 측에서 Android Studio가 즉시 경고
```

---

## ⚡ 성능 임팩트

```
[수정 전: 메인에서 모든 작업]
  콜드 스타트:
    Application.onCreate: 200ms (SharedPreferences read + DB open)
    MainActivity.onCreate: 350ms (DB 쿼리 + 네트워크 동기)
    → 첫 프레임 850ms
    ANR rate (Play Console) 0.58%

[수정 후: 패턴 3 + StrictMode + App Startup]
  Application.onCreate: 12ms
  MainActivity.onCreate: 18ms
  첫 프레임 즉시 (loading skeleton), 데이터 도착 후 갱신
  → 첫 프레임 120ms, 데이터 완성 350ms
  ANR rate 0.07%
  jank rate 8% → 2%

[추가 개선: ANR-Watchdog 도입 후 1개월]
  Crashlytics에서 "Main thread stuck > 3s" 28건 보고
  → 그 중 24건이 특정 화면의 비트맵 디코드
  → BitmapFactory.decodeStream을 Dispatchers.IO 로 이동
  ANR rate 0.07% → 0.04%
  → 시스템 ANR로 잡히지 않던 *프리 ANR*까지 잡음
```

```
컨텍스트 스위치 비용 시뮬레이션:
  단순 데이터 fetch 1회: withContext 50μs + 작업 100ms = 100.05ms
  → 컨텍스트 스위치 비용은 0.05% — 사실상 무료

  미세 반복:
    list.map { withContext(Dispatchers.Default) { transform(it) } }
    1000회 × 50μs = 50ms 컨텍스트 스위치 비용
    → 메인 잠금 50ms = 3 프레임 jank
  → 묶기: list.chunked(100).forEach { chunk ->
              withContext(Dispatchers.Default) { chunk.map(::transform) }
          }
```

---

## 🤔 트레이드오프

```
Dispatchers.IO 일률 사용:
  ✅ 단순, 쉬운 가이드
  ❌ CPU 바운드를 IO 풀에 던지면 IO 풀 starvation
  ❌ Default와 IO의 디자인 의도 흐려짐
  → 명시적 분리 권장

StrictMode penaltyDeath:
  ✅ 위반 즉시 발견
  ❌ 외부 SDK의 정당한 동작에서도 크래시 가능
  ❌ release 빌드에는 절대 금지
  → BuildConfig.DEBUG 분기 + 점진 도입

ANR-Watchdog 라이브러리:
  ✅ 시스템에 없는 더 짧은 임계
  ✅ 프리 ANR 추적
  ❌ 메인 스레드에 매 100ms ping → 약간의 오버헤드(<0.5%)
  ❌ 비정상 화면 전환 시 false positive 가능
  → 임계 충분히 보수적(3~4초)으로

GlobalScope vs ViewModelScope:
  ✅ GlobalScope: ViewModel 죽어도 작업 보존 (분석 로그 전송 등)
  ❌ GlobalScope: 누수 위험, ANR 위험
  → 거의 항상 viewModelScope/lifecycleScope. GlobalScope는 예외적 fire-and-forget.

App Startup 라이브러리:
  ✅ 콜드 스타트 통합
  ❌ Initializer 의존 그래프 관리 비용
  ❌ 일부 SDK는 자기 CP 제거 불가
  → 큰 앱에서 효과 큼, 작은 앱은 ROI 낮음
```

---

## 📌 핵심 정리

```
Dispatcher 매핑
  Main      — UI 갱신, Flow collect, ViewModel state 수신
  IO        — 디스크/DB/네트워크/SharedPreferences/DataStore
  Default   — CPU 바운드 (parse, sort, diff, image decode)
  → 잘못 매핑하면 다른 풀 starvation

withContext 경계
  Repository에서 withContext(Dispatchers.IO) 통일
  ViewModel은 viewModelScope.launch (Main이 기본)
  UI는 collect만, 가공은 백그라운드
  미세 반복 withContext 금지 — 묶어서 한 번에

StrictMode
  debug 빌드에서만, penaltyLog + 선택적 penaltyDeath
  detectDiskReads/Writes/Network/CustomSlowCalls
  메인 스레드 IO를 코드 작성 시점에 발견

ANR-Watchdog
  시스템보다 짧은 임계(3초)로 *프리 ANR* 수집
  Crashlytics/Sentry 통합으로 원격 추적
  시스템 ANR rate와 함께 보면 회귀 신호 더 빠르게

스코프 안전
  viewModelScope / lifecycleScope / repeatOnLifecycle
  GlobalScope는 정말 fire-and-forget에서만
  SupervisorJob으로 자식 실패 격리

ContentProvider 지연
  App Startup으로 통합, Initializer 안에서 비동기 위임
  manifest tools:node="remove" 로 자동 CP 제거

측정으로 검증
  Macrobenchmark before/after
  Play Console ANR rate < 0.47%
  jank rate, frame timing
  → "고쳤다고 믿는 것"과 "지표가 내려간 것"은 다르다

연결
  Ch3-04 traces 분석 → 진단의 결과를 코드로 옮기는 단계
  Ch4-* 시작 단계 → 콜드 스타트 ANR과 직접 연계
  android-framework-internals → MessageQueue/Looper 이해
  performance-testing → before/after 회귀 측정 원칙
```

---

## 🤔 생각해볼 문제

**Q1.** `withContext(Dispatchers.IO)` 안에서 `parseLargeJson(raw)` 같은 CPU 바운드 작업을 함께 처리하면 어떤 부작용이 생기는가? 그 부작용이 *진짜* 문제가 되는 임계는 언제부터인가?

**Q2.** ANR-Watchdog 라이브러리로 임계 3초 알림을 켰더니 한 화면에서 *시스템 ANR(5초)은 거의 없는데* Watchdog 알림이 일주일에 200건 쌓였다. 이 정보로 무엇을 추론하고, 다음에 어떻게 조사·수정해야 하는가?

**Q3.** 어떤 라이브러리(가령 분석 SDK)의 ContentProvider를 `tools:node="remove"` 로 지우고 App Startup으로 통합했더니, 사용자 일부에서 *해당 라이브러리 기능이 동작하지 않는다*는 보고가 들어왔다. 무엇이 잘못되었을 가능성이 있고 어떻게 검증해야 하는가?

> 💡 **해설**
>
> **Q1.** Dispatchers.IO의 풀은 디스크/네트워크의 *블로킹 syscall*을 동시에 많이 처리하도록 기본 64개 스레드로 큼. parseLargeJson 같은 CPU 작업을 IO 풀에서 돌리면 그 스레드가 CPU를 점유하면서도 IO 풀의 한 자리를 차지한다. 동시에 다른 곳에서 디스크/네트워크 요청이 64개를 넘으면 큐잉되어 IO 응답이 느려진다. 또 IO 스레드는 보통 nice 값이 높지 않아 CPU 스케줄링상 Default 풀(코어 수와 일치, 더 CPU 적합)에 비해 효율이 떨어진다. 임계: 작업이 단발성이고 100ms 이하면 부작용 미미. 그러나 (a) parse 자체가 200ms+ 걸리는 큰 JSON, (b) 동시 IO 호출이 많은 화면(이미지 로딩 + API + DB), (c) 저가 CPU 기기일 때 IO 풀 starvation이 가시화. 측정: Perfetto로 IO 풀 스레드들이 CPU bound인지 IO wait인지 추적, IO 큐 적체 시간 측정. 처방: `withContext(Dispatchers.IO) { raw = api.fetch() }; withContext(Dispatchers.Default) { parsed = parseLargeJson(raw) }` 로 풀 분리.
>
> **Q2.** 시스템 ANR(5초)은 안 나지만 3초 임계 알림이 빈번하다는 것은 *메인 스레드가 자주 3~5초 사이 멈춘다*는 의미다. 즉 사용자는 *심각한 jank* 또는 *짧은 프리징*을 체감하고 있지만 ANR 다이얼로그까지 가지 않을 뿐. 200건/주는 분명한 회귀 신호. 추론: (1) 시스템 ANR이 적다는 점에서 5초를 잘 안 넘으니 "거의 ANR" 패턴 — 디스크 sync, 큰 JSON 파싱, 비트맵 디코드 같은 *예측 가능한 무거운 작업*이 메인에서 가끔 발생. (2) 화면별로 집중되어 있으니 그 화면의 특정 코드 경로가 원인. 조사: (a) Watchdog 보고된 메인 스레드 스택을 군집화 — 상위 1~2개 시그니처가 80%를 차지하는지. (b) 해당 화면을 Perfetto로 1주일 사용 시나리오 시뮬레이션해 메인 스레드 트랙에서 3초+ 슬랩 찾기. (c) StrictMode를 그 화면에서만 강제로 활성화해 디버그에서 발견. (d) 사용자 디바이스 분포 — 저가 기기에서만 나타나면 해당 코드의 CPU 가정 재검토. 수정: 상위 시그니처의 함수를 Dispatchers.IO/Default로 오프로드, Macrobenchmark before/after, 1주 후 Watchdog 알림 추이 확인.
>
> **Q3.** SDK가 자기 ContentProvider에 의존하는 *초기화 순서* 또는 *컨텍스트 주입*을 가정하고 있을 가능성이 가장 높다. ContentProvider는 Application.onCreate *이전에* 호출되어 `attachInfo`로 Context를 제공받는다. SDK는 이 시점에 자기 상태를 정적 필드에 저장해두고, 이후 다른 API 호출 시 그걸 가정한다. App Startup의 Initializer는 ContentProvider 안에서 호출되지만 *시점*은 같다 — 단 SDK가 자기 클래스의 `attachInfo`/`onCreate`가 호출되었음을 확인하는 코드가 있으면, 우회된 초기화는 무시된다. 검증: (1) SDK 문서에서 "manual init" 또는 "explicit start" 메서드 확인 — `Firebase.initializeApp(context)` 같은 패턴이 있으면 Initializer에서 명시적으로 호출. (2) 영향 받은 사용자의 OS 버전·디바이스로 분기 — 일부 SDK는 자기 CP가 없으면 fail-silent. (3) logcat에서 SDK의 "not initialized" 경고 검색. (4) A/B 테스트: 일부 사용자에는 `tools:node="remove"` 유지, 일부는 복원해 비교. 결론: `tools:node="remove"`는 강력하지만 SDK 계약을 깨뜨릴 수 있으므로, *SDK가 명시적 init API를 제공하는 경우에만* 안전. 그 외에는 시스템 자동 CP를 살려두고 *내부에서 비동기 위임*하는 패턴이 안전.

---

<div align="center">

**[⬅️ 이전: traces 분석](./04-reading-traces.md)** | **[다음: 시작 단계 ➡️](../startup-performance/01-startup-stages.md)**

</div>
