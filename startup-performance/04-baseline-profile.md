# Baseline Profile — 시작 핫 메서드 AOT 컴파일

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Baseline Profile 이 "어디서" 효과를 만드는가? 시작 단계 8개 중 어느 단계가 줄어드는가?
- ART 의 JIT / AOT / profile-guided 컴파일과 Baseline Profile 의 관계는?
- 같은 코드인데 Baseline Profile 만 추가했을 때 평균 -20~30% 가 나오는 메커니즘은?
- 어떻게 생성하고 어떻게 효과를 측정하는가? 측정값이 의심스러울 때 어떻게 검증하는가?
- "릴리스에 Baseline Profile 만 넣으면 끝" 으로 충분한가? 아니면 유지 관리가 필요한가?

---

## 🔍 왜 이게 존재하는가

### 문제: 첫 실행에서 ART 가 시작 코드를 거의 인터프리트한다

```
첫 실행 (Baseline Profile 없음):
  ART 의 컴파일 단계:
    인터프리터       → 시작
    JIT             → 핫 메서드 탐지 후 컴파일
    AOT             → 백그라운드에서 점진적 컴파일

  시작 경로의 메서드들은 "처음" 실행되므로
  JIT 가 핫이라고 판단하기 전 / 컴파일하는 동안
  → 대부분 인터프리터로 실행됨
  → 인터프리터는 AOT 대비 4~10배 느림
  → 시작 비용이 본질적으로 비싸짐

이후 실행:
  ART 가 "이전 실행에서 어떤 메서드가 핫이었는지" 프로파일 저장
  유휴 / 충전 중 dex2oat 가 백그라운드로 AOT 컴파일
  → 5~10번 실행 후엔 시작이 점점 빨라짐
  → 하지만 "첫 N회" 가 느리다

문제:
  사용자의 첫인상은 첫 실행 — 이걸 빠르게 해야 함
  → Baseline Profile = "첫 실행부터" 시작 핫 메서드를 AOT 로 만들어 두기
```

```
요약:
  ART JIT/AOT 의 본질적 학습 곡선이 첫 N회 시작 비용으로 환산됨
  → Baseline Profile 은 이 곡선의 시작점을 끌어올리는 사전 학습
```

---

## 😱 잘못된 이해

### Before: "Baseline Profile = AOT 컴파일을 켜는 옵션"

```
❌ "Baseline Profile 을 넣으면 앱 전체가 AOT 가 됩니다"

✅ 실제:
   Baseline Profile 은 "이 메서드들을 시작 시점에 미리 AOT 로 만들어 둬" 라는
   목록일 뿐.
   - 모든 메서드를 컴파일하지 않음
   - 시작 + 첫 화면 경로의 핫 메서드만 (보통 수천 개)
   - 그 외 메서드는 여전히 JIT / 인터프리터로 시작
```

### Before: "한 번 생성하면 끝, 자동으로 업데이트됨"

```
❌ "Baseline Profile 자동 생성 시스템이 알아서 유지"

✅ 실제:
   Baseline Profile 은 *생성된 시점* 의 코드 흐름을 캡처
   기능이 추가되거나 시작 경로가 바뀌면 stale 해질 수 있음
   → 주기적 재생성 권장 (예: 마이너 릴리스마다)
   → 또는 CI 에 baseline profile generation 단계 포함
```

### Before: "효과는 Macrobenchmark 가 알아서 보장"

```
❌ "Macrobenchmark 가 효과 측정해주니까 믿으면 됨"

✅ 실제:
   - profileinstaller 가 실제로 설치되었는지 확인 필요
   - 디바이스가 Baseline Profile 을 적용한 후 측정인지 확인
   - 일부 디바이스에선 Cloud Profile (Play 의 집계 프로파일) 과 섞일 수 있음
   - 측정 워밍업과 환경 통제가 안 되면 -5% / -30% 사이 편차
```

---

## ✨ 올바른 이해와 패턴

### After: Baseline Profile 의 작동 흐름

