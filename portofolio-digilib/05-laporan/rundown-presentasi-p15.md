# Rundown Presentasi P15 — DIGILIB

Tujuan: kelima anggota tidak kehilangan arah. Presentasi 15 menit + tanya jawab 5 menit.
Pembawa acara / penjaga waktu: **Ahdan**. Isi diambil dari `presentasi-p15.pptx` (10 slide)
dan `07-refleksi/skrip-demo.md`. Struktur mengikuti PDF bagian 6.

Aturan main:
- Bukan laporan kemajuan. Jangan bilang "sekarang saya lapor P9". Bilang "metodenya begini, buktinya ini".
- Setiap angka yang disebut harus punya ID bukti. Kalau lupa, buka evidence index, jangan mengarang.
- Kalau demo gagal, pakai screenshot cadangan atau video. Jangan debug di depan audiens.

## Ringkasan waktu

| Menit       | Bagian                     | Slide | Pembicara | Asal materi     |
|-------------|----------------------------|-------|-----------|-----------------|
| 0:00–1:00   | Pembuka                    | 1–2   | Ahdan     | P9 + P13        |
| 1:00–3:00   | Metode dan rencana uji     | 3     | Dafit     | P9              |
| 3:00–6:00   | Hasil pengujian            | 4–5   | Fathan    | P9 + P12 + P13  |
| 6:00–9:00   | Keputusan dan implementasi | 6     | Ade       | P10 + P11 + P12 |
| 9:00–13:00  | Demo sistem                | 7     | Kelvin    | P13 + P15       |
| 13:00–15:00 | Penutup                    | 8     | Ahdan     | P14 + P15       |
| 15:00–20:00 | Tanya jawab                | 9–10  | Semua     | seluruh bukti   |

## Alur per bagian

### 0:00–1:00 — Pembuka (Ahdan, slide 1–2)

Naskah siap dibaca (~60 detik). Tanda kurung = arahan panggung, jangan dibacakan.

(Buka slide 1)

"Assalamualaikum warahmatullahi wabarakatuh, Ibu Fatima dan teman-teman. Saya M. Aovar Ahdan
— panggil saja Ahdan — dari Kelompok 4. Bersama empat rekan tim, hari ini kami menjawab satu
pertanyaan pemilik aplikasi: apakah DIGILIB versi ini layak diluncurkan?"

(Tunjuk kalimat keputusan di slide 1)

"Jawaban kami: Conditional Go untuk pilot, bukan rilis penuh. Artinya sistem dicoba dulu di
satu kelas selama satu minggu, dengan catatan peminjaman manual sebagai cadangan."

(Buka slide 2)

"Objeknya DIGILIB, lima modul yang saling terhubung: autentikasi dan role, katalog,
peminjaman, keranjang, dan laporan. Alurnya: login, pinjam buku, masuk keranjang,
selesaikan peminjaman, lalu lihat laporan."

(Tunjuk dua build di slide 2)

"Kami bandingkan `6e30775` sebagai baseline dan `7819145` sebagai perbaikan. Semua angka
yang kami tunjukkan — 8 dari 13, 13 dari 13, sampai status 403 — berasal dari
perbandingan kedua versi ini."

"Metode ujinya saya serahkan ke Dafit."

Catatan: kalau lupa digit commit, sebut "versi baseline" dan "versi perbaikan"; digitnya
ada di slide. Jangan menambah klaim "semua lolos", "selesai semua", atau "tanda tangan
sudah ada" di pembuka.

### 1:00–3:00 — Metode (Dafit, slide 3)

Naskah siap dibaca (~1:40–2:00). Tanda kurung = arahan panggung, jangan dibacakan.

(Tunjuk slide 3)

"Terima kasih, Ahdan. Saya Dafit. Metodenya saya jelaskan singkat supaya angka yang Fathan
sampaikan nanti bisa dipercaya.

Kami pakai tiga level pengujian. 
Integration menguji bagian yang disambung INT-01 misalnya:
login lalu pinjam, apakah transaksi benar-benar terbentuk. 

System menguji alur penuh sampai
laporan, lewat SYS-01. 

Acceptance menguji dari sisi pemakai: AC-01 anggota memulai
peminjaman, AC-03 anggota ditolak membuka halaman admin.

Jumlahnya 13 test: lima integration, lima system, tiga acceptance. Ada 27 assertion,
artinya 27 hal yang kami cek.

Skenario acceptance kami tulis Diberikan–Ketika–Maka. Contoh AC-01: diberikan akun anggota,
ketika membuka /borrow, maka transaksi dibuat dan diarahkan ke /cart.

Kami jalankan memakai PHPUnit 9.6.3 dengan database SQLite di memory, supaya setiap test
mulai bersih dan tidak menyentuh data asli. Suite yang sama kami jalankan di dua worktree
terpisah: `6e30775` sebagai baseline dan `7819145` sebagai versi perbaikan. Data uji rekaan:
`student@gmail.com`, `admin@gmail.com`, dan buku `BK-001` sampai `BK-006`; semuanya
tercantum di test plan.

