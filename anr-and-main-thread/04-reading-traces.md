# traces 분석 — /data/anr/traces.txt 읽기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `/data/anr/anr_*` 파일의 헤더, 스레드 블록, 락 정보를 구분해 읽을 수 있는가?
- 메인 스레드의 state(Runnable, Native, Blocked, Waiting) 가 각각 의미하는 ANR 원인은?
- `held by tid=N` 같은 락 소유자 라인을 통해 *누가 메인을 막고 있는지* 어떻게 추적하는가?
- StrictMode 위반 로그와 traces를 어떻게 교차 검증하는가?
- Play Console의 ANR 그룹화는 traces의 어떤 시그니처를 기준으로 이뤄지는가?

---

## 🔍 왜 이게 존재하는가

### 문제: ANR 상황은 *현장의 스냅샷*이 유일한 진실이다

ANR이 발생한 디바이스에서 사용자가 "Wait"을 누르고 회복되거나 "Close app"을 누르고 끝나면 *문제 상황은 사라진다*. 재현이 어렵고, 재현해도 다른 조건이면 다른 원인이 나올 수 있다. system_server는 ANR 감지 즉시 *해당 시점의 모든 스레드 스택과 락 상태를 디스크에 박아두는데*, 이게 `traces` 파일이다.

```
/data/anr/anr_2026-06-04-14-30-22-001
  - 메인 스레드 자바 스택
  - 다른 스레드 자바 스택
  - 네이티브 스택 (가능한 경우)
  - 보유 락 / 대기 락
  - thread state, scheduler priority
  - 시스템 부하 정보 (CPU usage)

이게 ANR 디버깅의 출발점이자 가장 강력한 단일 증거.
```

읽는 법을 모르면 traces는 의미 없는 텍스트 더미지만, 패턴을 알면 *5초 안에 원인의 80%*를 좁힐 수 있다.

---

## 😱 잘못된 이해

### Before: 메인 스레드 스택만 보면 된다

```
❌ 잘못된 이해
"main 스레드 스택 첫 줄이 원인"

✅ 실제:
- 메인 스레드 상태가 Blocked면 → 락 소유자 스레드를 봐야 함
- 메인 상태가 Native면 → 네이티브 스택 unwind 필요
- 메인 상태가 Runnable인데 스택 깊은 곳이 무거운 함수면
  → 그 함수의 호출 경로와 데이터 크기를 봐야 함
- 메인이 wait면 → 누가 notify를 약속했나 봐야 함
→ 메인 + 관련 스레드 + 락 그래프 까지 함께 봐야 진실.
```

### Before: `at android.os.MessageQueue.nativePollOnce` 가 보이면 정상이다

```
❌ 잘못된 이해
"nativePollOnce는 메인이 idle일 때 보이는 것 → ANR 원인 아님"

✅ 실제:
ANR 덤프 시점에 메인이 정말 idle이었다면 ANR이 안 났을 것.
nativePollOnce가 traces에 보인다는 건 *덤프 직전 이미 회복*해서
다음 메시지를 기다리는 중일 수 있다.
또는 *덤프 시점*은 idle이지만 *ANR 판정 직전*에는 무거운 작업이 있었다.

→ traces는 ANR 감지 후 ~50ms 뒤 스냅샷.
   그래서 "흔적 + 누적 정보"로 해석해야 함.
   CPU usage 섹션의 60% main 같은 정보가 보조 증거.
```

### Before: tid=1 이 항상 메인 스레드

```
❌ 잘못된 이해
"tid 1 = main"

✅ 실제:
Linux PID와 tid는 다르다.
traces에서 메인 스레드는 항상 이름 "main" 으로 찾는다.
일부 ROM 에서 tid 가 1이 아닐 수 있고
프로세스의 메인 tid는 그 프로세스의 PID와 같다(Linux 규칙).
→ 헤더에 PID가 12345면 메인 tid도 12345.
```

---

## ✨ 올바른 이해와 패턴

### After: traces 파일 구조

