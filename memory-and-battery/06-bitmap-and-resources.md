# 비트맵과 리소스 — 이미지 메모리의 함정

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 비트맵의 메모리는 정확히 `width × height × bytesPerPixel` 인가? 압축된 JPEG 1MB 가 디코딩 후 메모리에서 왜 64MB 가 되는가?
- `ARGB_8888`, `RGB_565`, `HARDWARE` config 의 차이와 각각의 사용처는?
- Glide/Coil 의 메모리 캐시·디스크 캐시는 어떤 알고리즘으로 동작하며, 어디서 트림되는가?
- `inSampleSize`, `inJustDecodeBounds` 의 정확한 의미와 다운샘플링 전략은?
- vector drawable 과 비트맵 PNG의 비용 비교: 어디서 vector 가 이기고 어디서 진다?

---

## 🔍 왜 이게 존재하는가

### 문제: 한 장의 이미지가 앱 힙의 절반을 먹는다

```kotlin
// 4K 카메라 사진 한 장 로드
val bitmap = BitmapFactory.decodeFile("/sdcard/Pictures/IMG_4032x3024.jpg")
// JPEG 파일 크기: ~3MB
// 디코딩 후 메모리:
//   4032 × 3024 × 4 bytes (ARGB_8888)
//   = 48,771,072 bytes ≈ 46.5 MB

// Pixel 7 일반 힙 한계 256MB
// → 한 장에 18% 점유
// → 5장만 로드해도 90%+
// → 곧 OOM
```

```
비트맵 메모리의 본질:
  파일은 압축되어 있지만 (JPEG, PNG)
  화면에 표시하려면 픽셀 그대로의 raw data 필요
  메모리 = width × height × bytesPerPixel
  → 압축률과 무관, 해상도와 bit depth 가 결정

  4032 × 3024 사진 (12MP)
    ARGB_8888 (32bit): 46.5 MB
    RGB_565   (16bit): 23.3 MB
    ARGB_4444 (16bit): 23.3 MB (deprecated)

흔한 사고:
  ImageView 크기는 200×200 dp 인데 원본 4032×3024 그대로 로드
  → 50배 큰 메모리 사용 + 디코딩 시간 ~200ms
  → 다운샘플링하면 200×200 = 160KB 로 290배 감소
```

---

## 😱 잘못된 이해

### Before: "BitmapFactory.decodeResource로 작은 PNG는 안전하다"

```kotlin
// ❌ "리소스에서 가져오는 거니까 알아서 적절한 크기로 디코딩되겠지"
val bitmap = BitmapFactory.decodeResource(resources, R.drawable.banner)
// banner.png 가 600×400 인 줄 알았는데
// 사실 디자이너가 4K 폰 위한 2400×1600 으로 export
// → 메모리 15MB 차지

// ✅ 실제:
// decodeResource 는 density scaling 만 자동, 다운샘플링 없음
// drawable-xxxhdpi 폴더에 큰 이미지 두면 그대로 로드됨
// → 명시적 다운샘플링 필요
```

### Before: "Glide 쓰니까 비트맵 메모리는 신경 안 써도 된다"

```kotlin
// ❌ 잘못된 가정
Glide.with(context).load(url).into(imageView)
// "Glide 가 알아서 잘 하니까 OOM 안 남"

// ✅ 실제:
// Glide 는 ImageView 크기에 맞춰 자동 다운샘플링 — 좋음
// 그러나:
//   - 메모리 캐시 크기는 maxMemory()/8 = ~32MB (디바이스에 따라)
//   - 이 안에 들어갈 만큼 작은 비트맵만 캐시됨
//   - 같은 url 로 다른 크기로 요청 시 별도 캐시
//   - 사용자 갤러리 같은 화면에서 100장 동시 로드 시 트래싱 가능
//
// 또 디스크 캐시 (DiskLruCache) 가 250MB 까지 차지 가능
// 사용자 "이 앱 용량 큰데?" 의 원인이 될 수 있음
```

