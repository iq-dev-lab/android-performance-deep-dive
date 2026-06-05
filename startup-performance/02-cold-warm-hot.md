# 콜드 / 웜 / 핫 스타트 — 세 가지 시작 유형

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 콜드·웜·핫 스타트는 시스템이 어느 자원을 가지고 있느냐로 결정된다 — 정확히 무엇인가?
- 같은 앱인데도 매 시작마다 콜드/웜/핫이 갈리는 시점은 어떤 신호로 결정되는가?
- 콜드 스타트의 시간을 *지배하는* 단계는 무엇인가? (클래스 로딩? DI? 첫 프레임?)
- Macrobenchmark 의 `StartupMode.COLD/WARM/HOT` 는 내부적으로 어떻게 상태를 강제하는가?
- "최적화는 콜드만 보면 된다" 는 직관은 맞는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "시작 시간" 한 숫자가 가지는 분포의 위험

```kotlin
// "콜드 스타트 1.2초입니다" 라고 한 줄로 보고했지만
// 실제 사용자 분포는 이렇다:

// 콜드 (앱이 메모리에 전혀 없음)       : 1200ms
// 웜   (프로세스 살아있고 Activity 재생성) :  450ms
// 핫   (Activity 까지 살아있음, resume)    :  120ms

// 사용자가 자주 마주치는 시작은 어떤 것인가?
//   하루 첫 실행            : 콜드 1번
//   알림 탭, 작업 전환       : 웜 / 핫 수십 번
//
// → "콜드 1.2초" 만 줄여도 사용자는 거의 못 느낀다
// → 웜이 450 → 200ms 가 되면 하루 종일 부드러워진다
//
// 분포를 알아야 무엇을 먼저 고칠지 결정할 수 있다
```

---

## 😱 잘못된 이해

### Before: "시작 = 항상 콜드"

```kotlin
// ❌ "사용자는 매번 콜드 스타트를 한다"
//
// 실제 사용 패턴 (대부분의 앱):
//   콜드 : 전체 시작의 5~15%
//   웜   : 전체 시작의 25~40%
//   핫   : 전체 시작의 50~70%
//
// 백그라운드에 있던 앱으로 돌아갈 때, 알림 탭, 멀티태스크 전환
// → 대부분 핫 또는 웜
// → 콜드만 최적화하면 자주 발생하는 경험은 그대로
```

### Before: "프로세스가 살아있으면 무조건 핫"

```
❌ "ps -A 에서 보이면 핫"

✅ 실제:
   프로세스가 살아있다 ≠ Activity 가 살아있다
   메모리 압박 시 시스템이 Activity 만 죽이고 프로세스는 유지하는 경우 있음
   → 웜: 프로세스 O, Activity X → onCreate 부터 다시
   → 핫: 프로세스 O, Activity O → onResume 만

⛳ 구분 기준:
   콜드 = 새 프로세스 생성 (Application.onCreate 까지 다 실행)
   웜   = 기존 프로세스 + 새 Activity
   핫   = 기존 Activity 가 백그라운드에서 포그라운드로
```

---

## ✨ 올바른 이해와 패턴

### After: 세 시작 유형의 정확한 정의

```
콜드 (Cold)
  프로세스 자체가 없음 → fork 부터 시작
  → Application.onCreate, ContentProvider, 첫 Activity, 첫 프레임 모두 실행
  → 가장 느림 (800~2000ms 범위가 흔함)
  발생 조건:
    [1] 첫 부팅 후 첫 실행
    [2] 사용자가 강제 종료
    [3] 시스템이 메모리 회수로 프로세스 종료 (LMK)
    [4] 일정 시간 미사용 후 시스템이 프로세스 정리

웜 (Warm)
  프로세스는 살아있음, Activity 가 새로 생성됨
  → Application.onCreate 는 스킵
  → 첫 Activity onCreate 부터 다시 (재생성)
  → 보통 300~700ms
  발생 조건:
    [1] 시스템이 메모리 압박으로 top Activity 만 정리
    [2] 사용자가 Back 으로 Activity 를 종료했고 다시 들어옴
    [3] Configuration change (rotation 등) — 일종의 웜

핫 (Hot)
  Activity 가 백그라운드에 살아있음 → onResume 만
  → 가장 빠름 (50~200ms)
  발생 조건:
    [1] Recent apps 에서 복귀
    [2] 알림 탭으로 살아있는 Activity 로 이동
    [3] 다른 앱 갔다가 돌아옴
```

### After: Macrobenchmark 로 세 모드를 강제 측정