```
----- pid 12345 at 2026-06-04 14:30:22.001 -----     ← 헤더 1행
Cmd line: com.example.app                            ← 프로세스 명
Build fingerprint: 'google/raven/raven:14/...'       ← 디바이스 정보
ABI: 'arm64'
Build type: optimized                                ← 빌드 타입
Zygote loaded classes=N/A pre-initialized classes=0
Intern table: 12345 strong; 0 weak
JNI: CheckJNI is off; globals=1234 (plus 567 weak)
Libraries: ... (1234 entries)
Heap: 32% free, 32MB/47MB; 12345 objects             ← 힙 상태
Dumping cumulative Gc timings
Total number of allocations 1234567
Total bytes allocated 123MB
...
Suspending all threads took: 1.234ms                 ← 덤프 비용

DALVIK THREADS (45):                                 ← 스레드 수
"main" prio=5 tid=1 Blocked                          ← ★ 스레드 블록 시작
  | group="main" sCount=1 dsCount=0 flags=1 obj=0x...
  | sysTid=12345 nice=0 cgrp=top-app sched=0/0 handle=0x...
  | state=S schedstat=( 1234567 567890 1234 ) utm=12 stm=3 core=4 HZ=100
  | stack=0x7fff... stackSize=8MB
  | held mutexes=
  at com.example.db.UnsafeDb.read(UnsafeDb.kt:42)
  - waiting to lock <0x0a0b0c0d> (a java.lang.Object) held by thread 12
  at com.example.MainActivity.onCreate(MainActivity.kt:34)
  at android.app.Activity.performCreate(Activity.java:8000)
  ...
  at android.os.Looper.loop(Looper.java:201)
  at android.app.ActivityThread.main(ActivityThread.java:7000)

"DB-Writer" prio=5 tid=12 Runnable                   ← 락 소유자!
  | sysTid=12356 nice=0 ...
  at java.io.FileOutputStream.writeBytes(Native method)
  at java.io.FileOutputStream.write(FileOutputStream.java:354)
  at com.example.db.UnsafeDb.writeAll(UnsafeDb.kt:25)
  - locked <0x0a0b0c0d> (a java.lang.Object)        ← ★ 메인이 기다리는 락
  ...

(더 많은 스레드 블록)

----- end 12345 -----
```

### After: 메인 스레드 state 별 해석

```
state=Runnable
  → 자바 코드 실행 중. 스택 첫 줄이 곧 원인.
  → "어떤 메서드를 처리 중인가" 가 답.

state=Native
  → JNI / 네이티브 코드 안. 스택 첫 줄이 "native method" 로 표시.
  → 네이티브 스택을 별도로 보거나 함수 이름으로 추정.

state=Blocked
  → monitor 락 대기. "waiting to lock <0x...>" 라인 동반.
  → 락 소유자(held by thread X)를 찾아 그쪽 스택 분석.

state=Waiting / TimedWaiting
  → Object.wait() / park / sleep 중. "waiting on <0x...>" 라인 동반.
  → 누가 notify/unpark 해야 하는지가 답.

state=Suspended
  → 디버거 또는 GC suspend. ANR 분석에서는 흔치 않음.
```

### After: 락 그래프 추적

```
패턴: "waiting to lock <0xABC> (...) held by thread N"
  → 그 traces 안에서 "tid=N" 스레드 블록을 찾는다.
  → 그 스레드가 "locked <0xABC>" 라인을 갖고 있어야 함.
  → 그 스레드 스택의 첫 줄이 "락을 놓지 못하는 이유".

추가 패턴: 그 스레드도 Blocked 라면
  → 또 다른 락을 기다림 → 또 추적 → ...
  → 순환이면 deadlock.
```

---

## 🔬 내부 동작 원리

### 1. traces 덤프 트리거

```java
// frameworks/base/services/core/java/com/android/server/am/AnrHelper.java
private void processAnrRecords() {
    // [1] firstPids: anr 프로세스 + system_server + surfaceflinger + ...
    // [2] nativePids: zygote, audioserver, ...
    File tracesFile = StackTracesDumpHelper.dumpStackTraces(
        firstPids, ...);
    // tracesFile = /data/anr/anr_<timestamp>
}
```

### 2. ART의 SignalCatcher가 자바 스택 수집