---

## ✨ 올바른 이해와 패턴

### After: 디코딩 전 크기 확인 후 다운샘플링

```kotlin
fun decodeSampledBitmap(
    path: String,
    reqWidth: Int,
    reqHeight: Int,
): Bitmap {
    // [1단계] 파일은 디코딩하지 않고 size 만 확인
    val options = BitmapFactory.Options().apply {
        inJustDecodeBounds = true
    }
    BitmapFactory.decodeFile(path, options)

    // [2단계] inSampleSize 계산 (2의 거듭제곱이 가장 효율적)
    options.inSampleSize = calculateInSampleSize(
        options.outWidth, options.outHeight,
        reqWidth, reqHeight
    )
    options.inJustDecodeBounds = false

    // [3단계] 실제 디코딩
    return BitmapFactory.decodeFile(path, options)
}

private fun calculateInSampleSize(
    srcW: Int, srcH: Int, reqW: Int, reqH: Int,
): Int {
    var sample = 1
    while (srcW / sample > reqW * 2 && srcH / sample > reqH * 2) {
        sample *= 2
    }
    return sample
}

// 4032 × 3024 → 200 × 200 ImageView
// inSampleSize = 16 → 디코딩 결과 252 × 189
// 메모리: 252 × 189 × 4 = 190 KB (원본 46.5MB 대비 244배 감소)
```

### After: ImageDecoder (Android 9.0+) — 더 효율적인 API

```kotlin
val source = ImageDecoder.createSource(file)
val bitmap = ImageDecoder.decodeBitmap(source) { decoder, info, source ->
    // 디코딩 직전 콜백 — 크기 조정 가능
    val ratio = max(
        info.size.width.toFloat() / targetWidth,
        info.size.height.toFloat() / targetHeight,
    )
    decoder.setTargetSize(
        (info.size.width / ratio).toInt(),
        (info.size.height / ratio).toInt(),
    )
    // HARDWARE config 사용 (네이티브 메모리에 직접)
    decoder.allocator = ImageDecoder.ALLOCATOR_HARDWARE
}
```

### After: Coil 로 간결하게 (Kotlin 친화)

```kotlin
// build.gradle: implementation("io.coil-kt:coil-compose:2.5.0")

// XML View
imageView.load("https://example.com/photo.jpg") {
    crossfade(true)
    placeholder(R.drawable.placeholder)
    error(R.drawable.error)
    size(200, 200)  // 명시적 크기 — Coil 이 다운샘플링
    bitmapConfig(Bitmap.Config.RGB_565)  // 16bit — 메모리 절반
}

// Compose
AsyncImage(
    model = "https://example.com/photo.jpg",
    contentDescription = null,
    modifier = Modifier.size(200.dp),
)
```

---

## 🔬 내부 동작 원리

### 1. Bitmap.Config 별 메모리

```
ARGB_8888  (32bit)  표준 — 알파 + RGB 각 8bit
  Alpha 8 | Red 8 | Green 8 | Blue 8
  bytesPerPixel = 4
  품질 최고, 메모리 최다

RGB_565    (16bit)  알파 없음, RGB 압축
  Red 5 | Green 6 | Blue 5  (Green이 인간 시각에 민감해서 6bit)
  bytesPerPixel = 2
  메모리 절반, 그라데이션에서 banding(층계) 나타날 수 있음
  사용처: 알파 채널 필요 없는 큰 배경, 썸네일

ALPHA_8    (8bit)   알파만
  bytesPerPixel = 1
  사용처: 마스크, 텍스트 라스터라이즈 결과

ARGB_4444  (16bit)  deprecated — 알파 + RGB 각 4bit
  banding 너무 심해 사용 안 함

HARDWARE   (Android 8.0+)
  텍스처를 GPU 메모리에 직접 저장
  bytesPerPixel = 4 (사실상)
  Java 힙 점유 없음 — Dalvik OOM 회피
  그러나 native heap = 시스템 RAM 점유
  픽셀 직접 접근 불가 (getPixel 등 호출 시 throw)
  사용처: ImageView 에 단순 표시할 때
```

