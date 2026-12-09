> **Salinan baca-saja** dari basis pengetahuan pembimbing (diambil 2026-12-09). Jangan diedit di repo ini. Nama dalam `kode` menunjuk catatan lain yang tidak disalin; tanyakan ke pembimbing bila perlu. Tautan antarcatatan sudah diubah menjadi teks biasa.

# Audit folder `sumber-data` (PTB versi Challenge 2020)

Lokasi: `bimbinganAngkatan2023/sumber-data/Training_PTB` (1,3 GB). Audit hanya membaca header, ukuran berkas, dan hash; tidak ada berkas data yang dijalankan.

## Kesimpulan
Folder ini **bukan PTBDB asli**, melainkan versi PTB dari PhysioNet/CinC Challenge 2020 (nama berkas `S0001.hea`/`.mat`), sama dengan mirror Kaggle. Label MI dan kontrol sehat lengkap (368 dan 80 rekaman), tetapi hanya 12 lead dan tanpa ID pasien. ID pasien **dapat direkonstruksi** dengan mencocokkan header ke 549 header PhysioNet asli (516 dari 516 rekaman terpetakan; 8 rekaman ambigu dan 12 kontrol diverifikasi dengan sinyal asli, 20/20 cocok).

## Perbedaan dengan PTBDB asli
| Hal | `sumber-data` | PTBDB asli (PhysioNet) |
|---|---|---|
| Jumlah rekaman | 516 `.hea` + 516 `.mat` | 549 baris `RECORDS` |
| Sinyal per rekaman | 12 (I, II, III, aVR, aVL, aVF, V1-V6) | 15 (12 + vx, vy, vz) |
| ID pasien | tidak ada; komentar header hanya Age, Sex, Dx, Rx, Hx, Sx (516/516 header) | folder `patientXXX` (290 pasien) |
| Label | kode SNOMED CT di `#Dx:` | teks "Reason for admission" |
| Rekaman yang hilang | 33 rekaman diagnosis lain; seluruh 368 MI dan 80 kontrol sehat ada | - |

## Integritas dan ukuran
- 516/516 pasangan `.hea` dan `.mat` ada; ukuran `.mat` konsisten dengan header (selisih tidak lebih dari 4096 byte) untuk semua rekaman.
- Seluruh rekaman 1000 Hz, durasi 32 sampai 120 detik (median 115,2), total 15,88 jam; tidak ada rekaman di bawah 10 detik.
- **Hash gabungan SHA-256:** `431d9ce6c02d6a581efcb609945201e8b04b0a783c4a59fbd41f0189c6ed20fc` atas 1.032 berkas. Prosedur, dijalankan dari dalam `Training_PTB`: `find . -type f \( -name '*.hea' -o -name '*.mat' \) | LC_ALL=C sort | xargs shasum -a 256 | shasum -a 256`.

## Label (nama kode dari tabel resmi Challenge 2020)
- Infark miokard (164865005): 368 rekaman. Sinus rhythm (426783006), yaitu kontrol sehat: 80 rekaman. Diagnosis lain: 68 rekaman.
- 63 rekaman punya lebih dari satu kode diagnosis; 42 di antaranya rekaman MI. Tidak ada kontrol sehat dengan diagnosis tambahan.
- Usia kosong pada 9 rekaman (7 di antaranya MI atau kontrol sehat). Jenis kelamin: 377 laki-laki, 138 perempuan, 1 kosong.
- Dari header PhysioNet asli untuk 368 rekaman MI: 22 punya `Acute infarction (localization): no` dan 86 punya `Former infarction` bukan "no". **Jangan menulis "akut" di judul.**

## Rekonstruksi ID pasien
Metode: urutan rekaman Challenge disejajarkan secara monoton dengan urutan `RECORDS` PhysioNet, dengan kecocokan jumlah sampel, usia, dan jenis kelamin.
- Terpetakan 516/516; label MI atau kontrol sehat cocok dengan "Reason for admission" asli 516/516; tidak ada pasien dengan kelas campuran; urutan pasien kontigu (261 pergantian, tidak ada pasien yang muncul kembali).
- 262 pasien: MI 148 (368 rekaman), kontrol sehat 52 (80 rekaman), diagnosis lain 62 (68 rekaman). Angka MI dan kontrol sehat sama persis dengan angka di makalah (`gupta-2020-cardiologist-level-mi`, `liu-2021-evombn`).
- **Ambigu:** 249 langkah punya lebih dari satu kandidat dalam 3 rekaman berikutnya, tetapi hanya 8 yang kandidatnya milik pasien berbeda: S0080, S0081, S0082, S0439 (MI), S0521 (kontrol sehat), S0429, S0435, S0514 (diagnosis lain). **Kedelapannya sudah diverifikasi dengan sinyal asli (lihat bagian di bawah): pemetaan awal benar untuk 8 dari 8.**
- **Batas verifikasi:** sinyal dibandingkan untuk 20 rekaman saja (8 ambigu + 12 kontrol tak ambigu). Untuk 496 rekaman lain, dasar pemetaan adalah keunikan metadata (hanya 8 langkah yang kandidatnya lintas pasien), bukan perbandingan sinyal.
- Keluaran: `analisis-data/record_to_patient.csv` (kolom `cross_patient_ambiguous` dan `signal_verified`), `analisis-data/verifikasi_sinyal.json`, dan skrip di `analisis-data/skrip/`.

