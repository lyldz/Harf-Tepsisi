# Harf Tepsisi — Proje Rehberi & Mimari Dokümantasyonu

> **Son Güncelleme:** 2026-12-01 • **Aktif Sürüm:** `v1.0.9` (`versionCode = 10`) • **Ana Dal:** `main` (`846473a`)

---

## 1. Proje Ne Yapar? (Gerçek Mimari & Çalışma Mantığı)

**Harf Tepsisi**, 1. sınıf okuma-yazma öğrenimi için **MEB 2024 Türkiye Yüzyılı Maarif Modeli** harf sırasına göre tasarlanmış, çevrimdışı öncelikli **Tek Dosyalık PWA (`index.html`) + Hafif Native Android WebView (`MainActivity.java`)** eğitim uygulamasıdır.

### Temel Çalışma Mantığı
1. **Çift Hedefli Hibrit Yapı (Web PWA + Android WebView):**
   - **PWA:** Kök dizindeki `index.html`, `manifest.json`, `sw.js` ve yerel `fonts/` dosyalarıyla statik olarak çalışır. `sw.js` (`CACHE_NAME = 'harf-tepsisi-v12'`) HTML gezintileri ve aynı kaynaklı GET istekleri için *network-first*, çevrimdışı durumda önbellek geri dönüşü uygular.
   - **Android WebView:** `MainActivity.java`, `file:///android_asset/index.html` dosyasını tam ekran dikey (`Theme.NoTitleBar.Fullscreen`, `screenOrientation="portrait"`) modda açar.
2. **MEB 2024 Okuma Motoru (`index.html`):**
   - Harf grupları: 1. Grup (`A-N-E-T-İ-L`), 2. Grup (`O-K-U-R-I-M`), 3. Grup (`Ü-...`); varsayılan aktif set `A, N, E, T, İ, L, O`.
   - İki çalışma modu: **Kelimeler (`MASTER_DICTIONARY`)** ve **Hızlı Okuma Piramitleri (`PYRAMID_SENTENCES`)**; en yeni eklenen odak harfini içeren kelime ve piramitlere öncelik verilir.
   - **10 Saniyelik Geri Sayım + Aralıklı Tekrar (`retryQueue`):** Okunamayan kelimeler birkaç kart sonra tekrar kuyruğa alınır; doğru okumalarda Web Audio sentez melodisi (`AudioEngine`), yıldız ve HTML5 Canvas konfeti ödülü tetiklenir.
   - Tek dokunuşla renkli heceleme, büyük/küçük harf kipi, yazı boyutu ayarı ve `@media (prefers-color-scheme: dark)` ile otomatik açık/koyu tema ("Playful Dark Classroom") desteklenir.
3. **Native Android Köprüsü (`window.AndroidBridge` — `MainActivity.java`):**
   - `speakText(text)`: WebView `speechSynthesis` sorunlarını aşmak için Android yerel `TextToSpeech` motorunu (`tr-TR`, `speechRate = 0.82f`, cihaz varsayılan diline geri dönüşlü) kullanır.
   - `vibrateDevice(durationMs)`: Yerel titreşim geri bildirimi (`Vibrator` / `VibrationEffect`).
   - `downloadAndInstallApk(downloadUrl)`: GitHub Release yönlendirmelerini (5 yönlendirmeye kadar) takip ederek APK'yı `cacheDir/HarfTepsisi-update.apk` konumuna indirir, `window.onUpdateDownloadProgress` / `onUpdateDownloadError` üzerinden ilerleme bildirir, Android 8+ `REQUEST_INSTALL_PACKAGES` iznini denetler ve `FileProvider` (`${applicationId}.fileprovider`) ile kurulumu başlatır.
4. **Uygulama İçi Güncelleyici (`index.html`):** `DOMContentLoaded` sonrası 1,5 sn'de `lyldz/Harf-Tepsisi` son GitHub sürümünü `CURRENT_VERSION` ile karşılaştırır ve etiket başına bir kez (`localStorage` `harf_seen_update_<tag>`) güncelleme penceresi gösterir.

---

## 2. Klasör ve Dosya Yapısı

### A. Web / PWA (Tek Doğruluk Kaynağı — Kök Dizin)
| Dosya / Klasör | Görev |
|---|---|
| `index.html` | Monolitik uygulama (CSS, açık/koyu tema, UI, MEB kelime/piramit sözlükleri, zamanlayıcı, aralıklı tekrar, Web Audio, konfeti, SW kaydı, GitHub güncelleyici). |
| `sw.js` | Service Worker (`harf-tepsisi-v12`), çevrimdışı destekli *network-first* önbellek. |
| `manifest.json` | PWA manifesti (`standalone`, `portrait-primary`, ikon tanımları). |
| `fonts/lexend-latin*.woff2` | Gömülü çevrimdışı `Lexend` değişken yazı tipi (Türkçe `ğ ş İ ı` destekli). |
| `icon*.png` & `logo.png` | 3D ahşap harf tepsisi ve yıldız uygulama ikonları / başlık logosu. |