```kotlin
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {
    @get:Rule val rule = MacrobenchmarkRule()

    @Test fun cold() = run(StartupMode.COLD)
    @Test fun warm() = run(StartupMode.WARM)
    @Test fun hot()  = run(StartupMode.HOT)

    private fun run(mode: StartupMode) = rule.measureRepeated(
        packageName = PKG,
        metrics = listOf(StartupTimingMetric()),
        iterations = 10,
        startupMode = mode
    ) {
        pressHome()
        startActivityAndWait()
    }
}

// Macrobenchmark 내부:
//   COLD: 매 iteration 마다 `am force-stop com.example.app` → 프로세스 강제 종료
//   WARM: 프로세스 유지, 시작한 Activity 만 finish 후 재시작
//   HOT:  Activity 도 유지, pressHome → resume 으로 돌아옴
```

---

## 🔬 내부 동작 원리

### 1. ActivityManagerService 가 결정하는 시작 유형

```
사용자가 앱 아이콘 탭:
  AMS 가 startActivity 처리
  → resolveIntent 로 대상 Activity 결정
  → 같은 process / task 가 살아있는지 확인:
       살아있고 top Activity 동일 → 핫 (resume)
       프로세스 살아있고 Activity 없음 → 웜 (새 Activity)
       프로세스 없음 → Zygote fork → 콜드

  → AMS 의 ProcessRecord, ActivityRecord 자료구조가 이 상태를 추적
```

> AMS / ActivityRecord / ProcessRecord 의 내부 자료구조는
> `android-framework-internals-deep-dive` 의 AMS 챕터 참고.

### 2. 콜드 스타트의 단계별 비용 분포 (실측 예)

```
Pixel 6, baseline profile 없음, 평균 콜드:
  [B] class preload / linking     30~40%  ← 의존성 무게에 비례
  [D]+[E] App init / ContentProv  25~35%  ← 우리 코드 통제 영역
  [F] 첫 Activity inflate         15~25%  ← 레이아웃 깊이
  [G]+[H] 첫 프레임 / GPU         10~15%
  [A]+[C] Zygote / main 진입       2~5%

→ "콜드를 지배하는 것" 은 클래스 로딩 + 앱 init
→ Baseline Profile + App Startup + 지연 init 이 효과적인 이유
```

### 3. 웜 스타트가 콜드와 다른 점

```
웜은 콜드가 거치는 [A]~[E] 를 거의 모두 건너뛴다:
  [A] Zygote fork              생략 (프로세스 있음)
  [B] class preload            대부분 캐시
  [C] ActivityThread.main      이미 돌고 있음
  [D] bindApplication / CP     생략
  [E] Application.onCreate     생략 (Application 인스턴스 살아있음)
  [F] 첫 Activity onCreate     실행됨
  [G] 첫 measure/layout/draw   실행됨
  [H] RenderThread + 표시      실행됨

→ 웜의 비용은 사실상 [F]+[G]+[H] = 첫 Activity 비용
→ 콜드 최적화의 [E] 가 웜에는 영향 없음
→ 웜 단축은 "첫 Activity 자체를 가볍게" 외엔 길이 없음
```

### 4. 핫 스타트와 onResume 의 길이

```
핫 스타트:
  Activity 인스턴스 존재, 뷰 트리 존재
  onRestart → onStart → onResume 만 실행
  보통 50~200ms

핫에서 가장 흔한 함정:
  onResume 안에서 무거운 새로고침 (재로드, recyclerview submitList 풀세트)
  → "핫이 왜 200ms나?" 의 원인
  → onResume 은 가능한 한 가볍게, 데이터 갱신은 비동기로
```

```kotlin
// 핫에서 자주 보이는 안티패턴
override fun onResume() {
    super.onResume()
    val items = repository.loadAllItems() // ❌ DB 동기 쿼리, 100~300ms
    adapter.submitList(items)
}

// 수정
override fun onResume() {
    super.onResume()
    lifecycleScope.launch {
        val items = withContext(Dispatchers.IO) { repository.loadAllItems() }
        adapter.submitList(items)
    }
    // → onResume 자체는 5ms 미만으로 끝남
}
```

### 5. logcat "Displayed" 라인의 정확한 의미

```bash
# 시스템이 첫 프레임 렌더링 완료를 인식한 시점
adb logcat -d | grep Displayed
# ActivityTaskManager: Displayed com.example.app/.MainActivity: +1s234ms

# 측정 기준:
#   start: AMS 가 startActivity 처리 시작 시점 (사용자 탭 직후)
#   end:   첫 프레임이 큐에서 SurfaceFlinger 까지 도달한 시점
#
# 콜드 / 웜 모두 이 로그가 찍힌다 — 단, 시작 길이가 다르다
# 핫은 보통 안 찍힘 (이미 살아있던 Activity 의 resume)
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 앱을 세 모드로 강제

```bash
# 콜드 강제
adb shell am force-stop com.example.app
adb shell am start -n com.example.app/.MainActivity
adb logcat -d | grep Displayed
# Displayed +1s120ms