```
[1] 개발 시 — 프로파일 생성
    BaselineProfileRule 로 "시작 후 첫 화면까지" 한 번 실행
    → ART 가 그동안 어떤 메서드가 호출되었는지 캡처
    → baseline-prof.txt 파일 생성

[2] APK 빌드 시 — 프로파일 포함
    AGP 가 baseline-prof.txt 를 APK 의 assets/dexopt/ 에 포함

[3] 설치 시 — profileinstaller 가 적용
    androidx.profileinstaller 라이브러리가 시작 시 ART 에 프로파일 전달
    ART 가 다음 idle 시점에 dex2oat 로 해당 메서드들 AOT 컴파일

[4] 두 번째 실행부터 효과 (또는 백그라운드 컴파일 후)
    시작 경로 메서드가 이미 AOT 코드 → 인터프리터/JIT 비용 사라짐
    → 평균 -20~30% TTID
```

### After: 가장 간단한 생성 — BaselineProfileRule

```kotlin
// baselineprofile 모듈 (분리된 :baselineprofile 모듈)
@RunWith(AndroidJUnit4::class)
@LargeTest
class StartupBaselineProfileGenerator {
    @get:Rule
    val rule = BaselineProfileRule()

    @Test
    fun generate() = rule.collect(
        packageName = "com.example.app",
        includeInStartupProfile = true
    ) {
        pressHome()
        startActivityAndWait()
        // 첫 화면에서 critical UX 동작도 한 번씩
        device.findObject(By.text("Search")).click()
        device.wait(Until.hasObject(By.res("results")), 3000)
    }
}
```

```kotlin
// app/build.gradle.kts
plugins {
    id("androidx.baselineprofile")
}

baselineProfile {
    saveInSrc = true              // src/release/generated/baselineProfiles/ 에 저장
    automaticGenerationDuringBuild = false
}

dependencies {
    implementation("androidx.profileinstaller:profileinstaller:1.4.0")
    "baselineProfile"(project(":baselineprofile"))
}
```

```bash
# 생성 명령
./gradlew :app:generateReleaseBaselineProfile
# → baseline-prof.txt 파일이 생성되어 src 에 저장
# → 다음 릴리스 빌드부터 자동 포함
```

### After: 효과 측정 패턴

```kotlin
@RunWith(AndroidJUnit4::class)
class StartupBaselineEffectBenchmark {
    @get:Rule val rule = MacrobenchmarkRule()

    @Test fun noProfile()      = run(CompilationMode.None())
    @Test fun withBaseline()   = run(CompilationMode.Partial(
        baselineProfileMode = BaselineProfileMode.Require))
    @Test fun fullyAot()       = run(CompilationMode.Full())

    private fun run(mode: CompilationMode) = rule.measureRepeated(
        packageName = PKG,
        metrics = listOf(StartupTimingMetric()),
        compilationMode = mode,
        iterations = 15,
        startupMode = StartupMode.COLD
    ) {
        pressHome()
        startActivityAndWait()
    }
}

// 결과 예 (Pixel 6):
//   None         P50 1450ms  P90 1620ms
//   Partial+BP   P50 1050ms  P90 1190ms     -28% / -27%
//   Full         P50  980ms  P90 1100ms     -32% / -32%
//
// → Full(전체 AOT) 대비 Baseline Profile 은 거의 비슷한 효과
// → APK 크기 / 설치 시간 / 메모리 면에서 Baseline Profile 이 훨씬 효율적
```

---

## 🔬 내부 동작 원리

### 1. ART 의 3단계 컴파일 결정

```
ART 의 메서드 호출 흐름:
  메서드 호출
    → 컴파일된 코드(.oat) 있나?
        YES → 직접 실행 (네이티브 코드)
        NO  → 인터프리터 진입
              → 호출 카운터 증가
              → 임계값 초과 시 JIT 컴파일 큐에 추가
              → 다음 호출부터 컴파일된 코드 사용

  프로파일 수집:
    ART 는 "어떤 메서드가 호출됐는지" 를 .prof 파일에 누적
    → /data/misc/profiles/cur/.../ 경로
    → 충전 중 / 유휴 시 dex2oat 가 이 프로파일 기반으로 AOT 컴파일

Baseline Profile 의 자리:
  설치 직후 .prof 의 "사전 채워진" 부분으로 들어감
  → profileinstaller 가 이 작업 담당
  → ART 는 "이 메서드들도 AOT 컴파일하라" 는 힌트로 받아들임
```