```cpp
// art/runtime/signal_catcher.cc (의미 단순화)
void SignalCatcher::HandleSigQuit() {
    Runtime* runtime = Runtime::Current();
    std::ostringstream os;
    DumpStackTraces(os);
    // 결과를 ANR_TRACE_FILE 에 append
    WriteToFile(os.str());
}

void DumpStackTraces(std::ostream& os) {
    // 모든 자바 스레드 일시 정지
    ScopedSuspendAll ssa("Stack dump");
    runtime->GetThreadList()->ForEach([&](Thread* t) {
        DumpThread(os, t);   // 헤더 + 스택 + 락 정보
    });
}
```

### 3. 락 정보의 표시

```
ART는 두 가지 락을 추적:
  (a) monitor 락 (synchronized) — locked <0xADDR> / waiting to lock <0xADDR>
  (b) park 기반 락 (java.util.concurrent.locks) — sun.misc.Unsafe.park 스택

monitor 락은 ART의 fat lock 마킹 + 소유자 thin lock 헤더로 추적.
park는 LockSupport 의 parkBlocker 객체로 추적 가능.
```

### 4. CPU usage 섹션

```
ActivityManager: CPU usage from 12345ms to 0ms ago:
  62% 12345/com.example.app: 50% user + 12% kernel
  21% 1234/system_server: ...
  11% 5678/com.android.systemui: ...
 100% TOTAL: 75% user + 25% kernel

해석:
  앱 프로세스가 62% CPU → 메인 스레드가 *바쁘게* 일하고 있었다는 신호
  10% 미만 → 메인이 *기다리고* 있었다는 신호 (락/네트워크/syscall)
  → state와 교차하면 더 정확한 분류
```

### 5. CheckJNI / GC 정보

```
Heap: 32% free, 32MB/47MB; 12345 objects

특이값:
  Heap > 90% used → GC 압박 누적 → STW로 jank/ANR 가능
  Total bytes allocated 비대 → 할당 폭주
  Heap fragmentation 정보 → 큰 객체 할당 실패 가능

JNI 정보:
  globals/weak 갯수가 폭주 → JNI 누수 의심
  CheckJNI on → 디버그 빌드에서 ANR 가능성 (실프로덕션과 다름)
```

---

## 💻 실험으로 확인하기

### 실험 1: 실제 traces 예시 — 락 경합

```
"main" prio=5 tid=1 Blocked
  | sysTid=12345 nice=0 cgrp=top-app sched=0/0
  | state=S schedstat=( ... ) utm=12 stm=3 core=4
  at com.example.db.Cache.read(Cache.kt:42)
  - waiting to lock <0x12345678> (a java.lang.Object) held by thread 12
  at com.example.MainViewModel.load(MainViewModel.kt:55)
  at com.example.MainActivity.onCreate(MainActivity.kt:33)
  at android.app.Activity.performCreate(Activity.java:8000)
  at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:3500)
  ...
  at android.os.Looper.loop(Looper.java:201)
  at android.app.ActivityThread.main(ActivityThread.java:7000)

"pool-1-thread-2" prio=5 tid=12 Runnable
  | sysTid=12356 nice=0 cgrp=background sched=0/0
  | state=R schedstat=( ... )
  at libcore.io.Linux.fdatasync(Native method)
  at libcore.io.ForwardingOs.fdatasync(ForwardingOs.java:175)
  at java.io.FileOutputStream.flushAndSync(FileOutputStream.java:447)
  at com.example.db.Cache.writeAll(Cache.kt:25)
  - locked <0x12345678> (a java.lang.Object)
  at com.example.WriteWorker.run(WriteWorker.kt:18)
  at java.lang.Thread.run(Thread.java:1012)
```

```
분석:
  메인 — Cache.read에서 락 대기. 락 주소 0x12345678, 소유자 tid=12.
  tid=12 — Cache.writeAll에서 같은 락 보유, 현재 fdatasync 중.
  → 락 보유자가 디스크 sync로 8초 점유 → 메인 5초 ANR.

처방:
  (a) writeAll의 fdatasync를 락 밖에서 (락 내부는 인덱스 업데이트만)
  (b) WriteAheadLog 패턴 — log append는 락 없이, 일관성은 별도
  (c) 데이터 자료구조를 ConcurrentHashMap 으로 — read는 락 없이
```

