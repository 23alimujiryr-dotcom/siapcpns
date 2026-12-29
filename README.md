# SiapCPNS — Web Belajar & Simulasi CAT SKD

Aplikasi web statis satu file (`index.html`) tanpa dependensi build untuk latihan SKD CPNS berbasis **KepmenPANRB Nomor 674 Tahun 2026**.

## Fitur
- 36 bank soal orisinal: TWK (12), TIU (12, termasuk *Penalaran Induktif* dan *Penalaran Matriks 3×3*), dan TKP (12, bobot skor 1–5 per opsi).
- Mode Belajar (alasan kesalahan instan) & Mode Simulasi CAT (acak, timer proporsional, penanda ragu-ragu).
- Evaluasi keseluruhan: total skor, benar/salah/kosong, proyeksi passing grade 550, grafik akurasi, dan riwayat lokal (`localStorage`).
- Kalkulator Passing Grade interaktif, kisi-kisi resmi 2026, dan daftar referensi.
- Dukungan otomatis mode terang & gelap (dengan tombol toggle di header).

## Cara Deploy Menjadi Situs Publik (Gratis)
1. **GitHub Pages**: Upload folder ini ke repositori GitHub → *Settings* → *Pages* → pilih branch `main` folder `/` → Simpan.
2. **Netlify Drop**: Buka `app.netlify.com/drop` lalu seret folder `siapcpns-site` (atau file `index.html`) untuk langsung mendapat URL `https://*.netlify.app`.
3. **Cloudflare Pages / Vercel**: Hubungkan repositori atau unggah folder ini tanpa perlu build command.
