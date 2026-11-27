# ⚡ MARATON · Canlı Bilgi Yarışması (Web & Mobil PWA)

**MARATON**, 431 benzersiz sorudan oluşan havuzu, 3 aşamalı baraj sistemi, sürpriz **+500 puanlık Joker Sorusu**, ses efektleri ve **Firebase Realtime Database** destekli çoklu oyuncu odalarıyla hem bilgisayarda hem de mobil cihazlarda uygulama olarak kurulabilen (PWA) bir bilgi yarışmasıdır.

---

## 🚀 Özellikler

* **431 Benzersiz Soru Havuzu:** Genel Kültür (271), Tarih (100 - Ortaokul, Lise ve Üniversite düzeyi), Matematik Problemleri (15), Türkçe (15), Fen Bilgisi (15) ve Sosyal Bilgiler (15).
* **Tekrarsız Akıllı Soru Seçimi:** Her yeni yarışmada daha önce sorulan sorular `localStorage` hafızasında tutulur; böylece havuzdaki tüm sorular bitene kadar **her yarışmada tamamen farklı 15 soru** gelir.
* **3 Etap & Baraj Sistemi:**
  * **1. Etap (1–5. Sorular):** Soru başı **40 Puan** (20 saniye) — **5. Soru Sonu: 200 Puan Barajı**
  * **2. Etap (6–10. Sorular):** Soru başı **60 Puan** (25 saniye) — **10. Soru Sonu: 500 Puan Barajı**
  * **3. Etap (11–15. Sorular):** Soru başı **100 Puan** (30 saniye) — **Final: 1000 Puan**
* **Sürpriz Joker Sorusu (+500 Ekstra Puan):** Her yarışmada rastgele bir soruda ortaya çıkar; doğru bilene ekstra **+500 Puan** kazandırır.
* **Çoklu Oyuncu (Multiplayer):** Oda kodu (`MRT...`) oluşturarak arkadaşlarınızla ortak zamanlayıcı ve canlı sıralama tablosu eşliğinde yarışabilirsiniz.
* **Mobil Kurulum (PWA):** Android ve iOS cihazlarda ana ekrana eklenerek tam ekran mobil uygulama gibi çalışır ve çevrimdışı oynanabilir.

---

## 📦 Paket İçeriği

```text
maraton_github_paketi/
├── index.html               # Ana uygulama (431 soru + Firebase + PWA)
├── manifest.json            # Mobil uygulama manifest dosyası
├── sw.js                    # Çevrimdışı çalışma (Service Worker)
├── README.md                # Proje tanıtımı ve GitHub Pages kurulumu
├── NASIL_OYNANIR.md         # Detaylı oyun kuralları ve mobil kurulum rehberi
└── icons/
    ├── icon-192.png         # Android / PWA uygulama ikonu (192x192)
    ├── icon-512.png         # Yüksek çözünürlüklü uygulama ikonu (512x512)
    └── apple-touch-icon.png # iOS Safari ana ekran ikonu (180x180)
```

---

## 🌐 GitHub Pages ile Yayına Alma

1. GitHub hesabınızda `maraton-yarisma` adında yeni bir **Public** depo (repository) oluşturun.
2. Bu ZIP paketinin içindeki **tüm dosya ve klasörleri** (`index.html`, `manifest.json`, `sw.js`, `README.md`, `NASIL_OYNANIR.md` ve `icons/` klasörü) deponun ana dizinine yükleyin.
3. Deponuzda **Settings > Pages** sekmesine gidin.
4. **Build and deployment > Source** kısmından **Deploy from a branch** seçeneğini, dal olarak `main` ve klasör olarak `/ (root)` seçip **Save** butonuna basın.
5. Birkaç dakika içinde siteniz `https://kullaniciadiniz.github.io/maraton-yarisma/` adresinde yayına girecektir.

---

## 📱 Telefona Uygulama Olarak Kurma

* **Android (Chrome):** Yayınlanan siteyi açın, sağ üstteki **⋮ (Üç Nokta)** menüsünden **"Ana ekrana ekle"** veya **"Uygulamayı yükle"** seçeneğine dokunun.
* **iPhone / iPad (Safari):** Siteyi Safari'de açın, alt ortadaki **Paylaş** simgesine dokunun ve **"Ana Ekrana Ekle"** seçeneğini seçin.

---

© Oğuz Bulut
