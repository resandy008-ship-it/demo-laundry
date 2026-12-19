# Demo: Aplikasi Laundry ("Laundry Kita")

Demo statis (HTML/CSS/JS, tanpa build) untuk prospek usaha laundry kiloan/satuan yang mau sistem kasir + cek status online.
Nama usaha dan pelanggan semuanya fiktif. Label "DEMO — Data Contoh" ada di bagian atas tiap halaman.

## Cara buka
Buka `index.html` langsung di browser (double-click), tidak perlu server atau build step.

## Halaman
- `index.html` (mobile-first, untuk pelanggan) — Masukkan nomor nota (cth: `LDY-SEED1`), tampil status cucian sebagai timeline 4 tahap (Diterima → Dicuci → Disetrika → Siap Diambil), jenis cucian, total, dan estimasi selesai.
- `kasir.html` (untuk laptop kasir) — Form terima cucian baru: nama & WA pelanggan, jenis (Kiloan atau Satuan per item: selimut/bed cover/jaket/boneka/sepatu), layanan (Reguler/Express), total dan estimasi otomatis terhitung. Tombol "Buat Nota" membuat nota dengan kode unik, bisa dicetak (print browser) atau dikirim ke WhatsApp pelanggan.
- `admin.html` — Rekap pendapatan hari ini (jumlah nota & total pendapatan), tab filter per status, daftar cucian dengan tombol "Lanjut ke status berikutnya" untuk mensimulasikan progres cucian.

## Data & alur
Semua katalog layanan dan harga contoh ada di `data.js`. 6 nota contoh (`LDY-SEED1`..`LDY-SEED6`) sudah diisi dengan status berbeda-beda dan jam dibuat dihitung mundur dari sekarang, jadi rekap pendapatan hari ini selalu terlihat hidup kapan pun dibuka.

Cucian baru yang dibuat dari `kasir.html`, dan perubahan status dari `admin.html`, disimpan di `localStorage` browser supaya ketiga halaman (kasir, admin, cek status) bisa saling melihat data yang sama selama sesi yang sama (tanpa perlu server/database sungguhan).

## Verifikasi
`check.py` (Playwright) menguji: cek status pakai nomor nota (ditemukan status "siap" & "diterima", dan nomor tidak ada), alur kasir buat nota kiloan dan satuan (hitung harga otomatis benar), dan panel admin (rekap, filter tab, tombol "Lanjut" memindahkan cucian ke status berikutnya) — pada lebar 375px dan 1280px, dengan screenshot ke folder `draf/`.