### 2. 비트맵 픽셀 데이터의 저장 위치

```
Android 7.x 이하:
  비트맵 픽셀 → Java 힙 (dalvik)
  → Java 힙 한계(256MB)에 잡힘
  → 큰 비트맵 = 빠른 OOM

Android 8.0+ (Oreo):
  비트맵 픽셀 → native heap
  → 시스템 RAM 한계 (GB 단위)
  → Java 힙 OOM 회피
  그러나 native heap 부족 시 SIGABRT
    "Could not allocate native bitmap"

Android 9.0+ (Pie):
  HARDWARE config 도입
  → GPU 텍스처 메모리로 직접
  → 일반 native heap 도 안 씀
  → 가장 효율적이지만 픽셀 접근 불가

GPU 메모리 한계:
  플래그십 ~512MB ~ 1GB
  GL_MAX_TEXTURE_SIZE 한계 (보통 16384, 일부는 4096)
  과도하면 텍스처 업로드 실패
```

### 3. Glide / Coil 의 캐시 계층

```
[3계층 캐시]

L1: Active 비트맵 (현재 화면에 사용 중)
    Weak reference 로 추적
    → 같은 url 다른 ImageView 가 요청 시 같은 Bitmap 객체 공유

L2: Memory cache (LruCache)
    크기: 일반적으로 maxMemory() / 8
    Pixel 7 256MB → ~32MB
    화면에서 사라진 비트맵을 LRU 로 보관
    BitmapPool 과 협업 — evict 된 비트맵의 메모리는 풀로 재사용

L3: Disk cache (DiskLruCache)
    크기: Glide 기본 250MB
    위치: /data/data/<pkg>/cache/image_manager_disk_cache/
    압축된 형태로 저장 — 원본 또는 transformed
    네트워크 비용 회피

[로드 흐름]
  요청 → L1 hit? → 즉시 반환
        ↓ miss
        L2 hit? → 즉시 반환
        ↓ miss
        L3 hit? → 디코딩 → L2 저장 → 반환
        ↓ miss
        네트워크 → 디스크 저장 → 디코딩 → L2 → 반환

[트림 시점]
  onTrimMemory(BACKGROUND) → L2 size 절반
  onTrimMemory(COMPLETE)   → L2 모두 비움
  → 사용자가 다른 앱 가면 메모리 양보
```

### 4. inSampleSize 의 실제 동작

```
inSampleSize = 1   원본 크기 그대로
inSampleSize = 2   양 차원 1/2, 메모리 1/4
inSampleSize = 4   양 차원 1/4, 메모리 1/16
inSampleSize = 8   양 차원 1/8, 메모리 1/64

내부 동작:
  JPEG 의 경우 IDCT 단계에서 1/2, 1/4, 1/8 다운샘플링 지원
  → CPU 비용도 절감 (전체 디코딩 후 리사이즈보다 빠름)
  PNG 의 경우 전체 디코딩 후 nearest-neighbor 다운샘플링

inSampleSize 가 2의 거듭제곱이 아니면:
  내림한 거듭제곱으로 처리
  inSampleSize = 3 → 실제로는 2 사용
  → 명시적으로 2의 거듭제곱을 쓰는 게 예측 가능

inDensity / inTargetDensity 로 비정수 스케일도 가능
  그러나 거의 사용 안 함 — 복잡도 증가
```

### 5. Vector drawable 의 비용

