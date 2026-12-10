<div align="center">

<img src="icon-512.png" alt="Harf Tepsisi uygulama simgesi" width="160">

# Harf Tepsisi

**İlkokul 1. sınıf için ses temelli okuma ve hızlı okuma pratiği yaptıran, Android ve web (PWA) uygulaması.**

[![Son sürüm](https://img.shields.io/github/v/release/lyldz/Harf-Tepsisi?label=s%C3%BCr%C3%BCm)](https://github.com/lyldz/Harf-Tepsisi/releases/latest)
[![APK derlemesi](https://github.com/lyldz/Harf-Tepsisi/actions/workflows/build-apk.yml/badge.svg)](https://github.com/lyldz/Harf-Tepsisi/actions/workflows/build-apk.yml)
![Android 5.0+](https://img.shields.io/badge/Android-5.0%2B-3DDC84?logo=android&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-destekli-5A0FC8?logo=pwa&logoColor=white)
![Java 17](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)

</div>

---

## Genel Bakış

Okumayı yeni öğrenen bir çocuğun, yalnızca **öğrendiği harflerden oluşan** kelime ve cümlelerle pratik yapmasına ihtiyaç vardır. Harf Tepsisi bunu sağlar: tepsideki harfler seçilir, uygulama bu harflerle yazılabilen kelimeleri ve piramit cümlelerini sırayla gösterir, süre tutar ve okunamayanları tekrar sorar.

**Kimin için:** 1. sınıf öğrencileri ve onlarla evde okuma çalışan veliler. Harf sırası **MEB 2024 Türkiye Yüzyılı Maarif Modeli** esas alınarak hazırlanmıştır.

### Ekran Görüntüleri

<!-- Ekran görüntüsü buraya eklenecek -->

---

## Özellikler (v1.0.10)

### Okuma çalışması

- **İki mod:** *Kelimeler* ve *Hızlı Okuma (Piramit)*.
- **Harfe göre içerik:** Yalnızca tepsideki harflerle yazılabilen kelime ve cümleler gösterilir; en son eklenen harfi içerenlere öncelik verilir.
- **Okuma sayacı:** 5, 10 (varsayılan) veya 15 saniye ya da süresiz.
- **Aralıklı tekrar:** Süresi dolan kelime birkaç kart sonra yeniden gelir.
- **Renkli heceleme:** Tek dokunuşla hecelere ayırma.
- **Harf biçimi:** İlk harf büyük, tümü büyük veya tümü küçük (Türkçe `İ` / `ı` kurallarıyla).
- **Sesli okuma:** Android'de cihazın yerel Türkçe metin okuma (TTS) motoru, tarayıcıda Web Speech API.

### Harf tepsisi

| Grup | Harfler | Durum |
| --- | --- | --- |
| 1. Grup (ANETİL) | A, N, E, T, İ, L | Varsayılan olarak açık |
| 2. Grup (OKURIM) | O, K, U, R, I, M | `O` varsayılan olarak açık, diğerleri seçilebilir |
| 3. Grup | Ü | Seçilebilir |

3. grubun kalan harfleri ve sonraki gruplar için hazır müfredat seti henüz tamamlanmamıştır (bkz. [Yol Haritası](#yol-haritası)).

### Motivasyon

- Her doğru okumada yıldız, konfeti, ses efekti ve titreşim (destekleyen cihazlarda).
- Ses efektleri kapatılabilir, yıldız sayacı sıfırlanabilir.

### Görünüm

- Cihaz temasına göre otomatik açık / koyu görünüm.
- Uygulamaya gömülü **Lexend** yazı tipi (çevrimdışı çalışır).
- Dikey telefon ekranına göre tasarlanmış yerleşim.

### Kurulum ve güncelleme

- Android APK veya tarayıcıdan ana ekrana eklenebilen PWA.
- Açılışta GitHub Releases üzerinden yeni sürüm denetimi; her yeni sürüm için pencere bir kez kendiliğinden açılır. Ayarlardan elle de denetlenebilir.
- Android'de APK uygulama içinden ilerleme çubuğuyla indirilir ve sistem paket yükleyicisine aktarılır.

---

## Teknoloji ve Mimari

| Katman | Kullanılan |
| --- | --- |
| Arayüz ve uygulama mantığı | Tek dosyada HTML, CSS ve JavaScript (`index.html`), harici JS kütüphanesi yok |
| Tarayıcı API'leri | Service Worker, Web App Manifest, Web Audio, Canvas, Web Speech |
| Android kabuğu | Java 17, WebView, `TextToSpeech`, `androidx.core 1.12.0` (`FileProvider`) |
| Derleme | Gradle 8.6, Android Gradle Plugin 8.2.2, `compileSdk` / `targetSdk` 34, `minSdk` 21 |
| CI/CD | GitHub Actions → GitHub Releases |

```mermaid
flowchart LR
    subgraph web["Web uygulaması (depo kökü)"]
        UI["index.html<br/>arayüz, sözlükler, sayaç"]
        SW["sw.js<br/>önce ağ, sonra önbellek"]
    end

    subgraph android["Android kabuğu"]
        WV["WebView"]
        BR["AndroidBridge<br/>ses, titreşim, güncelleme"]
    end

    CI["GitHub Actions"]
    REL["GitHub Releases"]

    UI -->|"tarayıcıda"| SW
    UI -->|"APK içine kopyalanır"| WV
    WV <--> BR
    web --> CI
    android --> CI
    CI -->|"APK yayınlar"| REL
    REL -->|"sürüm denetimi"| UI
    REL -->|"APK indirme"| BR
```

```text
.
├── index.html              # Uygulamanın tamamı
├── manifest.json           # PWA manifesti
├── sw.js                   # Service Worker
├── fonts/                  # Gömülü Lexend yazı tipi
├── icon*.png, logo.png     # Simgeler ve logo
├── android/
│   └── app/
│       ├── build.gradle    # Sürüm ve SDK ayarları
│       └── src/main/
│           ├── AndroidManifest.xml
│           ├── assets/     # Web dosyalarının APK'ya giren kopyası
│           ├── java/       # MainActivity.java
│           └── res/        # Başlatıcı simgeleri ve kaynaklar
├── .github/workflows/
│   └── build-apk.yml       # APK derleme ve yayınlama
├── PROJE_REHBERI.md        # Mimari ve proje notları
└── GEMINI.md               # Yapay zekâ aracı talimatları
```

---

## Kurulum

### Hazır APK (Android 5.0 ve üzeri)

1. [Son sürüm sayfasından](https://github.com/lyldz/Harf-Tepsisi/releases/latest) `.apk` dosyasını indirin.
2. Dosyayı açın; Android isterse bu kaynaktan uygulama yüklemeye izin verin.

> APK'lar **debug anahtarıyla** imzalanır.

### Web sürümünü yerelde çalıştırma

Derleme veya paket kurulumu gerekmez. Dosyaları herhangi bir statik web sunucusuyla yayınlamak yeterlidir; örneğin Python 3 ile:

```bash
git clone https://github.com/lyldz/Harf-Tepsisi.git
cd Harf-Tepsisi
python3 -m http.server 8000
```

Ardından tarayıcıda `http://localhost:8000` adresini açın.

### APK'yı kaynaktan derleme

**Önkoşullar**

- JDK 17
- Gradle 8.6 (depoda Gradle Wrapper yoktur)
- Android SDK, API 34 (`ANDROID_HOME` ayarlanmış olmalı)

```bash
# Güncel web dosyalarını Android varlıklarına kopyalayın
cp index.html manifest.json sw.js logo.png icon*.png android/app/src/main/assets/
cp -r fonts android/app/src/main/assets/

# Derleyin
cd android
gradle assembleDebug
```

Çıktı `android/app/build/outputs/apk/` altında oluşur.

Projede Docker yapılandırması ve ortam değişkeni bulunmaz.

---

## Kullanım ve Yapılandırma

### Çalışma akışı

1. **✏️ Harf Seç** ile tepsideki harfleri belirleyin.
2. **Kelimeler** veya **Hızlı Okuma (Piramit)** modunu seçin.
3. Çocuk okuyunca karta ya da **🎉 BİLDİM, OKUDUM!** butonuna dokunun.
4. Takıldığında **🔊** ile dinletin, **🧩 Hecelere Ayır** ile heceleri gösterin.

### Hazır harf setleri

| Seçenek | Harfler |
| --- | --- |
| 📘 ANETİLO (varsayılan) | A, N, E, T, İ, L, O |
| 🚀 2. Grup | ANETİLO + K, U, R, I, M |
| ✨ 6 Yeni Harf | ANETİLO + K, U, R, I, M, Ü |

Harfler tek tek de açılıp kapatılabilir; en az iki harf seçili kalmalıdır.

> Harf seçimi, ayarlar ve yıldız sayısı kalıcı olarak saklanmaz; uygulama yeniden açıldığında varsayılana döner.

### PWA olarak telefona ekleme

Web sürümünü tarayıcıda açıp menüden **Ana Ekrana Ekle** veya **Uygulamayı Yükle** seçeneğini kullanın. Daha önce çevrimiçiyken önbelleğe alınan dosyalar internet yokken de açılır.

### Geliştirici notları

- Kökteki web dosyaları esas kaynaktır; değişiklikleri `android/app/src/main/assets/` ile eşitleyin ve `sw.js` içindeki `CACHE_NAME` değerini artırın.
- Sürüm yükseltirken `android/app/build.gradle`, `index.html` (`<title>`, `CURRENT_VERSION` ve ayarlardaki sürüm etiketi), `README.md` ve `.github/workflows/build-apk.yml` birlikte güncellenmelidir.
- `main` / `master` dalına push, `v*` etiketi veya elle tetikleme APK derleyip GitHub Release oluşturur ya da günceller. Yalnızca doküman değiştiren commit'lere `[skip ci]` ekleyin.

---

## Yol Haritası

[PROJE_REHBERI.md](PROJE_REHBERI.md) dosyasında belgelenen planlar:

| Hedef sürüm | Plan |
| --- | --- |
| v1.1.0 | MEB 2024 3. ve 4. harf gruplarının tamamlanması |
| v1.2.0 | Çocuk bazlı okuma ilerleme özeti ve veli istatistik ekranı |
| v1.3.0 | Kalıcı release imzalı APK ve `targetSdk 35+` güncellemesi |

---

## Lisans

Lisans belirtilmemiş. Depoda bir `LICENSE` dosyası bulunmamaktadır.
