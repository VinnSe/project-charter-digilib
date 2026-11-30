# Refleksi Tim — Siklus Gibbs (P15)

Status: **final untuk kesepakatan tim**. Bagian Description, Evaluation,
Analysis, Conclusion, Action plan, dan Feelings sudah ada. Feelings ditulis dari
kata kunci yang disebutkan anggota, lalu dirangkai agent dengan kejadian nyata
dari bukti. Blok kesepakatan tim terisi 5 dari 5 memakai file TTD yang sudah ada
dan tanggal 30 November 2026 sesuai konfirmasi user. PDF tidak mewajibkan TTD di
refleksi, jadi ini catatan internal kelompok.

## 1. Description — apa yang terjadi

Kelompok 4 melakukan pengujian DIGILIB pada tiga level (integration, system, acceptance) 
dengan 13 test dan 27 assertion per build. Eksekusi di `v1-baseline` (`6e30775`) 
menghasilkan 8 dari 13 lulus (61,5%) dan 5 kegagalan yang dikelompokkan menjadi tiga defect Major. 
Setelah perbaikan, suite yang sama di `v2-fixes` (`7819145`) menghasilkan 13 dari 13 lulus (100,0%). 
Regression dijalankan di dua worktree dengan database dan port terpisah. 
Keputusan akhir:
No-Go untuk rilis penuh, Conditional Go untuk pilot dan mini paralel.

Bukti: `03-evidence/E-P9-PHPUnit.log`, 
       `03-evidence/P13-v1/E-P13-v1-PHPUnit.log`,
       `03-evidence/P13-v2/E-P13-v2-PHPUnit.log`,
       `05-laporan/laporan-akhir.md`.

## 2. Feelings — apa yang dirasakan anggota

Kalimat di bawah dirangkai dari kata kunci yang disebutkan masing-masing
anggota, lalu dipasangkan dengan kejadian yang tercatat di bukti.

| Anggota                 | Catatan perasaan                                                                                                                                                        | Kejadian yang memicu                                                                                                                         |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Kelvin Septio           | Saya merasa cemas dan bingung saat regression v1 masih gagal 5 dari 13 test, lalu kesal karena akar masalahnya ternyata kriteria hak akses yang tidak masuk sejak awal. | 5 kegagalan di `03-evidence/P13-v1/E-P13-v1-PHPUnit.log`; 5 Whys di `06-metrik/analisis-penyebab-dan-rekomendasi.md`                         |
| M. Dafit Irwansyah      | Saya merasa bingung dan hilang arah ketika skema v1 dan v2 berbeda, lalu cemas karena INT-04 dan INT-05 masih gagal di v1.                                              | `05-laporan/regression-test-report.md` (migrasi role, hapus price, tambah user_id); `03-evidence/E-INT-04.json`, `03-evidence/E-INT-05.json` |
| Fathan Al Mu'thi Arsyad | Saya merasa tenang karena UAT akhirnya diterima 5 dari 5 dan semua bukti bisa ditelusur sampai ke ID.                                                                   | `02-test-case/uat-form.md`; `05-laporan/evidence-index.md`                                                                                   |
| Ade Henry Febrian       | Saya merasa tenang setelah dashboard KPI selesai, bangga karena tiga defect tertutup di v2, dan lega karena angka defect density berhasil dikoreksi.                    | `06-metrik/dashboard-kpi.md`; `04-defect-log/defect-log.md`; `05-laporan/regression-test-report.md`                                          |
| M. Aovar Ahdan          | Saya merasa bingung dan cemas saat menyiapkan readiness report dan rollback, karena TTD dosen belum terpasang dan availability belum terukur.                           | `05-laporan/implementation-readiness-report.md`; `06-metrik/dashboard-kpi.md`                                                                |

## 3. Evaluation — apa yang berjalan baik dan kurang

Berjalan baik:
- Bukti diberi ID dan ditulis sebelum assertion, sehingga test yang gagal tetap
  menghasilkan bukti (`01-test-plan/test-plan.md`).
- Regression memakai suite identical di dua worktree, bukan check-out bolak-balik
  (`05-laporan/regression-test-report.md`).
- Rantai requirement → test → run → defect → commit → retest tersedia
  (`03-evidence/rantai-bukti-p13.md`).
- Rollback dan konversi data dibuktikan dengan log, bukan hanya rencana
  (`03-evidence/rollback-test.log`, `data-conversion-verification.log`).

Kurang atau belum:
- Kriteria hak akses baru masuk pengujian setelah defect muncul; 3 dari 5
  kegagalan (60%) berasal dari area akses/role (`06-metrik/analisis-penyebab-dan-rekomendasi.md`).
- Target non-fungsional seperti p95 dan availability belum ditetapkan sejak awal,
  sehingga availability tetap belum terukur (`06-metrik/dashboard-kpi.md`).
- Code coverage tidak diukur karena Xdebug/PCOV tidak terpasang; yang dipakai
  adalah requirement coverage dan diberi label eksplisit.
- Tanda tangan dosen pada readiness report dan persetujuan keputusan masih
  menyusul; tidak diklaim sudah ada.
- Video demo sudah direkam di `03-evidence/video-demo-p15.mp4` (2:00,8,
  `v2-fixes`, metadata di `video-demo-p15.md`); delapan screenshot P13 tetap
  dipakai sebagai cadangan.

