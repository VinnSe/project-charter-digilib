# Skrip Demo — P15 DIGILIB

Tujuan: membuktikan alur utama berjalan pada build yang sudah diperbaiki, dalam
maksimal 4 menit, dengan satu alur normal, satu skenario negatif, dan satu
pemulihan dari gangguan (PDF bagian 6; slide 8 dan 9).

## Lingkungan dan data

| Item | Nilai |
|---|---|
| Build | `v2-fixes` / `7819145` — folder `D:/digilib-pjbl-v2` |
| URL | `http://127.0.0.1:8002` |
| Database | `digilib_v2` (terpisah dari `digilib_v1` di port 8001) |
| Akun anggota | `student@gmail.com` / `12345678` (data rekaan) |
| Akun admin | `admin@gmail.com` / `12345678` (data rekaan) |
| Buku uji | `BK-001` |
| Sumber data | `01-test-plan/test-plan.md` — seluruhnya rekaan/demo |

## Persiapan sebelum tampil

- [ ] Server `v2` aktif di port 8002 dan database `digilib_v2` siap.
- [ ] Akun `student@gmail.com` dan `admin@gmail.com` bisa login.
- [ ] `BK-001` tersedia; stok habis tidak dipakai pada alur normal.
- [ ] Delapan screenshot cadangan ada di `03-evidence/P13-screenshots/`.
- [x] Video demo sudah direkam: `03-evidence/video-demo-p15.mp4` (2:00,8);
  pakai screenshot bila video gagal diputar.
- [ ] Jangan debug di depan audiens. Ulangi dari screenshot cadangan.

## Langkah demo (total 4 menit)

| # | Waktu | Aksi | Hasil diharapkan | Cadangan bila gagal |
|---|---|---|---|---|
| 1 | 0:00–0:30 | Buka `http://127.0.0.1:8002/login`, login sebagai `student@gmail.com` | Redirect ke dashboard; nama akun tampil | Tunjukkan `E-RT-03-v2.png` dan jelaskan status akhir transaksi |
| 2 | 0:30–1:00 | Klik menu Pinjam `/borrow` | Transaksi dibuat, redirect ke `/cart`, session `code_borrow` terisi (AC-01) | `E-RT-03-v2.png` — baris transaksi ber-centang di `/report` |
| 3 | 1:00–1:40 | Cari `BK-001`, klik Ambil, kirim `/add-cart` | Buku masuk keranjang, `being_borrowed` bertambah (INT-02, AC-02) | `E-RT-02-v2.png` — buku ditemukan dengan stok tersedia |
| 4 | 1:40–2:10 | **Pemulihan:** kirim `BK-001` untuk kedua kalinya | Duplikasi ditolak, jumlah detail tetap 1 (INT-03) | `E-RT-02-v2.png` — kondisi keranjang stabil |
| 5 | 2:10–2:50 | Klik selesaikan `/add-borrow` | Status transaksi menjadi 1, session dihapus, redirect `/report` (INT-05) | `E-RT-03-v2.png` — centang dan tombol Detail hilang |
| 6 | 2:50–3:20 | Buka `/report` | Riwayat peminjaman tampil, status selesai (SYS-01) | `E-RT-03-v2.png` |
| 7 | 3:20–4:00 | **Skenario negatif:** logout, login `admin@gmail.com`, buka `/borrow` | Halaman Forbidden, HTTP 403 (SYS-02, DEF-01) | `E-RT-01A-v2.png` — tab Forbidden dengan address bar 8002 |

Screenshot cadangan tambahan: `E-RT-01B-v2.png` untuk penolakan anggota di
`/add-book` (SYS-03, AC-03) bila dosen meminta contoh arah sebaliknya.

## Penutup demo dan tanya jawab

- Simpan bukti yang ditunjukkan: `E-RT-01A-v2.png`, `E-RT-02-v2.png`, `E-RT-03-v2.png`.
- Jawab pertanyaan dengan ID bukti, bukan ingatan. Contoh: "Pass rate 100%"
  merujuk `03-evidence/P13-v2/E-P13-v2-PHPUnit.log`.
- Jika tidak tahu, akui dan janjikan tindak lanjut; jangan mengarang angka.

## Status

Skrip dan screenshot cadangan sudah lengkap. Video demo sudah direkam di
`03-evidence/video-demo-p15.mp4` (2:00,8, build `v2-fixes`) beserta metadata dan
SHA-256 di `03-evidence/video-demo-p15.md`. Tidak ada klaim bahwa video
sudah diunggah ke LMS; unggah masih menjadi tugas kelompok.
