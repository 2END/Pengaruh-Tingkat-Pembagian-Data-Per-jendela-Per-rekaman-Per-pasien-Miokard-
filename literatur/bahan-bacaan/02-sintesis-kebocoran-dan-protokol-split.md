> **Salinan baca-saja** dari basis pengetahuan pembimbing (diambil 2026-12-09). Jangan diedit di repo ini. Nama dalam `kode` menunjuk catatan lain yang tidak disalin; tanyakan ke pembimbing bila perlu. Tautan antarcatatan sudah diubah menjadi teks biasa.

# Protokol split dan risiko kebocoran antar-subjek pada PTBDB

**[F]** = terverifikasi dari sumber yang dibaca. **[I]** = inferensi saya, belum diukur. Pembaruan putaran 4: 18 makalah dicatat; 17 punya hasil PTBDB terverifikasi dan 1 (ECGformer) hanya mengklaim PTB.

## Klaim inti
Hasil di PTBDB tidak bisa dibandingkan langsung antar makalah dan notebook, karena protokol split tidak seragam dan sering tidak dinyatakan. **Besarnya efek split belum terukur secara terkontrol**: satu-satunya makalah yang melaporkan dua protokol (Gupta) tidak memberi perbandingan yang sebanding (lihat koreksi di bawah).

## Koreksi putaran 4: apa yang sebenarnya dikatakan Gupta et al.
Pada putaran sebelumnya, "99,43% (record-wise) vs 97,83% (patient-wise)" saya pakai sebagai bukti terkuat. Setelah membaca teks penuh (`gupta-2020-cardiologist-level-mi`), perbandingan itu tidak sebanding:
- **[F]** 99,43% adalah rata-rata **20 model terbaik dari 100** (Tabel 7), memakai pasangan lead (v6, vz). Rata-rata seluruh 100 model: 94,67% ± 4,04 (Tabel 6).
- **[F]** 97,83% adalah rata-rata 10 percobaan dengan **tiga** lead (v6, vz, ii) (Tabel 12). Untuk pasangan lead yang sama (v6, vz), patient-wise 96,47% ± 0,51 (Tabel 11), yaitu **lebih tinggi** daripada rata-rata record-wise seluruh model (94,67%). Jumlah ulangan untuk Tabel 10-11 tidak dinyatakan jelas, dan pasangan lead yang ditampilkan adalah pasangan terbaik.
- **[F]** Penulis menyaring split uji yang "poor" dan mengakui set uji kecil. Satu split tetap yang pernah baik memberi 99,89% ± 0,43 (Tabel 8).
- **[F]** Yang tetap bernilai: penulis menyatakan hasil patient-wise lebih rendah "as expected ... there may be some leakage", dan studi pembanding di Tabel 9 "do not explicitly mention" record-wise atau patient-wise.
- **Akibatnya:** Gupta bukan bukti terkontrol bahwa split per-rekaman menggelembungkan akurasi. Dukungan Card A sekarang bertumpu pada struktur data dan pernyataan eksplisit penulis, bukan pada selisih 1,6 poin.

## Mengapa kebocoran masuk akal secara struktural
- **[F]** Dari teks `liu-2021-evombn`: PTBDB berisi "368 MI records from 148 patients and 80 healthy control (HC) records from 52 patients". Rata-rata sekitar 2,5 rekaman per pasien MI (368/148) dan sekitar 1,5 per kontrol sehat (80/52); rasio itu hitungan saya.
- **[F]** `gupta-2020-cardiologist-level-mi` menyatakan bahwa pada split per-rekaman, rekaman lain dari pasien yang sama dapat muncul di validasi atau uji.
- **[F]** `makimoto-2020-cnn-ecg-images` menghindarinya lewat desain: satu EKG per pasien (289 EKG dari 290 pasien).
- Seberapa besar efek kebocoran itu pada metrik belum diukur.