```
Vector drawable (VectorDrawable):
  XML 으로 path 정의
  렌더링 시 동적으로 비트맵으로 라스터라이즈
  메모리: 표시 크기 × bytesPerPixel + 캐시
  파일 크기: 보통 < 5KB (PNG 대비 작음)

장점:
  ✅ 모든 해상도에서 선명
  ✅ APK 크기 작음 (mdpi~xxxhdpi 폴더 안 필요)
  ✅ 색상 동적 변경 가능 (tint)

단점:
  ❌ 복잡한 path 는 라스터라이즈 비용
     첫 표시에 ~1~10ms (path 복잡도 따라)
  ❌ 같은 vector 를 여러 곳에서 다른 크기로 → 각각 라스터라이즈
  ❌ 사진/사실적 이미지엔 부적합 (path 폭증)

권장:
  아이콘, 단순한 illustration → vector
  사진, 복잡한 라스터 이미지 → PNG/WebP

WebP (lossless or lossy):
  PNG 대비 25~50% 작은 파일
  Android 4.0+ 네이티브 지원
  → 사진/이미지의 표준 선택
```

---

## 💻 실험으로 확인하기

### 실험 1: 비트맵 메모리 실측

```kotlin
fun measureBitmap(resId: Int, config: Bitmap.Config) {
    val before = Runtime.getRuntime().let { it.totalMemory() - it.freeMemory() }
    val nativeBefore = Debug.getNativeHeapAllocatedSize()

    val options = BitmapFactory.Options().apply { inPreferredConfig = config }
    val bitmap = BitmapFactory.decodeResource(resources, resId, options)

    val after = Runtime.getRuntime().let { it.totalMemory() - it.freeMemory() }
    val nativeAfter = Debug.getNativeHeapAllocatedSize()

    val javaDiffMB = (after - before) / 1024 / 1024
    val nativeDiffMB = (nativeAfter - nativeBefore) / 1024 / 1024

    Log.d("BMP", """
        ${bitmap.width} x ${bitmap.height}
        config = ${bitmap.config}
        getAllocationByteCount = ${bitmap.allocationByteCount / 1024 / 1024} MB
        Java heap diff   = $javaDiffMB MB
        Native heap diff = $nativeDiffMB MB
    """.trimIndent())
}

// 4032 × 3024 사진:
//   ARGB_8888: allocationByteCount = 46 MB, native heap +46 MB (Android 8.0+)
//   RGB_565  : allocationByteCount = 23 MB
//   HARDWARE : allocationByteCount = 46 MB, but Java heap 0, native heap 0
//              → GPU memory (별도 통계 필요)
```

### 실험 2: 다운샘플링 효과

```kotlin
val sampleSizes = listOf(1, 2, 4, 8, 16)
for (sample in sampleSizes) {
    val opts = BitmapFactory.Options().apply {
        inSampleSize = sample
        inPreferredConfig = Bitmap.Config.RGB_565
    }
    val start = SystemClock.elapsedRealtime()
    val bmp = BitmapFactory.decodeFile(path, opts)
    val duration = SystemClock.elapsedRealtime() - start

    Log.d("DOWNSAMPLE", "sample=$sample: ${bmp.width}x${bmp.height}, " +
        "${bmp.allocationByteCount/1024}KB, ${duration}ms")
}

// 4032×3024 JPEG (3MB) 측정 결과 (Pixel 7):
// sample=1 : 4032x3024, 23808KB, 142ms
// sample=2 : 2016x1512, 5952KB,  41ms
// sample=4 : 1008x756,  1488KB,  18ms
// sample=8 : 504x378,   372KB,    9ms
// sample=16: 252x189,   93KB,     5ms
// → sample=8 부터 메모리 64배 감소, 디코딩 16배 빠름
```

### 실험 3: Glide 캐시 동작 관찰

```kotlin
class GalleryActivity : AppCompatActivity() {
    override fun onCreate(s: Bundle?) {
        super.onCreate(s)
        // 100장 동시 로드
        repeat(100) { i ->
            val view = ImageView(this)
            Glide.with(this)
                .load("https://picsum.photos/id/$i/1200/800")
                .override(300, 200)
                .into(view)
            gridLayout.addView(view)
        }
    }
}

// Profiler Memory 탭에서:
// - native heap 이 ~80MB 증가 (활성 비트맵)
// - 화면 스크롤 시 LRU evict 동작 — 톱니 패턴
// - onTrimMemory 콜백 시 native heap 감소

// adb shell dumpsys gfxinfo 로 GPU 메모리도 확인
```

