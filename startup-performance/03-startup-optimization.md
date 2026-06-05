# 시작 최적화 — App Startup과 지연 초기화

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "Application.onCreate 를 가볍게" 라는 조언을 실제로는 어떻게 데이터로 검증하며 줄이는가?
- 라이브러리들이 자동으로 끼워 넣은 ContentProvider 들을 어떻게 하나로 통합하는가?
- `by lazy` / `object` / Hilt EntryPoint 지연 패턴은 각각 어떤 비용 모델을 가지는가?
- "init 의존성 그래프" 를 어떻게 그리고 어디서 끊는가?
- `Trace.beginSection` 으로 시작 단계를 박는 가장 효율적인 패턴은?

---

## 🔍 왜 이게 존재하는가

### 문제: Application.onCreate 가 모든 SDK 의 쓰레기통이 된다

```kotlin
// 흔한 안티패턴 (실제 프로덕션에서 자주 보임)
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()

        // 다음 모든 일이 동기로, 직렬로 실행됨
        FirebaseApp.initializeApp(this)          // 40ms
        Crashlytics.start(this)                  // 25ms
        Analytics.initialize(this, KEY)          // 60ms
        AppsFlyerLib.getInstance().init(...)     // 45ms
        Branch.getAutoInstance(this)             // 30ms
        Hilt.componentBuilder()...               // 80ms ← DI 그래프 빌드
        Logger.configure(this)                   // 15ms
        FeatureFlagSdk.bootstrap(this)           // 50ms
        ImageLoader.setSingleton(initCoil(this)) // 20ms
        // ...
    }
}

// 합계: 365ms
// 첫 화면에서 사실상 절반은 안 쓰는데도 매번 실행됨
// → "내가 안 만든 SDK 가 시작을 잡아먹는다"
```

```
설계 결함:
  "Application.onCreate 가 SDK init 의 공식 자리" 라는 관행
  + 라이브러리들이 ContentProvider 로 자체 init 까지 추가
  → 누구도 전체 시작 비용을 측정/관리하지 않게 됨

해법:
  [1] 통합: 여러 ContentProvider → App Startup 라이브러리로 하나로
  [2] 지연: 첫 화면에서 쓰지 않는 SDK 는 그 자리에서 init
  [3] 측정: 모든 init 에 Trace 섹션, Macrobenchmark 로 회귀 감지
```

---

## 😱 잘못된 이해

### Before: "init 은 한 곳에 모아두는 게 깔끔하다"

```kotlin
// ❌ "Application.onCreate 한 곳에서 다 처리" 가 좋다는 통념
//
// 실제로는:
//   - 절대 첫 화면에 안 쓰는 SDK 도 함께 실행
//   - 의존성 알기 어려움 (init 순서 = 줄에 적힌 순서?)
//   - 회귀가 어디서 들어왔는지 추적 불가
```

### Before: "by lazy 만 붙이면 지연 초기화"

```kotlin
// ❌ 흔한 오해
class FooSdk(private val ctx: Context) {
    val client by lazy { buildClient(ctx) }
}
// "client 를 처음 쓸 때까지 안 만들어집니다" → OK

// 하지만 만약 Application.onCreate 에서
val foo = FooSdk(this)
// 이 객체 생성 자체가 무겁다면?
// (생성자 안에서 파일 IO, 네트워크 설정 등)
// → by lazy 는 프로퍼티만 지연, 객체 생성 비용은 그대로

// ✅ 객체 생성 자체도 지연시켜야 함:
val foo by lazy { FooSdk(this) }
```

### Before: "Background thread 로 옮기면 끝"

```kotlin
// ❌ 위험한 접근
override fun onCreate() {
    super.onCreate()
    Thread {
        FeatureFlagSdk.bootstrap(this)
    }.start()
    // 첫 화면에서 FeatureFlag 가 필요한데
    // bootstrap 이 끝나기 전에 접근 → race condition
}

// ✅ 올바른 접근: 명확한 동기화 또는 의존성 명시
// "이 SDK 는 X 시점 전에 반드시 준비됨" 을 보장하는 계약 필요
```

---

## ✨ 올바른 이해와 패턴

### After: App Startup 라이브러리로 ContentProvider 통합

