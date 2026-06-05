# 시작 단계 — Zygote fork부터 첫 프레임까지

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 아이콘 탭부터 첫 프레임까지의 일은 정확히 어떤 단계로 쪼개지는가?
- Zygote fork가 시작 시간에서 차지하는 비중이 왜 "거의 0"인가?
- `Application.onCreate`와 첫 `Activity.onCreate`는 어떤 순서로 실행되며, 그 사이에 ContentProvider가 끼어드는 이유는?
- TTID(Time To Initial Display)와 TTFD(Time To Fully Drawn)는 같은 "시작 시간"인데 왜 다른 숫자인가?
- "콜드 스타트 1.8초"를 단계별로 분해할 때 어떤 도구로 어떻게 자르는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "콜드 스타트 1.8초"라는 숫자만으로는 아무것도 고칠 수 없다

```kotlin
// 흔한 보고
// "콜드 스타트가 1.8초입니다. 빠르게 만들어 주세요."
//
// → 1.8초의 어디가 비싼가?
//   Zygote fork? Application.onCreate? 첫 Activity 측정?
//   각 단계가 100ms인지 800ms인지 모르면 손도 못 댄다.
//
// → 잘못 가는 길:
//   "그냥 Application.onCreate를 줄여보자"
//   → 200ms가 180ms로 줄어도 전체 1.8초는 거의 그대로
//   → 진짜 비싼 곳은 첫 Activity의 inflate + measure 800ms 였음
```

```
시작 시간은 "한 덩어리"가 아니다:
  Zygote fork (~10ms, 거의 공짜)
  ART class preload / linking
  ActivityThread.main → bindApplication
  ContentProvider 동기 init (놓치기 쉬움)
  Application.onCreate (DI / 로깅 / Analytics)
  첫 Activity onCreate / onStart / onResume
  첫 measure / layout / draw
  RenderThread → GPU 제출 → vsync → 화면 표시

  → 어디가 비싼지 모르면 어디를 고칠지 모른다
  → 단계 분해가 모든 시작 최적화의 출발점
```

---

## 😱 잘못된 이해

### Before: "시작 = Application.onCreate + 첫 Activity"

```kotlin
// ❌ 잘못된 이해
// "Application.onCreate + Activity.onCreate = 시작 시간"
//
// 실제로는 그 전에:
//   - Zygote에서 프로세스 fork
//   - LoadedApk 구성
//   - ContentProvider.attachInfo / onCreate (Application.onCreate 직전)
//   - Application 생성자 자체
//
// 그 후에:
//   - 첫 프레임의 measure / layout / draw
//   - RenderThread가 GPU 명령 만들고 vsync 기다림
//
// → Application.onCreate와 Activity.onCreate "사이의 일들"이 합쳐서
//    300~500ms를 잡아먹는 경우가 흔하다
```

### Before: "Zygote fork가 무거울 것이다"

```
❌ "프로세스를 새로 만드니까 fork가 비싸겠지"

✅ 실제: Zygote fork는 보통 5~20ms.
   Zygote가 미리 Android 프레임워크 클래스·라이브러리를 로드해 둔
   부모 프로세스이고, copy-on-write로 fork하기 때문에
   "Android Runtime 부팅 비용"이 시작마다 반복되지 않는다.

   → 시작이 느린 진짜 이유는 "내 앱이 추가로 하는 일"이지
      OS의 fork 비용이 아니다
```

---

## ✨ 올바른 이해와 패턴

### After: 시작 단계를 8개로 쪼개라

```
[A] Zygote fork                       5~20ms
[B] ART class preload / linking       30~80ms  (앱 의존성에 따라)
[C] ActivityThread.main 진입          10~30ms
[D] bindApplication / ContentProvider 50~250ms (Firebase·WorkManager 등)
[E] Application.onCreate              50~400ms (DI / 로깅 / SDK init)
[F] 첫 Activity onCreate→onResume     80~300ms (inflate / setContentView)
[G] 첫 measure / layout / draw        30~200ms (뷰 계층 깊이 영향)
[H] RenderThread + GPU + vsync 표시   16~50ms

합계: 보통 300ms~1.5s
```

### After: TTID vs TTFD를 분리해서 관리