Satu aturan yang kami pegang: file bukti ditulis sebelum assertion. Jadi walaupun test di v1
gagal, buktinya tetap tersimpan — gagal tidak berarti jejaknya ikut hilang.

Hasil dari 13 test itu ditunjukkan Fathan."

Catatan: kalau ditanya format GWT-nya, tunjuk `01-test-plan/test-plan.md` baris Acceptance dan
kolom Expected AC-01…AC-03 di `02-test-case/test-case.md`. Di kode tidak ada komentar
"Given/When/Then"; strukturnya setara dengan siap–lakukan–cek, misalnya INT-01 di
`tests/Feature/Pjbl/P9IntegrationTest.php`.

### 3:00–6:00 — Hasil (Fathan, slide 4–5)

(Tunjuk slide 4, gambar perbandingan v1 vs v2)
"Terima kasih, Ahdan. Saya Fathan. Sekarang hasil pengujiannya. 
Slide 4 menunjukkan perbandingan dua versi: v1 sebagai baseline, v2 sebagai perbaikan. 
Yang kita pantau adalah lulus atau gagal tiap level uji."

"v1: 13 test dijalankan, 8 lulus, 5 gagal. Artinya pass rate 61,5%."

(Tunjuk slide 5, tabel)

v2: 13 lulus, 0 gagal. Pass rate 100%.
Jauhi tipu daya: suite yang sama, 13 test dan 27 assertion, environment sama.
Yang berubah hanyalah kode perbaikan. Jadi perbedaannya itu jawabannya."
Lima test yang gagal di v1:

(Tunjuk tabel, sebut satu per satu)
INT-04: stok habis, barang yang dipinjam tidak jadi tercatat. 
INT-05: session code_borrow tidak dihapus, peminjaman terpotong. 
SYS-02: admin /borrow ditolak 403. SYS-03: anggota /add-book ditolak 403. 
AC-03: acceptance, anggota /add-book ditolak 403."

Akar penyebabnya: tiga gagal INT/SYS berasal dari pembatasan role. 
Kita pakai 5 Whys: kenapa anggota ditolak akses /add-book? Karena kriteria hak akses tidak masuk Definition of Done sejak requirement. 
Perbaikannya tiga: middleware role, validasi stok, dan hapus session."

(Tunjuk bukti)

Bukti:
E-INT-04
E-INT-05
E-SYS-02
E-SYS-03
E-AC-03 di folder P13-v2. 
Log PHPUnit: E-P13-v1-PHPUnit.log 
E-P13-v2-PHPUnit.log."

Nah, intinya: sebelum perbaikan, 5 dari 13 test gagal; sesudah perbaikan, 13 dari 13 lulus. 
Yang terbukti adalah perbaikan role benar-benar menghapus akses yang seharusnya ditolak."

(Tunjuk Ade, tindak lanjut)
Setelah ini, Ade bahas keputusan.

### 6:00–9:00 — Keputusan (Ade, slide 6)

(Tunjuk slide 6, kutipan keputusan)

Terima kasih, Ahdan. Saya Ade. Sekarang kita bahas keputusan: layak diluncurkan atau tidak?

(Tunjuk slide)
Keputusan awal: **No-Go untuk rilis penuh**. 
Kenapa? Karena tidak ada Critical, tetapi 3 Major masih terbuka, pass rate di bawah ambang, 
dan prosedur pemulihan belum dicoba di baseline."

"Tapi ini bukan akhir. Setelah P13, semua syarat untuk lanjut ke **Conditional Go** sudah terpenuhi, yaitu 5 syarat:"

"(Angkat 5 jari, sebut satu per satu)**
Syarat yang pertama: DEF-01, DEF-02, DEF-03 ditutup, dan dibuktikan di v2-fixes lewat regression P13.
Syarat kedua: pass rate minimal 95% di v2, dan hasilnya 100%.
Syarat ketiga: uji rollback sampai berhasil restore, dan berhasil.
Syarat keempat: UAT ditandatangani pemilik aplikasi, dan 5 dari 5 berhasil.
Syarat kelima: pelatihan admin dan anggota selesai, 5 dari 5 ada tanda tangan.

Strategi yang diusulkan: **pilot** di satu kelas selama satu minggu, dengan catatan peminjaman manual sebagai cadangan. 
Ini cara yang lebih aman daripada langsung rilis ke semua pengguna.

(Tunjuk bukti, kalau perlu)

Buktinya: 
implementation-readiness-report.md
rollback-test-report.md
data-conversion-verification.log
uat-form.md
dan daftar-hadir-pelatihan.md.

"Yang jujur disebut: TTD dosen, availability belum terukur, dan code coverage tidak diukur.
Tapi ini bukan alasan gagal ini pengakuan keterbatasan
dan saya tekankan: ini yang bisa kita lengkapi sebelum rilis penuh."

(Tunjuk slide, inti)

