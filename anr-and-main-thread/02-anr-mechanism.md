# ANR 메커니즘 — MessageQueue부터 InputDispatcher까지

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 메인 스레드의 `Looper.loop()`이 점유되면 정확히 *어디서* 입력 이벤트가 막히는가?
- InputDispatcher와 앱 프로세스의 InputEventReceiver는 어떤 채널로 연결되어 있는가?
- ANR 발생 시 system_server가 traces 덤프를 어떻게 트리거하는가?
- AMS의 ANR 처리가 *자기 자신을 ANR 만들지 않도록* 어떤 격리 설계가 있는가?
- ANR_KILL_THRESHOLD가 의미하는 "한 번 더 봐주는" 회로는 무엇인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 메인 스레드 하나가 너무 많은 일을 한다

```
메인 스레드 = UI 스레드 = MessageQueue를 펌프하는 스레드

이 한 스레드가 처리하는 메시지 종류:
  - 입력 이벤트 (터치, 키, 모션)
  - Choreographer 콜백 (frame, animation, input, traversal)
  - View.post / View.postDelayed
  - Handler.sendMessage / postDelayed
  - LifecycleEventObserver 콜백
  - Service.onStartCommand (시스템이 메인 스레드에서 호출)
  - BroadcastReceiver.onReceive
  - ContentProvider 의 일부 콜백

모든 메시지가 단일 큐에서 직렬로 처리된다.
큐의 어떤 메시지 하나가 길게 점유하면 → 그 뒤 메시지 모두 대기.
```

ANR은 이 *단일 큐 직렬 처리* 모델의 부산물이다. Android는 의도적으로 UI를 단일 스레드에 한정해 View 트리의 락 없는 단순성을 얻었고, 그 대가로 *큐 적체 = 시스템 정지*가 되었다. ANR 메커니즘은 이 정지를 *시스템이 감지하고 사용자에게 알리는* 회로다.

---

## 😱 잘못된 이해

### Before: 메인 스레드가 멈추면 OS가 자동으로 알아낸다

```kotlin
// ❌ 잘못된 이해
// "Linux 커널이 메인 스레드의 CPU 사용량을 모니터링해서
//  멈춰 있으면 system_server에 알린다"

// ✅ 실제:
// 커널은 ANR을 모른다. 커널 입장에서 메인 스레드는
// "sleep 또는 wait 중인 정상 스레드"일 뿐.
// ANR 감지는 전적으로 사용자 공간의 위임 회로:
//   - InputDispatcher가 timeout을 측정
//   - AMS가 BroadcastQueue/Service의 timeout 메시지를 스케줄
// 즉 "내가 보낸 일이 응답을 안 한다"는 능동적 감시.
```

### Before: ANR 발생 시 즉시 앱 프로세스가 종료된다

```
❌ 잘못된 이해
"ANR = SIGKILL 즉시"

✅ 실제:
1) system_server가 traces를 덤프(앱 프로세스에 SIGQUIT 비슷한 시그널)
2) 사용자에게 다이얼로그 표시 (포그라운드 한정)
3) 사용자가 "Close app" 누르면 그때 forceStopPackage
4) 메모리 압박/누적 ANR 등 임계 조건이면 시스템이 직접 kill
→ "Wait"를 누르면 앱이 회복할 수 있다.
```

### Before: InputDispatcher는 메인 스레드 안에서 동작한다

```
❌ 잘못된 이해
"앱 프로세스의 메인 스레드 안에 InputDispatcher가 있다"

✅ 실제:
InputDispatcher는 system_server 안의 native 컴포넌트
(thread name: InputDispatcher).
앱과는 InputChannel(socketpair)로 IPC.
앱의 메인 스레드에는 InputEventReceiver가 있어
fd를 Looper의 epoll에 등록해두고, 이벤트가 오면 콜백.

즉 "보내는 측"은 system_server, "받는 측"은 앱.
ANR 감지는 보내는 측이 한다.
```

---

## ✨ 올바른 이해와 패턴

### After: ANR이 발생하는 *전체 사슬*

