# Pengaruh Tingkat Pembagian Data ( Per-jendela, Per-rekaman, Per-pasien, Per-detak) terhadap kinerja Deteksi Infark Miokard pada PTB Diagnostic ECG Database : Evaluasi Terkontrol

Repositori kerja Judul 1 gabungan: seberapa besar kinerja deteksi infark miokard (MI) menggelembung ketika data dibagi per segmen (detak atau jendela) atau per rekaman dibandingkan per pasien, pada PTB Diagnostic ECG Database, dengan model, praproses, dan jumlah ulangan yang sama. Temu mingguan: Rabu 10.00.

## Pembagian tugas
| Pelaksana | Jalur | Tugas |
|---|---|---|
| Amorita S. Zendrato | 1. Data dan kode | Olah data, pipeline, konfigurasi |
| Andra Hendarto | 2. Literatur dan rujukan | Mengumpulkan kata kunci yang berhubungan dengan judul di Mendeley; tabel ekstraksi literatur |
| Yohana Simbolon | 3. Dokumentasi dan jurnal | Penjurnalan dan dokumentasi |

## Yang TIDAK ada di repositori ini
- **Data mentah** (`.mat`, `.hea`, `.dat`). Data dibaca dari luar repositori; atur lokasinya lewat variabel lingkungan `PTBDB_DIR` (menunjuk ke `Training_PTB`). Jangan menyalin data ke sini.
- Token, kunci API, atau berkas `.env`.
- Bobot model besar.

## Struktur dan pemilik jalur
| Folder | Isi | Jalur (penanggung jawab) |
|---|---|---|
| `kode/` | pipeline: baca data, segmentasi, split, model, evaluasi | 1 Data dan kode (Amorita) |
| `konfigurasi/` | satu konfigurasi per kondisi | 1 (Amorita) |
| `literatur/` | tabel ekstraksi, catatan makalah, daftar pustaka terverifikasi | 2 Literatur (Andra) |
| `literatur/bahan-bacaan/` | tiga bacaan wajib W0 (salinan baca-saja dari pembimbing) | pembimbing |
| `data-pendukung/` | `record_to_patient.csv` (peta rekaman ke pasien) | pembimbing |
| `dokumentasi/` | Daily, log pemakaian AI, notulen temu, tabel jurnal | 3 Dokumentasi dan jurnal (Yohana) |
| `hasil/runs/` | satu folder per run (mulai F4) | 1 |
| `naskah/` | template jurnal, gambar, tabel (mulai F6) | ditentukan nanti |

Satu jalur menulis di foldernya sendiri supaya cabang jarang bentrok.

## Rujukan perencanaan (di luar repositori ini)
Workflow, protokol praregistrasi, dan basis pengetahuan ada di folder pembimbing `bimbinganAngkatan2023/kb-vault/Research/ptbdb-ecg-usage/` (tidak disalin ke sini). Aturan kerja ringkas ada di [CONTRIBUTING.md](CONTRIBUTING.md).
