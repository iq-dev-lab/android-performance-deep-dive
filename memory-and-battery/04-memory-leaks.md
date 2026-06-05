# 메모리 누수 — Context, 리스너, 코루틴

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "메모리 누수"는 정확히 어떤 상태를 가리키며, GC 언어에서도 왜 발생하는가?
- Activity Context가 가장 흔한 누수 대상인 이유는 무엇이며, 어떤 패턴이 위험한가?
- LeakCanary는 어떻게 "이 객체가 누수되었다"를 판단하는가? `WeakReference`와 GC root 추적의 역할은?
- `GlobalScope.launch`는 왜 위험한가, `viewModelScope`와는 어떻게 다른가?
- `dumpsys meminfo`와 hprof 분석으로 어떤 정보를 어떻게 얻는가?

---

## 🔍 왜 이게 존재하는가

### 문제: GC가 회수 못하는 객체가 쌓이는 상태

```kotlin
// 가장 흔한 누수 사례 — static 필드가 Activity 참조 보관
class AnalyticsManager {
    companion object {
        @JvmStatic var lastActivity: Activity? = null  // ❌
    }
}

class MyActivity : AppCompatActivity() {
    override fun onCreate(s: Bundle?) {
        super.onCreate(s)
        AnalyticsManager.lastActivity = this
        // onDestroy에서 null 처리 잊음 → 다음 Activity 생성 시까지 유지
        // 화면 회전 5번 → Activity 5개 누적 → ~5 × 12MB = 60MB 누수
    }
}
```

```
"누수"의 정확한 정의 (GC 언어에서):
  - 객체에 GC가 도달 가능 (reachable)
  - 그러나 프로그램은 그 객체를 더 이상 사용하지 않음
  - GC는 도달 가능 = 살아있다고 판단 → 회수 못함
  - 시간이 지나며 이런 객체가 누적 → 힙 사용량 단조 증가 → OOM

C/C++의 "free 안 한 메모리" 와 다름:
  Java/Kotlin은 자동 회수 — 문제는 "참조가 끊기지 않는 것"
  → "의도치 않은 reachability"가 본질
```

---

## 😱 잘못된 이해

### Before: "GC가 알아서 청소하니까 누수는 native 코드 얘기"

```kotlin
// ❌ "Kotlin은 자동 메모리 관리, 누수 걱정 NO"
class CacheManager {
    private val callbacks = mutableListOf<Callback>()

    fun register(cb: Callback) { callbacks.add(cb) }
    // unregister 없음 → Callback 들이 영원히 누적
}

// ✅ 실제: GC는 "참조가 끊긴 것"만 회수
//    리스트가 참조를 잡고 있으면 GC는 절대 회수하지 않음
//    → 등록은 가능하지만 해제 못 하는 API = 명백한 누수 설계
```

### Before: "LeakCanary가 알람 안 울리면 누수 없다"

```kotlin
// ❌ "디버그 빌드에서 LeakCanary 통과 = 안심"

// ✅ 실제:
// LeakCanary는 "예상 시점에 GC 되지 않은 객체"만 감지
//   - Activity.onDestroy() 후에도 살아있는 Activity
//   - Fragment.onDestroy() 후에도 살아있는 Fragment
//   - 명시적으로 watch()한 객체
//
// 다음은 LeakCanary가 못 잡는 누수:
//   - Application scope에 무한히 누적되는 캐시
//   - WorkManager Worker에 잡힌 큰 객체
//   - 살아있는 Service의 Singleton에 누적되는 리스너
//   - bitmap 캐시에 잡힌 큰 메모리 (이건 누수가 아니라 의도된 점유로 보임)
```

---

## ✨ 올바른 이해와 패턴

### After: 라이프사이클에 묶인 등록/해제 짝

