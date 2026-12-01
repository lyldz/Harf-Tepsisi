# Antigravity Proje Talimatları (Harf Tepsisi)

- Her oturum başında ilk olarak `PROJE_REHBERI.md` dosyasını oku ve projenin mevcut durumunu buradan öğren.
- Yeni bir özellik eklendiğinde, sürüm yükseltildiğinde veya mimari değiştiğinde `PROJE_REHBERI.md` dosyasını güncel tut.
- Kök dizindeki web dosyaları (`index.html`, `manifest.json`, `sw.js`, `fonts/`, ikonlar) tek doğruluk kaynağıdır; değişiklik yaptığında `android/app/src/main/assets/` ile eşitle ve `sw.js` içindeki `CACHE_NAME` değerini artır.
- Sürüm yükseltirken 4 yeri birlikte güncelle: `android/app/build.gradle`, `index.html` (`CURRENT_VERSION` ve `<title>`), `README.md` ve `.github/workflows/build-apk.yml`.
- Çevrimdışı `Lexend` yazı tiplerini ve Android yerel Türkçe `TextToSpeech` (`AndroidBridge.speakText`) köprüsünü koru; dikey tek ekran sığma düzenini bozma.
- `main` dalına her push APK derleme iş akışını tetikler; yalnızca doküman değişen commit'lere mutlaka `[skip ci]` ekle.