```
[사용자 터치]
   ↓ (드라이버 → /dev/input)
[InputReader: system_server 내부]
   ↓
[InputDispatcher: system_server 내부]
   ↓ enqueue → outbound queue (per-window)
   ↓ 소켓 write 로 앱에 전송
   ↓ ANR 타이머 시작 (5초)
─────────────────────────────────────
[앱의 메인 스레드 Looper]
   ↓ epoll wakeup → InputEventReceiver.dispatchInputEvent()
   ↓ 메인 스레드의 Choreographer "input" 단계에서 처리
   ↓ View.onTouchEvent / GestureDetector / Compose pointerInput
   ↓ 처리 끝나면 finishInputEvent() → 소켓 write 로 finished 신호
─────────────────────────────────────
[InputDispatcher]
   ↑ finished 소켓 read
   ↑ ANR 타이머 취소

타이머가 만료되면 → InputDispatcher::onAnrLocked → AMS 콜백
```

### After: ANR을 일으키는 두 가지 *상태*

```
상태 A — 메인 스레드가 *바쁘다*
  무거운 작업(IO, DB, 계산)이 진행 중
  epoll이 wakeup 됐어도 InputEventReceiver의 콜백이 호출되지 못함
  → finishInputEvent가 안 옴 → ANR

상태 B — 메인 스레드가 *블록되었다*
  락 대기(synchronized, lock(), Mutex)
  Binder 동기 호출이 system_server를 기다림
  네이티브 syscall(read, write)이 블록
  → 상태 A와 동일한 결과: finishInputEvent가 안 옴 → ANR

두 상태는 ANR 결과는 같지만 traces에서 구분된다:
  A → Runnable + 메서드 깊은 스택
  B → Blocked / Waiting + 락 정보
```

---

## 🔬 내부 동작 원리

### 1. 메인 스레드의 Looper.loop() 구조

```java
// android.os.Looper (단순화)
public static void loop() {
    final Looper me = myLooper();
    final MessageQueue queue = me.mQueue;
    for (;;) {
        Message msg = queue.next();   // 블로킹 — 메시지 또는 입력 fd 대기
        if (msg == null) return;
        try {
            msg.target.dispatchMessage(msg);
        } finally {
            msg.recycleUnchecked();
        }
    }
}
```

```java
// android.os.MessageQueue.next() (단순화)
Message next() {
    int pendingIdleHandlerCount = -1;
    int nextPollTimeoutMillis = 0;
    for (;;) {
        nativePollOnce(mPtr, nextPollTimeoutMillis);
        // nativePollOnce 내부에서 epoll_wait
        // 등록된 fd 중 하나(입력 채널 fd 포함)가 wakeup 되면 리턴

        synchronized (this) {
            // 시간 도래한 메시지 찾기
            // 없으면 nextPollTimeoutMillis 갱신 후 루프
        }
    }
}
```

핵심: `MessageQueue.next()` 의 `nativePollOnce()` 안에서 epoll이 *메시지 큐*와 *입력 채널 fd*를 동시에 감시한다. 따라서 메시지 처리가 길게 늘어지면 다음 next() 진입이 늦어져 입력 이벤트도 늦게 디큐된다. *메시지와 입력은 같은 큐가 아니지만 같은 스레드에서 같은 루프로 처리된다*는 점이 ANR의 구조적 원인이다.

### 2. InputChannel — system_server ↔ 앱의 socket

```cpp
// frameworks/native/libs/input/InputTransport.cpp
// 의미 위주 발췌

// 앱 시작 시 ViewRootImpl이 createInputChannel을 요청
// system_server는 socketpair(AF_UNIX, SOCK_SEQPACKET, 0, ...) 로 fd 쌍 생성
// 한쪽은 InputDispatcher가 보유 (write 측)
// 다른 쪽은 앱 프로세스에 전달 (read/write 측)

// InputDispatcher가 이벤트 전송:
status_t InputPublisher::publishMotionEvent(uint32_t seq, ...) {
    InputMessage msg;
    msg.header.type = InputMessage::Type::MOTION;
    msg.body.motion.seq = seq;
    // ... 필드 채움
    return mChannel->sendMessage(&msg);  // socket write
}

// 앱이 finished 신호 전송:
status_t InputConsumer::sendFinishedSignal(uint32_t seq, bool handled) {
    InputMessage msg;
    msg.header.type = InputMessage::Type::FINISHED;
    msg.body.finished.seq = seq;
    msg.body.finished.handled = handled;
    return mChannel->sendMessage(&msg);
}
```