Kesimpulannya: sistem layak dicoba dulu dalam skala kecil, bukan langsung dipakai semua. Itu keputusan Conditional Go.

### 9:00–13:00 — Demo (Kelvin, slide 7)

Build: `v2-fixes` / `7819145`, `http://127.0.0.1:8002`, database `digilib_v2`.
Akun demo: `student@gmail.com` dan `admin@gmail.com`; buku `BK-001`.

| # | Waktu     | Aksi                                    | Hasil                                                                    | Cadangan bila gagal |
|---|-----------|-----------------------------------------|--------------------------------------------------------------------------|---------------------|
| 1 | 0:00–0:30 | Login `student@gmail.com`               | Redirect dashboard                                                       | `E-RT-03-v2.png`    |
| 2 | 0:30–1:00 | Klik Pinjam `/borrow`                   | Transaksi dibuat, redirect `/cart`, session `code_borrow` terisi (AC-01) | `E-RT-03-v2.png`    |
| 3 | 1:00–1:40 | Cari `BK-001`, Ambil, kirim `/add-cart` | Masuk keranjang, `being_borrowed` bertambah (INT-02, AC-02)              | `E-RT-02-v2.png`    |
| 4 | 1:40–2:10 | Kirim `BK-001` kedua kali               | Duplikasi ditolak, detail tetap 1 (INT-03)                               | `E-RT-02-v2.png`    |
| 5 | 2:10–2:50 | Selesaikan `/add-borrow`                | Status 1, session dihapus, redirect `/report` (INT-05)                   | `E-RT-03-v2.png`    |
| 6 | 2:50–3:20 | Buka `/report`                          | Riwayat tampil, status selesai (SYS-01)                                  | `E-RT-03-v2.png`    |
| 7 | 3:20–4:00 | Logout, login admin, buka `/borrow`     | Forbidden 403 (SYS-02, DEF-01)                                           | `E-RT-01A-v2.png`   |

Kalau server tidak aktif: putar `03-evidence/video-demo-p15.mp4` (2:00,8) atau tunjukkan
8 screenshot di `03-evidence/P13-screenshots/`. Video sudah ada, tapi belum diunggah ke LMS.

Pindah: "Itu bukti yang kami maksud. Kesimpulannya saya serahkan ke Ahdan."

### 13:00–15:00 — Penutup (Ahdan, slide 8)

Start: target non-fungsional dan kriteria akses sejak requirement.
Stop: menutup defect tanpa retest di build lain.
Continue: bukti ber-ID dan regression otomatis.

Sebut terus terang: rekomendasi R-1…R-6 berpemilik; yang belum beres adalah TTD dosen,
unggah LMS, availability belum terukur, code coverage tidak diukur.

### 15:00–20:00 — Tanya jawab (semua, slide 9–10)

Jawab dengan ID bukti:

| Pertanyaan             | Jawab singkat                             | Bukti                                    |
|------------------------|-------------------------------------------|------------------------------------------|
| Kenapa pass rate 100%? | 13 dari 13 test lulus di v2               | `P13-v2/E-P13-v2-PHPUnit.log`            |
| Defect benar tertutup? | DEF-01…03 ditutup di `7819145`            | `04-defect-log/defect-log.md`, `P13-v2/` |
| Akses sudah aman?      | Admin 403, anggota ditolak di `/add-book` | `E-SYS-02`, `E-SYS-03`, `E-AC-03`        |
| Rollback diuji?        | Restore berhasil, sebelum = sesudah       | `05-laporan/rollback-test-report.md`     |
| Data asli atau rekaan? | Rekaan/demo, dinyatakan di test plan      | `01-test-plan/test-plan.md`              |
| Availability berapa?   | Belum terukur                             | dashboard KPI                            |
| Code coverage?         | Tidak diukur                              | dashboard KPI                            |
| TTD dosen sudah?       | Menyusul saat masuk kelas                 | `PJBL-STATUS.md`                         |

Kalau tidak tahu: akui dan janjikan tindak lanjut. Jangan mengarang angka.

## Setelah presentasi (saat masuk kelas)

- TTD dosen di `implementation-readiness-report.md` dan `persetujuan-keputusan.md`.
- Unggah portofolio, laporan PDF, evidence index, video, dan refleksi ke LMS sesuai
  `PANDUAN-UPLOAD-LMS.md`; simpan screenshot bukti unggah.

## Pembagian peran (ringkas)

Giliran bicara di podium: Ahdan — pembuka + penutup + penjaga waktu; Dafit — metode (INT);
Fathan — hasil (SYS/AC) dan akar penyebab; Ade — kualitas (ISO 25010), keputusan, metrik;
Kelvin — demo sistem.

Kepemilikan bukti di dokumen tidak ikut berganti: Kelvin tetap Test Lead / koordinator dan
pemilik aplikasi (simulasi); Aovar tetap Documentation Lead serta pemilik log rollback dan
verifikasi konversi data. Perubahan di atas hanya mengubah siapa yang berbicara saat
presentasi, bukan penulis bukti di `evidence-index.md`.
