> **Salinan baca-saja** dari basis pengetahuan pembimbing (diambil 2026-12-09). Jangan diedit di repo ini. Nama dalam `kode` menunjuk catatan lain yang tidak disalin; tanyakan ke pembimbing bila perlu. Tautan antarcatatan sudah diubah menjadi teks biasa.

# ptbdb-ecg-usage

## Project Summary
- Memetakan seberapa jauh PTB Diagnostic ECG Database dipakai dalam publikasi dan di kode Kaggle, untuk bimbingan penelitian angkatan 2023.
- Hasil sejauh ini (batas bawah, bukan hitungan lengkap): 18 makalah dicatat (17 dengan hasil PTBDB terverifikasi, 1 hanya mengklaim PTB), 1 review, 35 notebook Kaggle (6 benar-benar memproses PTB).
- Temuan utama: 8 dari 18 makalah tidak menyatakan unit split dan 2 memakai split acak; PTBDB hanya sekitar 2,5 rekaman per pasien MI, jadi split per-rekaman berisiko; mirror Kaggle tidak membawa ID pasien. Dua makalah melaporkan selisih intra- vs inter-pasien 7,1 dan 4,4 poin pada PTB (abstrak), tetapi bukan perbandingan lintas model; selisih Gupta tidak sebanding. Lihat `ptbdb-leakage-and-split-protocol`.

## Start Here
Bagian ini sengaja di luar "Important Links", karena `sync` menimpa daftar di sana dengan 4 baris tetap.
- Sintesis dan Research Question Card: `ptbdb-leakage-and-split-protocol`
- Tinjauan literatur: `ptbdb-literature-usage-review`
- Ringkasan kode Kaggle: `ptbdb-kaggle-code-summary`
- Fakta dataset: `kaggle-ptbdb-mirror-format`, `physionet-ptbdb-original`
- Rencana judul penelitian (Judul 1 gabungan, Judul 3; target SINTA 2): `ptbdb-rencana-3-judul-sinta2`
- Workflow Judul 1 (studi literatur sampai publikasi, 12 minggu): `ptbdb-judul1-workflow`
- Lembar tugas W0 dan agenda temu 16 Des: `ptbdb-w0-lembar-tugas`
- Protokol praregistrasi Judul 1 (draf): `judul1-protokol-praregistrasi`
- Lint: `lint-report`

## Current Focus
- Menjalankan workflow Judul 1 gabungan (pelaksana: Andra, Amorita, Yohana; temu mingguan Rabu 10.00; pembimbing menyetujui di tiap gerbang). Gerbang berikutnya: G1 pada akhir W2 (27 Des 2026).

## Current Questions
- Berapa selisih performa deteksi MI antara split per-rekaman dan per-pasien pada PTBDB asli?
- Apakah set detak turunan (14.552 detak) dievaluasi dengan split yang memisahkan subjek?
- Apakah keluarga notebook Challenge 2020 mengelompokkan pasien saat split?

## Next Actions
- [x] Verifikasi 6 sumber yang terblokir (selesai 2026-12-02; semua terbaca penuh setelah putaran 4).
- [x] Verifikasi hasil PTB-XL dan lokalisasi EvoMBN lewat PDF MDPI (selesai putaran 4).
- [x] Baca teks penuh ECGformer dan Gupta et al. (selesai putaran 4).
- [x] Cek dataset yang diunduh: `sumber-data` adalah versi Challenge 2020 (516 rekaman, 12 lead, tanpa ID pasien), bukan PTBDB asli. Audit di `sumber-data-training-ptb-audit`.
- [x] Verifikasi 8 rekaman ambigu dengan sinyal asli: 8 dari 8 cocok unik (20 dari 20 termasuk 12 kontrol). Lihat `sumber-data-training-ptb-audit`.
- [x] Keputusan 2026-12-02: Judul 3 memakai 12 lead dari `sumber-data`; Judul 2 digabung ke Judul 1.
- [ ] Putuskan slot judul ketiga (kandidat di `ptbdb-rencana-3-judul-sinta2`) atau lanjut dengan dua judul; lalu kerjakan Minggu 0.
- [ ] G1 (akhir W2, 27 Des 2026): kontribusi satu kalimat dan pembeda terhadap Han & Shi 2019 dan 2020, setelah cek kebaruan manual. Lihat F1 di `ptbdb-judul1-workflow`.
- [ ] Verifikasi peringkat SINTA jurnal kandidat secara manual di browser (paling lambat F7, W11).

## Important Links
- `01-Plan`
- `02-Index`
- `registry`
- `2026-12-09`

## Recent Changes
- 2026-12-09T04:57:33Z: sync refreshed scaffold, registry, index, and daily note (auto).
- 2026-12-09T04:44:08Z: sync refreshed scaffold, registry, index, and daily note (auto).
- 2026-12-09T04:10:22Z: sync refreshed scaffold, registry, index, and daily note (auto).
- 2026-12-09T04:05:53Z: sync refreshed scaffold, registry, index, and daily note (auto).
- 2026-12-09T02:51:11Z: sync refreshed scaffold, registry, index, and daily note (auto).
- 2026-12-09T02:50:52Z: sync refreshed scaffold, registry, index, and daily note (auto).
- 2026-12-02T06:50:32Z: sync refreshed scaffold, registry, index, and daily note (auto).
- 2026-12-02T06:42:51Z: sync refreshed scaffold, registry, index, and daily note (auto).
