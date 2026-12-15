# Catatan Audit Data — Jalur 1: Data dan Kode (Amorita)

- **Pelaksana:** Amorita
- **Status:** **(Hash Tidak Cocok — Menunggu Arahan Bapak)**

---

## 1. Pemeriksaan Direktori & Jumlah Berkas (`Training_PTB`)
- **Lokasi lokal:** `D:\Sistem INFORMASI\SEMS 7\SKRIPSI\PTB\Training_PTB` (disimpan di luar repositori GitHub, seluruh berkas diatur *read-only* `chmod 444`).
- **Jumlah berkas `.hea`:** `516` (Sesuai target: 516)
- **Jumlah berkas `.mat`:** `516` (Sesuai target: 516)

---

## 2. Verifikasi Hash Gabungan (SHA-256)
Saya sudah menjalankan perintah dalam direktori `Training_PTB` menggunakan Git Bash:
```bash
find . -type f \(-name '*.hea' -o -name '*.mat'\) | LC_ALL=C sort | xargs shasum -a 256 | shasum -a 256

Nilai yang dari bapak yaitu : 431d9ce6c02d6a581efcb609945201e8b04b0a783c4a59fbd41f0189c6ed20fc

Nilai yang saya hasilkan : de53f0d5c2c98cb6508b93deab83abacea904262dcd8b70d90190f12fa8518b0

Nilai uji pembanding sha256sum : 213e908c4ff97b5aeca9a92578ecea75e5b33e67d7a1a201c645cb22164bbe74

HASIL VERIFIKASI : TIDAK COCOK