# Video Demo P15 — DIGILIB

File: `03-evidence/video-demo-p15.mp4`  
Direkam: 30 November 2026.  
Sumber alur: `07-refleksi/skrip-demo.md` (7 langkah, alur normal + negatif + pemulihan).

## Identitas build

| Item | Nilai |
|---|---|
| Build | `v2-fixes` / `7819145` (worktree `D:/digilib-pjbl-v2`) |
| URL | `http://127.0.0.1:8002` |
| Database | `digilib_v2`, akun `student@gmail.com` dan `admin@gmail.com` (rekaan) |
| Durasi | 120,82 detik (2:00,8) |
| Resolusi | 1280 × 720, H.264 + AAC |
| Ukuran | 1.524.113 byte |
| SHA-256 | `7d38a672f17605cfa17546b244939e51ed739697d13e2cae714694ac4c43d8a1` |

## Cara merekam

Layar aplikasi direkam dari sesi browser sungguhan yang menjalankan build
`v2-fixes` di port 8002, bukan dari PHPUnit in-memory dan bukan dari screenshot
statis. Frame diambil lewat `Page.startScreencast` pada CDP browser, lalu
dirangkai dengan ffmpeg menjadi MP4. Narasi dibuat dengan text-to-speech (TTS,
penyedia `edge`) dari kalimat yang mengikuti skrip demo; suara aplikasi tidak
dirakam. Caption dan identitas build ditanam di dalam frame supaya video tetap
dapat diverifikasi tanpa pembukaan deskripsi.

## Kronologi sesuai skrip

| Menit | Langkah | Bukti yang sesuai |
|---|---|---|
| 0:00–0:09 | Judul: build, commit, URL, sumber skrip | `README.md` repo |
| 0:09–0:28 | Login `student@gmail.com`, tampil dashboard | `E-AC-01` |
| 0:28–0:39 | Klik Pinjam: `/borrow` membuat transaksi, redirect `/cart` | `E-AC-01` |
| 0:39–0:52 | Cari `BK-001`, klik Ambil, stok tersedia berkurang | `E-INT-02`, `E-AC-02` |
| 0:52–1:05 | Kirim `BK-001` kedua kali, duplikasi ditolak | `E-INT-03` |
| 1:05–1:30 | Simpan: status transaksi 1, session dihapus, redirect `/report` | `E-INT-05` |
| 1:30–1:37 | `/report` menampilkan riwayat peminjaman | `E-SYS-01` |
| 1:37–1:45 | Logout, login `admin@gmail.com` | — |
| 1:45–1:55 | Admin membuka `/borrow`, halaman 403 Forbidden | `E-SYS-02`, DEF-01 |
| 1:55–2:01 | Penutup dan penunjuk bukti | `P13-v2/` |

## Verifikasi setelah eksekusi

Database `digilib_v2` berisi tepat 1 transaksi dengan 1 detail, status `1`,
dan `BK-001` bertanda `being_borrowed = 1`. Itu membuktikan pengiriman kedua
ditolak (jika diterima, jumlah detail akan menjadi 2). Frame klaim 403 sudah
diperiksa: menampilkan teks `403 | HALAMAN INI HANYA UNTUK PEMINJAM.` beserta
caption langkah 7 dan label build `v2-fixes 7819145`.

Video ini melengkapi bukti visual P13 (`P13-screenshots/`) dan tidak
menggantikan log PHPUnit atau bukti JSON. Narasi adalah suara sintetis, bukan
diktean anggota; tidak ada klaim bahwa anggota merekam suara sendiri.