# 웜 강제 (Activity 만 finish, 프로세스 유지)
# Activity 안에 finish() 후 다시 시작
adb shell am start -n com.example.app/.MainActivity
# Displayed +420ms

# 핫 (Activity 살아있는 상태에서 home → 복귀)
adb shell input keyevent KEYCODE_HOME
adb shell monkey -p com.example.app -c android.intent.category.LAUNCHER 1
# Displayed 안 찍힘 / 매우 짧음
```

### 실험 2: 사용자 분포 추정

```kotlin
// Application 에서 콜드/웜/핫 추적
class MyApp : Application() {
    private var processStartElapsed = SystemClock.elapsedRealtime()
    private var firstActivityCreated = false

    override fun onCreate() {
        super.onCreate()
        // 여기 도달 = 콜드 (또는 시스템 재시작)
        registerActivityLifecycleCallbacks(object : ActivityLifecycleCallbacks {
            override fun onActivityCreated(a: Activity, b: Bundle?) {
                if (!firstActivityCreated) {
                    firstActivityCreated = true
                    val mode = if (SystemClock.elapsedRealtime() - processStartElapsed < 100)
                        "COLD" else "WARM"
                    Analytics.log("startup_mode", mode)
                }
            }
            override fun onActivityResumed(a: Activity) { /* 핫 분기는 별도 추적 */ }
            // ...
        })
    }
}

// 실측 결과 (가상 앱 1주 분석):
//   COLD: 12%
//   WARM:  31%
//   HOT:   57%
//
// → 핫이 절반 넘음 → onResume 가벼움이 가장 큰 ROI
```

### 실험 3: Macrobenchmark 분포 측정

```kotlin
// 세 모드 모두 10회씩 → 분포 (P50/P90)
// 결과 예:
//
//   StartupMode.COLD   P50 1180ms  P90 1380ms
//   StartupMode.WARM   P50  420ms  P90  540ms
//   StartupMode.HOT    P50  110ms  P90  170ms
//
// P90 이 P50 보다 크게 벌어지면 분산 큼 → 회귀 의심
// CI 에서 P90 임계값 알림 추천
```

---

## ⚡ 성능 임팩트

```
일반 앱 (가상):
                Before              After (최적화 적용)
  Cold P50      1200ms              700ms     -42%   ← Baseline Profile + App Startup
  Warm P50       450ms              250ms     -44%   ← 첫 Activity inflate 평탄화
  Hot  P50       150ms               80ms     -47%   ← onResume 동기 IO 제거

사용자 분포로 가중:
  Cold 12% × 1200 = 144
  Warm 31% ×  450 = 140
  Hot  57% ×  150 =  86
  ───────────────────
  가중 평균: 370ms (Before)

  After:
  Cold 12% ×  700 =  84
  Warm 31% ×  250 =  78
  Hot  57% ×   80 =  46
  ───────────────────
  가중 평균: 208ms       -44%

→ 단일 콜드 숫자만 봤다면 -42% 였지만
   실제 사용자 체감은 가중평균 -44%
   특히 핫 단축이 일상 사용감을 좌우
```

---

## 🤔 트레이드오프

```
세 모드 모두 측정:
  ✅ 사용자 체감을 정확히 모델링
  ✅ 회귀 원인 빨리 좁힘 (콜드만 늘었나, 핫도 늘었나)
  ❌ Macrobenchmark 실행 시간 3배
  ❌ CI 시간 증가
  → CI 에는 콜드만, 출시 전엔 셋 다 같은 절충안 흔함

핫 스타트 과대 최적화:
  ❌ onResume 을 너무 잘게 비동기화 → 코드 복잡도 폭증
  ❌ 어차피 100ms 미만이면 사용자는 차이 못 느낌
  → 핫은 "동기 IO 없음" 까지만 보장하면 충분

콜드 집착:
  ❌ "콜드 -50% 달성" 이라며 자랑하지만 사용자 분포에서 콜드 10%
  ❌ 같은 시간 들였으면 웜 -30% 이 사용자 체감엔 더 큼
  → 분포 먼저 측정, ROI 로 우선순위 결정
