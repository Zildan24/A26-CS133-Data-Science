# A26-CS133-Data-Science
Dokumentasi Analisis Data, Dataset Relasional, dan Pemodelan Prediktif Himar Coffee Garut (Tim A26-CS133)

# Analisis Data & Pemodelan Prediktif — Himar Coffee Garut (Tim A26-CS133)

## 1. Identifikasi Masalah dan Peran Data
- **Masalah Mitra:** Rekapitulasi penjualan masih dilakukan secara manual dari ekspor kasir POS, belum tersedia dasbor pemantauan tren harian, dan staf operasional kesulitan memprediksi lonjakan pesanan pada akhir pekan maupun saat ada acara komunitas (*event*).
- **Peran Data Science:** Mengolah dan membersihkan laporan penjualan POS kasir, mengintegrasikannya dengan katalog menu asli menjadi skema data relasional untuk kebutuhan tim Full-Stack dan Gen AI, membangun dasbor analitik interaktif berbasis Streamlit, serta melatih model *machine learning* untuk memprediksi permintaan harian.

## 2. Pertanyaan Bisnis
1. **Performa Menu Signature Riil:** Menu *Signature* mana yang memberikan kontribusi volume penjualan dan pendapatan bersih tertinggi sepanjang Oktober 2026?
2. **Pola Hari Sibuk (Weekday vs Weekend):** Pada hari apa saja lonjakan transaksi penjualan paling tinggi terjadi, dan berapa selisih rata-rata penjualan antara hari kerja dan akhir pekan?
3. **Deteksi Puncak Permintaan (Peak Demand Days):** Pada tanggal berapa saja terjadi lonjakan penjualan ekstrem selama periode pengamatan, dan produk apa yang paling mendorong lonjakan tersebut?
4. **Proyeksi Pesanan dan Omset Harian:** Berapa estimasi jumlah pesanan (*cup*) dan proyeksi omset harian pada hari kerja, akhir pekan, maupun saat ada *event* untuk membantu penjadwalan staf dan persiapan stok bahan baku?

## 3. Temuan dan Rekomendasi Operasional
| Temuan Analisis (Data Riil Okt 2026) | Rekomendasi Tindakan bagi Mitra & Tim |
| :--- | :--- |
| Total penjualan kategori *Signature* mencapai **1.037 cup** (Subtotal **Rp 35,27 juta** / Net **Rp 38,77 juta**), dipimpin oleh **The Lost Sheep** (363 cup / 35,00%) dan **Merry Gloss** (333 cup / 32,11%) yang terjual konsisten setiap hari (31/31 hari). | Menempatkan *The Lost Sheep* dan *Merry Gloss* sebagai menu unggulan utama (*best seller*) pada halaman depan katalog web dan menjadikannya prioritas jawaban rekomendasi Chatbot AI. |
| Penjualan akhir pekan (*Weekend*) melonjak **+90,36%** dibanding hari kerja (**50,44 cup/hari** vs **26,50 cup/hari**), dengan puncak tertinggi konsisten pada hari **Sabtu** (rata-rata **63,80 cup/hari**, *multiplier* 1,95x rata-rata harian). | Menambah alokasi jadwal *shift* barista pada hari Sabtu dan menyiapkan stok bahan baku (biji kopi, susu, sirup *signature*) hingga 2x lipat dibanding hari Senin–Kamis. |
| Teridentifikasi lonjakan ekstrem (*Peak Demand Days* di atas kuartil atas $Q_3$) yang dipicu oleh aktivitas akhir pekan dan periode tanggal gajian (*payday*), dengan kontribusi terbesar berasal dari tiga menu utama (*The Lost Sheep*, *Merry Gloss*, dan *Dark Terror*). | Menerapkan sistem peringatan dini (*early warning*) pada dasbor manajemen menjelang akhir pekan dan tanggal gajian untuk mencegah kehabisan stok (*stockout*) bahan baku utama. |
| Produk **Jegeur Bageur** memiliki kontribusi terendah di antara menu *Signature* (**86 cup** atau 8,29% dari total volume, dengan 5 hari tanpa penjualan sepanjang Oktober 2026). | Mengevaluasi strategi promosi *bundling* untuk *Jegeur Bageur* bersama menu camilan atau menampilkannya sebagai opsi alternatif menyegarkan pada rekomendasi AI. |