### 실험 4: vector vs PNG 비교

```kotlin
// 동일 아이콘 24x24
fun measureVector() {
    val drawable = ContextCompat.getDrawable(this, R.drawable.ic_star_vector)
    val start = SystemClock.elapsedRealtimeNanos()
    val bmp = drawable!!.toBitmap(24, 24)
    val duration = (SystemClock.elapsedRealtimeNanos() - start) / 1_000_000.0
    Log.d("V", "vector → bitmap: ${"%.3f".format(duration)}ms")
}

fun measurePng() {
    val start = SystemClock.elapsedRealtimeNanos()
    val bmp = BitmapFactory.decodeResource(resources, R.drawable.ic_star_png)
    val duration = (SystemClock.elapsedRealtimeNanos() - start) / 1_000_000.0
    Log.d("P", "PNG decode: ${"%.3f".format(duration)}ms")
}

// 24×24 단순 별 아이콘:
//   PNG: 디코딩 0.4ms, 메모리 2.3KB
//   Vector: 라스터화 1.8ms, 메모리 2.3KB + 캐시
//   → 작은 아이콘은 사실 PNG 가 더 빠름
//   → 그러나 vector 는 다른 해상도에서 재사용 가능
```

---

## ⚡ 성능 임팩트

```
이미지 처리 최적화의 효과 (갤러리 앱 — 100장 썸네일)

[Before — 원본 그대로 로드]
  네트워크: 100 × 평균 250KB = 25MB 다운로드
  디코딩: 100 × 평균 80ms = 총 8s 메인 스레드 점유 → ANR
  메모리: 100 × 46MB(4K) = 4.6GB → 즉시 OOM
  → 사용 불가

[After1 — 다운샘플링 + ARGB_8888]
  네트워크: 동일 25MB
  디코딩: 100 × 5ms = 500ms (백그라운드)
  메모리: 100 × 240KB = 24MB
  → 동작 OK, jank 어느 정도

[After2 — Glide + RGB_565 + HARDWARE]
  네트워크: 첫 1회만 25MB, 이후 디스크 캐시 hit
  디코딩: 워커 스레드에서 5ms × 100 = 백그라운드
  메모리: native heap 24MB → 12MB (RGB_565) → HARDWARE 시 GPU 텍스처
  → 부드러운 스크롤, jank 거의 없음
  → 메모리 압박 시 자동 evict

세부 비용 (Pixel 7):
  JPEG 디코딩 4032×3024 ARGB_8888: 142ms, 46MB
  JPEG 디코딩 4032×3024 RGB_565  : 138ms, 23MB (디코딩 시간 거의 같음)
  JPEG 디코딩 252×189 (sample=16): 5ms, 0.18MB
  WebP 디코딩 (동등 화질): JPEG 대비 ~10% 빠름

GPU 텍스처 업로드:
  비트맵 → GPU 텍스처 업로드 ~1~3ms (크기 따라)
  매 프레임 큰 비트맵 업로드 시 RenderThread 잠식 → jank
  HARDWARE 비트맵은 이 업로드 비용 없음 (이미 GPU 메모리)
```

---

## 🤔 트레이드오프