```kotlin
// 앱 측 InputEventReceiver (java)
// android.view.InputEventReceiver
public final class InputEventReceiver {
    // native fd가 Looper의 epoll에 등록
    // 데이터 도착하면 nativeConsume → dispatchInputEvent → onInputEvent
    // 처리 끝나면 finishInputEvent(InputEvent, boolean) 호출
}
```

### 3. anrTracker — InputDispatcher의 타임아웃 회로

```cpp
// frameworks/native/services/inputflinger/dispatcher/AnrTracker.cpp
// 의미적 유사 구조

class AnrTracker {
    // 각 connection의 타임아웃을 정렬된 multimap으로 관리.
    // firstTimeout() 으로 가장 임박한 만료를 얻고
    // 그 시간을 Looper의 다음 wakeup 시간으로 사용.
    std::multimap<nsecs_t /*timeout 시각*/, sp<Connection>> mAnrTimeouts;

public:
    void insert(nsecs_t timeout, sp<Connection> c);
    void erase(sp<Connection> c);
    nsecs_t firstTimeout();
};

// dispatchOnceInnerLocked 내부:
// (1) anrTracker.firstTimeout() <= now() ? → processAnrsLocked()
// (2) 다음 wakeup 시간 = min(다음 이벤트 시각, firstTimeout())
```

### 4. onAnrLocked → AMS 까지의 사슬

```cpp
// InputDispatcher.cpp
void InputDispatcher::onAnrLocked(const sp<Connection>& connection) {
    nsecs_t currentTime = now();
    nsecs_t dispatchLatency = currentTime - connection->awaitingFirstEvent;

    std::string reason =
        StringPrintf("%s is not responding. Waited %" PRId64 "ms for %s",
                     connection->getInputChannelName().c_str(),
                     ns2ms(dispatchLatency),
                     dispatchEntry->eventEntry->getDescription().c_str());

    // 정책 콜백으로 system_server(자바)에 전달
    mPolicy->notifyAnr(applicationHandle, windowHandle,
                       connection->getPid(), reason);

    // anrTracker에서 제거 (중복 ANR 방지)
    mAnrTracker.erase(connection);
}
```

```java
// frameworks/base/services/core/java/com/android/server/wm/InputManagerCallback.java
@Override
public void notifyAnr(IBinder applicationHandle, IBinder windowToken,
                      int pid, String reason) {
    // ActivityTaskManagerService 로 라우팅
    final long timeoutMillis = mService.mAmInternal.inputDispatchingTimedOut(
        pid, aboveSystem, reason);
    // ...
}
```

```java
// ActivityManagerService.java (의미 단순화)
public long inputDispatchingTimedOut(ProcessRecord proc, ...) {
    // [a] AnrHelper에 위임 — 별도 스레드에서 동작
    mAnrHelper.appNotResponding(proc, ..., reason);

    // [b] timeout 연장 여부 결정 (drag-drop 같은 특수 케이스)
    return mConstants.KEY_DISPATCHING_TIMEOUT;
}
```

### 5. AnrHelper — ANR 처리가 새로운 ANR을 만들지 않는 설계

```java
// frameworks/base/services/core/java/com/android/server/am/AnrHelper.java
// 핵심 아이디어: ANR 처리(스택 덤프, 다이얼로그, 로그)는 무거우므로
// system_server의 메인 핸들러에서 하면 system_server 자체가 hang
// → 전용 스레드(HandlerThread "AnrAuxiliaryTaskExecutor")에서 처리

class AnrHelper {
    private final HandlerThread mAuxiliaryTaskExecutor;
    private final ArrayList<AnrRecord> mAnrRecords = new ArrayList<>();

    void appNotResponding(ProcessRecord anrProc, String activity, ...) {
        synchronized (mAnrRecords) {
            mAnrRecords.add(new AnrRecord(anrProc, ...));
        }
        mAuxiliaryTaskExecutor.getThreadHandler().post(this::processAnrRecords);
    }

    private void processAnrRecords() {
        // [1] dumpStackTraces
        //     - 앱 프로세스에 SIGQUIT (실은 BinderInternal.dumpJavaCallstack)
        //     - watchdog firstPids 와 함께 덤프
        //     - /data/anr/anr_<timestamp> 파일 생성
        // [2] dropbox 로깅 (data_app_anr)
        // [3] ApplicationErrorReport 발사
        // [4] AMS.appNotRespondingLocked() 호출 → 다이얼로그 트리거
    }
}
```

### 6. 스택 덤프 — /data/anr/ 파일 생성