## 4. Analysis — mengapa

Analisis 5 Whys menemukan akar masalah: **kriteria hak akses tidak ditetapkan
sebagai bagian dari Definition of Done sejak awal**. Route hanya memakai
middleware `auth`, tidak ada pengelompokan per role, dan tidak ada checklist
verifikasi akses sebelum rilis. Akibatnya tiga defect akses baru terdeteksi saat
P9. Ini masalah proses, bukan sekadar baris kode yang terlewat.

Analisis Pareto: 60% kegagalan terpusat pada pembatasan akses, 20% pada validasi
stok, 20% pada penyelesaian transaksi. Koreksi metrik juga terjadi: defect density
v1 dihitung ulang dari 1,49 menjadi 1,63 per KLOC karena 2.013 baris adalah
jumlah `app/` v2, bukan v1 (`06-metrik/dashboard-kpi.md`).

## 5. Conclusion — apa yang dipelajari

Target kualitas fungsional dan non-fungsional, termasuk hak akses, harus ditulis
sejak requirement dan masuk Definition of Done. Bukti ber-ID dan regression
otomatis membuat perbaikan dapat dibuktikan, bukan sekadar diklaim. Keputusan
Conditional Go tetap lebih jujur daripada rilis penuh karena availability, code
coverage, dan TTD dosen belum lengkap.

## 6. Action plan — apa yang dilakukan berikutnya

Angka R-1 sampai R-6 mengikuti `06-metrik/analisis-penyebab-dan-rekomendasi.md`.
Status di bawah memakai bukti terbaru P13/P14; snapshot P12 yang menyebut R-4 dan
R-5 "terbuka" dipertahankan sebagai catatan historis, bukan dihapus.

| ID  | Tindakan                                             | Pemilik        | Target terukur                          | Bukti selesai                                                      | Status terbaru                                          |
|-----|------------------------------------------------------|----------------|-----------------------------------------|--------------------------------------------------------------------|---------------------------------------------------------|
| R-1 | Terapkan pembatasan role dan uji akses tiap rilis    | Dafit + Fathan | 0 pelanggaran akses di v2               | `P13-v2/E-SYS-02.json`, `E-SYS-03.json`, `E-AC-03.json`            | Selesai                                                 |
| R-2 | Validasi stok sebelum `addCart`                      | Dafit          | INT-04 lulus di v2                      | `P13-v2/E-INT-04.json`                                             | Selesai                                                 |
| R-3 | Set status peminjaman dan hapus session saat selesai | Dafit          | INT-05 lulus di v2                      | `P13-v2/E-INT-05.json`                                             | Selesai                                                 |
| R-4 | Uji rollback sebelum rilis terbatas                  | Aovar          | restore berhasil, ada log               | `03-evidence/rollback-test.log`                                    | Selesai (snapshot P12 masih terbuka)                    |
| R-5 | Isi UAT dan laksanakan pelatihan                     | Kelvin         | minimal 4 dari 5 penguji + daftar hadir | `02-test-case/uat-form.md`, `05-laporan/daftar-hadir-pelatihan.md` | UAT 5/5 dan daftar hadir 5/5; TTD dosen menyusul        |
| R-6 | Tambahkan pengukuran p95 pada tiap rilis             | Ade            | p95 terekam di dashboard                | `03-evidence/E-P12-PERF.json`                                      | Selesai untuk lingkungan lokal; data produksi belum ada |

## Kesepakatan tim

| Anggota                 | Pernyataan setuju | Tanda tangan                                    | Tanggal          |
|-------------------------|-------------------|-------------------------------------------------|------------------|
| Kelvin Septio           | Setuju            | `03-evidence/tanda-tangan-uat-kelvin.jpeg`      | 30 November 2026 |
| M. Dafit Irwansyah      | Setuju            | `03-evidence/tanda-tangan-dafit.jpeg`           | 30 November 2026 |
| Fathan Al Mu'thi Arsyad | Setuju            | `03-evidence/tanda-tangan-fathan.jpeg`          | 30 November 2026 |
| Ade Henry Febrian       | Setuju            | `03-evidence/tanda-tangan-ade.jpeg`             | 30 November 2026 |
| M. Aovar Ahdan          | Setuju            | `03-evidence/tanda-tangan-ahdan.jpeg`           | 30 November 2026 |

Kesepakatan diisi dari konfirmasi user bahwa kelima anggota menyetujui isi
refleksi. Kolom "Tanda tangan" memakai path file TTD yang sudah ada dan dipakai
juga pada form lain — bukan salinan atau nama file baru — supaya jejak buktinya
tetap satu. Tanggal 30 November 2026 berasal dari konfirmasi user, bukan rekaan
agent. PDF tidak mewajibkan TTD di refleksi; ini catatan internal kelompok.

## Penutup

Refleksi ini berbasis bukti eksekusi nyata. Kesepakatan kelima anggota sudah
terisi di bagian "Kesepakatan tim". Yang masih belum ada hanya TTD dosen pada
dua form go-live. Video demo sudah direkam dan tidak termasuk bagian yang
ditunda. Tidak ada lagi tindak lanjut internal untuk refleksi ini sebelum
unggah LMS.