```kotlin
// build.gradle.kts
dependencies {
    implementation("androidx.startup:startup-runtime:1.2.0")
}

// 각 init 을 Initializer 로 작성
class LoggerInitializer : Initializer<Logger> {
    override fun create(context: Context): Logger {
        Trace.beginSection("LoggerInit")
        return try {
            Logger.configure(context)
        } finally {
            Trace.endSection()
        }
    }
    override fun dependencies(): List<Class<out Initializer<*>>> = emptyList()
}

class CrashlyticsInitializer : Initializer<FirebaseCrashlytics> {
    override fun create(context: Context): FirebaseCrashlytics {
        Trace.beginSection("CrashlyticsInit")
        return try {
            FirebaseCrashlytics.getInstance().apply { /* ... */ }
        } finally {
            Trace.endSection()
        }
    }
    // Crashlytics 는 Firebase 가 먼저 init 되어야 함
    override fun dependencies(): List<Class<out Initializer<*>>> =
        listOf(FirebaseInitializer::class.java)
}
```

```xml
<!-- AndroidManifest.xml -->
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">
    <meta-data
        android:name="com.example.LoggerInitializer"
        android:value="androidx.startup" />
    <meta-data
        android:name="com.example.CrashlyticsInitializer"
        android:value="androidx.startup" />
</provider>
```

```
효과:
  Before: ContentProvider 7개 → 각자 attachInfo + onCreate × 7
          (provider 등록 / dispatch 오버헤드만 합쳐서 ~70ms)
  After:  InitializationProvider 1개 → Initializer 들을 의존성 정렬로 실행
          (provider 오버헤드 한 번 ~10ms)
  → 단순 통합만으로 50~80ms 회수
```

### After: 첫 화면 의존성으로 지연 분류

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        Trace.beginSection("Application.onCreate")
        super.onCreate()

        // [필수 — 첫 프레임 전에 반드시 준비]
        Logger.configure(this)
        ExceptionHandler.install(this)
        // ↑ 첫 화면에서 사용 / 충돌 추적

        // [지연 — 사용 시점에 init]
        // FirebaseAnalytics, AppsFlyer, FeatureFlag 등은
        // App Startup 의 lazy initializer 패턴으로
        // 또는 첫 사용 지점에서 by lazy

        Trace.endSection()
    }
}

// 첫 사용 지점에서 init
class HomeViewModel(
    private val analytics: Lazy<Analytics>  // ← 진짜 호출 시 init
) {
    fun onScreenShown() {
        analytics.get().log("home_view")
        // 여기서 처음으로 Analytics 가 init 됨
    }
}
```

### After: 지연 초기화 비용 모델

```kotlin
// 패턴 1: object — 클래스 첫 참조 시 init (싱글톤)
object FeatureFlags {
    val client = buildClient()  // 첫 FeatureFlags.client 호출 시 1회
}
// 비용: 첫 사용 시 동기 비용 그대로
// 적용 위치: "어디서든 처음 부를 때 OK" 인 무관계 싱글톤

// 패턴 2: by lazy — 첫 get() 호출 시 init
class Repo(private val ctx: Context) {
    val db by lazy { Room.databaseBuilder(ctx, AppDb::class.java, "db").build() }
}
// 비용: 첫 호출자가 부담
// 주의: 첫 호출이 UI 스레드면 jank 가능

// 패턴 3: App Startup Lazy Initializer + AppInitializer.initializeComponent
class MyAnalyticsInitializer : Initializer<Analytics> {
    override fun create(ctx: Context) = Analytics.init(ctx)
    override fun dependencies() = emptyList<Class<out Initializer<*>>>()
}
// manifest 에서 자동 init 활성화 안 함
// 첫 사용 지점에서:
val analytics = AppInitializer.getInstance(ctx)
    .initializeComponent(MyAnalyticsInitializer::class.java)
// 비용: 명시적 지연, 호출 지점이 명확함
```

---

## 🔬 내부 동작 원리

### 1. InitializationProvider 의 등록 메커니즘

```
시작 시:
  ActivityThread.handleBindApplication
    → installContentProviders
      → 각 <provider> 의 onCreate 를 호출 (직렬)
      → InitializationProvider.onCreate 가 호출되면:
         AppInitializer.getInstance(ctx).discoverAndInitialize()
         → manifest 의 <meta-data> 에서 Initializer 클래스 목록 수집
         → dependencies() 그래프로 위상 정렬
         → 각 Initializer.create() 를 순서대로 호출

  → 즉 ContentProvider 1개로 N개 Initializer 를 처리
  → 의존성 그래프가 명시적이라 순서 명확
```

```java
// androidx.startup.AppInitializer (개념적)
fun discoverAndInitialize(metadata: Bundle) {
    val components = mutableSetOf<Class<out Initializer<*>>>()
    metadata.keySet().forEach { key ->
        if (metadata.getString(key) == "androidx.startup") {
            components.add(Class.forName(key).asInitializer())
        }
    }
    components.forEach { doInitialize(it, mutableSetOf()) }
}

