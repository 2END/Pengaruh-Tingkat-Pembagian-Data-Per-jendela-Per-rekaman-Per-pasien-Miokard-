# data-pendukung/

Data kecil turunan yang dibutuhkan pipeline. Bukan data sinyal mentah.

## record_to_patient.csv
Peta rekaman ke pasien untuk `Training_PTB` (versi PhysioNet/CinC Challenge 2020 dari PTBDB). Versi Challenge tidak membawa ID pasien, jadi ID direkonstruksi dengan mencocokkan header (jumlah sampel, usia, jenis kelamin) ke header PTBDB asli di PhysioNet.

| Kolom | Arti |
|---|---|
| `challenge_record` | nama rekaman di `Training_PTB` (S0001 dst.) |
| `raw_record` | rekaman di PTBDB asli (`patientXXX/sNNNN`) |
| `patient` | ID pasien, **dasar split per pasien** |
| `class` | `MI`, `HC` (kontrol sehat), `other` (diagnosis lain; dikeluarkan dari analisis) |
| `n_samples`, `age`, `sex` | dari header |
| `cross_patient_ambiguous` | 1 bila header cocok dengan lebih dari satu pasien (8 rekaman) |
| `signal_verified` | 1 bila dicocokkan dengan sinyal asli (20 rekaman: 8 ambigu + 12 kontrol) |

- 516 baris; 262 pasien; MI 148 pasien (368 rekaman), HC 52 (80), other 62 (68). Kelas yang dipakai: 448 rekaman, 200 pasien.
- Tidak ada pasien dengan kelas campuran.
- **Batas:** hanya 20 dari 516 rekaman yang diverifikasi dengan sinyal; sisanya bergantung pada keunikan header. Memverifikasi 448 rekaman MI/HC terhadap `.dat` asli adalah tugas opsional di F3.
- Sumber asli: salinan dari `bimbinganAngkatan2023/analisis-data/record_to_patient.csv` (disalin 2026-12-09). Jangan diedit; bila ada koreksi, laporkan ke pembimbing agar berkas sumber diperbarui.
