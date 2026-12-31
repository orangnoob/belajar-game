# DevQuest — Akademi Game Dev

Website pembelajaran game development dengan versi aplikasi Android berbasis Kotlin dan WebView.

## Website

Buka `Game.html` untuk menjalankan versi web. Konten dan antarmuka web asli tetap menjadi sumber utama aplikasi Android.

## Android

Project Android berada di folder [android/](android/).

- Kotlin + Android WebView.
- Website asli dibundel secara lokal di `android/app/src/main/assets/Game.html`.
- Ikon aplikasi dan splash screen DevQuest.
- GitHub Actions membangun APK setiap ada push ke `main` yang mengubah folder `android/`.
- Build sukses otomatis dipublikasikan sebagai GitHub Latest Release dengan APK terlampir.

Lihat [panduan Android](android/README.md) dan [audit fitur sumber](android/FEATURE_AUDIT.md).

## Catatan

Progres dan skor pada website sumber hanya berlaku selama sesi aktif. Versi Android mempertahankan perilaku tersebut; reload aplikasi mereset progres dan skor.