### 실험 2: 메인 스레드 Native — JNI 블록

```
"main" prio=5 tid=1 Native
  | sysTid=12345 nice=0 cgrp=top-app
  | state=S
  | held mutexes=
  #00 pc 0000000000054321  /apex/com.android.runtime/lib64/bionic/libc.so (__epoll_pwait+8)
  #01 pc 000000000012345a  /system/lib64/libsqlite.so (sqliteSyncStep+...)
  #02 pc ...
  at libcore.io.Linux.fcntlInt(Native method)
  at com.example.db.NativeDb.query(NativeDb.kt:88)
  at com.example.MainActivity.onCreate(MainActivity.kt:30)
  ...

분석:
  state=Native + 네이티브 스택에 sqlite, epoll 보임
  → 메인에서 SQLite native 쿼리 또는 fcntl 락 대기

처방:
  withContext(Dispatchers.IO) { db.query(...) }
  또는 Room의 suspend DAO
```

### 실험 3: 메인 스레드 Waiting — wait/notify 의존

```
"main" prio=5 tid=1 Waiting
  | sysTid=12345
  at java.lang.Object.wait(Native method)
  - waiting on <0xABCDEF01> (a com.example.BootstrapLatch)
  at java.lang.Object.wait(Object.java:386)
  at com.example.BootstrapLatch.await(BootstrapLatch.kt:25)
  at com.example.MainActivity.onCreate(MainActivity.kt:18)
  ...

"BootstrapInitializer" prio=5 tid=18 Runnable
  | state=R
  at java.net.SocketInputStream.socketRead0(Native method)
  ...
  at com.example.BootstrapClient.fetch(BootstrapClient.kt:42)
  at com.example.BootstrapInitializer.run(BootstrapInitializer.kt:30)

분석:
  메인이 BootstrapLatch에 wait
  Initializer 스레드는 네트워크 소켓 read 중
  → 메인이 "초기화 완료"를 기다리고 있지만 네트워크가 지연

처방:
  메인에서 await 하지 말고 콜백/Flow로 비동기 통지
  또는 await에 timeout — wait(2_000)
```

### 실험 4: StrictMode 위반 로그와 교차

```bash
# 같은 ANR 시점의 logcat에서 StrictMode 검색
adb logcat -d | grep -i strictmode

# 예시 출력:
# StrictMode: StrictMode policy violation; ~duration=320 ms:
#   android.os.strictmode.DiskReadViolation
#     at libcore.io.BlockGuardOs.access(BlockGuardOs.java:74)
#     at java.io.UnixFileSystem.checkAccess(UnixFileSystem.java:251)
#     at java.io.File.exists(File.java:813)
#     at com.example.MainActivity.onCreate(MainActivity.kt:42)

# 분석:
# ANR 발생 직전 ~320ms 디스크 read 위반이 같은 스레드에서 발생
# → 누적 디스크 read가 ANR 원인 확정
# 처방: 해당 라인의 File.exists() 호출을 IO 코루틴으로
```

### 실험 5: 디바이스에서 traces 가져오기

```bash
# Android 11+ 에서는 권한 제약. bugreport 사용 권장.
adb bugreport bugreport.zip
unzip bugreport.zip -d bugreport
ls bugreport/FS/data/anr/
# anr_2026-06-04-...

# Play Console "Android vitals → ANR" 에서
# Stack trace 다운로드 가능 (그룹화된 시그니처별)
```

---

## ⚡ 성능 임팩트

```
traces 덤프 자체의 비용:
  Suspending all threads: 1~10ms
  스레드별 스택 unwind: ~5ms × 스레드 수
  파일 쓰기: 10~100ms (디스크 의존)
  → ANR 이후 ~50~300ms 추가 메인 차단 (이미 ANR 상태라 추가 영향은 적음)

traces 정보의 분석 ROI:
  메인 스레드 state 보기 — 5초
  스택 첫 5줄 보기 — 30초
  락 그래프 추적 — 2분
  CPU usage 교차 — 1분
  → 총 ~5분 안에 80% 원인 좁히기 가능

Play Console ANR 그룹화:
  주로 메인 스레드 스택의 상위 N 프레임 시그니처
  → 같은 시그니처는 같은 ANR로 묶임
  → 같은 함수에서 발생한 다양한 원인이 한 그룹에 섞일 수 있음
  → 그룹 안에서 traces 표본을 여러 개 봐야 분기 식별
```

