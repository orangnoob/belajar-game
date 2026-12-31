# Audit Fitur Website — DevQuest

Sumber audit: `Game.html` (644 KB, React production bundle, Tailwind CSS, inline SVG).

## Struktur dan dependensi

- Satu dokumen HTML mandiri dengan React dan React DOM yang sudah dibundel dalam inline ES module.
- CSS/Tailwind sudah dibundel inline.
- Tidak ditemukan impor modul eksternal atau API backend dalam bundle yang diaudit.
- Google Fonts dimuat dari `fonts.googleapis.com`; font fallback tetap tersedia jika perangkat offline.
- UI utama dirender ke elemen `#root`.

## Inventaris fitur

| Area | Fitur yang ditemukan |
| --- | --- |
| Dashboard | Hero, tombol mulai/lanjut belajar, ringkasan level/materi/assessment |
| Navigasi | Dashboard, Jalur Belajar, Assessment, Progres Saya; menu mobile |
| Kurikulum | 3 level: Pemula, Menengah, Mahir |
| Materi | 3 materi per level; isi, estimasi waktu, latihan praktik, tandai selesai, lanjut materi |
| Assessment | 3 soal pilihan ganda per level, navigasi soal, skor, kelulusan, jawaban benar dan pembahasan, ulangi tes |
| Progres | Persentase materi selesai dan skor terbaik per level |
| Filter | Semua Level atau level tertentu |
| Visual | Ilustrasi SVG inline, ikon, dialog HTML, layout responsif |

## Perilaku data

Status materi selesai dan skor disimpan dalam React component state saja. Tidak ada mekanisme persistensi localStorage, IndexedDB, atau backend pada bundle yang diperiksa. Reload halaman mereset progres. Implementasi Android tidak menambahkan persistensi agar perilaku asli tidak berubah.

## Risiko dan batasan integrasi

- Font Google memerlukan koneksi internet; fallback CSS digunakan saat offline.
- Semua interaksi utama berjalan di dalam WebView dari file lokal.
- Navigasi link HTTP/HTTPS eksternal dialihkan ke browser perangkat.
- Perlu pengujian perangkat untuk dialog HTML, keyboard/back, viewport, font, dan tampilan di berbagai ukuran layar.