> ART 의 컴파일 결정 흐름, dex2oat, profile-guided optimization 의
> 자세한 메커니즘은 `android-runtime-deep-dive` 참고.

### 2. profileinstaller 가 하는 일

```kotlin
// androidx.profileinstaller 의 개념적 흐름
// 앱 시작 시 한 번 실행됨 (App Startup Initializer 로 등록)

class ProfileInstaller {
    fun writeProfile(context: Context) {
        // 1. APK 의 assets/dexopt/baseline.prof 읽기
        val baseline = readAssetFile("dexopt/baseline.prof")
        // 2. ART 의 프로파일 디렉토리에 병합
        //    /data/misc/profiles/cur/0/<pkg>/primary.prof
        val target = profileFile(context)
        mergeProfile(target, baseline)
        // 3. ART 의 background dexopt 가 다음 사이클에서 컴파일
    }
}
```

```
적용 타이밍:
  설치 직후 첫 실행 — 프로파일 병합만 일어남 (AOT 컴파일 아직 안 됨)
  ART 가 idle 시 백그라운드 dex2oat 실행
  → 보통 1~2회 실행 후 또는 첫 충전 시 적용 완료
  → 따라서 "첫 실행"은 효과가 적고 두 번째부터 본격적
```

```kotlin
// 즉시 적용을 강제할 수도 있음 (Macrobenchmark 가 내부적으로 함)
adb shell cmd package compile -f -m speed-profile com.example.app
// → 이미 수집된 프로파일로 즉시 dex2oat 실행
// → Baseline Profile 효과를 첫 실행부터 측정 가능
```

### 3. Baseline Profile 의 포맷

```
baseline-prof.txt (사람이 읽을 수 있는 형식):

HSPLcom/example/app/MainActivity;-><init>()V
HSPLcom/example/app/MainActivity;->onCreate(Landroid/os/Bundle;)V
HPLcom/example/app/data/Repo;->loadFeed()Ljava/util/List;
PLcom/example/app/ui/HomeViewModel;->fetch()V
...

각 줄 의미:
  H = Hot (자주 호출)
  S = Startup (시작 경로)
  P = Post-startup (시작 후 자주 호출)
  L<class>;-><method><signature>

→ AGP 가 빌드 시 이걸 binary .prof 로 변환해 APK 에 포함
```

```
범위 결정의 핵심:
  시작 경로 (HS) 만으로도 보통 평균 -20%
  자주 쓰는 첫 화면 동작까지 포함 (HP) 시 +5~10% 추가
  너무 광범위하게 (앱 전체 메서드) → 효과 미미, APK 커짐, 컴파일 시간 늘어남
```

### 4. Profile-guided 컴파일과의 결합

```
첫 실행:
  Baseline Profile 의 메서드들은 AOT (빠름)
  나머지 메서드는 인터프리터 / JIT

실행을 거듭하면서:
  ART 가 추가로 핫이라고 판단한 메서드를 .prof 에 누적
  Baseline Profile 의 메서드들 + 사용자별 핫 메서드
  → 점점 더 많은 메서드가 AOT 가 됨

상호 보완:
  Baseline Profile = 개발자가 "이건 무조건 빨라야 함" 이라고 지정
  Cloud Profile (Play 의 집계) = 사용자 분포에서 핫인 메서드
  사용자 개별 Profile = 그 사용자의 실제 핫 메서드
  세 가지가 OR 로 합쳐져 결과적인 AOT 후보가 됨
```

> Profile-guided 컴파일과 Cloud Profile 의 결합 방식은
> `android-runtime-deep-dive` 의 dex2oat 챕터 참고.

### 5. Baseline Profile 이 "어디서" 효과를 내는가

```
시작 단계 8개 중 BP 효과 분포:
  [A] Zygote fork              영향 없음 (OS 비용)
  [B] class preload            약간 (로드 후 즉시 실행되는 메서드들)
  [C] ActivityThread.main      거의 없음 (이미 AOT)
  [D] bindApplication/CP       중간 (Initializer 들 AOT)
  [E] Application.onCreate     큼 (DI / 로깅 / Analytics init 코드)
  [F] 첫 Activity onCreate     큼 (inflate / Activity 메서드)
  [G] 첫 measure/layout/draw   큼 (View 계층 메서드)
  [H] RenderThread / GPU       영향 없음 (네이티브)

  → 의미있는 효과는 [D]~[G]
  → 평균 -20~30% TTID 가 여기서 나옴
```

