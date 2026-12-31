# DevQuest Android

Project Android Kotlin yang menjalankan website DevQuest asli melalui Android WebView.

## Struktur

- `app/src/main/assets/Game.html` — salinan website sumber yang dibundel ke APK.
- `app/src/main/java/com/devquest/app/MainActivity.kt` — host WebView dan integrasi tombol Back.
- `app/src/main/res/` — ikon aplikasi, tema, dan splash screen.
- `.github/workflows/android.yml` (di root repository) — CI dan publikasi APK.

## Fitur website yang dipertahankan

Audit awal terhadap `Game.html` menemukan:

- Dashboard.
- Jalur Belajar dengan tiga level: Pemula, Menengah, dan Mahir.
- Sembilan materi belajar (tiga materi per level), termasuk teks, estimasi waktu, dan praktik.
- Assessment per level dengan tiga soal pilihan ganda per level, skor, status kelulusan, serta pembahasan jawaban.
- Progres Saya yang menghitung materi selesai dan skor terbaik selama sesi aktif.
- Filter level, navigasi desktop/mobile, dialog materi dan assessment, serta ilustrasi SVG.

**Batasan dari website sumber:** progres dan skor hanya disimpan dalam state React selama sesi. Memuat ulang halaman mengatur ulang progres. Port Android ini mempertahankan perilaku sumber dan tidak mengubahnya menjadi penyimpanan permanen.

## Build lokal

Persyaratan: JDK 17, Android SDK 35, dan Gradle 8.9.

```bash
cd android
gradle assembleDebug
gradle assembleRelease
```

APK release: `app/build/outputs/apk/release/app-release.apk`.

## GitHub Actions dan Release

- Push ke `main` yang mengubah `android/**` atau workflow ini menjalankan build APK.
- Pull request menjalankan build dan mengunggah APK sebagai Actions Artifact.
- Build sukses pada push ke `main` membuat GitHub Release otomatis dengan `make_latest: true`.
- Format versi/tag: `0.1.<run_number>` / `v0.1.<run_number>`.
- Nama APK: `DevQuest-<version>.apk`.
- Workflow memakai JDK 17, Gradle 8.9, dan pola artifact/release yang serupa dengan repository KeepLife.

Build release saat ini menggunakan debug signing agar APK dapat diinstal untuk pengujian. Sebelum distribusi Play Store atau update produksi, ganti ke release keystore privat melalui GitHub Actions Secrets. Jangan commit keystore atau password ke repository.

## Mobile UI

Pada layar ponsel, aplikasi memakai navigasi bawah untuk Dashboard, Jalur Belajar, Assessment, dan Progres. Tombol aksi mengambang membuka Jalur Belajar, sedangkan tombol menu pada header membuka drawer sheet. Layout konten, hero, dialog, ruang sentuh, dan safe area bawah disesuaikan untuk layar kecil. Navigasi sidebar desktop tetap dipertahankan pada layar lebar.