```kotlin
// TTID (Time To Initial Display)
//   = 시스템이 "첫 프레임이 그려졌다"고 인식한 시점
//   = logcat "Displayed com.example.app/.MainActivity: +1200ms"
//   = 사용자에게 첫 픽셀이 보인 순간
//
// TTFD (Time To Fully Drawn)
//   = 앱이 reportFullyDrawn() 을 호출한 시점
//   = 진짜 "쓸 수 있는" 화면이 된 순간
//   = 보통 TTID + 데이터 로드 + 첫 의미있는 컨텐츠
//
// 둘은 다른 문제다:
//   TTID 단축 → 첫 Activity 가벼움, Baseline Profile, 스플래시 통합
//   TTFD 단축 → 네트워크 / DB / placeholder 전략

class FeedActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_feed)
        // → 여기까지 끝나면 TTID 측정 종료
    }

    private fun onFeedLoaded(items: List<FeedItem>) {
        adapter.submitList(items) {
            // 첫 의미있는 콘텐츠가 그려진 직후
            reportFullyDrawn()
            // → 여기서 TTFD 측정 종료
        }
    }
}
```

---

## 🔬 내부 동작 원리

### 1. Zygote fork — Android Runtime의 핵심 트릭

```
부팅 시:
  init → zygote 프로세스 시작
  zygote가 ART + 핵심 프레임워크 클래스를 로드 (BootClassLoader)
  → preload_classes 목록 ~수천 개 클래스 미리 로딩
  → 이후 "fork 해서 init만 다시"

앱 시작 시:
  Launcher 의 startActivity 호출
  → AMS(ActivityManagerService) 가 Zygote 에게 fork 요청
  → zygote는 fork() 만 하고 ZygoteInit 의 진입점에서 분기
  → 새 프로세스는 ART + 프레임워크 클래스를 이미 가진 상태로 시작

비용:
  fork 자체 5~20ms (copy-on-write)
  + 앱 디스크에서 APK 매핑 (시간은 페이지 폴트로 분산)
  + ART Quickening / 첫 진입 시 클래스 검증
```

```bash
# Perfetto로 Zygote 단계 확인
adb shell perfetto -o /data/misc/perfetto-traces/start.trace -t 5s \
    sched freq am wm gfx view dalvik

# 트레이스 분석에서 "zygote64" 프로세스의 fork 호출 직후
# 새 PID 의 프로세스가 등장하는 시점을 찾는다
# → fork 자체는 보통 ~10ms 내외
```

### 2. ActivityThread.main → bindApplication

```java
// android.app.ActivityThread (간략화)
public static void main(String[] args) {
    Looper.prepareMainLooper();
    ActivityThread thread = new ActivityThread();
    thread.attach(false, startSeq);
    // ↑ AMS 에 "나 살아있다"를 알리고
    //   AMS 가 bindApplication 을 메인 큐에 던진다
    Looper.loop();
    // ↑ 이때부터 메인 스레드는 큐를 도는 루퍼가 됨
}

// bindApplication 핸들러
private void handleBindApplication(AppBindData data) {
    // [1] LoadedApk 준비 (ClassLoader, resources)
    // [2] ContentProvider 동기 install
    installContentProviders(app, data.providers);
    //     ↑ Application.onCreate "이전에" 동기로 실행됨
    //     ↑ Firebase / WorkManager-Initializer / 자체 ContentProvider
    // [3] Application.onCreate 호출
    mInstrumentation.callApplicationOnCreate(app);
}
```

```
의미:
  ContentProvider.onCreate 가 Application.onCreate 전에 실행된다
  → "Application 시작이 느리다"의 정체가 사실 ContentProvider 일 때가 많다
  → 라이브러리들이 자기 ContentProvider 를 manifest 에 끼워서 자동 init 함
  → 이걸 Trace.beginSection 으로 측정하지 않으면 진짜 원인을 못 찾음
```

### 3. 첫 Activity 진입 — onCreate → onStart → onResume