fun <T : Any> doInitialize(c: Class<out Initializer<T>>, visited: MutableSet<...>) {
    if (c in mInitialized) return
    if (c in visited) throw CyclicDependency(...)
    visited.add(c)
    val initializer = c.getDeclaredConstructor().newInstance()
    initializer.dependencies().forEach { doInitialize(it, visited) }  // DFS
    val result = initializer.create(context)
    mInitialized[c] = result
}
```

### 2. by lazy 의 ART 수준 비용

```kotlin
// 코틀린 by lazy 는 기본적으로 LazyThreadSafetyMode.SYNCHRONIZED
val client by lazy { buildClient() }
// → 첫 호출 시 동기화 블록 + Holder 패턴
// → 캐시된 후엔 단순 필드 읽기
```

```
첫 호출 비용:
  Sync lazy:     동기화 비용 + create 비용
  Publication:   create 비용 (재호출 가능, race 허용)
  None:          create 비용만 (스레드 안전 없음)

권장:
  앱 시작 critical path 에선 publication 또는 매뉴얼 캐시
  멀티스레드 우려가 있는 곳만 synchronized
```

### 3. Hilt EntryPoint 패턴으로 DI 비용 분산

```kotlin
// Application.onCreate 에서 전체 DI 그래프를 한 번에 빌드하지 않고
// 필요한 시점에서만 컴포넌트의 한 가지만 풀어 받는 패턴

@EntryPoint
@InstallIn(SingletonComponent::class)
interface AnalyticsEntryPoint {
    fun analytics(): Analytics
}

// 사용
val analytics = EntryPointAccessors
    .fromApplication(ctx, AnalyticsEntryPoint::class.java)
    .analytics()
```

```
효과:
  Hilt 의 DI 그래프 빌드는 첫 inject 시점에 부분적으로 일어남
  → Application.onCreate 의 Hilt 비용을 첫 화면 진입 후로 분산
  → "콜드 -50ms, 첫 화면 +10ms" 같은 트레이드오프
  → 첫 프레임 측정 (TTID) 에 유리
```

### 4. StrictMode 로 시작 동안 디스크 IO 사전 탐지

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        if (BuildConfig.DEBUG) {
            StrictMode.setThreadPolicy(
                StrictMode.ThreadPolicy.Builder()
                    .detectDiskReads()
                    .detectDiskWrites()
                    .detectNetwork()
                    .penaltyLog()
                    .build()
            )
        }
        super.onCreate()
        // 시작 동안 SDK 가 슬쩍 디스크 IO 하면 logcat 에 위반 로그
    }
}
```

> StrictMode 위반 패턴과 traces 해석은
> `anr-and-main-thread/05-fixing-patterns.md` 참고.

### 5. 의존성 그래프 그리기

```
SDK init 의존성:
  Logger        ← 모두가 의존, 첫 번째
  Crashlytics   ← Logger
  Analytics     ← Logger, FeatureFlag
  FeatureFlag   ← Logger, Network
  Network       ← Logger
  ImageLoader   ← (독립)
  Hilt 그래프   ← (독립적이지만 비용 큼)

→ 위상 정렬:
  Logger → Network → FeatureFlag → Analytics
  Logger → Crashlytics
  ImageLoader (병렬)
  Hilt (지연)

→ App Startup 의 dependencies() 로 명시
→ 변경 사항이 그래프에 반영되어야 함을 코드 리뷰 규칙으로
```

---

## 💻 실험으로 확인하기

### 실험 1: Trace 섹션으로 init 비용 측정

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        Trace.beginSection("Application.onCreate")
        super.onCreate()
        Trace.beginSection("Init.Logger")
        Logger.configure(this); Trace.endSection()
        Trace.beginSection("Init.Hilt")
        DaggerAppComponent.factory().create(this); Trace.endSection()
        // ...
        Trace.endSection()
    }
}
```

```bash
# Perfetto 캡처
adb shell perfetto -o /data/misc/perfetto-traces/init.trace -t 6s \
    sched freq am wm gfx view binder_driver dalvik