## Bukti dari literatur (18 makalah dicatat)
| Protokol | Makalah | Metrik utama |
|---|---|---|
| Per-pasien/subjek dinyatakan atau dijamin desain (6) | `strodthoff-2019-fcn-mi` | Sens 93,3%, spes 89,7% |
| | `jian-2021-multiscale-mi` | Deteksi 95,76%; lokalisasi 61,82% |
| | `lopez-espejo-2019-dilated-residual-mi` | 99,99% ± 0,02 |
| | `liu-2021-evombn` | Deteksi 97,11%; lokalisasi 71,65% (inter-pasien, 5-fold) |
| | `bhia-2026-comparative-dl-cvd` | LSTM 99,98% (per-subjek, 80/20 x 5 seed) |
| | `makimoto-2020-cnn-ecg-images` | Akurasi 81 ± 4% (satu EKG per pasien, gambar) |
| Kedua protokol dilaporkan (1) | `gupta-2020-cardiologist-level-mi` | (v6, vz): record-wise 94,67% ± 4,04 (semua model), patient-wise 96,47% ± 0,51; 99,43% hanya untuk 20 model terbaik |
| Acak tanpa grup pasien yang dinyatakan (2) | `aghababaei-2025-cnn-gru-mi` | Presisi 99,69%, sensitivitas 99,68% (acak 85/15, tanpa stratifikasi, masukan detak) |
| | `premanand-2021-tree-based-ptb` | 95,57% sampai 98,23% (shuffle, 70/30, set turunan) |
| Tidak dinyatakan (8) | `ullah-2021-heartbeat-arrhythmia`, `ahnaf-2026-mi-diagnosis-ml-dl`, `kachuee-2018-transferable-representation`, `elmir-2023-gaf-cnn`, `ibtehaz-2021-edith-biometrics`, `guhdar-2025-augmentation-timeseries`, `sheth-2024-dwt-lightweight-cnn`, `subhiyakto-2024-resampling-heartbeat` | 91,18% sampai 100% |
| Klaim PTB tanpa hasil PTB terpisah (1) | `akan-2024-ecgformer` | 98% berasal dari set lima kelas (support 21.892), bukan set PTB dua kelas |

Total 6 + 1 + 2 + 8 + 1 = 18.

- **[F]** 8 dari 18 makalah tidak menyatakan unit split; 2 lagi menyatakan acak tanpa kelompok pasien; 1 hanya mengklaim PTB.
- **[F]** Hasil dengan split per-pasien/subjek yang dinyatakan tetap lebar: 61,82% (lokalisasi 6 kelas) sampai 99,99%, dengan tugas dan modalitas berbeda. Split per-pasien saja tidak menjelaskan variasi, dan akurasi tinggi tidak otomatis berarti kebocoran (López-Espejo 99,99%; Bhia 99,98%).
- **[F]** Transfer PTBDB ke PTB-XL di `liu-2021-evombn` adalah transfer arsitektur dengan pelatihan ulang blok LSE di PTB-XL, bukan uji model PTB pada data eksternal.
- **[F]** Review `xiong-2022-dl-mi-review`: 47 studi (lebih dari 79%) dari studi deep learning MI yang ditinjau memakai PTBDB; 10-fold CV paling populer (menurut ringkasan halaman).

## Set detak turunan
- **[F]** `premanand-2021-tree-based-ptb` menyatakan memakai set turunan Kaggle `shayanfazeli/heartbeat`: 14.552 sampel, 125 Hz, 188 kolom (187 titik + label), lalu "concatenate and shuffle" dan split 70/30. Teks menulis "each row represents a patient's ECG".
- **[F]** Distribusi kelas di Premanand dan `subhiyakto-2024-resampling-heartbeat` sama: 4.045 normal dan 10.505 abnormal (14.550 total). `elmir-2023-gaf-cnn` melaporkan 14.552 sampel (11.642/2.910).
- **[I]** Ketiga makalah memakai set yang sama. Subhiyakto dan Elmir tidak menyebut sumbernya; kecocokan jumlah adalah dasarnya.
- **[I]** Satu baris adalah satu detak, bukan satu pasien, dan baris tidak membawa ID subjek (belum diverifikasi pada set Kachuee). Split acak pada set ini dengan sendirinya tidak memisahkan subjek.
- `aghababaei-2025-cnn-gru-mi` juga memakai detak (56.354 menurut abstrak) dengan split acak 85/15 tanpa stratifikasi, dan mengakui tidak ada validasi eksternal.

## Bukti dari notebook Kaggle (35 notebook)
- **[F]** Satu-satunya notebook MI vs sehat (`issvishnudatta/cnn-for-detecting-mi-final-ii`) memecah 27.128 detak dengan `train_test_split` acak 50/25/25 tanpa grup pasien.
- **[F]** `hashini210523t/combined-dataset-training` (bagian PTB-DN): segmen latih `[:0.83N]` dan uji `[0.17N:]` tumpang tindih sekitar 66%. Kemungkinan salah indeks; penulis belum dikonfirmasi.
- **[F]** Mirror Kaggle berformat Challenge 2020 (`S0001.hea`), tanpa ID pasien di header: `kaggle-ptbdb-mirror-format`. Split per-pasien tidak bisa dibuat dari mirror ini saja.
- Detail: `ptbdb-kaggle-code-summary`.