```kotlin
// ActivityThread 가 LaunchActivityItem 을 처리
// → performLaunchActivity
//   → Activity 인스턴스 생성 (newInstance)
//   → attach
//   → mInstrumentation.callActivityOnCreate(activity, ...)
//     → onCreate 안에서 setContentView → LayoutInflater.inflate
//   → callActivityOnStart
//   → callActivityOnResume
// → 그 다음 ViewRootImpl.setView 가 호출되면서
//   첫 measure / layout / draw 가 트리거됨

// setContentView 의 inflate 비용
// XML 50줄짜리 레이아웃 = 보통 30~80ms
// 깊은 ConstraintLayout = 100ms+
// RecyclerView with prefetch = 추가 50~100ms
```

> 더 자세한 라이프사이클 흐름과 ActivityThread 의 메시지 분기는
> `android-framework-internals-deep-dive` 의 ActivityThread / Application 챕터 참고.

### 4. 첫 프레임 — Choreographer 첫 콜백

```
ViewRootImpl.setView 직후:
  Choreographer 가 다음 vsync 에 doFrame() 콜백 예약
  doFrame:
    [INPUT]      이 시점엔 보통 비어있음
    [ANIMATION]  Animator 콜백
    [TRAVERSAL]  performTraversals
      → measure (뷰 계층 전체 측정 패스)
      → layout  (좌표 배치)
      → draw    (DisplayList 작성)
  → RenderThread 에 DisplayList 전달
  → GPU 명령 build / submit
  → vsync 에서 화면 표시
  → 시스템이 "Displayed" 로그 출력
```

### 5. ART profile-guided 컴파일 (시작과의 관계)

```
첫 실행:
  메서드 대부분이 인터프리터 / JIT 컴파일 대상
  → 핫 메서드는 JIT 가 컴파일, 그동안 인터프리터로 실행
  → 시작 경로의 핫 메서드들이 JIT 부담을 떠안음

후속 실행:
  ART 가 "이번 실행에서 어떤 메서드가 핫이었는지"를 프로파일로 저장
  유휴 시 / 충전 중에 dex2oat 가 백그라운드로 AOT 컴파일
  다음 시작 시 더 많은 코드가 AOT 상태

Baseline Profile:
  "첫 실행부터" 핫 메서드를 AOT 컴파일하도록 사전 힌트
  → 시작 경로의 JIT 부담을 거의 없앰
  → 04-baseline-profile.md 에서 자세히
```

> ART 의 AOT/JIT 결정 흐름과 dex2oat 동작은
> `android-runtime-deep-dive` 의 컴파일 챕터 참고.

---

## 💻 실험으로 확인하기

### 실험 1: logcat 한 줄로 TTID 잡기

```bash
adb logcat -d | grep -i "Displayed"
# 예:
# ActivityTaskManager: Displayed com.example.app/.MainActivity: +1s234ms
#
# → 시스템이 첫 프레임을 인식한 순간까지의 시간
# → 단, 시작 호출 시점부터의 절대 측정이므로 안정적
```

### 실험 2: Macrobenchmark 로 단계별 분해

```kotlin
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {

    @get:Rule
    val rule = MacrobenchmarkRule()

    @Test
    fun coldStartup() = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(
            StartupTimingMetric(),                       // TTID
            TraceSectionMetric("Application.onCreate"),  // E 단계
            TraceSectionMetric("FirstActivityCreate"),   // F 단계
            FrameTimingMetric()                          // G+H 단계
        ),
        iterations = 10,
        startupMode = StartupMode.COLD
    ) {
        pressHome()
        startActivityAndWait()
    }
}
```

```kotlin
// Application / 첫 Activity 에 Trace 섹션을 직접 박는다
class MyApp : Application() {
    override fun onCreate() {
        Trace.beginSection("Application.onCreate")
        super.onCreate()
        initDi()       // ~120ms
        initLogging()  // ~30ms
        initAnalytics()// ~70ms
        Trace.endSection()
    }
}

class MainActivity : AppCompatActivity() {
    override fun onCreate(s: Bundle?) {
        Trace.beginSection("FirstActivityCreate")
        super.onCreate(s)
        setContentView(R.layout.activity_main)
        Trace.endSection()
    }
}
```

### 실험 3: Perfetto 트레이스에서 단계 보기