---

## 💻 실험으로 확인하기

### 실험 1: 생성

```bash
# baselineprofile 모듈 생성 (Android Studio: New Module → Baseline Profile Generator)
./gradlew :app:generateReleaseBaselineProfile

# 생성 결과 확인
cat app/src/release/generated/baselineProfiles/baseline-prof.txt | head -20
# HSPLcom/example/app/MainActivity;-><init>()V
# HSPLandroidx/startup/InitializationProvider;-><init>()V
# ...

# 라인 수 (보통 2000~5000개)
wc -l app/src/release/generated/baselineProfiles/baseline-prof.txt
```

### 실험 2: A/B 비교

```kotlin
@RunWith(AndroidJUnit4::class)
class StartupAB {
    @get:Rule val rule = MacrobenchmarkRule()

    @Test
    fun coldNone() = run(CompilationMode.None())

    @Test
    fun coldWithBP() = run(CompilationMode.Partial(
        baselineProfileMode = BaselineProfileMode.Require,
        warmupIterations = 3
    ))

    private fun run(mode: CompilationMode) = rule.measureRepeated(
        packageName = PKG,
        metrics = listOf(
            StartupTimingMetric(),
            TraceSectionMetric("Application.onCreate"),
            TraceSectionMetric("performTraversals")
        ),
        compilationMode = mode,
        iterations = 15,
        startupMode = StartupMode.COLD
    ) {
        pressHome()
        startActivityAndWait()
    }
}
```

```
출력 예 (실측 비교):
  coldNone:
    startupMs            P50 1450  P90 1620
    Application.onCreate P50  410  P90  470
    performTraversals    P50  220  P90  280

  coldWithBP:
    startupMs            P50 1050  P90 1190     -28% / -27%
    Application.onCreate P50  290  P90  340     -29% / -28%
    performTraversals    P50  150  P90  190     -32% / -32%

→ Application.onCreate 와 첫 measure/layout/draw 가 가장 큰 효과
→ 단계별 분해가 "BP 가 어디서 일하는지" 시각화
```

### 실험 3: 프로파일 적용 확인

```bash
# 디바이스에서 프로파일 상태 확인
adb shell cmd package dump-profiles com.example.app
adb shell ls -la /data/misc/profiles/cur/0/com.example.app/

# 강제 컴파일 (Macrobenchmark 내부 동작과 동일)
adb shell cmd package compile -f -m speed-profile com.example.app
# → 다음 시작부터 BP 효과 완전 반영

# 리셋 (BP 효과 없는 상태 시뮬레이션)
adb shell cmd package compile --reset com.example.app
```

### 실험 4: 잘못 만든 BP 의 함정

```kotlin
@Test
fun badGenerator() = rule.collect(packageName = PKG) {
    startActivityAndWait()
    // ❌ 첫 화면 진입 직후 끝 — 그 후 흐름은 캡처 안 됨
    // → 첫 화면 진입 후 사용자가 즉시 하는 동작이 BP 에서 빠짐
    // → "TTID 는 빨라졌는데 첫 탭이 여전히 느림" 결과
}

@Test
fun goodGenerator() = rule.collect(
    packageName = PKG,
    includeInStartupProfile = true
) {
    startActivityAndWait()
    // ✅ 첫 화면 핵심 동작 한 번씩
    device.findObject(By.text("Search")).click()
    device.wait(Until.hasObject(By.res("results")), 3000)
    device.findObject(By.text("Profile")).click()
    device.wait(Until.hasObject(By.res("profile_view")), 3000)
}
```

---

## ⚡ 성능 임팩트