```
// 덤프 대상 PID 선정:
//   firstPids = [anrPid, system_server pid, surfaceflinger pid, ...]
//   nativePids = 시스템 native 프로세스들 (zygote, audioserver, ...)
//   추가로 그 시점 메인 스레드에 active한 binder peer들

// 덤프 방식:
//   Java 프로세스 → ART의 SignalCatcher 스레드에 SIGQUIT
//     → 자바 스레드 스택을 /data/anr/anr_<timestamp> 에 append
//   Native 프로세스 → debuggerd 를 통한 native unwind

// 결과 파일 예시:
//   /data/anr/anr_2026-06-04-14-30-22-001
//   첫 줄: ----- pid 12345 at 2026-06-04 14:30:22 -----
//   섹션: main 스레드 스택, 다른 스레드 스택, 락 상태 등
```

### 7. ANR_KILL_THRESHOLD — 한 번 봐주는 회로

```java
// AMS 내부 의미 코드
// 한 프로세스가 짧은 시간 안에 여러 번 ANR을 내면 신뢰성 의심.
// 누적 ANR 카운트가 임계를 넘으면 사용자 응답을 기다리지 않고 즉시 kill.

// 또한 oom_adj 상위(시스템 중요도 낮음)이고
// 메모리 압박이 있는 경우 LMK가 ANR 상태의 앱을 우선 회수.
```

---

## 💻 실험으로 확인하기

### 실험 1: ANR 발생 시 traces 파일 채집

```bash
# 사전 준비: ANR 발동 가능한 앱(이전 챕터의 AnrLabActivity)
# 디바이스에서 ANR을 발생시킨 직후:

adb shell ls -lt /data/anr/ | head
# anr_2026-06-04-14-30-22-001  ← 가장 최근

adb pull /data/anr/anr_2026-06-04-14-30-22-001 ./anr.txt
# (Android 11+ 에서 일부 ROM 은 /data/anr 직접 접근 불가
#  → adb bugreport 사용 권장)

adb bugreport bugreport.zip
# 압축 안에 FS/data/anr/* 포함
```

### 실험 2: ANR 시점의 logcat 시그널 잡기

```bash
adb logcat -c   # 클리어
# ANR 발동
adb logcat -d | grep -A 20 "ANR in"

# 전형적 출력:
# ActivityManager: ANR in com.example.app (com.example.app/.MainActivity)
# ActivityManager: PID: 12345
# ActivityManager: Reason: Input dispatching timed out (Waited 5012ms ...)
# ActivityManager: Load: 1.84 / 1.23 / 0.71
# ActivityManager: CPU usage from 12345ms to 0ms ago:
# ActivityManager:   45% 12345/com.example.app: 30% user + 15% kernel
# ActivityManager:   12% 1234/system_server: ...
# ActivityManager: 100% TOTAL: 70% user + 30% kernel
```

### 실험 3: 메인 스레드 워치독을 직접 띄워 보기

```kotlin
// 프로덕션에서 ANR 직전 상태를 잡기 위한 패턴.
// 메인 스레드에 매 1초마다 ping을 보내고,
// 5초 안에 ack가 없으면 백그라운드 스레드가 스택을 캡쳐.
class MainThreadWatchdog(
    private val threshold: Long = 5_000L
) : Thread("MainThreadWatchdog") {
    private val mainHandler = Handler(Looper.getMainLooper())
    @Volatile private var lastTick = SystemClock.uptimeMillis()

    init { isDaemon = true }

    override fun run() {
        while (true) {
            val sent = SystemClock.uptimeMillis()
            mainHandler.post { lastTick = SystemClock.uptimeMillis() }
            sleep(1_000)
            val ago = SystemClock.uptimeMillis() - lastTick
            if (ago > threshold) {
                // 메인 스레드가 threshold 이상 ping에 응답 못함
                // = ANR 직전 상태
                dumpMainStack()
            }
        }
    }

    private fun dumpMainStack() {
        val main = Looper.getMainLooper().thread
        val stack = main.stackTrace.joinToString("\n") { "  at $it" }
        Log.w("Watchdog", "main thread stuck > ${threshold}ms\n$stack")
    }
}
```

### 실험 4: InputChannel fd 확인

