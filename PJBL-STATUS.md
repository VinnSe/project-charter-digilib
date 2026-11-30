# STATUS PJBL MK35 — DIGILIB

Diperbarui: 30 Nov 2026.

## Posisi

- Objek: DIGILIB, sumber `ellenaasari/digilib`, versi kelompok `VinnSe/project-charter-digilib`
- Alur utama: `login → /borrow → pilih buku → /cart → /add-borrow → /report`
- 5 modul: autentikasi/role, katalog buku & kategori, peminjaman, keranjang, laporan
- Objek sudah disetujui dosen
- Tag: `v1-baseline` = `6e30775`, `v2-fixes` = `7819145` (sudah di-push)
- HEAD sebelum commit bookkeeping ini: `1c8e7e2` (commit bookkeeping status ini
  menyusul; untuk HEAD terkini jalankan `git rev-parse --short HEAD`). Remote `main`
  dan tag sudah sinkron pada saat penulisan; verifikasi dengan `git ls-remote origin HEAD`
- Worktree regression: `D:/digilib-pjbl-v1` (`6e30775`) dan `D:/digilib-pjbl-v2` (`7819145`)

## Keputusan kelompok

| Topik | Keputusan |
|---|---|
| Peran | Kelvin Test Lead; Dafit INT; Fathan SYS+AC; Ade Quality Analyst; Aovar Implementation/Dokumentasi |
| Commit | author `Ade0746` dari satu laptop + `Co-authored-by` per kontributor + tabel di README |
| Perbaikan P13 | memakai perbaikan role yang sudah ada di v2 (bukan perbaikan baru) |
| Data uji | akun demo + 5 kategori + 6 buku `BK-001…BK-006`, dinyatakan rekaan |
| Hasil uji | asli dari eksekusi, defect tidak disembunyikan |

## P9 — selesai

Commit `ddb9c1c`. Test dijalankan di worktree `D:\digilib-pjbl-v1` pada `v1-baseline`:
13 test, 27 assertion, 8 lulus, 5 gagal (pass rate 61,5%).

Defect: DEF-01 role (SYS-02, SYS-03, AC-03), DEF-02 stok habis (INT-04),
DEF-03 status/session (INT-05). Bukti di `portofolio-digilib/03-evidence/`.

## P10 — selesai

Commit `2c3d97c`. File `portofolio-digilib/06-metrik/quality-checklist.md`.
ISO/IEC 25010 edisi 2011: 5 product quality + 1 quality in use.
6 indikator: 2 memenuhi, 3 tidak, 1 belum terukur — snapshot P10 saat UAT masih
draft; status UAT terkini 5 dari 5 ada di `02-test-case/uat-form.md`.
Checklist 8 butir: 3 Ya, 4 Tidak, 1 belum terukur.

## P11 — selesai

Commit `851f756`. File `05-laporan/implementation-readiness-report.md` dan
`go-live-checklist.md`. Tabel kriteria memakai angka nyata P9: pass rate 61,5%,
3 Major terbuka, 3 pelanggaran akses role. Keputusan usulan: No-Go rilis penuh
→ Conditional Go setelah 5 syarat. Strategi: pilot + mini paralel.
Go-live checklist: 3 dari 10 item selesai. Tanda tangan UAT/PIC sengaja kosong.

## P12 — selesai

Commit `dfd302b`. File `06-metrik/dashboard-kpi.md` dan
`analisis-penyebab-dan-rekomendasi.md`.
Bukti performa: `E-P12-PERF.json` (20 request `/book`, rata-rata 0,0130 detik,
p95 0,0116 detik, maks 0,0907 detik) dan `E-P12-Perf.log`.
Dashboard 10 indikator: 4 Hijau, 2 Merah, 4 Kuning. DRE 100% ditandai
provisional (D = 0). Code coverage tidak diukur (Xdebug/PCOV absen).
Pareto: 3 dari 5 kegagalan (60%) pada area akses/role. 5 Whys menemukan akar
proses: kriteria hak akses tidak masuk Definition of Done. 6 rekomendasi
berpemilik dan bertarget 30 Nov 2026.
Koreksi P13: defect density v1 di dashboard diubah dari 1,49 menjadi 1,63
per KLOC karena 2013 baris adalah jumlah baris v2, bukan v1.

## P13 — selesai

Commit: `c56853e`.
Suite 13 test yang sama dijalankan di dua worktree dengan environment identik.
Hasil: v1 `6e30775` 8/13 lulus (61,5%), v2 `7819145` 13/13 lulus (100%),
27 assertion di kedua build, 0 defect baru.

File:
- `03-evidence/P13-v1/` dan `P13-v2/` — 13 bukti JSON + log PHPUnit per build
- `03-evidence/rantai-bukti-p13.md` — requirement → test → run → defect → commit → retest
- `05-laporan/regression-test-report.md` — analisis dampak, strategi suite, hasil, audit bukti
- `06-metrik/perbandingan-v1-v2.md` — selisih absolut/relatif dan ancaman validitas
- `04-defect-log/defect-log.md` — status DEF-01…03 berubah menjadi Closed