```bash
# Perfetto 캡처 시작 → 앱 콜드 스타트 → 캡처 종료
adb shell perfetto -o /data/misc/perfetto-traces/cold.trace -t 8s \
    sched freq am wm gfx view binder_driver dalvik

# ui.perfetto.dev 에 업로드 후 검색:
#   "bindApplication"      → bindApplication 시작
#   "Application.onCreate" → 위에서 박은 섹션
#   "performTraversals"    → 첫 프레임의 measure/layout/draw
#   "DrawFrame"            → RenderThread 의 GPU 명령 생성
#
# 각 섹션의 폭(시간) 으로 단계별 비용을 mm 자처럼 잰다
```

### 실험 4: 단계별 표 만들기

```
실측 예 (Pixel 6, 콜드, baseline profile 없음):
  [A] Zygote fork                12 ms
  [B] class preload              45 ms
  [C] ActivityThread.main        18 ms
  [D] ContentProvider init      180 ms  ← Firebase / WorkManager
  [E] Application.onCreate      220 ms  ← DI 그래프 / 로깅
  [F] 첫 Activity onCreate      180 ms  ← inflate
  [G] 첫 measure/layout/draw     85 ms
  [H] RenderThread + 표시        32 ms
  ─────────────────────────────────────
  TTID 합계                     772 ms

→ 가장 비싼 [D] / [E] / [F] 가 전체의 75% 차지
→ 손을 어디 댈지가 자명해진다
```

---

## ⚡ 성능 임팩트

```
단계 분해 전:
  "콜드 스타트 1.8초" 라는 한 줄
  → 가설은 5개, 검증은 0개
  → 보통 가장 만만한 곳(Application.onCreate) 만 만지다 끝남
  → 1.8 → 1.7s, 효과 5%

단계 분해 후:
  [D] ContentProvider 통합 (App Startup 라이브러리)
      180ms → 40ms     (-140ms)
  [E] Application.onCreate 의 DI 일부 지연 초기화
      220ms → 90ms     (-130ms)
  [F] 첫 Activity 의 inflate 평탄화 + Baseline Profile
      180ms → 100ms    (-80ms)
  ─────────────────────────────────────────────────
  TTID 1800ms → 1450ms 정도, 약 -19%

  Baseline Profile 추가 시 평균 -20~30% 추가 가능
  → TTID 1450ms → 1100ms

체감:
  사용자 인식 임계 ~1000ms
  → 1.8s 의 "느린 앱" 에서 1.1s 의 "꽤 빠른 앱" 으로 평가가 바뀐다
```

---

## 🤔 트레이드오프

```
정밀 분해의 비용:
  ✅ 어디가 비싼지 데이터로 안다
  ✅ 회귀가 어디서 들어왔는지 알 수 있다
  ❌ Trace 섹션 박는 시간 / Macrobenchmark 모듈 세팅
  ❌ 매 릴리스마다 측정 유지

너무 잘게 자르기:
  ✅ 정밀도 높음
  ❌ Trace.beginSection 자체 오버헤드 (수십 μs)
  ❌ 분석 시간이 폭증
  → 최상위 8단계만 박고, 비싼 곳을 다시 들여다보는 2단계 접근

TTID 만 보고 만족:
  ❌ TTFD 가 여전히 3초 일 수 있음 (네트워크 응답 후 첫 콘텐츠)
  → reportFullyDrawn() 호출 + TTFD 도 함께 추적

기기 편차:
  저가형 기기에서는 [B] class preload 와 [F] inflate 가 2배 비쌈
  → 측정은 항상 "타깃 사용자 분포" 에 가까운 기기에서
```

---

## 📌 핵심 정리

```
시작은 한 덩어리가 아니다 — 8단계로 쪼개라
  [A] Zygote fork
  [B] class preload / linking
  [C] ActivityThread.main
  [D] bindApplication / ContentProvider init
  [E] Application.onCreate
  [F] 첫 Activity onCreate~onResume
  [G] 첫 measure / layout / draw
  [H] RenderThread + GPU + vsync

TTID vs TTFD
  TTID: 시스템 인식 "첫 프레임" (logcat Displayed)
  TTFD: reportFullyDrawn() 호출 시점
  둘은 별개의 메트릭, 별개의 최적화 전략

ContentProvider 가 숨은 도둑
  Firebase / WorkManager 등 자동 init 라이브러리
  Application.onCreate 전에 동기로 실행됨
  App Startup 라이브러리로 통합 가능 (03 문서)

측정 도구
  logcat Displayed              → TTID 한 번에 보기
  Trace.beginSection            → 직접 단계 박기
  Perfetto                      → 시각적 분해
  Macrobenchmark StartupMetric  → 회귀 측정

연결 레포
  framework-internals → ActivityThread.bindApplication 흐름
  runtime             → ART JIT/AOT, profile-guided compile
  performance-testing → CI 회귀 알림
```