## Sebaran rekaman per pasien
- MI (148 pasien, dalam 516): 1 rekaman = 59 pasien; 2 = 11; 3 = 27; 4 = 49; 5 = 2. **89 dari 148 pasien MI (60%) punya 2 rekaman atau lebih.**
- Kontrol sehat (52 pasien): 1 = 38; 2 = 7; 3 = 4; 4 = 1; 5 = 1; 7 = 1. Empat belas pasien punya 2 rekaman atau lebih.
- Jendela 10 detik tanpa tumpang tindih (lantai per rekaman): MI 3.934, kontrol sehat 928.

## Verifikasi sinyal (2026-12-02)
- **Hubungan nilai:** berkas `.dat` asli berisi 12 lead (int16); lead vx, vy, vz ada di `.xyz` terpisah. Nilai `.mat` Challenge sama dengan nilai `.dat` dibagi 2 dan dibulatkan: selisih maksimum 0,5 satuan pada semua pasangan benar. Header Challenge menulis gain `2000000/mV`, sedangkan header asli menulis 2000 adu/mV; karena nilai hanya dibagi 2, jangan mengandalkan gain header Challenge untuk satuan mV tanpa verifikasi.
- **Aturan kecocokan:** kandidat cocok bila selisih `.mat` terhadap `.dat`/2 tidak lebih dari 1 satuan pada minimal 99,9% sampel.
- **Hasil:** 20 rekaman diuji (8 ambigu + 12 kontrol yang tersebar di rentang S0001 sampai S0499). Pasangan benar cocok pada 100% sampel (selisih maksimum 0,5) untuk 20 dari 20, dan setiap rekaman cocok dengan tepat satu kandidat. Dari 26 kandidat pengecoh, yang terbaik hanya cocok pada 0,54% sampel (selisih maksimum terkecil 1.642 satuan).
- **Kesimpulan:** 8 rekaman ambigu terpetakan benar oleh pemetaan awal (S0080, S0081, S0082, S0439, S0521, S0429, S0435, S0514), sehingga tidak ada rekaman yang perlu disingkirkan dari split per pasien.
- Berkas: `analisis-data/verifikasi_sinyal.json`; skrip `verify_signals.py`, `probe_signal.py`, `fetch_dat.sh`. Dijalankan dengan Python venv terpisah (numpy 2.5.5, scipy 1.18.1).

## Sumber unduhan yang dipakai (URL persis)
Folder `sumber-data` **tidak saya unduh**; itu unduhan Anda sendiri dan hanya saya baca.
- Daftar rekaman: `https://physionet.org/files/ptbdb/1.0.0/RECORDS`
- Header asli (549 berkas): `https://physionet.org/files/ptbdb/1.0.0/<patientXXX>/<rekaman>.hea`
- Sinyal asli (40 berkas `.dat`, 104 MB): `https://physionet.org/files/ptbdb/1.0.0/<patientXXX>/<rekaman>.dat`
- Tabel SNOMED resmi Challenge 2020: `https://raw.githubusercontent.com/physionetchallenges/evaluation-2020/master/dx_mapping_scored.csv` dan `.../dx_mapping_unscored.csv`
- Kaggle (lewat Kaggle CLI): dataset `physionet/ptb-diagnostic-ecg-database` (daftar berkas, dua header `Training_PTB/S0001.hea` dan `S0002.hea`) dan 35 notebook di tab Code.
- Halaman dataset PhysioNet (`https://physionet.org/content/ptbdb/1.0.0/`) belum saya buka; yang saya ambil hanya berkas di jalur `/files/`.

## Terkait
- `kaggle-ptbdb-mirror-format`
- `physionet-ptbdb-original`
- `ptbdb-rencana-3-judul-sinta2`
- `ptbdb-leakage-and-split-protocol`