## Pembaruan putaran 5: presedent perbandingan intra- vs inter-pasien pada PTB
Pencarian Europe PMC (judul dan abstrak) menemukan makalah yang tidak ada di 18 makalah awal. Dibaca pada tingkat abstrak:
- **[F]** `han-2019-energy-entropy-mi`: SVM, intra-pasien 99,81% vs inter-pasien 92,69% (selisih 7,12 poin).
- **[F]** `han-2020-ml-resnet-mi`: ML-ResNet, intra-pasien 99,92% vs inter-pasien 95,49% (selisih 4,43 poin).
- **[F]** `bdir-2025-ai-mi-ecg-scoping-review`: ulasan 220 studi; 36% tidak menyebut cara split; beberapa melaporkan akurasi turun pada validasi inter-pasien atau eksternal.
- **Implikasi:** dugaan kebocoran pada PTB sudah punya dua perbandingan dalam-makalah dengan selisih 4 sampai 7 poin. Yang tersisa terbuka: perbandingan lintas model dengan pipeline identik, tingkat rekaman sebagai tahap antara, ulangan berulang dengan interval kepercayaan. Klaim "pertama" tidak boleh dipakai.
- **Batas:** hanya abstrak yang dibaca; kontrol (lead, praproses, satuan analisis) belum dinilai. Cakupan pencarian: Europe PMC saja.

## Research Question Card A: kebocoran antar-subjek pada deteksi MI
- **Pertanyaan:** seberapa besar selisih performa deteksi MI pada PTBDB antara split per-rekaman (atau per-detak) dan per-pasien, dengan lead, arsitektur, dan jumlah percobaan yang sama?
- **Dukungan awal:** struktur data (sekitar 2,5 rekaman per pasien MI, `liu-2021-evombn`) dan pernyataan eksplisit Gupta tentang risiko kebocoran. **Bukan** selisih 99,43% vs 97,83% (tidak sebanding).
- **Bukti yang kurang:** dua makalah (Han & Shi 2019, 2020) membandingkan intra- vs inter-pasien, tetapi satu model per makalah; abstrak tidak menyebut tingkat rekaman atau ulangan berulang. Perbandingan lintas model dengan pipeline identik belum saya temukan. Dua makalah dengan split per-subjek (López-Espejo, Bhia) tetap melaporkan hampir 100%. Data Gupta untuk (v6, vz) justru menunjukkan patient-wise tidak lebih rendah.
- **Kriteria falsifikasi:** selisih rata-rata antar arsitektur kurang dari 0,5 poin pada 5 seed, dilaporkan untuk semua seed, tidak hanya yang terbaik.
- **Langkah minimal:** satu CNN sederhana, dua split, 5 seed, semua hasil dilaporkan, dengan ID pasien: PTBDB asli (folder pasien) atau `sumber-data` dengan pemetaan ID yang direkonstruksi (`sumber-data-training-ptb-audit`).
- **Catatan desain dari Gupta:** jangan memilih model atau split terbaik berdasarkan akurasi uji; laporkan rata-rata dan simpangan seluruh ulangan.

## Research Question Card B: set detak turunan
> Status 2026-12-02: digabung ke Judul 1 sebagai deret detak (`ptbdb-rencana-3-judul-sinta2`). Set turunan Kaggle tidak bisa dikelompokkan per pasien (`kaggle-heartbeat-derived-set-audit`), jadi kondisi per pasien memakai segmentasi ulang.
- **Pertanyaan:** berapa penurunan akurasi normal vs abnormal pada set detak turunan bila detak dari subjek yang sama dipisahkan antar latih dan uji?
- **Dukungan awal:** [F] tiga makalah memakai set yang sama dengan split acak atau tidak dinyatakan (Premanand, Subhiyakto, Elmir); Premanand menyatakan shuffle dan 70/30.
- **Kriteria falsifikasi:** penurunan kurang dari 1 poin.
- **Langkah minimal:** perlu pemetaan detak ke subjek; set turunan Kachuee belum terbukti membawa ID subjek, sehingga mungkin harus disegmentasi ulang dari PTBDB asli.

## Referensi metodologi (bukan PTBDB)
- Cao et al. 2022 (arXiv:2206.14200, MIT-BIH saja; tidak menyebut PTB): mendefinisikan paradigma intra-pasien (sampel acak, detak pasien sama bisa ada di latih dan uji) vs inter-pasien, dan menyatakan model intra-pasien perlu dievaluasi ulang. Dibaca dari PDF; PTB disebut 0 kali.

## Pertanyaan terbuka
- Apakah `pc.split_data` pada keluarga notebook Challenge 2020 mengelompokkan pasien?
- Header mirror Kaggle: terjawab. Dari 516 header, tidak ada ID pasien (hanya Age, Sex, Dx, Rx, Hx, Sx). ID direkonstruksi dari header PhysioNet; sinyal belum dibandingkan.
- Apakah SMOTE dijalankan sebelum split di `premanand-2021-tree-based-ptb` (dijelaskan sebelum split) dan `subhiyakto-2024-resampling-heartbeat` (urutan tidak dinyatakan)?
- Apakah perbandingan intra- vs inter-pasien di Han & Shi 2019 dan 2020 terkontrol (lead, praproses, satuan analisis)? Hanya abstrak yang dibaca.

## Terkait
- `ptbdb-literature-usage-review`
- `ptbdb-kaggle-code-summary`
- `physionet-ptbdb-original`