```kotlin
class FragmentWithSensor : Fragment() {
    private val sensorManager: SensorManager by lazy {
        requireContext().getSystemService(SensorManager::class.java)
    }
    private val accelListener = object : SensorEventListener {
        override fun onSensorChanged(e: SensorEvent?) { /* ... */ }
        override fun onAccuracyChanged(s: Sensor?, a: Int) {}
    }

    override fun onStart() {
        super.onStart()
        sensorManager.registerListener(
            accelListener,
            sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER),
            SensorManager.SENSOR_DELAY_GAME,
        )
    }

    override fun onStop() {
        sensorManager.unregisterListener(accelListener)  // ⭐ 짝
        super.onStop()
    }
}
// 패턴: register는 onStart/onResume, unregister는 onStop/onPause
// SensorManager는 시스템 서비스 → Fragment 보다 오래 삶
// 등록을 해제 안 하면 SensorManager가 Fragment를 잡고 있게 됨
```

### After: ViewModel 안에 Activity 참조 금지

```kotlin
// ❌ ViewModel이 Activity Context 보관
class UserViewModel(private val activity: Activity) : ViewModel() {
    // ConfigurationChange로 Activity 재생성 시 옛 Activity 잡힘 → 누수
}

// ✅ ApplicationContext 또는 Hilt로 주입
@HiltViewModel
class UserViewModel @Inject constructor(
    @ApplicationContext private val appContext: Context,
    private val repo: UserRepository,
) : ViewModel() {
    // appContext는 process 라이프타임 = 누수 정의에 해당 안 함
}
```

### After: 코루틴은 적절한 scope에

```kotlin
// ❌ GlobalScope — 작업이 영원히 살 수 있음
GlobalScope.launch {
    while (true) {
        val data = api.poll()  // 화면이 사라져도 계속 폴링
        // viewModel.update(data)  ← viewModel은 이미 죽었을 수도
    }
}

// ✅ viewModelScope / lifecycleScope
class FeedViewModel : ViewModel() {
    init {
        viewModelScope.launch {
            while (isActive) {
                val data = repo.poll()
                _feed.value = data
                delay(5_000)
            }
        }
    }
    // onCleared 시 자동 cancel → 누수 없음
}

class FeedFragment : Fragment() {
    override fun onViewCreated(view: View, s: Bundle?) {
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(STARTED) {
                viewModel.feed.collect { renderFeed(it) }
            }
        }
        // STOPPED에서 자동 cancel
    }
}
```

---

## 🔬 내부 동작 원리

### 1. GC root와 reachability

```
GC가 살아있다고 판단하는 객체 = root에서 도달 가능한 객체

GC root 의 종류:
  [A] Stack 변수 (현재 실행 중인 메서드의 로컬)
  [B] Static 필드 (클래스 로더가 살아있는 한)
  [C] Native references (JNI global ref 등)
  [D] System class loader가 잡고 있는 시스템 클래스
  [E] Live 스레드의 로컬

도달 가능 그래프:
  GC root → field → field → ... → 객체
  이 경로 중 한 군데라도 끊기면 객체는 회수됨

누수 = 의도치 않게 도달 가능 경로가 살아있음
  대부분 [B] static field 또는 [E] 살아있는 스레드/Handler 가 원인
```

### 2. Activity Context 누수의 흔한 경로

```
경로 1: Static field
  AnalyticsManager.lastActivity → Activity
  Activity → Window → DecorView → 전체 view tree → 비트맵들
  → 한 번 누수에 ~12~30MB

경로 2: Anonymous inner class의 implicit outer ref
  class MyActivity {
    val handler = object : Handler() {  // ← MyActivity 참조 암시
      override fun handleMessage(m: Message) { ... }
    }
    init {
      handler.sendEmptyMessageDelayed(0, 60_000)
    }
    // 60초 안에 Activity 종료 → Handler가 MessageQueue에 잡혀 있음 →
    // MessageQueue → Message → Handler → MyActivity 살아있음
  }

경로 3: 외부 라이브러리의 callback 등록
  Glide.with(activity).load(url).into(imageView)
  → Glide RequestManager가 activity 참조 (lifecycle 감지를 위해)
  → 정상적으론 onDestroy에서 자동 해제, but 일부 잘못된 코드에서 누수

경로 4: Service의 BroadcastReceiver
  service.registerReceiver(myReceiver)
  → service 죽을 때 unregister 안 하면 receiver leak
  → receiver가 outer Activity 참조 시 chain
```

