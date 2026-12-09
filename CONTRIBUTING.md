# Aturan kerja

## Cabang
- `main` hanya berisi pekerjaan yang sudah disetujui pembimbing. Jangan commit langsung ke `main`.
- Satu cabang per jalur, dibuat pembimbing:
  - `jalur1-data-kode-amorita`
  - `jalur2-literatur-andra`
  - `jalur3-dokumentasi-yohana`
- Cabang tambahan untuk tugas baru: `<jalur>/<topik-singkat>`, mis. `jalur1/segmentasi-jendela`.
- Gabung ke `main` lewat Pull Request; pembimbing yang menyetujui.

## Commit
- Format Conventional Commits: `feat:`, `fix:`, `docs:`, `chore:`, `test:`, `refactor:`.
- Pesan commit memuat apa yang berubah dan alasannya. Satu commit satu hal.
- Commit sering (minimal di akhir sesi kerja) supaya kegiatan terlihat di riwayat.

## Yang tidak boleh di-commit
Data mentah, token, `.env`, bobot besar (lihat `.gitignore`). Bila ragu, tanyakan sebelum `git add`.

## Aturan penelitian
1. Semua ulangan dilaporkan; tidak memilih model atau split terbaik berdasarkan data uji.
2. Setiap klaim punya bukti; yang belum ada ditandai `[KLAIM PERLU BUKTI]`.
3. Setiap sitasi dicek DOI atau PMID-nya; yang belum ditandai `[SITASI PERLU DICEK]`.
4. Pemakaian alat AI dicatat di `dokumentasi/log-penggunaan-ai.md`.
5. Protokol dibekukan di G2 (3 Jan 2027). Jangan menulis model sebelum itu.
