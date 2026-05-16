# 🎮 Harften Harfe - Kelime Bulmaca Oyunu

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-green?style=for-the-badge)](#)

**Harften Harfe**, Flutter ile geliştirilmiş, oyuncuların kelime dağarcığını ve analitik düşünme becerilerini test eden dinamik bir mobil kelime bulmaca oyunudur. Proje; hem algoritma tasarımı (graf tabanlı kelime merdiveni) hem de veri madenciliği (TDK sözlük entegrasyonu botu) unsurlarını barındıran, production-ready niteliğinde profesyonel bir portfolyo çalışmasıdır.

---

## 🌟 Öne Çıkan Özellikler & Oyun Modları

### 1. 🪜 Merdiven Modu (Ana Oyun)
* **Algoritma Mantığı:** Oyuncuya bir başlangıç kelimesi (Örn: `MASAL`) ve bir hedef kelime (Örn: `YATAK`) verilir.
* **Kural:** Her basamakta önceki kelimenin yalnızca **bir harfini değiştirerek** ve her adımda anlamlı yeni bir kelime üreterek hedef kelimeye en optimum hamle sayısıyla ulaşılması gerekir.
* **TDK Entegrasyonu:** Her basamaktaki hedef kelimenin TDK sözlük anlamı oyuncuya ipucu olarak sunulur.

### 🧩 2. Çengel Modu (Mini Oyun)
* Seviye motoru tarafından dinamik olarak oluşturulan bir çengel bulmaca matrisi yapısı.
* Tabloda gizlenmiş kelimeleri bularak kilitli harflerden "Gizli Şifre"yi çözme mekanizması.

### 🛍️ 3. Dükkan & Kozmetik Sistemi
* Oyun içi kazanılan altınlarla (🪙) veya gizemli sandıklar açılarak alınabilen özelleştirmeler:
    * **Temalar:** Dinamik HSV renk uzayı formülleriyle üretilen canlı degrade arka planlar.
    * **Klavyeler:** Temaya uyum sağlayan özel tasarımlı oyun içi klavyeler.
    * **Çerçeveler:** Oyuncu profil resmini süsleyen ve lig derecesine göre şekillenen özel çerçeve tasarımları.

### 🎡 4. Günlük Çark & Can Sistemi
* Günde bir kez çevrilebilen, ödül (altın/can) kazandıran şans çarkı bileşeni.
* Hatalı tahminlerde azalan ve her 15 dakikada bir otomatik yenilenen (zamana dayalı state yönetimi) can mekanizması.

### 🛠️ 5. Geliştirici Otomasyon Araçları (Scripts)
Proje, manuel veri girişini sıfıra indiren özel Dart betikleri içerir:
* `real_level_generator.dart`: Kelimeler arasındaki tek harf farklarını bir Graf (Graph) yapısına dönüştürür ve BFS (Breadth-First Search) algoritması kullanarak 500 benzersiz, kısa yollu ve çözülebilir seviye üretir.
* `dictionary_maker.dart`: Oluşturulan seviyelerdeki tüm benzersiz kelimeleri filtreler ve TDK API'sine (`sozluk.gov.tr`) asenkron istekler (anti-blokaj bot başlıkları ile) atarak otomatik olarak `anlamlar.json` sözlük dosyasını oluşturur.

---

## Görseller
<img width="399" height="712" alt="image" src="https://github.com/user-attachments/assets/1e3ba822-966f-485d-86fb-f636214564cc" />
<img width="399" height="711" alt="image" src="https://github.com/user-attachments/assets/0e2066fd-04d2-4332-ac0a-e88e909adf99" />
<img width="400" height="713" alt="image" src="https://github.com/user-attachments/assets/657fcfb9-a9bf-48f1-9b06-96db1e5c96f4" />
<img width="402" height="713" alt="image" src="https://github.com/user-attachments/assets/c87cc697-ae90-47eb-ac52-aef4875254ca" />
<img width="401" height="711" alt="image" src="https://github.com/user-attachments/assets/9d045b76-ca1d-4de7-8d3b-45e07ad867a5" />
<img width="399" height="711" alt="image" src="https://github.com/user-attachments/assets/6d940f96-32b3-4cf4-94b3-abc5890341db" />
<img width="398" height="711" alt="image" src="https://github.com/user-attachments/assets/479bb239-f2e3-469e-8d45-3cfb8da3e05d" />
<img width="400" height="712" alt="image" src="https://github.com/user-attachments/assets/f64ccd33-3e2b-4069-a6a6-86bf37862fac" />


## 🏗️ Proje Mimarisi & Klasör Yapısı

```text
lib/
├── main.dart                      # Uygulama giriş noktası, tema ve global konfigürasyonlar
├── screens/                       # Arayüz (UI) Ekranları
│   ├── home_screen.dart           # Ana menü ve navigasyon merkezi
│   ├── game_screen.dart           # Merdiven modu oyun alanı ve klavye yönetimi
│   ├── mini_game_screen.dart      # Çengel bulmaca ekranı ve matris mantığı
│   ├── level_selection_screen.dart# Seviye seçimi (Kilitli/Açık dinamik grid)
│   ├── shop_screen.dart           # Kozmetik mağazası ve satın alım yönetimi
│   ├── lucky_wheel_screen.dart    # Özel boyama (CustomPainter) içeren şans çarkı
│   └── collection_screen.dart     # Oyuncu profili, bulunan kelimeler koleksiyonu ve Lig sistemi
├── utils/                         # Veri ve Durum Yönetimi (State & Helpers)
│   ├── player_data.dart           # SharedPreferences tabanlı yerel veri saklama ve can yenileme
│   ├── game_logic.dart            # Kelime doğrulama ve seviye yükleme algoritmaları
│   ├── sound_manager.dart         # Ses efektleri tetikleyicisi (Mute/Unmute kilit mekanizması)
│   └── ad_service.dart            # Google Mobile Ads (AdMob) entegrasyon servisi
├── widgets/                       # Yeniden Kullanılabilir Arayüz Bileşenleri
│   ├── win_dialog.dart            # Bölüm sonu başarı ve emoji tabanlı sonuç paylaşım ekranı
│   └── shake_widget.dart          # Hatalı işlemlerde çalışan sarsıntı (shake) animasyonu
└── scripts/                       # Geliştirici Otomasyon Araçları
    ├── word_pool.dart             # Kelime havuzu veritabanı
    ├── real_level_generator.dart  # Graf tabanlı otomatik seviye üretim motoru
    └── dictionary_maker.dart      # TDK Sözlük veri madenciliği botu