### 3. LeakCanary의 동작 메커니즘

```
[1] ObjectWatcher 가 라이프사이클 콜백을 후킹
    Application.registerActivityLifecycleCallbacks
    → onActivityDestroyed(activity) → watcher.watch(activity)

[2] watch(obj):
    KeyedWeakReference(obj, key) 를 만들어 ReferenceQueue 와 함께 보관
    WeakReference 이므로 obj가 GC 되면 자동으로 queue에 enqueue 됨
    5초 후 ReferenceQueue 확인

[3] 5초 후 obj가 여전히 살아있으면:
    System.gc() 강제 호출 (이번엔 정당한 사용)
    → 그래도 살아있으면 → "leak suspected"

[4] heap dump (.hprof) 캡처
    Debug.dumpHprofData("/sdcard/leak.hprof")
    background thread 에서 Shark 라이브러리로 분석

[5] Shark 가 hprof 안에서:
    KeyedWeakReference 인스턴스 찾기 → 그 referent 가 누수 대상
    referent 에서 GC root 까지 shortest path 계산 (BFS)
    경로의 각 hop 을 "이 필드가 다음 객체를 잡고 있다" 로 표시
    → 사용자에게 "Activity → MainHandler → Looper → ..." 식으로 보고
```

### 4. dumpsys meminfo 와 hprof

```bash
# 라이브 메모리 통계
adb shell dumpsys meminfo com.example.app

# 출력 예:
# Applications Memory Usage (in Kilobytes):
# Uptime: 1234567 Realtime: 1234567
#
# ** MEMINFO in pid 12345 [com.example.app] **
#                  Pss    Private    Private  SwapPss     Heap     Heap     Heap
#                Total      Dirty      Clean    Dirty     Size    Alloc     Free
#                ------   ------    ------   ------   ------   ------   ------
#   Native Heap   34128    34020         0     1234    65536    42345    23191
#   Dalvik Heap   58234    58000        12     2345    98304    72456    25848
#   Stack          1024     1020         0        0
#   ...
#   TOTAL       158234   148934      4567     5612   163840   114801    49039
#
#   Objects
#                Views:      324         ViewRootImpl:        2
#         AppContexts:        5         Activities:           4
#              Assets:        3         AssetManagers:        3
#       Local Binders:       12         Proxy Binders:       28
#       Parcel memory:        4         Parcel count:        18
#
# ⚠️ Activities: 4 — 화면 회전 안 했는데 4개 = 누수 의심

# Heap dump
adb shell am dumpheap com.example.app /sdcard/dump.hprof
adb pull /sdcard/dump.hprof

# Android Studio 에서:
# Profiler > Memory > "Dump Java heap"
# 또는 .hprof 파일 직접 열기
# → 클래스별 인스턴스 수, retained size 확인
# → "MyActivity"가 2개 이상이면 누수 (현재 1개만 살아있어야 정상)
```

### 5. Shark heap dump 분석 흐름