# ui.perfetto.dev 에서 메인 스레드 트랙의 "Init.*" 섹션 폭을 잰다
# 예:
#   Init.Logger          12ms
#   Init.Hilt            85ms  ← 가장 비쌈
#   Init.Crashlytics     22ms
#   Init.Analytics       60ms  ← 이거 지연 가능?
#   Init.FeatureFlag     45ms
```

### 실험 2: Macrobenchmark 의 TraceSectionMetric

```kotlin
@Test
fun coldWithSections() = rule.measureRepeated(
    packageName = PKG,
    metrics = listOf(
        StartupTimingMetric(),
        TraceSectionMetric("Application.onCreate"),
        TraceSectionMetric("Init.Hilt"),
        TraceSectionMetric("Init.Analytics")
    ),
    iterations = 10,
    startupMode = StartupMode.COLD
) {
    pressHome()
    startActivityAndWait()
}

// 결과 예:
//   startupMs              P50 1180  P90 1310
//   Application.onCreate   P50  340  P90  410
//   Init.Hilt              P50   85  P90  105
//   Init.Analytics         P50   60  P90   85
```

### 실험 3: 지연 적용 전/후 비교

```kotlin
// Before
override fun onCreate() {
    super.onCreate()
    initAnalytics()    // 60ms
    initAppsFlyer()    // 45ms
    initFeatureFlag()  // 50ms
    initImageLoader()  // 20ms
}
// 총 175ms

// After: 첫 화면 진입 후로 지연
override fun onCreate() {
    super.onCreate()
    // 첫 화면 필수만
    initImageLoader()  // 20ms
}
// 총 20ms

// 첫 Activity onPostResume 에서:
override fun onPostResume() {
    super.onPostResume()
    lifecycleScope.launch(Dispatchers.Default) {
        initAnalytics()
        initAppsFlyer()
        initFeatureFlag()
    }
}

// 결과:
//   TTID: -150ms 단축
//   첫 화면 진입 후 ~100ms 동안 백그라운드 init
//   사용자는 TTID 단축만 체감
```

---

## ⚡ 성능 임팩트

```
가상 앱 (Pixel 6, baseline 없음):

Before:
  ContentProvider × 7         70ms
  Application.onCreate
    Logger                    12ms
    Crashlytics               22ms
    Firebase                  40ms
    Hilt                      85ms
    Analytics                 60ms
    AppsFlyer                 45ms
    FeatureFlag               50ms
    Image loader              20ms
  ─────────────────────────────
  D+E 합계                   404ms

After:
  InitializationProvider × 1  10ms
  App Startup 통합 init:
    Logger → Crashlytics → Firebase  74ms
    (Hilt / Analytics / AppsFlyer / FeatureFlag 지연)
    Image loader                     20ms
  ─────────────────────────────
  D+E 합계                  104ms     -300ms

TTID 변화:
  Before: 1200ms
  After:   900ms       -25%

추가로 Baseline Profile 적용 시:
  After-BP: 700ms       (총 -42%)
```

---

## 🤔 트레이드오프

```
공격적 지연:
  ✅ TTID 큰 단축
  ❌ 첫 사용 시점에서 spike 발생 (예: 첫 광고 노출 시 SDK init)
  ❌ 메인 스레드에서 지연 init 실행하면 그 순간 jank
  → 지연 init 은 가능한 한 백그라운드 스레드로

App Startup 통합:
  ✅ ContentProvider 오버헤드 회수
  ✅ 명시적 의존성 그래프
  ❌ Initializer 보일러플레이트
  ❌ 일부 SDK 는 자기 ContentProvider 를 manifest 에 자동 머지 (제거 필요)
     <provider tools:node="remove" .../>

지연 init 의 race 위험:
  ❌ "쓰는 곳" 이 "init 완료" 를 보장하지 못하면 NPE / 이상 동작
  → Lazy / suspend 등 강한 계약으로 컴파일 타임 보장

측정 비용:
  Trace.beginSection 자체는 수십 μs
  → 작은 함수 단위로 너무 많이 박으면 측정이 측정을 방해
  → 상위 단계만 박고 비싼 곳을 다시 박는 2단계 접근
```

---

## 📌 핵심 정리

```
3가지 무기
  [1] 통합 — App Startup 라이브러리로 ContentProvider 합치기
  [2] 지연 — 첫 화면에 안 쓰는 SDK 는 그 자리에서 init 안 함
  [3] 측정 — Trace.beginSection + Macrobenchmark TraceSectionMetric

App Startup 핵심
  InitializationProvider 1개로 모든 Initializer 처리
  dependencies() 로 의존성 그래프 명시
  Lazy Initializer 패턴으로 명시적 지연도 가능