---

## 🤔 트레이드오프

```
traces 덤프의 한계:
  ✅ 시점의 정확한 스레드 상태
  ❌ ANR *원인이 된 무거운 작업*은 이미 끝났을 수 있음
     (덤프 시점에는 다음 메시지를 기다리는 중)
  ❌ 네이티브 스택이 stripped binary 면 의미 없는 주소만
  → 추가 도구: Perfetto 트레이스로 *시간 흐름* 보완

Play Console traces:
  ✅ 프로덕션 디바이스 다양성
  ❌ 시그니처 기반 그룹화의 노이즈
  ❌ 디바이스/OS 버전별 흐름 차이가 가려질 수 있음
  → 디바이스/지역/OS 필터로 분기 보기

StrictMode penaltyDeath:
  ✅ 개발 단계에서 즉시 발견
  ❌ 너무 엄격하면 정당한 코드도 죽임
  ❌ 일부 SDK가 ContentProvider 안에서 디스크 read 함
  → debug 빌드에서만 + 정당한 케이스는 setThreadPolicyOverrides
```

---

## 📌 핵심 정리

```
traces 파일 구조
  헤더(pid, 시간, 디바이스) → 힙·JNI 요약 → 스레드 블록(들)
  각 스레드: 이름, prio, tid, state, schedstat, 스택, 락
  맨 끝 ----- end PID -----

메인 스레드 state 별 해석
  Runnable  → 스택 첫 줄이 곧 원인
  Native    → 네이티브 스택 unwind 필요
  Blocked   → "waiting to lock <ADDR> held by tid=N" 로 락 소유자 추적
  Waiting   → wait/park, 누가 notify 해야 하는지 추적

락 그래프
  Blocked → 소유자 tid → 그 스레드의 스택과 보유 락
  순환이면 deadlock, 일방향이면 락 보유 시간 단축이 처방

CPU usage 보조 증거
  앱이 >50% → 메인 바쁨 (계산/Runnable 분류)
  앱이 <10% → 메인 기다림 (락/syscall 분류)

StrictMode 교차
  ANR 직전 시점의 위반 로그 → 누적 디스크 read 같은 *덤프에 잘 안 보이는* 원인 식별

도구
  adb bugreport / Play Console ANR 상세
  Perfetto로 시간 축 보완
  simpleperf로 native 핫스팟

연결
  Ch3-02 ANR 메커니즘 → traces 가 만들어지는 경로
  Ch3-03 흔한 원인 → traces 패턴을 원인 분류와 매핑
  Ch3-05 해결 패턴 → 진단 결과를 코드 변경으로 연결
```

---

## 🤔 생각해볼 문제

**Q1.** 어떤 traces에서 메인 스레드 state가 Runnable이고 스택 첫 줄이 `android.os.MessageQueue.nativePollOnce(Native method)` 다. 동시에 CPU usage는 앱 프로세스 8%. 어떻게 해석해야 하며, 추가로 무엇을 봐야 하는가?

**Q2.** 한 traces에 두 스레드가 서로의 락을 기다리는 4-단계 deadlock이 보인다(T1→T2→T3→T1). 그러나 메인 스레드는 이 사이클에 *직접* 포함되지 않고, 단순히 T1이 holding한 다른 락을 기다린다. 이 경우 ANR 원인을 어떻게 설명하고 처방의 우선순위를 어떻게 정해야 하는가?

**Q3.** Play Console에서 같은 시그니처(예: `MainActivity.onCreate → DataStore.getValue`)로 묶인 ANR 그룹 안에 traces 표본 50개가 있다. 그 안에서 *실제로는 다른 원인*들이 섞여 있을 수 있는데, 어떤 추가 정보를 보면 분기를 식별할 수 있을까?