```
ARGB_8888 vs RGB_565
  ARGB_8888: 완벽한 품질, 메모리 2배
  RGB_565: 메모리 절반, 그라데이션 banding 가능
  → 사진/일반 → ARGB_8888
  → 큰 배경, 썸네일 → RGB_565

HARDWARE config
  ✅ Java/native heap 점유 0, 디코딩 후 즉시 GPU 텍스처
  ✅ ImageView 표시에 가장 효율적
  ❌ getPixel/setPixel 불가 — 이미지 분석/편집 불가
  ❌ Canvas.drawBitmap 등 일반 표시에만 적합
  ❌ Android 8.0+ 만 지원

다운샘플링 강도
  ✅ 강할수록 메모리·디코딩 시간 절감
  ❌ ImageView 크기 변경(Pinch-zoom 등) 시 품질 부족
  → ImageView 의 최대 가능 크기에 맞춰 다운샘플링

Vector drawable
  ✅ APK 작아짐, 모든 해상도 선명
  ✅ Tint 동적 적용
  ❌ 라스터라이즈 비용 — 복잡한 path 는 PNG 보다 느림
  ❌ 그라데이션, 사진은 표현 불가
  → 단순 아이콘, 단색 illustration 에 적합

Glide / Coil 캐시 크기
  ✅ 메모리 캐시 maxMemory()/8 — 자동 균형
  ❌ 디스크 캐시 250MB — 사용자 "용량 큰 앱" 인식
  → 큰 캐시는 명시적으로 조정 (.diskCacheStrategy 등)

WebP vs JPEG
  ✅ WebP 25~50% 더 작은 파일
  ✅ 무손실 모드 지원 (PNG 대체 가능)
  ❌ 디코딩 약간 더 느릴 수 있음 (구버전 디바이스)
  → 신규 프로젝트는 WebP 권장
```

---

## 📌 핵심 정리

```
비트맵 메모리 공식
  width × height × bytesPerPixel
  4K ARGB_8888 = 46MB, 한 장으로 힙 18% 점유
  파일 크기와 무관 — 해상도와 bit depth 만

config 선택
  ARGB_8888  표준, 완벽 품질
  RGB_565    알파 불필요한 경우 메모리 절반
  HARDWARE   ImageView 표시 전용, native/GPU 메모리, 0 Java heap
  ALPHA_8    마스크/텍스트 라스터

다운샘플링 패턴
  1. inJustDecodeBounds = true 로 size 만 확인
  2. inSampleSize 2의 거듭제곱 계산
  3. inJustDecodeBounds = false → 실제 디코딩
  ImageDecoder API (9.0+) 는 callback 에서 setTargetSize

Glide / Coil 캐시
  L1 active (weak ref)
  L2 memory LRU (maxMemory()/8)
  L3 disk LruCache (~250MB)
  onTrimMemory 에서 자동 트림

vector vs PNG/WebP
  단순 아이콘 → vector
  사진/복잡 이미지 → WebP (or PNG)
  vector 는 라스터라이즈 비용 — 매우 복잡한 path 주의

진단
  bitmap.allocationByteCount 로 실제 메모리 확인
  Debug.getNativeHeapAllocatedSize 로 native 추적
  dumpsys gfxinfo 로 GPU 텍스처 메모리
  Glide.with(ctx).clearMemory() 디버그 시 캐시 비우기
```

---

## 🤔 생각해볼 문제

**Q1.** 사용자가 카메라로 찍은 12MP 사진(4032×3024)을 SNS 앱의 200dp×200dp 썸네일로 표시한다. 다운샘플링 없이 그대로 로드하는 코드와 `inSampleSize=16` 적용 코드의 메모리·디코딩 시간·렌더링 품질을 비교하라. 어떤 trade-off가 있는가?

**Q2.** Android 8.0부터 비트맵 픽셀이 native heap에 저장되어 Java heap OOM이 줄었다. 그렇다면 이제 "비트맵 메모리는 신경 안 써도 된다"고 할 수 있는가? native heap이 부족할 때 어떤 양상이 발생하며, LMK 관점에서는 어떻게 다른가?

**Q3.** 디자이너가 24×24 아이콘 50개를 모두 vector drawable로 export 해 줬다. 화면에 동시에 표시되는 아이콘은 10개 정도이고, 각 화면 전환마다 다른 10개가 보인다. vector vs PNG 어느 쪽이 메모리·시작 시간·렌더링 성능 면에서 유리한가? 결정의 기준은?

