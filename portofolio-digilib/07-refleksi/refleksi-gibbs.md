# Refleksi Tim — Siklus Gibbs (P15)

Status: **draft substansi tim**. Bagian Description, Evaluation, Analysis,
Conclusion, dan Action Plan disusun dari bukti P9–P14. Bagian Feelings dan
tanda tangan harus diisi anggota; agent tidak menulis perasaan atas nama mereka.

## 1. Description — apa yang terjadi

Kelompok 4 melakukan pengujian DIGILIB pada tiga level (integration, system,
acceptance) dengan 13 test dan 27 assertion per build. Eksekusi di `v1-baseline`
(`6e30775`) menghasilkan 8 dari 13 lulus (61,5%) dan 5 kegagalan yang
dikelompokkan menjadi tiga defect Major. Setelah perbaikan, suite yang sama di
`v2-fixes` (`7819145`) menghasilkan 13 dari 13 lulus (100,0%). Regression
dijalankan di dua worktree dengan database dan port terpisah. Keputusan akhir:
No-Go untuk rilis penuh, Conditional Go untuk pilot dan mini paralel.

Bukti: `03-evidence/E-P9-PHPUnit.log`, `03-evidence/P13-v1/E-P13-v1-PHPUnit.log`,
`03-evidence/P13-v2/E-P13-v2-PHPUnit.log`, `05-laporan/laporan-akhir.md`.

## 2. Feelings — apa yang dirasakan anggota

Isi sendiri. Contoh kalimat pembuka: "Saya merasa cemas ketika regression
menemukan lima kegagalan, lalu lega setelah ketiganya tertutup di v2."

| Anggota | Catatan perasaan | Kejadian yang memicu |
|---|---|---|
| Kelvin Septio | -- | -- |
| M. Dafit Irwansyah | -- | -- |
| Fathan Al Mu'thi Arsyad | -- | -- |
| Ade Henry Febrian | -- | -- |
| M. Aovar Ahdan | -- | -- |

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
- Video demo belum direkam; cadangan yang tersedia adalah delapan screenshot P13.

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

| ID | Tindakan | Pemilik | Target terukur | Bukti selesai | Status terbaru |
|---|---|---|---|---|---|
| R-1 | Terapkan pembatasan role dan uji akses tiap rilis | Dafit + Fathan | 0 pelanggaran akses di v2 | `P13-v2/E-SYS-02.json`, `E-SYS-03.json`, `E-AC-03.json` | Selesai |
| R-2 | Validasi stok sebelum `addCart` | Dafit | INT-04 lulus di v2 | `P13-v2/E-INT-04.json` | Selesai |
| R-3 | Set status peminjaman dan hapus session saat selesai | Dafit | INT-05 lulus di v2 | `P13-v2/E-INT-05.json` | Selesai |
| R-4 | Uji rollback sebelum rilis terbatas | Aovar | restore berhasil, ada log | `03-evidence/rollback-test.log` | Selesai (snapshot P12 masih terbuka) |
| R-5 | Isi UAT dan laksanakan pelatihan | Kelvin | minimal 4 dari 5 penguji + daftar hadir | `02-test-case/uat-form.md`, `05-laporan/daftar-hadir-pelatihan.md` | UAT 5/5 dan daftar hadir 5/5; TTD dosen menyusul |
| R-6 | Tambahkan pengukuran p95 pada tiap rilis | Ade | p95 terekam di dashboard | `03-evidence/E-P12-PERF.json` | Selesai untuk lingkungan lokal; data produksi belum ada |

## Penutup

Refleksi ini berbasis bukti eksekusi nyata. Bagian yang belum ada — perasaan
anggota, TTD dosen, dan video demo — sengaja dibiarkan kosong sampai diisi orang
yang bertanggung jawab. Setelah diisi, ubah status di atas menjadi final sebelum
unggah LMS.