```

---

## 📌 핵심 정리

```
세 시작 유형
  콜드 : 프로세스 없음 → Application.onCreate 까지 전부
  웜   : 프로세스 있음, Activity 없음 → 첫 Activity 부터
  핫   : Activity 있음 → onResume 만

콜드를 지배하는 단계
  class preload + Application init + ContentProvider = 60~70%
  → Baseline Profile / App Startup / 지연 init 이 가장 큰 효과

웜의 비용 = 첫 Activity 비용
  Application 단축은 웜에 영향 없음
  → inflate 평탄화 / setContentView 비용 / 첫 measure 가 키

핫의 함정 = onResume 안의 동기 작업
  DB 쿼리 / 데이터 재로드 동기 호출이 흔한 안티패턴
  → 비동기 + 캐시로 50ms 미만 유지

분포로 ROI 결정
  콜드만 보지 말고 콜드/웜/핫 각각 비율과 P50/P90 측정
  사용자 가중 평균으로 최적화 우선순위 결정

Macrobenchmark StartupMode
  COLD: 매 iter force-stop
  WARM: 프로세스 유지, Activity 만 재생성
  HOT:  Home → resume 패턴
```

---

## 🤔 생각해볼 문제

**Q1.** "콜드 스타트" 와 "사용자가 처음 앱을 설치하고 여는 첫 실행" 은 같은 콜드인가? 어떤 차이가 시작 시간 분포에 영향을 주는가?

**Q2.** 핫 스타트가 150ms 인 앱과 80ms 인 앱이 있다. 두 앱의 사용자 체감 차이는 어떻게 표현될까? 인지 임계값과 연결해서 설명해보라.

**Q3.** Macrobenchmark 의 `StartupMode.WARM` 은 내부적으로 어떻게 "프로세스는 유지하고 Activity 만 죽이는" 상태를 만들어내는가? 일반적인 `am force-stop` 으로는 왜 안 되는가?

> 💡 **해설**
>
> **Q1.** 둘 다 콜드지만 비용이 다르다. 첫 설치 직후 첫 실행은 (1) ART 가 아직 .oat 파일을 만들지 않아서 핫 메서드가 모두 인터프리터/JIT 로 시작, (2) Baseline Profile 이 있어도 이 시점에 적용 — 이후 실행보다 JIT 부담이 큼, (3) ContentProvider/Application 의 첫 init 이 디스크 IO 많음(파일 캐시 미적중). 일상 콜드는 ART 가 백그라운드에서 dex2oat 로 쌓아둔 AOT 코드를 사용 + 페이지 캐시 효과로 200~400ms 더 빠른 경우가 흔하다. 그래서 Macrobenchmark 의 콜드 측정도 보통 "데이터 정리 후 첫 N회는 워밍업으로 버리고 측정" 하는 흐름을 권장한다.
>
> **Q2.** 인지 임계는 대략 100ms 이하 = "즉각", 100~300ms = "빠르다", 300ms+ = "느리다" 로 알려져 있다. 80ms 앱은 사용자가 거의 "탭 = 결과" 로 인식해 인터랙션 비용 자체가 사라진 느낌이 든다. 150ms 는 "약간의 지연이 느껴진다" 지만 받아들일 만한 수준. 차이는 60ms 에 불과해 보이지만 인지 임계를 넘었느냐 못 넘었느냐의 차이라 체감 차이는 "동일 카테고리" 가 아니라 "다른 카테고리" 의 앱처럼 느껴진다. 특히 알림 탭 → 화면 전환 흐름에서 80ms 앱은 한 동작처럼, 150ms 앱은 두 동작처럼 인식된다.
>
> **Q3.** Macrobenchmark 는 iteration 사이에 `Activity.finish()` 만 호출하거나 Activity 스택을 비우는 방식으로 "프로세스 살아있고 Application 인스턴스 유지, Activity 만 재생성" 상태를 만든다. 내부적으로는 UIAutomator 와 ActivityTaskManager 명령을 조합한다. `am force-stop` 은 프로세스 전체를 죽이므로 다시 시작하면 콜드가 되어버려 웜 측정이 불가능하다. 또한 WARM 측정의 신뢰성을 위해 페이지 캐시도 유지되어야 하는데 force-stop 후 충분히 빠른 재시작은 OS 가 캐시를 일부 유지해 진짜 콜드 라 보기 모호해진다 — 이런 미세한 차이까지 분리하기 위해 Macrobenchmark 는 모드별로 분리된 시작 절차를 제공한다.

---

<div align="center">

**[⬅️ 이전: 시작 단계](./01-startup-stages.md)** | **[다음: 시작 최적화 ➡️](./03-startup-optimization.md)**

</div>
