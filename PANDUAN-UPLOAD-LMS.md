# Panduan Unggah LMS — P15 DIGILIB

Diperbarui: 30 November 2026.
HEAD repository saat panduan ini dibuat: `4e20110c8ece36afac1253dc1965d2b8cd86fcb6`.

## Syarat dari soal

PDF baris 67: "Pengumpulan melalui LMS (tautan repository + berkas laporan PDF)."
Jadi yang WAJIB di submission adalah:

1. Tautan repository GitHub
2. Berkas laporan dalam format PDF

File lain di bawah bersifat pendukung, tetapi sebaiknya tetap diunggah bila LMS menyediakan kolom lampiran.

## 1. Tautan repository

```
https://github.com/VinnSe/project-charter-digilib
```

- Branch: `main`
- HEAD terakhir: `4e20110`
- Tag: `v1-baseline` = `6e30775`, `v2-fixes` = `7819145`

Sebelum submit, buka tautan itu di browser mode incognito/private. KalauREADME portofolio tidak terlihat, berarti repo masih private — ubah aksesnya atau tambahkan dosen sebagai collaborator. Jangan asumsikan dosen bisa membuka repo hanya karena link-nya benar.

## 2. File yang disiapkan

Semua path relatif terhadap `D:/digilib-pjbl/`.

| Prioritas | File | Ukuran | SHA-256 |
|---|---|---:|---|
| WAJIB | `portofolio-digilib/05-laporan/laporan-akhir.pdf` | 285.130 byte | `53a04d081f79844b27351f975bfde27240db7ea780649d89c069ccd96ac21270` |
| Disarankan | `portofolio-digilib/05-laporan/evidence-index.pdf` | 221.539 byte | `899437b085250ac11c10c1ca9f8b6c14c038013f2a3e0cc1cca3fa53ab56421a` |
| Disarankan | `portofolio-digilib/03-evidence/video-demo-p15.mp4` | 1.524.113 byte | `7d38a672f17605cfa17546b244939e51ed739697d13e2cae714694ac4c43d8a1` |
| Pendukung | `portofolio-digilib/05-laporan/presentasi-p15.pptx` | 54.402 byte | `bb4264dbef72a7d9fcf272d701c0a7cce11e783e062ec7a6bbef9081c01ea821` |
| Pendukung | `portofolio-digilib/05-laporan/laporan-akhir.docx` | 52.255 byte | `bf50f6ef6fe59680d7d355c023642e25b93728bbf80bbe5cd5e1bee73ad18c60` |
| Pendukung | `portofolio-digilib/05-laporan/evidence-index.docx` | 47.652 byte | `962699a0e21cff85dc309eb55d7abfa5bab3d5c2845f8a093ff38d3660a6d499` |
| Pendukung | `portofolio-digilib/03-evidence/video-demo-p15.md` | 2.605 byte | `3a1f2be70b21ea3d6183efc9162c94aa0f8514fa11f5f7f7b8192d6a662d6693` |
| Pendukung | `portofolio-digilib/07-refleksi/refleksi-gibbs.md` | 6.932 byte | `41802706a2e30d1f91eba0ad07e673ca54052078dc25b4f4113133d1bcbf6f72` |
| Pendukung | `portofolio-digilib/07-refleksi/peer-assessment/rekap-nilai.md` | 876 byte | `b1d164bc8746f0d31e7d01f1d1036d8ed5271a3c393f6c66c58096e084aae598` |

Peer assessment lengkap ada di `portofolio-digilib/07-refleksi/peer-assessment/` (5 lembar + rekap), dan refleksi ada di `portofolio-digilib/07-refleksi/`. Keduanya sudah termasuk dalam tautan repository, jadi tidak wajib diunggah ulang bacaannya satu per satu.

Verifikasi hash di Git Bash:

```bash
cd /d/digilib-pjbl
sha256sum portofolio-digilib/05-laporan/laporan-akhir.pdf
```

Di PowerShell:

```powershell
Get-FileHash "D:\digilib-pjbl\portofolio-digilib\05-laporan\laporan-akhir.pdf" -Algorithm SHA256
```

## 3. Cek dulu yang masih butuh orang

| Item | Penanggung | Status |
|---|---|---|
| TTD dosen di `05-laporan/implementation-readiness-report.md` bagian 10 | Fatima Felawati, M.Kom | belum |
| TTD dosen di `05-laporan/persetujuan-keputusan.md` | Fatima Felawati, M.Kom | belum |
| Kesepakatan/tanda tangan tim di `07-refleksi/refleksi-gibbs.md` | Kelompok 4 | terisi 5 dari 5; TTD memakai path yang sama dengan form lain, 30 November 2026 |
| Presentasi 15 menit + demo 4 menit + tanya jawab 5 menit | anggota kelompok | belum dilaksanakan |

Cek instruksi LMS: kalau submission mewajibkan form yang sudah bertanda tangan, lengkapi dua TTD dosen dulu. Kalau tidak, file versi sekarang sudah bisa diunggah, lalu ganti setelah tanda tangan terpasang.

## 4. Langkah unggah

1. Salin file ke satu folder sebelum membuka LMS, misalnya `C:/Users/MyBook Hype AMD/Downloads/pengumpulan-p15/`. Jangan memindahkan file aslinya dari repository.
2. Buka LMS, masuk ke submission Pertemuan 15 / tugas akhir PjBL MK35.
3. Kolom "Tautan repository": tempel `https://github.com/VinnSe/project-charter-digilib`.
4. Kolom "Laporan PDF": unggah `laporan-akhir.pdf`.
5. Kolom lampiran (bila ada): unggah `evidence-index.pdf`, `video-demo-p15.mp4`, dan `presentasi-p15.pptx`.
6. Tempel teks keterangan singkat di kolom komentar:

```
Portofolio testing DIGILIB: https://github.com/VinnSe/project-charter-digilib
Laporan akhir terintegrasi: laporan-akhir.pdf
Regression: v1 6e30775 8/13 lulus (61,5%) -> v2 7819145 13/13 lulus (100%).
Tiga defect Major dinyatakan Closed. Video demo memakai v2-fixes, durasi 2:00,8.
```

7. Simpan bukti unggah: screenshot halaman submission yang menunjukkan waktu, nama file, dan tautan. Ini bukan artefak buatan agent — lakukan setelah kamu benar-benar menekan submit.
8. Setelah submit, beri tahu saya supaya `PJBL-STATUS.md` dan README diperbarui menjadi "sudah diunggah".

## 5. Setelah submission

- Jangan hapus worktree `D:/digilib-pjbl-v1` dan `D:/digilib-pjbl-v2` sebelum submission diterima; laporan P13/P14 mengutip path keduanya.
- Kalau dosen meminta revisi, ubah `.md` sumber dulu, lalu regenerasi `.docx` dan PDF-nya supaya ketiga versi tetap cocok.
- Kalau TTD dosen baru terpasang setelah unggah, pasang file tanda tangannya, perbarui form, regenerasi Word + PDF, commit, push, lalu unggah ulang file yang berubah.
