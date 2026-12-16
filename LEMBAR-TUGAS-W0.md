
# Lembar tugas W0 (9-13 Des 2026) dan persiapan temu 16 Des

Fase F0 Kickoff (persiapan). W0 tidak punya gerbang persetujuan. Batas pengumpulan: **Selasa 15 Des 2026 malam**, dibahas di temu Rabu 16 Des pukul 10.00.

Pembagian **ditetapkan pembimbing pada temu 9 Des 2026**: Amorita = Jalur 1, Andra = Jalur 2, Yohana = Jalur 3. Setiap jalur punya satu penanggung jawab, tetapi ketiganya membaca bahan yang sama.

## Tugas bersama (ketiganya)
1. Baca berkas bernomor 01-03 di `literatur/bahan-bacaan/` (salinan baca-saja dari pembimbing; jangan diedit).
2. Baca `literatur/bahan-bacaan/04-istilah-mi.md`. Tulis ulang dengan kata sendiri dalam dua kalimat: apa itu MI, dan mengapa judul tidak boleh memakai kata "akut" atau "diagnosis".
3. Tulis tiga pertanyaan yang belum Anda pahami; bawa ke temu.
4. Catat setiap pemakaian alat AI (alat, tahap, tanggal) di `dokumentasi/log-penggunaan-ai.md`. Aturan ini berlaku sejak sekarang.
5. Kerja di cabang jalur masing-masing (lihat `CONTRIBUTING.md`); jangan commit langsung ke `main`. Setelah `git fetch origin`, ambil pembaruan terbaru dengan `git merge origin/main` di cabang Anda.

## Jalur 1: Data dan kode (Amorita)
**Tujuan:** memastikan data yang dipakai tim identik dengan data yang diaudit.
1. Pastikan folder `Training_PTB` (lokasinya diberikan pembimbing; atur lewat variabel `PTBDB_DIR`) bisa dibuka dan hanya dibaca. Data tidak boleh masuk repositori. Hitung berkas: harus **516 `.hea` dan 516 `.mat`**.
2. Hitung hash gabungan dengan perintah ini dari dalam `Training_PTB`, lalu bandingkan:
   `find . -type f \( -name '*.hea' -o -name '*.mat' \) | LC_ALL=C sort | xargs shasum -a 256 | shasum -a 256`
   Nilai yang diharapkan: `431d9ce6c02d6a581efcb609945201e8b04b0a783c4a59fbd41f0189c6ed20fc`.
3. Buka `data-pendukung/record_to_patient.csv` (sudah ada di repositori). Konfirmasi: 516 baris; 148 pasien MI, 52 pasien kontrol sehat; 20 baris `signal_verified=1`.
4. Siapkan lingkungan Python dengan `uv` (versi Python dan paket dicatat di `kode/`). Jangan menulis model; protokol belum dibekukan.
5. Baca salah satu rekaman `.hea` dan `.mat` dengan Python (jumlah lead, laju sampel, panjang), dan laporkan.

**Keluaran:** catatan setengah halaman berisi hasil hitung berkas, hash (cocok atau tidak), dan satu kutipan keluaran langkah 5. **Bila hash tidak cocok, berhenti dan laporkan ke pembimbing; jangan mencoba memperbaiki data.**

## Jalur 2: Literatur dan rujukan (Andra)
**Tujuan:** siap membaca dan mencatat literatur mulai W1 (F1).
1. Pastikan akses ke Scopus atau Google Scholar lewat institusi dan catat caranya.
2. Siapkan **Mendeley** dengan satu koleksi/folder `Judul1-PTBDB`. Kumpulkan kata kunci yang berhubungan dengan judul di Mendeley (sesuai pembagian tugas di README repositori kerja).
3. Kumpulkan teks penuh yang sah (akses institusi atau akses terbuka): Han & Shi 2019, Han & Shi 2020, dan Bdir 2025. Rujukan:
   - Han & Shi 2019, "Automated interpretable detection of myocardial infarction fusing energy entropy and morphological features", *Computer Methods and Programs in Biomedicine* 175:9-23.
   - Han & Shi 2020, "ML-ResNet: A novel network to detect and locate myocardial infarction using 12 leads ECG", *Computer Methods and Programs in Biomedicine* 185:105138.
   - Bdir dkk. 2025, "Artificial Intelligence for Myocardial Infarction Detection via Electrocardiogram: A Scoping Review", *Journal of Clinical Medicine* 14(19):6792.
   Bila ada yang tidak bisa diakses, laporkan ke pembimbing.
4. Buat kerangka tabel ekstraksi (kosong) dengan kolom: sitasi, tugas, satuan masukan, unit split, tingkat yang dibandingkan, model, metrik, ulangan, catatan kebocoran.
5. Jalankan dua query kebaruan dari F1 pada Scopus atau Google Scholar **hanya untuk mencoba akses**; hasil lengkap dicatat di W1.

**Keluaran:** koleksi Mendeley berisi tiga makalah, daftar kata kunci, kerangka tabel ekstraksi, dan catatan akses (apa yang bisa dan tidak bisa dibuka).

## Jalur 3: Dokumentasi dan jurnal (Yohana)
**Tujuan:** log kerja berjalan sejak hari pertama dan daftar jurnal siap diverifikasi.
1. Buat catatan Daily pertama tim (format singkat: tanggal, yang dikerjakan, hambatan, rencana). Simpan di `dokumentasi/daily/` pada repositori kerja (cabang jalur 3).
2. Buat berkas log pemakaian alat AI bersama (alat, tahap, tanggal, oleh siapa).
3. Kandidat awal dari pembimbing (belum diverifikasi, nama resmi cek di situsnya): RESTI, JITEKI, JTIIK, JNTETI, MATRIK. Buka situs resmi tiap jurnal; tabel disimpan di `dokumentasi/jurnal/`. Catat: nama resmi, penerbit, bahasa naskah yang diterima, biaya, templat, dan jadwal terbit. **Peringkat SINTA jangan dicatat dari ingatan atau situs pihak ketiga**; tandai "belum diverifikasi" sampai dicek di laman SINTA resmi lewat browser.
4. Siapkan notulen temu 16 Des (agenda ada di bawah).

**Keluaran:** Daily pertama, log AI, tabel jurnal (tanpa klaim peringkat), draf notulen.

## Agenda temu Rabu 16 Des 2026, 10.00
1. Tiap jalur melapor (5 menit): selesai, terhambat, bertanya.
2. Hasil hash dan hitung berkas (Jalur 1): data siap atau tidak.
3. Akses literatur (Jalur 2): apa yang belum bisa dibuka.
4. Konfirmasi peran untuk W1-W2 dan perlu tidaknya rotasi jalur.
5. Jadwal F1 (W1-W2) dan gerbang persetujuan pertama (G1, akhir W2).
6. Keputusan slot judul ketiga (opsional).

## Definisi selesai W0
- [ ] Ketiganya sudah membaca bahan 01-04 dan mengumpulkan pertanyaan.
- [ ] Hash gabungan cocok (atau ketidakcocokan dilaporkan).
- [ ] Mendeley dan akses literatur siap; tiga makalah terkumpul.
- [ ] Daily pertama dan log AI ada.
- [ ] Setiap orang sudah bekerja di cabang jalurnya dan minimal satu commit.

## Terkait
- `README.md`, `CONTRIBUTING.md`, dan `literatur/bahan-bacaan/` di repositori ini.