지연 패턴 비용 모델
  object         — 첫 참조 시 1회, 무거우면 사용자 부담
  by lazy        — 첫 get 시 동기화 + create, sync 비용
  Hilt EntryPoint — DI 그래프를 부분적으로 풀어 받기

StrictMode 활용
  Debug 빌드에 detectDiskReads/Writes/Network → 시작 동안 IO 위반 잡기

ContentProvider 의 함정
  라이브러리들이 자체 ContentProvider 를 manifest 머지
  tools:node="remove" 로 제거 후 App Startup Initializer 로 통제

지연의 위험 — race condition
  "처음 쓸 때 init" 은 멀티스레드 / 빠른 첫 접근에 취약
  Lazy / suspend / 명시적 await 계약으로 보장
```

---

## 🤔 생각해볼 문제

**Q1.** 어떤 SDK 가 "내가 자동으로 init 됩니다, 사용자가 신경 쓸 필요 없습니다" 라고 광고할 때 시작 성능 관점에서 어떤 위험 신호로 받아들여야 하는가? 어떻게 통제할 수 있는가?

**Q2.** App Startup 의 Initializer 가 의존성 그래프를 표현할 때, 라이브러리 A 가 라이브러리 B 에 의존하지만 그래프에 적지 않으면 어떤 일이 생기는가? 디버깅하기 어려운 이유는?

**Q3.** "Application.onCreate 에서 백그라운드 스레드로 SDK 를 init 시키고 메인 스레드는 빨리 첫 화면으로 보내자" 라는 접근의 위험과 잘 작동시키는 조건은 무엇인가?

> 💡 **해설**
>
> **Q1.** "자동 init" 은 보통 ContentProvider 머지로 구현되며, Application.onCreate 전에 동기로 실행되어 시작 시간을 침범한다. 위험 신호로 받아들이고 다음 조치를 취한다: (1) `tools:node="remove"` 로 라이브러리의 ContentProvider 를 manifest 에서 제거. (2) 그 라이브러리의 init 을 App Startup Initializer 로 다시 wrap 하여 의존성/순서를 통제. (3) Initializer 안에서 Trace 섹션을 박아 비용을 가시화. (4) 첫 화면에서 필요 없으면 Lazy Initializer 로 분류해 첫 사용 시점에 init. "편의" 뒤에 시작 시간 비용이 숨어 있다는 걸 의심하는 게 출발점이다.
>
> **Q2.** A 가 B 를 dependencies() 에 적지 않으면 App Startup 은 B 가 init 됐는지 모른 채 A.create() 를 호출한다. B 의 싱글톤이 lazy 하게 어딘가에서 또 init 되면 두 번 init 되거나, 더 나쁜 경우 A 가 B 를 못 찾아 NPE / 비정상 동작이 발생한다. 디버깅이 어려운 이유: (1) 콜드 스타트에서만 재현되는 race 일 수 있고, (2) 에러가 A 시점에 발생하지만 원인은 그래프 누락, (3) 라이브러리 종속성 변경에 따라 비정기적으로 깨짐. 코드 리뷰에서 "새 Initializer 추가 시 의존성 그래프 갱신" 을 체크리스트화하고, 통합 테스트에서 콜드 시작 시 모든 핵심 컴포넌트 접근을 한 번씩 해보는 게 안전망이 된다.
>
> **Q3.** 위험: (1) 첫 화면에서 그 SDK 의 결과가 필요하면 race — 백그라운드 init 이 아직 안 끝났는데 메인이 접근. (2) 백그라운드 스레드의 CPU 점유가 메인 스레드의 inflate/measure 와 경쟁해 오히려 TTID 가 더 느려질 수 있음 (특히 빅코어/리틀코어 스케줄링). (3) 일부 SDK 는 메인 스레드에서만 init 가능 (예: Looper 접근). 잘 작동시키려면: (a) 백그라운드 init 의 결과를 명시적으로 await 하는 계약 — Deferred/Flow/StateFlow 등. (b) "첫 화면 critical path" 에서 그 SDK 를 절대 안 쓴다는 검증 — 코드 분석 + Detekt 룰. (c) 백그라운드 init 을 `Dispatchers.Default` 의 제한된 worker 로 실행해 메인과의 자원 경쟁 완화. (d) Macrobenchmark 로 TTID 가 진짜 짧아졌는지 데이터로 확인 — 기대만으로는 안 됨.

---

<div align="center">

**[⬅️ 이전: 콜드 / 웜 / 핫 스타트](./02-cold-warm-hot.md)** | **[다음: Baseline Profile ➡️](./04-baseline-profile.md)**

</div>