## 4. Sumber Data, Integrasi Relasional, dan Pelabelan
Untuk menjaga akurasi analisis sekaligus mendukung kebutuhan fitur ekosistem aplikasi secara menyeluruh (periode **1 Juli – 31 Desember 2026**), dataset disusun dalam struktur relasional 7 tabel (`Transaksi`, `Produk`, `Kategori`, `Varian_Harga`, `Event`, `Pesanan`, dan `Detail_Pesanan`) dengan pemisahan label yang transparan:
- **Data Primer UMKM (`DATA_RIIL_POS`):** Laporan penjualan harian resmi kategori *Signature Beverages* periode **1–31 Oktober 2026** (**119 baris** transaksi bersih dari sistem kasir POS Himar Coffee) yang dipetakan langsung ke katalog asli mitra (**74 produk**, **11 kategori**, **89 varian harga**).
- **Data Pelengkap (`SIMULASI_TERKALIBRASI`):** Data simulasi (**10.050 baris**) untuk kategori non-*Signature* (63 produk lainnya) serta histori transaksi web pada bulan Juli–Desember 2026 yang dibangkitkan berdasarkan bobot empiris lonjakan hari dalam seminggu (*Day-of-Week Multipliers*), efek *payday*, dan jadwal *event* komunitas asli mitra.
- **Keterbatasan Data:** Data primer kasir baru mencakup periode 1 bulan penuh (Oktober 2026) dan 1 kategori utama tanpa stempel waktu per jam (*hourly timestamp*), sehingga analisis belum menangkap variasi musiman antar-tahun maupun fluktuasi jam sibuk harian (*peak hours*).

## 5. Metodologi & Evaluasi Pemodelan Prediktif
- **Rekayasa Fitur (*Feature Engineering*):** Model dilatih menggunakan fitur kalender dan konteks operasional meliputi hari dalam seminggu (`Hari`), indikator hari Sabtu (`Is_Saturday`), indikator akhir pekan (`Is_Weekend`), periode gajian (`Is_Payday`), dan jadwal acara komunitas (`Ada_Event`).
- **Strategi Validasi:** Menggunakan pembagian data kronologis (*chronological split*) untuk mencegah kebocoran data masa depan (*data leakage*), serta *Leave-One-Out Cross-Validation* (LOO-CV) khusus untuk mengevaluasi generalisasi pada data riil 31 hari.
- **Perbandingan Performa Model:**
  | Model Prediktif | MAE (Cup) | RMSE (Cup) | MAPE (%) | Keterangan |
  | :--- | :---: | :---: | :---: | :--- |
  | **Ridge Regression** | *(isi nilai)* | *(isi nilai)* | *(isi nilai)* | Model linear terregularisasi sebagai *baseline* stabil pada sampel kecil. |
  | **Random Forest Regressor** | *(isi nilai)* | *(isi nilai)* | *(isi nilai)* | Model *ensemble* berbasis pohon keputusan untuk menangkap interaksi non-linear. |
  | **Gradient Boosting Regressor** | *(isi nilai)* | *(isi nilai)* | *(isi nilai)* | Model *boosting* sekuensial untuk meminimalkan galat residual harian. |

## 6. Keluaran Utama untuk Ekosistem Aplikasi
- **Dasbor Analitik Interaktif (Streamlit):** Visualisasi KPI penjualan, perbandingan *Weekday vs Weekend*, deteksi hari puncak permintaan, serta simulator proyeksi pesanan dan omset harian bagi pemilik usaha.
- **Integrasi Data Lintas Divisi:** Penyediaan basis pengetahuan terstruktur (`knowledge_base_himar.json`) untuk mendukung konteks jawaban Chatbot AI serta proyeksi jadwal permintaan (`prediksi_mingguan_himar.csv`) untuk antarmuka manajemen.