> 💡 **해설**
>
> **Q1.** 다운샘플링 없이 로드하면 4032×3024×4 = 46.5MB의 비트맵이 native heap에 할당되고, JPEG 디코딩에 Pixel 7 기준 약 142ms가 메인 스레드를 점유한다(워커 스레드로 옮겨도 디코딩 자체 비용은 동일). 200dp ImageView는 보통 600×600 픽셀이므로 46.5MB 중 99% 이상이 낭비되며, 표시 시 GPU가 자동 축소하면서 약간의 텍스처 비용도 추가된다. inSampleSize=16을 적용하면 252×189 비트맵으로 약 190KB(244배 감소), 디코딩은 5ms로 28배 빠르다. 200dp 표시에는 충분한 해상도이며 시각적 품질 차이는 거의 없다. trade-off는 사용자가 zoom in 등으로 더 큰 화면을 요구할 때 품질이 부족하다는 점이지만, 그런 시나리오에선 별도로 큰 비트맵을 재요청하는 패턴(Glide의 thumbnail() API)이 표준이다. 즉 "표시 크기에 맞는 비트맵을 로드한다"가 거의 항상 정답이다.
>
> **Q2.** 절대 그렇지 않다. native heap은 시스템 RAM이 한계인데, 여러 앱이 비트맵을 native heap에 쌓으면 시스템 RAM 압박을 가속한다. 가장 큰 차이는 "OOM의 양상"이다. dalvik OOM은 `OutOfMemoryError` 예외로 try-catch 가능하지만, native heap 부족 시 `mmap` 또는 jemalloc allocation 실패는 SIGABRT로 프로세스가 즉시 죽고 tombstone에 "Could not allocate native bitmap"이 남는다 — try-catch 불가, 사용자에게 즉시 크래시 다이얼로그. LMK 관점에서 native heap을 많이 쓰는 앱은 RSS(Resident Set Size)가 크므로 같은 oom_adj 그룹 내에서 우선 타겟이 된다. 백그라운드 캐시 상태일 때 더 빨리 죽어 사용자가 콜드 스타트를 더 자주 보게 된다. 또한 GPU 텍스처(HARDWARE 비트맵)는 별도 GPU 메모리 풀이라 GL_OUT_OF_MEMORY로 또 다른 실패 모드를 만든다. 결론: 메모리 위치가 바뀐 것이지 총량 관리 필요는 그대로다.
>
> **Q3.** 이 시나리오에서는 vector가 유리할 가능성이 높다. 첫째 APK 크기: PNG 50개(다양한 dpi 폴더 × 50)는 보통 ~200KB, vector 50개는 ~50KB — 다운로드 비용 감소. 둘째 메모리: 두 방식 모두 화면에 표시되는 10개만 비트맵으로 라스터라이즈되어 24×24×4 = 2.3KB씩 ~23KB만 점유 — 거의 동일. 셋째 렌더링: 24×24 단순 아이콘의 vector 라스터라이즈는 첫 표시에 ~1~2ms로 그리 비싸지 않으며, 시스템이 결과를 캐시하므로 두 번째 표시부터는 PNG와 동일하다. 결정 기준은 (1) path 복잡도 — 별·체크·화살표 같은 단순 도형이면 vector 무난, 50+ path를 가진 일러스트면 PNG 권장, (2) 다국적 + 다양한 화면 크기 지원 필요 → vector 압도적, (3) 동적 tint(다크모드 색상 변경)가 필요한가 → vector만 가능, (4) 라스터라이즈가 첫 화면 jank를 만들 가능성 — Macrobenchmark의 frameOverrunMs로 검증 필요. 일반적으로 "아이콘은 vector"가 표준이고, 복잡 illustration 또는 사진은 WebP가 표준이다.

---

<div align="center">

**[⬅️ 이전: 배터리](./05-battery.md)** | **[다음: Android Studio Profiler ➡️](../measurement-tools/01-android-studio-profiler.md)**

</div>
