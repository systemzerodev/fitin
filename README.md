# FitIn

![FitIn — Pelacak Kalori & Progres](./assets/readme-thumbnail.png)

Web app (PWA) pencatat kalori, porsi makan harian Indonesia, air minum, dan progres berat badan yang ringan dan ramah untuk pemula.

> Catatan: Angka estimasi kalori dan nutrisi di aplikasi ini hanya sebagai panduan harian, bukan pengganti saran dokter atau ahli gizi.

## Fitur Utama (MVP v1.0)
- Kalkulator kebutuhan kalori harian (rumus Mifflin-St Jeor) dengan batas bawah kalori aman
- Catatan makan menu harian Indonesia dengan satuan porsi lokal
- Pelacak air minum harian dan riwayat berat badan
- Mode Tamu lokal (`localStorage`) dan opsi sinkron akun dengan Supabase
- Ekspor kartu progres mingguan ke gambar PNG
- Mode terang & gelap serta siap dipasang ke layar utama HP (PWA)

## Teknologi
- HTML, CSS, dan JavaScript murni (tanpa build step)
- PWA (`manifest.json` dan Service Worker)
- GitHub Pages (hosting statis)
- Supabase (opsional untuk akun & database dengan Row Level Security)

## Menjalankan Secara Lokal
Gunakan server lokal agar `manifest.json`, Service Worker, dan pembacaan `data/foods.json` berjalan normal (misalnya ekstensi **Live Server** di VS Code atau `npx serve .`).