```
Pixel 6 / 가상 중간 규모 앱:

CompilationMode 비교 (StartupMode.COLD):
                  P50      P90     APK 크기  설치 시간
  None         1450ms   1620ms     12.4MB     2.3s
  Partial+BP   1050ms   1190ms     12.6MB     2.4s   (+0.2MB / +0.1s)
  Full         980ms    1100ms     12.4MB     5.8s   (+3.5s 설치)

요약:
  Baseline Profile:
    -28% TTID 평균
    설치 비용 거의 없음
    APK 크기 0.2MB 추가 (baseline-prof.txt)
    Full AOT 대비 거의 같은 시작 성능 + 훨씬 작은 비용

저가형 디바이스에서 효과가 더 큼:
  Pixel 4a 가상치: -35~40% TTID
  → CPU 가 느릴수록 인터프리터 비용이 더 크기 때문

첫 화면 인터랙션도 빨라짐:
  첫 탭 응답: 280ms → 180ms     -36%
  (BP 에 첫 화면 동작 포함했을 경우)
```

---

## 🤔 트레이드오프

```
Baseline Profile 도입:
  ✅ 평균 -20~30% TTID, 거의 공짜
  ✅ APK 크기 영향 미미 (~0.2MB)
  ✅ Full AOT 대비 설치 시간 합리적
  ❌ 생성 / 갱신 파이프라인 필요
  ❌ 잘못 만든 BP 는 효과가 없거나 미미

Stale BP 의 위험:
  ❌ 기능 추가 후 BP 갱신 없으면 새 메서드는 여전히 인터프리터
  ❌ 시작 경로 자체가 바뀌면 (예: A/B 테스트 분기) BP 가 엉뚱한 곳을 컴파일
  → 정기 갱신 (마이너 릴리스마다 / CI 자동화) 필수

광범위 BP 의 위험:
  ❌ 모든 메서드를 BP 에 넣으면 사실상 Full AOT
  ❌ 설치 시간, RAM, 메모리 매핑 비용 증가
  → 시작 + 첫 화면 critical path 만으로 충분

Profile installer 적용 타이밍:
  ❌ 첫 실행에는 효과 없음 (백그라운드 컴파일 후 적용)
  → 사용자 첫인상은 BP 없이 시작
  → Play 의 Cloud Profile 이 이를 보완
```

---

## 📌 핵심 정리

```
Baseline Profile 의 본질
  "시작 경로의 핫 메서드 목록" 을 APK 에 동봉
  설치 후 ART 가 사전 AOT 컴파일
  첫 실행부터 시작 코드가 네이티브 속도

작동 흐름
  [생성] BaselineProfileRule 로 시작+첫 화면 시나리오 실행 → baseline-prof.txt
  [빌드] AGP 가 APK assets/dexopt/baseline.prof 로 포함
  [설치] profileinstaller 가 ART 프로파일에 병합
  [컴파일] ART 백그라운드 dex2oat 가 AOT 변환
  [실행] 시작 메서드 호출 시 AOT 코드 실행 (인터프리터 / JIT 우회)

ART 와의 관계
  Baseline Profile = 사전 채워진 .prof
  실행 누적 .prof = 사용자별 핫 메서드
  Cloud Profile = Play 의 집계 프로파일
  → 셋이 OR 로 합쳐져 결과 AOT 후보

효과의 자리
  [D] bindApplication / ContentProvider init
  [E] Application.onCreate
  [F] 첫 Activity onCreate / inflate
  [G] 첫 measure / layout / draw
  → 평균 -20~30% TTID

생성 잘하기
  시작 후 첫 화면의 핵심 동작 한두 가지 포함
  너무 광범위하지 않게 (시작 + 첫 화면 = 충분)
  CI 자동화로 정기 갱신 (stale 방지)

측정
  Macrobenchmark CompilationMode.Partial(baselineProfileMode = Require)
  None / Partial+BP / Full 세 모드 비교
  TraceSectionMetric 으로 어느 단계가 줄었는지 분해

연결 레포
  android-runtime          → ART AOT/JIT/profile-guided
  performance-testing      → CI 에서 자동 생성 / 회귀 측정
```

---

## 🤔 생각해볼 문제

**Q1.** Baseline Profile 이 적용되어도 첫 실행에서는 효과가 거의 없는 이유는 무엇인가? 사용자 입장에서 이 한계가 진짜 문제인지 평가해보라.