```
.hprof 파일 구조:
  - 모든 object instance의 ID와 클래스
  - object의 모든 필드 값
  - GC root 목록 (thread local, static field 등)

Shark의 GC root → leak 까지 경로 계산:
  [Goal]   Activity instance ID 1234
  [Roots]  ThreadLocal(thread=main), staticField(AnalyticsManager.lastActivity), ...

  BFS:
    Level 0: roots
    Level 1: roots 가 직접 참조하는 객체들
    Level 2: ...
    ...
    Level N: target 발견
  → 가장 짧은 경로가 누수의 시작점

  Shark는 노이즈 필터링:
    - 시스템 클래스 라이브러리의 정상 참조는 제외
    - Android framework 알려진 leak은 마킹만 하고 무시
    - 사용자 코드 안의 의심 경로만 보고

샘플 출력:
  HEAP ANALYSIS RESULT
  ====================
  1 APPLICATION LEAKS

  References underlined with "~~~" are likely causes.
  Learn more: https://squ.re/leaks.

  ┬───
  │ GC Root: Global variable in native code
  │
  ├─ android.os.Looper instance
  │    Leaking: NO (Main Thread looper is not leaking)
  │    ↓ Looper.mQueue
  ├─ android.os.MessageQueue instance
  │    Leaking: UNKNOWN
  │    ↓ MessageQueue.mMessages
  ├─ android.os.Message instance
  │    ↓ Message.target
  │      ~~~~~~
  ├─ com.example.MyActivity$1 instance     ← anonymous Handler
  │    Leaking: UNKNOWN
  │    Anonymous class implementing android.os.Handler.Callback
  │    ↓ MyActivity$1.this$0
  │                   ~~~~~~
  ╰→ com.example.MyActivity instance       ← 누수 대상
       Leaking: YES (ObjectWatcher was watching this because ...)
```

---

## 💻 실험으로 확인하기

### 실험 1: LeakCanary 도입

```kotlin
// build.gradle (app)
dependencies {
    debugImplementation("com.squareup.leakcanary:leakcanary-android:2.12")
}
// 그게 다 — Application 코드 수정 없음
// 디버그 빌드에 LeakCanary가 자동 설치되어 알림으로 leak 보고
```

```kotlin
// 의도적 누수 만들기
object LeakyStore {
    val activities = mutableListOf<Activity>()
}

class LeakyActivity : AppCompatActivity() {
    override fun onCreate(s: Bundle?) {
        super.onCreate(s)
        LeakyStore.activities.add(this)  // 화면 회전 시 누수
    }
}

// 화면 회전 5번 후 LeakCanary 알림:
// "5 distinct leaks detected" + 위와 같은 경로 보고
```

### 실험 2: dumpsys meminfo 로 Activity 수 확인

```bash
# 정상 상태
adb shell dumpsys meminfo com.example.app | grep Activities
#  Activities:     1

# 화면 회전 10번 후
adb shell dumpsys meminfo com.example.app | grep Activities
#  Activities:    11    ← 회전마다 새로 생기고 옛 것 남음

# 메모리도 비교
adb shell dumpsys meminfo com.example.app | head -20
# TOTAL: 48 MB → 142 MB 로 증가 (회전 10번에 ~94MB 누수)
```

### 실험 3: hprof 캡처 → Android Studio 분석

```bash
# 의심 시점에 heap dump
adb shell am dumpheap com.example.app /sdcard/before.hprof

# 다른 작업 후 (예: 화면 회전 10번)
adb shell am dumpheap com.example.app /sdcard/after.hprof

# Android Studio:
# File > Open > after.hprof
# Memory view → "Instance Count" 정렬 → 클래스 검색
# "MyActivity" 클래스가 11개 인스턴스 → 누수 확정

# 인스턴스 클릭 → "Depth" 보고 → GC root 까지의 경로 확인
# 경로의 어느 객체에 우리 코드가 책임 있는지 식별
```

### 실험 4: 코루틴 누수 확인

```kotlin
class CoroutineLeakActivity : AppCompatActivity() {
    override fun onCreate(s: Bundle?) {
        super.onCreate(s)
        // ❌ GlobalScope — Activity 죽어도 작업 계속
        GlobalScope.launch {
            while (true) {
                Log.d("LEAK", "tick from $this@CoroutineLeakActivity")
                delay(1_000)
            }
        }
    }
}
// finish 후에도 로그가 계속 찍힘 = Activity 참조 살아있음
// 화면 회전 5번 → 5개 coroutine이 동시에 tick
```

---

## ⚡ 성능 임팩트