```bash
# 앱의 메인 스레드가 어떤 fd를 epoll로 감시하는지 확인.
adb shell ps -A | grep com.example.app  # pid 확인
adb shell ls -l /proc/<pid>/fd | grep socket
# AnonInode와 socket fd 중 하나가 InputChannel
# (이름은 안 보이지만 system_server의 같은 inode와 짝)
```

---

## ⚡ 성능 임팩트

```
입력 디스패치 지연의 누적 비용:

[정상]
  사용자 탭 → InputDispatcher가 0~16ms 안에 앱에 전송
  앱이 다음 vsync(최대 16.6ms) 안에 처리 → finished
  엔드투엔드 지연 < 50ms

[메인 스레드가 100ms 점유]
  앱이 다음 폴링까지 100ms 지연
  finished도 100ms 지연
  엔드투엔드 지연 100~150ms → 사용자 "약간 느린" 체감

[메인 스레드가 1000ms 점유]
  엔드투엔드 지연 1초 → 사용자 "끊긴다" 체감
  여러 입력 이벤트가 큐에 적체 시작

[메인 스레드가 5000ms 점유]
  ANR_KILL_THRESHOLD 초과 → InputDispatcher::onAnrLocked
  AnrHelper 가 traces 덤프(50~200ms 추가 소요)
  ANR 다이얼로그 표시
  사용자 신뢰 추락 — 세션 종료 가능성 높음
```

```
AnrHelper 가 별도 스레드에서 처리하는 이유의 비용:
  [동기 처리 시 가상 시나리오]
  AMS의 메인 핸들러가 dumpStackTraces() 동안 점유
  → 그동안 system_server의 다른 ANR 감지가 멈춤
  → 캐스케이드 ANR (앱 A의 ANR이 앱 B의 ANR을 가림)
  → 별도 스레드로 격리하여 ~5% 시스템 안정성 비용으로 회피.
```

---

## 🤔 트레이드오프

```
단일 메인 스레드 모델:
  ✅ View 트리에 락 불필요 — 단순한 모델
  ✅ 모든 UI 코드가 동기 가정 가능
  ❌ ANR이라는 *내재적* 위험
  ❌ 작은 메인 스레드 작업도 결국 누적 효과

InputChannel 소켓 IPC:
  ✅ 시스템 ↔ 앱의 명확한 경계
  ✅ 앱 프로세스가 죽어도 시스템은 안전
  ❌ 모든 이벤트가 IPC 비용
  ❌ ANR 감지가 *socket 응답 기반* — 메인 스레드 외 원인(소켓 버퍼 가득)도 ANR로 보일 수 있음

AnrHelper 별도 스레드 격리:
  ✅ system_server 자체 안전
  ❌ ANR 발생 직후 ~50ms는 정보 수집에 사용 — 그 사이 같은 앱이 회복하면 false positive 가능
  ❌ 덤프 비용이 시스템 IO에 영향

ANR_KILL_THRESHOLD 누적 카운트:
  ✅ 반복 ANR 앱을 빠르게 정리
  ❌ 정당한 작업(콜드 시작 직후 무거운 마이그레이션)이 반복되면 부당하게 kill
  → 개발자는 "처음 한 번만 무거운 작업"을 별도 BG 스레드로 빼야 함
```

---

## 📌 핵심 정리

```
메인 스레드 = Looper.loop() = MessageQueue.next() 의 무한 루프
  nativePollOnce → epoll_wait → 메시지 + 입력 fd 동시 감시
  메시지 처리가 길어지면 다음 폴링까지 입력도 대기

InputDispatcher는 system_server 안, 앱과는 InputChannel socket
  각 connection에 anrTracker 타이머 등록
  finished 신호로 타이머 해제, 만료 시 onAnrLocked

ANR 사슬
  onAnrLocked → notifyAnr → AMS.inputDispatchingTimedOut
  → AnrHelper 전용 스레드 → dumpStackTraces / dropbox / 다이얼로그

격리 설계
  AnrHelper 별도 스레드: ANR 처리가 system_server 메인을 막지 않게
  ANR_KILL_THRESHOLD: 반복 ANR 시 사용자 응답 안 기다리고 종료

ANR을 일으키는 두 상태
  바쁨(Runnable): 무거운 메소드 진행 중
  블록(Blocked/Waiting): 락/binder/syscall 대기
  → traces에서 thread state로 구분

연결
  Ch3-01 ANR이란 무엇인가 → 임계값과 정책
  Ch3-04 traces 분석 → 이 메커니즘이 만든 결과물 읽기
  android-framework-internals → Looper/MessageQueue 토대
```