DEF-01, DEF-02, DEF-03 dinyatakan Closed. Dua syarat Conditional Go (defect
tertutup dan pass rate minimal 95%) sudah terpenuhi. Screenshot visual sudah
lengkap: 8 file di `03-evidence/P13-screenshots/` beserta README metadata.
Screenshot diambil dari aplikasi yang berjalan pada dua versi, bukan dari
PHPUnit in-memory. Catatan alur: v1 memakai Kode Anggota, v2 sudah menghapusnya
dan memakai akun login (`Auth::id()` / `user_id`).

## Yang masih harus diselesaikan kelompok sendiri

Belum bisa dikerjakan agent; wajib dilengkapi sebelum submission.

Form kosong sudah disiapkan pada commit `d4e20a7`: `02-test-case/uat-form.md`,
`05-laporan/daftar-hadir-pelatihan.md`, `05-laporan/persetujuan-keputusan.md`,
dan blok tanda tangan di `02-test-case/peer-review-form.md`. Panduan lengkap
ada di `PANDUAN-5-ITEM.md` (root repository). Go-live checklist sudah
diselaraskan: 10 dari 10 item selesai. Status tanda tangan per 28 November 2026:
item 1 UAT lengkap; item 2 daftar hadir dan item 3 peer review sudah 5 dari 5; item 4 readiness dan item 5 persetujuan memakai TTD
Kelvin yang sama untuk perannya, sementara TTD dosen pembimbing menyusul. Uji
rollback berhasil (`03-evidence/rollback-test.log`) dan konversi data
terverifikasi (`03-evidence/data-conversion-verification.log`).

| Item | Waktu terbaik | Alasan |
|---|---|---|
| UAT ditandatangani pemilik aplikasi — **SELESAI** | Sebelum P14 | `uat-form.md` 5 dari 5 berhasil, Keputusan Diterima, tanda tangan Kelvin sebagai pemilik aplikasi (simulasi) |
| Daftar hadir pelatihan admin/anggota — **5 dari 5 TTD** | Sebelum P14 | `daftar-hadir-pelatihan.md`: kelima peserta terpasang |
| Tanda tangan form peer review — **5 dari 5 TTD** | Sebelum P14 | `peer-review-form.md`: kelima reviewer `Setuju` dan bertanda tangan |
| Persetujuan keputusan — **TTD Kelvin terpasang** | Sebelum P14 | `persetujuan-keputusan.md`: pemilik aplikasi dan dosen `Disetujui`; TTD dosen menyusul |
| Tanda tangan readiness report — **TTD Kelvin terpasang** | Sebelum P14 | bagian 10: Kelvin untuk Pemilik aplikasi & Ketua tim QA; dosen pembimbing menyusul |

Peer assessment dan refleksi individu tetap menjadi luaran P15, bukan bagian
dari lima item sebelum P14.

Kalau semua ditunda sampai setelah P15, P11/P12/P14 harus direvisi agar statusnya konsisten. Hindari itu.

## Item lain di luar lima di atas

| Item | Penanggung | Waktu |
|---|---|---|
| Menyampaikan presentasi 15 menit, demo 4 menit, dan tanya jawab 5 menit | anggota kelompok | saat P15 |
| Izin push commit ke GitHub — **SELESAI** | user | remote `main` sinkron dengan HEAD kerja; verifikasi `git ls-remote origin HEAD` |

Dua item yang sebelumnya dicatat di sini — tanda tangan readiness report dan
persetujuan keputusan — sudah masuk ke dalam lima item di atas supaya tidak
terhitung dua kali.

Objek DIGILIB sudah disetujui dosen; pembagian peran dan format `Co-authored-by` sudah diputuskan, jadi tidak perlu diulang.

Konversi laporan ke PDF sudah selesai: `05-laporan/laporan-akhir.pdf` (12 halaman)
dan `evidence-index.pdf` (10 halaman), dibuat dari `.docx` final user memakai Word
COM. `.md`, `.docx`, dan evidence index tidak diubah supaya rapian user tetap utuh.
Push sudah selesai. Uji rollback dan verifikasi konversi data sudah selesai.

## Sesi berikutnya / administrasi akhir

1. P14 — selesai; laporan akhir + evidence index tersedia dalam `.md`, `.docx`, dan `.pdf`
2. P15 — selesai; skrip demo, presentasi, peer assessment, refleksi Gibbs
3. Lampirkan TTD dosen pada readiness report dan persetujuan keputusan
4. Video demo sudah direkam (`03-evidence/video-demo-p15.mp4`, 2:00,8);
   unggah video + portofolio + refleksi ke LMS. Checklist file, hash, dan langkah
   submit ada di `PANDUAN-UPLOAD-LMS.md` (root repository).