```
누수의 비용 시뮬레이션 (Pixel 7, 일반 Activity ~12MB):

화면 회전 횟수    누수 Activity 수   힙 사용량        효과
─────────────────────────────────────────────────────────────
0                 1                 64 MB           정상
5                 6                 124 MB          GC 빈도 증가
10                11                184 MB          GC pause 평균 8ms
20                21                304 MB          한계(256MB) 도달, OOM 위험
30                31                428 MB          확실히 OOM

LeakCanary 자체 비용 (디버그 빌드):
  ObjectWatcher 의 메모리 ~수 MB
  heap dump 시 ~500ms 멈춤 (사용자에게 보이지 않게 백그라운드)
  release 빌드엔 포함 안 됨 — production 영향 0

dumpsys meminfo 의 활용:
  CI 또는 monkey test 후 자동 측정
  Activity / Bitmap / Service 카운트가 "예상치"보다 많으면 누수 의심
  → 회귀 감지로 활용
```

---

## 🤔 트레이드오프

```
LeakCanary 활용
  ✅ 사용 매우 쉬움, 도입 비용 0
  ✅ Activity / Fragment 누수의 90% 잡음
  ❌ Application scope 누수, 무한 캐시 누수는 못 잡음
  ❌ 디버그 빌드에서만 동작
  → "필수 도구"지만 "유일한 도구는 아님"

엄격한 라이프사이클 매핑
  ✅ 누수 원천 차단
  ❌ 매 컴포넌트마다 등록/해제 boilerplate
  → Hilt, viewModelScope 등 프레임워크가 보일러플레이트 줄여줌

WeakReference 활용
  ✅ "혹시 모를 누수" 방어
  ❌ 사용 시점에 null 체크 강제
  ❌ "weak로 감싸기"가 누수의 근본 해결책은 아님
     - 진짜 문제는 "왜 그 참조가 잡혀 있어야 하는가" 설계

코루틴 scope 선택
  ✅ viewModelScope, lifecycleScope, repeatOnLifecycle 패턴 사용 시 누수 거의 없음
  ❌ GlobalScope / 직접 만든 CoroutineScope 사용 시 위험
  → "scope를 만들었으면 cancel 책임 명확히"
```

---

## 📌 핵심 정리

```
누수의 정의
  GC가 도달 가능 = 살아있다고 판단
  프로그램은 더 이상 사용 안 함
  → 회수 못함 → 누적 → OOM

가장 흔한 누수 원천
  [1] static field가 Activity / Context 보관
  [2] inner class / anonymous Handler 의 implicit outer ref
  [3] 리스너 / 콜백 등록 후 해제 누락
  [4] GlobalScope.launch 또는 cancel 안 되는 코루틴
  [5] Glide·OkHttp 등 외부 라이브러리 잘못된 lifecycle

라이프사이클 짝 원칙
  register / unregister
  acquire / release
  observe / cancel
  → 등록과 해제는 같은 라이프사이클 콜백 짝에

도구
  LeakCanary       : Activity / Fragment 누수의 첫 방어선
  dumpsys meminfo  : 객체 수, 힙 크기의 빠른 확인
  hprof + Studio   : 정밀 경로 추적
  StrictMode       : SqliteCursor, Closeable 누수 사전 탐지

ViewModel 패턴
  Activity Context 보관 금지
  ApplicationContext 또는 DI 주입
  viewModelScope 사용 — onCleared 자동 cancel
```

---

## 🤔 생각해볼 문제

**Q1.** `static` 필드에 Activity를 저장하면 누수가 발생한다고 한다. 그런데 같은 static 필드에 ApplicationContext를 저장하는 것은 보통 안전하다고 권고된다. 두 경우의 차이를 "누수의 정의"에 비추어 설명하라.

**Q2.** LeakCanary가 `Activity.onDestroy()` 후 5초가 지나도 GC되지 않은 Activity를 누수로 판단한다. 만약 큰 비트맵 캐시가 차 있어 GC가 늦게 실행되는 정상 상황이라면 LeakCanary가 false positive를 보고할 수 있는가? 어떻게 이런 오탐을 줄이는가?