> 💡 **해설**
>
> **Q1.** 표면적으로는 *덤프 시점*에 메인이 idle이고 메시지를 기다리는 것처럼 보인다. 그러나 ANR이 났으니 *직전*에는 메인이 무엇인가로 5초를 점유했어야 한다. 가능성: (a) ANR 판정 직후 메인이 잠깐 회복해 nativePollOnce에 진입한 상태에서 덤프됨 — 흔한 false hit. (b) ANR의 원인이 *메인 외 컴포넌트의 응답 지연* — 예를 들어 InputDispatcher와의 소켓 통신 자체가 지연되었거나, 다른 high-priority 워커 스레드의 GC STW로 잠시 멈춤. 추가로 봐야 할 것: (1) CPU usage 섹션 — 8%면 메인이 거의 일 안 함. 시스템 전체가 idle인지, 다른 프로세스가 100% 였는지(예: system_server 자체 부하). (2) 같은 시점 logcat의 `am_anr` 로그에 `Wait queue head age` 같은 InputDispatcher 측 정보가 있을 수 있음. (3) Perfetto trace가 함께 있다면 메인 스레드의 *직전 5초* 활동을 추적. (4) 힙 정보 — GC 압박이 있었다면 STW로 nativePollOnce 진입이 지연되었을 수 있음. 결론: traces 한 장이 모든 답을 주지는 않으며, 시간 축 데이터(Perfetto)와 결합이 필요한 신호다.
>
> **Q2.** 메인이 직접 사이클에 없더라도 *T1이 영원히 풀리지 않음*이 메인의 ANR을 만들 수 있다. T1은 T2를 기다리고 T2는 T3, T3는 T1을 기다리는 무한 deadlock 상태고, 그 중 T1이 보유한 락 L을 메인이 기다리면 메인은 영원히 깨어나지 못한다. 처방 우선순위: (1) 첫째 — deadlock 사이클 자체를 끊는다. T1, T2, T3의 락 획득 순서를 통일하거나, 락 하나를 timeout 있는 tryLock으로 교체. 이게 해결되면 메인의 ANR도 자동 해결. (2) 둘째 — 메인이 T1의 락 L을 *반드시 잡아야 하는지* 재검토. 메인 스레드가 워커 락을 잡는 것 자체가 설계 안티패턴. L을 잡지 않아도 되도록 데이터 흐름을 재설계(snapshot/copy-on-write, immutable). (3) 셋째 — 발견 보조: ThreadMXBean의 findDeadlockedThreads로 prod에서 deadlock을 주기 감지하고 텔레메트리로 보고. 메인의 ANR은 *증상*이고 근본은 워커 deadlock이라는 점이 핵심 — 메인 쪽 코드만 고치면 deadlock은 그대로 남고 다음에 다른 모양으로 나타난다.
>
> **Q3.** 같은 시그니처로 묶여 있어도 분기 가능한 신호들이 있다. (1) 디바이스 모델 — 저가/고가 분포가 갈리면 IO 속도가 원인 분기. (2) Android 버전 — DataStore의 *특정 버전* 버그(예: 12.x의 동기 호출 회귀)는 OS 버전별로 다름. (3) 앱 상태 — 콜드 시작 직후인지(첫 DataStore 로드), 핫 상태인지. ANR 발생 시 `Activity Resumed since: X ms` 같은 메타가 있으면 비교. (4) 다른 스레드 활동 — 같은 시그니처라도 다른 워커가 무엇을 하고 있었는지로 *경합 vs 순수 IO* 분기. (5) 힙 사용률 — GC 압박 분기. (6) 메모리 압박 신호 — `oom_adj`, `Available memory` 가 traces에 있으면 LMK 직전 상태인지 식별. (7) 실 사용자 행동 — Play Console의 "user actions before ANR" 정보(있을 때). 분석 방법: 50 표본을 디바이스 × OS 매트릭스로 분포 표를 만들어 outlier 클러스터를 찾고, 클러스터별로 traces 1~2건씩 깊이 분석. 단일 시그니처를 단일 원인이라 가정하지 않는 것이 핵심.

---

<div align="center">

**[⬅️ 이전: 흔한 원인](./03-common-causes.md)** | **[다음: 해결 패턴 ➡️](./05-fixing-patterns.md)**

</div>
