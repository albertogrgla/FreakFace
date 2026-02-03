# Freak Face 😠😊

Yüz ifadesi eşleştirme oyunu — Web (Three.js) + Android (Expo).  
A face-matching game — Web (Three.js) + Android (Expo).

---

## 🇹🇷 Türkçe

### Oyun Hakkında

**Freak Face**, yıllar önce Java ile Android Studio'da yazılmış bir oyunun modern **Three.js** ile yeniden yazılmış halidir. Ekranda dönen suratlardan, altta gösterilen **hedef surat**la eşleşenlere tıklayarak puan kazanırsınız. Her seviyede zaman sınırı ve hedef puan vardır.

### Özellikler

- **3D grafikler** — Three.js ile havada dönen emoji suratlar
- **30 seviye** — Zorluk artan seviyeler
- **Kayıt** — Oyun ilerlemesi cihazda saklanır (sunucuya gönderilmez)
- **Ses** — Web Audio API ile ses efektleri
- **Nasıl Oynanır & Ayarlar & Hakkında** — Menü ekranları
- **Google AdMob** — Seviye sonrası reklam (isteğe bağlı)
- **Android uygulaması** — Expo + WebView ile AAB/APK üretimi

### Teknolojiler

- **Web:** HTML5, CSS3, JavaScript, Three.js (r128), Web Audio API  
- **Mobil:** Expo (React Native), WebView, EAS Build  
- **Reklam:** Google AdMob (interstitial)



### Proje Yapısı

```
FreakFace/
├── index.html          # Ana web sayfası
├── styles.css          # Stiller
├── game.js             # Oyun mantığı + Three.js
├── FreakFaceIcon.png   # Uygulama ikonu
├── expo-app/           # Expo (Android) projesi
│   ├── App.js          # WebView ile oyun
│   ├── app.json        # Expo yapılandırması
│   ├── assets/         # İkon, splash
│   ├── scripts/        # bundle-web script
│   └── EXPO_BUILD.md   # AAB talimatları
├── AAB_BUILD.md        # (Capacitor) AAB notları
└── README.md           # Bu dosya
```

### Yapımcılar

- **Alper Görgülü**  
- **Emre Taşbaş**

### Lisans

Bu proje eğitim / kişisel kullanım amaçlıdır.

---

## 🇬🇧 English

### About the Game

**Freak Face** is a face-matching game, originally written in Java for Android Studio and now rebuilt with **Three.js**. Match the **target face** shown at the bottom by tapping the matching faces spinning on screen. Each level has a time limit and a target score.

### Features

- **3D graphics** — Three.js with floating emoji faces
- **30 levels** — Increasing difficulty
- **Save progress** — Stored on device only (not sent to any server)
- **Sound** — Web Audio API for effects
- **How to Play, Settings, About** — Menu screens
- **Google AdMob** — Optional interstitial ads after levels
- **Android app** — Expo + WebView for AAB/APK builds

### Tech Stack

- **Web:** HTML5, CSS3, JavaScript, Three.js (r128), Web Audio API  
- **Mobile:** Expo (React Native), WebView, EAS Build  
- **Ads:** Google AdMob (interstitial)



### Project Structure

```
FreakFace/
├── index.html          # Main web page
├── styles.css          # Styles
├── game.js             # Game logic + Three.js
├── FreakFaceIcon.png   # App icon
├── expo-app/           # Expo (Android) project
│   ├── App.js          # WebView wrapper
│   ├── app.json        # Expo config
│   ├── assets/         # Icon, splash
│   ├── scripts/        # bundle-web script
│   └── EXPO_BUILD.md   # AAB instructions
├── AAB_BUILD.md        # (Capacitor) AAB notes
└── README.md           # This file
```

### Authors

- **Alper Görgülü**  
- **Emre Taşbaş**

### License

This project is for educational and personal use.