---

## 🤔 생각해볼 문제

**Q1.** `Looper.loop()` 안에서 `nativePollOnce()` 가 epoll로 감시하는 fd에는 메시지 큐의 eventfd와 입력 채널의 socket fd가 함께 들어 있다. 그런데 왜 메시지 처리 시간이 길면 입력 처리도 같이 늦어지는가? 두 fd는 독립적인데?

**Q2.** AnrHelper가 별도 스레드에서 동작하는 이유를 시스템 안정성 관점에서 설명했다. 반대로 *동기적으로 같은 스레드에서 처리한다면* 어떤 캐스케이드 장애가 생기는지 구체적인 시나리오 하나를 그려보라.

**Q3.** 어떤 ANR traces에서 메인 스레드 상태가 "Native (in libsqlite.so)"로 나타났다. 이 상태가 의미하는 바와, 같은 5초 ANR이라도 "Blocked"로 나타난 케이스와는 어떻게 진단·수정이 다른지 설명하라.

> 💡 **해설**
>
> **Q1.** 두 fd가 독립적이지만 *처리하는 스레드가 하나*이기 때문이다. epoll_wait가 wakeup되어 입력 fd에 데이터가 있다고 알려도, 그 알림을 받아 InputEventReceiver의 콜백을 호출할 수 있는 스레드는 메인 스레드 단 하나다. 메인 스레드가 직전 메시지(예: 무거운 DB 쿼리)를 처리 중이면 `dispatchMessage` 가 리턴할 때까지 다음 `next()` 호출이 안 일어나고, 따라서 epoll에서 *이미 알려진* 입력 이벤트도 디큐되지 못한다. fd 자체는 ready 상태로 대기 중이지만, 컨슈머가 없는 셈이다. 이게 단일 스레드 큐 모델의 본질이며, 입력을 별도 스레드에서 처리하지 않는 한 이 의존성은 끊을 수 없다.
>
> **Q2.** 시나리오: 앱 A가 메인 스레드에서 deadlock으로 영구 정지. system_server의 AMS 메인 핸들러가 동기로 `dumpStackTraces(A.pid, …)` 호출. 이 덤프는 A의 SignalCatcher에 SIGQUIT을 보내고 응답을 기다리는데, A의 SignalCatcher 자체가 메인 스레드의 락을 잡으려다 deadlock에 합류하면 응답이 안 옴. dump가 30초 타임아웃을 기다리는 동안 system_server의 메인 핸들러는 멈춤. 이 동안 앱 B의 입력 ANR이 발생해도 처리되지 못함. 또 같은 시간에 windowManager의 다른 정책 콜백, BroadcastQueue의 timeout 메시지도 큐에 적체. 결국 system_server 자체가 watchdog의 60초 임계를 넘기면 시스템 reboot. AnrHelper는 이 캐스케이드를 *전용 스레드 + 큐* 로 격리해 AMS 메인을 안전하게 보호한다.
>
> **Q3.** "Native (in libsqlite.so)"는 메인 스레드가 native 코드 안에 들어가 syscall 또는 native 락에서 멈춰 있다는 뜻이다. 흔히 SQLite 쿼리, 파일 IO, 또는 SQLite 내부의 fcntl 락 대기에 해당. 진단은 traces의 native frame을 unwind 해서 어느 함수까지 들어갔는지 확인 — `sqlite3_step`, `pread64`, `fdatasync` 같은 이름이 보이면 대용량 쿼리/디스크 sync 가 원인. 수정은 *해당 호출을 Dispatchers.IO 코루틴으로 오프로딩* 하거나 쿼리 자체를 인덱스/배치로 줄임. 반면 "Blocked"는 자바 monitor 락 대기 — `at sun.misc.Unsafe.park`, `waiting to lock <0x...>` 같은 라인이 보이며 락 소유자(다른 스레드)의 스택을 같은 traces에서 찾아야 한다. 수정은 락 보유 시간 단축, 락 분할, ConcurrentHashMap 같은 lock-free 자료구조로 전환. *증상은 같지만 원인층이 달라 처방도 다르다*는 점이 핵심이다.

---

<div align="center">

**[⬅️ 이전: ANR이란 무엇인가](./01-what-is-anr.md)** | **[다음: 흔한 원인 ➡️](./03-common-causes.md)**

</div>