Kesepakatan terbaru dari dosen (disampaikan user 30 November 2026): TTD dosen
dan unggah LMS dilakukan **saat masuk kelas**, bukan sebelum presentasi. Jadi
yang tersedia untuk dikerjakan sekarang hanya penyampaian presentasi 15 menit,
demo 4 menit, dan tanya jawab 5 menit oleh kelompok.

Lima item sebelum P14 sudah beres: UAT 5/5, daftar hadir 5/5, peer review 5/5,
TTD Kelvin di readiness, dan TTD Kelvin di persetujuan. Yang tersisa hanya TTD
dosen pada dua form terakhir.

## Berikutnya

P14 — **SELESAI**. Laporan akhir terintegrasi ada di
`05-laporan/laporan-akhir.md` dan evidence index di
`05-laporan/evidence-index.md` (82 entri). Sibling `.docx` keduanya adalah file
final dari user, disalin persis dari folder Downloads (hash SHA-256 cocok):
tabel dibersihkan, daftar isi ditambahkan, status RAG memakai warna. Judul, mata
kuliah, dan daftar anggota mengikuti keputusan user: judul sudah sesuai, mata
kuliah tidak perlu, anggota ada di cover. Kalimat "Catatan: 5 dari 5 tanda tangan
terpasang" di bagian go-live checklist merujuk ke daftar hadir pelatihan
(5 peserta: 1 admin, 4 anggota) dan benar adanya; `.md` memakai kalimat yang sama
dengan penunjuk path bukti. Status TTD dosen (item 4–5) dicatat terpisah di
bagian ringkasan eksekutif dan tidak diklaim selesai. Isi 7 bagian sesuai PDF:
ringkasan eksekutif, test summary, implementation, quality evaluation,
rekomendasi, lessons learned (Start–Stop–Continue), dan lampiran. Angka diambil
dari bukti yang terindeks, bukan dari ingatan.

## P15 — selesai sebagai artefak

Commit P15: `d46b0d9`. Penggantian Word final dari Downloads: `655d9dd`.
Koreksi arti catatan tanda tangan pelatihan: `8df6669`.

- `07-refleksi/peer-assessment.md` — aturan, rubrik 4 kriteria, skala 1–5, dan
  indeks lima lembar penilaian.
- `07-refleksi/peer-assessment/` — satu lembar per penilai (`kelvin.md`,
  `dafit.md`, `fathan.md`, `ade.md`, `aovar.md`), masing-masing 4 baris untuk
  rekan. Total 20 penilaian, tidak ada self-rating. Skor yang dipakai hanya
  1, 3, atau 5. Nilai berasal dari diktean penilai; agent mengetik, menulis draf
  komentar, mencantumkan bukti, dan menghitung rata-rata. Kelima lembar sudah
  lengkap 4 dari 4 dan indeks bertanda Ya untuk 5 penilai.
- `07-refleksi/peer-assessment/rekap-nilai.md` — matriks 20 penilaian dengan
  rata-rata diterima: Kelvin 3,75; Dafit 3,12; Fathan 3,12; Ade 3,38; Aovar 3,25.
- `07-refleksi/refleksi-gibbs.md` — enam tahap Gibbs dari bukti P9–P14;
  Feelings diisi dari kata kunci anggota lalu dirangkai dengan kejadian nyata;
  blok kesepakatan tim terisi 5 dari 5 memakai file TTD yang sudah ada dan
  tanggal 30 November 2026 sesuai konfirmasi user; bukan rekaan agent.
- `07-refleksi/skrip-demo.md` — 7 langkah, 4 menit, memakai `v2-fixes` port 8002;
  normal, negatif (admin 403), dan pemulihan (duplikasi ditolak).
- `05-laporan/presentasi-p15.pptx` — 10 slide, alokasi 1+2+3+3+4+2 = 15 menit
  sesuai PDF bagian 6, ditambah tanya jawab 5 menit.
- Screenshot cadangan sudah ada di `03-evidence/P13-screenshots/`. Video demo
  sudah direkam di `03-evidence/video-demo-p15.mp4` (2:00,8, `v2-fixes`,
  SHA-256 di `video-demo-p15.md`); TTD dosen masih menyusul. Video tidak
  diklaim sudah diunggah ke LMS.

## Perintah berguna

```bash
cd /d/digilib-pjbl-v2
PJBL_BUILD_LABEL="$(git describe --tags --always)" \
PJBL_COMMIT="$(git rev-parse --short HEAD)" \
PJBL_EVIDENCE_DIR="D:/digilib-pjbl/portofolio-digilib/03-evidence/P13-v2" \
php vendor/bin/phpunit -c phpunit.pjbl.xml --filter 'test_(int|sys|ac)_' --testdox
```
