# 🌙 Quran & Arabic Quest

A fun, self-guided app that helps children learn **Arabic letters, joined words, Arabic & Quranic sentences, essential Tajweed and all 114 Surahs**, step by step from zero.

## ✨ Features
- **7-level Quest Map.** Start from zero, jump to any level, or take the 6-question *Find My Level* check.
  1. Alphabet Island: 28 letters × 4 shapes, plus the Letter & Sound Hunter game
  2. Vowel Valley: Harakat, Sukoon, Shaddah, Tanween, Madd, plus the Vowel Catcher game
  3. Word & Qaida Bridge: Word Builder and Sound-to-Word matching
  4. Sentence Builder: word-by-word meanings and Sentence Scramble
  5. Tajweed Studio: Qalqalah, Ghunnah, Madd, Heavy/Light Laam, Ikhfa, Idgham, Iqlab, and Spot the Rule
  6. Starter Surahs & Hifz: Repeat 1×/3×/5×, Listen & Repeat, Memory Test, Verse Order puzzle, Mark Memorised
  7. All 114 Surahs Explorer (search and filter by Juz, type and length), vocab flashcards, Daily Mission
- **On-demand voice.** Listen buttons everywhere, spoken hints, slow speech, Alafasy recitation, and microphone practice.
- **Multiple child profiles** with stars, badges, streaks, plus export, import and reset.
- **Kind feedback.** Wrong answers are never punished.
- Day / Calm Night mode, and transliteration and translation that can be turned on or off.
- Works offline for letters, vowels, words, sentences, Tajweed and 14 starter Surahs.

## 📁 Project layout
```
web/       The app (single-file index.html) + PWA manifest, service worker, icons
android/   Android WebView wrapper with native text-to-speech, speech recognition & file saving
.github/workflows/android-apk.yml   Builds the APK in the cloud on every push
render.yaml                          Render static-site blueprint (publishes /web)
```

## 📱 Install on Android
1. On your phone, open **Releases → latest** in this repository.
2. Tap **QuranQuest.apk** to download it, then open it and allow *Install unknown apps* if asked.
3. For the Arabic voice: go to **Settings › Text-to-speech › Google › Install voice data › Arabic**.

Every push to `main` builds a new APK. It installs over the old one and keeps progress.

## 🌐 Website (Render)
Connect this repo in Render as a **Blueprint** (it reads `render.yaml`), or create a **Static Site** with publish directory `web`. On Android Chrome you can also tap **⋮ › Add to Home screen** to install the website like an app.

## 🛠️ Build the APK yourself
Requires JDK 17, the Android SDK and Gradle 8.7+:
```bash
cd android
gradle assembleRelease
# → android/app/build/outputs/apk/release/app-release.apk
```
`android/app/sideload.keystore` is a shared sideloading key (password `android`). **Make your own private key before publishing to Google Play.**

## 📖 Data sources
- Quran text and translations: [AlQuran Cloud API](https://alquran.cloud/api) (Uthmani, Saheeh International, transliteration)
- Recitation: Mishary Rashid Alafasy via the Islamic Network CDN