### B. Android Kabuğu (`android/`) & CI/CD
| Dosya / Klasör | Görev |
|---|---|
| `android/app/build.gradle` | `applicationId = "com.omerasaf.harftepsisi"`, `minSdk 21`, `targetSdk/compileSdk 34`, JDK 17, Gradle 8.6, `v1.0.9` (`versionCode 10`). |
| `android/app/src/main/AndroidManifest.xml` | `INTERNET`, `VIBRATE`, `REQUEST_INSTALL_PACKAGES` izinleri, dikey tam ekran `MainActivity` ve `FileProvider`. |
| `android/app/src/main/java/com/omerasaf/harftepsisi/MainActivity.java` | Tam ekran WebView, Türkçe yerel `TextToSpeech`, `AndroidBridge` ve APK indirici/kurucu. |
| `android/app/src/main/assets/` | Kök web dosyalarının APK içine gömülü kopyası (CI derlemesinde otomatik eşitlenir). |
| `android/app/src/main/res/xml/file_paths.xml` | `FileProvider` iç/dış önbellek ve dosya yolları. |
| `.github/workflows/build-apk.yml` | `main`/`master` push, `v*` tag ve `workflow_dispatch` üzerinde kök varlıkları `assets/` içine kopyalar, `gradle assembleDebug` ile APK üretir ve GitHub Release yayınlar. |

---

## 3. Tamamlanan Özellikler & Yapılacak İşler

### Tamamlananlar
- [x] MEB 2024 1. Grup (`A-N-E-T-İ-L`), 2. Grup (`O-K-U-R-I-M`) ve `Ü` harf havuzu ile kelime & piramit okuma modları.
- [x] 10 saniyelik sayaç, `retryQueue` aralıklı tekrar, tek dokunuşla renkli heceleme ve Web Audio + konfeti ödül sistemi.
- [x] Yerel `Lexend` yazı tipi, otomatik açık/koyu tema ("Playful Dark Classroom") ve tek ekrana sığan dikey yerleşim.
- [x] Android yerel Türkçe `TextToSpeech`, titreşim ve uygulama içi GitHub APK güncelleyici.

### Yarım Kalan / Yapılacak İşler
- [ ] **Kalan MEB 2024 3. Grup+ Harfleri:** `S, B, Y, D, Ö, C, Z, Ç, G, Ş, P, H, V, Ğ, F, J` harfleri ile bunlara ait kelime ve piramit setlerinin eklenmesi.
- [ ] **Kalıcı Release İmzası:** Şu an `assembleDebug` / `signingConfigs.debug` kullanılıyor; uzun vadeli güncellemeler için kalıcı release keystore (`KEYSTORE_BASE64`) eklenmesi.
- [ ] **Yerel Varlık Senkronu:** Kök `sw.js` (`v12`) ile `android/app/src/main/assets/sw.js` (`v11`) arasındaki ufak farkın ve diğer varlıkların düzenli eşitlenmesi.

---

## 4. İleride Eklenecek Özellikler (Roadmap)
1. **v1.1.0:** MEB 2024 3. ve 4. harf gruplarının tamamlanması.
2. **v1.2.0:** Çocuk bazlı okuma ilerleme özeti / veli istatistik ekranı.
3. **v1.3.0:** Kalıcı release imzalı APK ve `targetSdk 35+` güncellemesi.

---

## 5. Dikkat Edilmesi Gereken Teknik Kısıtlar
- **Varlık Eşitleme:** Kök dizindeki `index.html`, `manifest.json`, `sw.js`, `fonts/`, `logo.png` ve `icon*.png` tek doğruluk kaynağıdır; değişikliklerde `android/app/src/main/assets/` altına da yansıtılmalıdır.
- **4 Noktada Sürüm Eşitleme:** Sürüm yükseltirken `android/app/build.gradle` (`versionName`, `versionCode`), `index.html` (`<title>` ve `CURRENT_VERSION`), `README.md` ve `.github/workflows/build-apk.yml` (yedek etiket/gövde) birlikte güncellenmelidir.
- **Çevrimdışı Font & Ses:** Google Fonts CDN'e veya yalnızca WebView `speechSynthesis` API'sine güvenilmemeli; yerel `fonts/lexend-*.woff2` ve `AndroidBridge.speakText` korunmalıdır.
- **Tek Ekran Dikey Sığma:** Arayüz küçük telefon ekranlarında dikey kaydırma olmadan tek ekrana sığacak şekilde ayarlanmıştır; üst başlık/tepsi yüksekliği bozulmamalıdır.
- **PWA Önbellek Yenileme & CI:** PWA varlıkları değiştiğinde `sw.js` içindeki `CACHE_NAME` artırılmalıdır. Yalnızca doküman değişen commit'lere `[skip ci]` eklenmelidir.