---

## 🤔 생각해볼 문제

**Q1.** `ContentProvider.onCreate` 가 `Application.onCreate` 보다 먼저 실행된다는 사실이 라이브러리 설계에서 자주 악용된다. 이 구조의 이점은 무엇이며, 시작 성능에는 어떤 부작용을 만드는가?

**Q2.** Zygote fork 가 5~20ms 로 거의 공짜라고 했는데, 그래도 "Zygote 가 없다면" 시작 시간이 어떻게 달라질지 추정해보라. ART 부팅 비용은 어떤 항목으로 환산되는가?

**Q3.** TTID 가 1.2초인 앱과 TTFD 가 1.2초인 앱이 있다. 두 앱 모두 "1.2초만에 시작"이라고 광고할 수 있지만, 사용자 체감은 같지 않다. 어떤 차이가 생기는가? 각각을 단축하려면 무엇을 손대야 하는가?

> 💡 **해설**
>
> **Q1.** 라이브러리가 `<provider>` 를 manifest 에 선언하면 사용자가 `Application` 코드를 손대지 않아도 자동으로 초기화된다. Firebase, WorkManager, LifecycleProcessOwnerInitializer 등이 이 패턴을 쓴다. 이점은 "사용자 0줄 코드"지만, 부작용으로 (1) 모든 ContentProvider 의 `onCreate` 가 `Application.onCreate` 전에 직렬로 실행되어 시작 시간을 늘리고, (2) 사용자가 자기 앱이 무엇을 초기화하는지 모르게 된다. 큰 앱에서 ContentProvider 가 5~10개씩 끼어 있으면 합쳐서 200ms 가 우습게 든다. App Startup 라이브러리는 이 패턴을 단일 ContentProvider 안에서 모든 Initializer 를 순서 제어해 실행하도록 합쳐 비용을 줄인다.
>
> **Q2.** Zygote 가 없다면 매 앱 시작마다 ART 부팅과 BootClassLoader 가 사용하는 수천 개 핵심 클래스(예: `android.view.View`, `java.util.HashMap`)를 디스크에서 읽어 메모리에 매핑하고 클래스 검증을 수행해야 한다. 이는 fork 시 copy-on-write 로 공유되는 페이지 수백 MB 를 사실상 매번 새로 로드하는 셈이다. 추정치는 기기에 따라 300~1000ms 정도 추가될 수 있고, 메모리 사용량도 앱별로 핵심 라이브러리 사본이 따로 잡혀 수십 MB 손해를 본다. Zygote 의 본질은 "Android Runtime 부팅 비용을 부팅 시 한 번에 몰아넣고 모든 앱이 공유"하는 트릭이다.
>
> **Q3.** TTID 1.2초 앱은 시스템이 첫 프레임을 인식하는 데 1.2초가 걸리지만, 그 이후 데이터를 빨리 로드해서 의미있는 콘텐츠가 1.3초쯤 보일 수 있다. TTFD 1.2초 앱은 첫 프레임은 빠를 수 있으나(예: 0.4초) reportFullyDrawn() 까지 1.2초가 걸렸으니 처음 0.8초간 placeholder/shimmer 만 보였을 가능성이 높다. 사용자 체감은 후자가 더 부드럽다 — "곧 뭔가 나올 것 같다"는 신호가 일찍 있기 때문이다. TTID 단축은 시작 코드 경량화, Baseline Profile, inflate 평탄화로. TTFD 단축은 prefetch, 캐시, 네트워크 병렬화, placeholder 후 lazy 교체로 접근한다. 둘을 분리해서 추적하지 않으면 어느 쪽을 손대야 할지 모르게 된다.

---

<div align="center">

**[⬅️ 이전: 해결 패턴](../anr-and-main-thread/05-fixing-patterns.md)** | **[다음: 콜드 / 웜 / 핫 스타트 ➡️](./02-cold-warm-hot.md)**

</div>