**Q2.** 한 앱의 Baseline Profile 에 메서드를 10,000개 넣었더니 시작은 빨라졌지만 APK 크기와 설치 시간이 크게 늘었다. "효과는 있으니 그대로 두자" 와 "줄여야 한다" 중 어느 쪽이 맞는가? 어떤 데이터로 결정하는가?

**Q3.** 시작 경로가 A/B 테스트 분기로 두 가지로 나뉘는 앱이 있다고 하자 (예: 50% 사용자는 새 온보딩, 50% 는 기존 홈). 단일 Baseline Profile 로 양쪽을 모두 빠르게 만들 수 있는가? 어떤 트레이드오프가 있는가?

> 💡 **해설**
>
> **Q1.** Baseline Profile 은 설치 직후 ART 의 프로파일 파일에 사전 메서드 목록을 *기록* 만 한다. 실제 AOT 컴파일은 ART 의 background dex2oat 작업이 idle 또는 충전 시 실행되어야 끝난다. 따라서 설치 직후 첫 실행은 BP 효과가 거의 없고, 두 번째 또는 충전 후 첫 실행부터 본격적인 효과를 본다. 사용자 입장에서 이 한계의 의미: (1) 첫 인상은 BP 없이 시작 — 이것이 사용자의 평가에 큰 영향을 준다는 게 진짜 문제. (2) 일부 ROM 은 설치 직후 즉시 compile -f 를 트리거하므로 디바이스에 따라 다름. (3) Play 의 Cloud Profile 이 다른 사용자들의 핫 메서드를 미리 제공해 이 갭을 일부 보완한다. 진짜 첫 실행 최적화를 원하면 Baseline Profile 외에도 (a) Application 가벼움, (b) 지연 init, (c) 첫 화면 inflate 평탄화 같은 다른 기법이 필요하다.
>
> **Q2.** 줄여야 한다. Baseline Profile 의 가치는 "최소 비용으로 시작을 빠르게" 다. 10,000 메서드는 사실상 부분 Full AOT 가 되어 그 장점을 잃는다. 결정 기준 데이터: (1) Macrobenchmark 로 메서드 수를 5,000 / 7,500 / 10,000 등 단계별로 줄여 가며 TTID 변화 측정 — 보통 어느 지점부터 추가 효과가 미미해진다 (수확체감). (2) APK 크기 변화 (BP 파일 크기). (3) 설치 시간 (`adb install` 의 측정). (4) 디바이스 메모리 사용 (`dumpsys meminfo` 의 oat / vdex 영역). 이상적으로는 "효과의 90% 를 주는 최소 메서드 집합" 을 찾는다 — 보통 시작 + 첫 화면 critical path = 2000~4000 개로 충분하다. 더 넣어도 -2% 가 안 되면 줄이는 게 합리적이다.
>
> **Q3.** 단일 BP 로는 한쪽만 잘 컴파일된다. 양쪽 시나리오를 BaselineProfileRule.collect 안에서 모두 실행해 두 경로의 메서드를 모두 캡처하면 합집합 BP 가 만들어지지만, 각 사용자에게는 절반은 "다른 분기" 메서드라 무의미한 AOT 비용을 떠안긴다. 트레이드오프: (1) 합집합 BP — APK 크기 / 설치 시간이 한쪽 BP 의 1.5~1.8배, 사용자별 시작 효과는 한쪽 BP 와 비슷. 단순하고 안전. (2) 분기별 BP + 동적 적용 — Play 의 Cloud Profile 이 자연스럽게 분기별 핫을 학습해 보완해주므로 합집합 BP + Cloud Profile 조합이 실용적인 답. (3) 두 분기가 *심하게* 다르다면 (예: 다른 SDK 사용) 그 자체가 BP 외에도 별도 모듈 분리 / 동적 feature 로 다뤄야 할 신호. 일반적으로 합집합 BP + Cloud Profile + 마이너 릴리스마다 재생성이 운영상 가장 합리적이다.

---

<div align="center">

**[⬅️ 이전: 시작 최적화](./03-startup-optimization.md)** | **[다음: 스플래시와 인지 시간 ➡️](./05-splash-and-perception.md)**

</div>