**Q3.** `GlobalScope.launch { ... }`로 시작한 작업이 Activity 참조를 캡처했다고 하자. Activity가 finish된 후 이 코루틴이 5초 후 완료된다고 가정할 때, 5초 동안 어떤 일이 메모리에서 일어나는가? `viewModelScope`였다면 어떻게 다른가?

> 💡 **해설**
>
> **Q1.** 누수의 정의는 "GC에 도달 가능하지만 프로그램이 더 이상 사용하지 않는 객체"다. Activity는 화면 회전이나 finish 시 라이프사이클상 "사용 종료" 시점이 명확히 정의된다. 그 시점 이후에도 static 필드가 잡고 있으면 "사용 안 함 + 도달 가능"이 성립해 정의상 누수다. 반면 ApplicationContext는 프로세스 라이프타임 = 앱이 살아있는 한 항상 유효하며 "사용 안 함"이라는 시점이 없다. static 필드가 ApplicationContext를 잡아도 그건 의도된 라이프타임을 따르는 정상 보유다. 단, 주의할 점은 "Activity.getApplicationContext()"가 아니라 `applicationContext` 또는 `Application` 자체를 받아야 한다는 점이며, 어떤 경우에도 Activity Context를 ApplicationContext인 척 저장하면 누수가 된다.
>
> **Q2.** 발생할 수 있다. LeakCanary의 ObjectWatcher는 5초 대기 후 한 번 `System.gc()`를 강제 호출하고 그래도 살아있으면 누수로 판단한다. 그러나 `System.gc()`가 항상 즉시 모든 garbage를 회수한다는 보장은 없으며, 특히 큰 비트맵 캐시로 힙이 가득 차 있을 때 ART의 GC가 일부 약한 참조를 즉시 처리하지 못할 수 있다. 또한 native heap에 fence가 잡혀 있거나 백그라운드 작업의 큰 객체가 finalize 대기 중일 때도 일시적으로 reachable로 보일 수 있다. LeakCanary는 이런 경우를 줄이기 위해 retry 정책을 가지며, "Leaking: UNKNOWN" 표시로 의심 경로를 보여주되 확정하지 않는다. 또한 사용자가 `LeakCanary.config`에서 `requestUploadOnlyOnUserConsent` 또는 ignore list로 false positive를 추가 필터링할 수 있다. 운영 팁은 동일 leak 시그니처가 여러 빌드에서 일관되게 나타나는지 본 후 대응하는 것이다.
>
> **Q3.** 5초 동안 코루틴이 Activity 참조를 잡고 있으므로 Activity 객체와 그 view tree, ViewModel, 모든 멤버 필드가 메모리에 그대로 남아 회수되지 않는다. Activity의 size가 ~12MB라면 5초 동안 이 12MB가 "사용 안 함 + 도달 가능" 상태로 남으며, 사용자가 다시 같은 Activity를 띄우면 새 인스턴스 12MB가 추가로 잡혀 일시적으로 ~24MB가 차지된다. 화면 회전을 반복하면 누수가 누적되어 OOM 위험. 5초 후 코루틴이 끝나면 비로소 Activity 참조가 풀려 GC가 회수한다. `viewModelScope`였다면 ViewModel.onCleared() 시점(=Activity가 진짜 끝났을 때)에 scope가 자동 cancel되어 코루틴이 즉시 종료된다. cancel은 `CancellationException`을 던져 작업을 중단시키고, suspend 함수들이 이 예외를 따라 풀려 나오며 캡처한 참조가 해제된다. 따라서 누수 창이 0초에 가깝다. 핵심은 "scope = 라이프타임"이며 ViewModel의 라이프타임은 화면 회전을 견디므로 ViewModel이 잡는 Context는 ApplicationContext여야 한다는 점이 동시에 만족된다.

---

<div align="center">

**[⬅️ 이전: 할당 줄이기](./03-reducing-allocations.md)** | **[다음: 배터리 ➡️](./05-battery.md)**

</div>
