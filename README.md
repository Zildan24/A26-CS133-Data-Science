# A26-CS133-Data-Science
Dokumentasi Analisis Data, Dataset Relasional, dan Pemodelan Prediktif Himar Coffee Garut (Tim A26-CS133)
# Analisis Data & Pemodelan Prediktif — Himar Coffee Garut (Tim A26-CS133)

## 1. Identifikasi Masalah dan Peran Data
* **Masalah Mitra:** Rekapitulasi penjualan masih dilakukan secara manual dari ekspor kasir, belum tersedia dasbor pemantauan tren harian, dan staf kesulitan memprediksi lonjakan pesanan pada akhir pekan.
* **Peran Data Science:** Mengolah laporan penjualan POS, menyusun skema data terintegrasi untuk tim Full-Stack dan Gen AI, membangun dasbor analitik Streamlit, serta melatih model prediksi permintaan harian.

## 2. Pertanyaan Bisnis
1. **Performa Menu Signature Riil:** Menu Signature mana yang memberikan kontribusi volume penjualan dan pendapatan bersih tertinggi sepanjang Oktober 2026?
2. **Pola Hari Sibuk (Weekday vs Weekend):** Pada hari apa saja lonjakan transaksi penjualan paling tinggi terjadi, dan berapa selisih rata-rata penjualan antara hari kerja dan akhir pekan?
3. **Deteksi Puncak Permintaan (Peak Demand Days):** Pada tanggal berapa saja terjadi lonjakan penjualan ekstrem selama periode pengamatan, dan produk apa yang paling mendorong lonjakan tersebut?
4. **Proyeksi Pesanan dan Omset Harian:** Berapa estimasi jumlah pesanan (cup) dan proyeksi omset harian pada hari kerja, akhir pekan, maupun saat ada event untuk membantu penjadwalan staf?

## 3. Temuan dan Rekomendasi Operasional
| Temuan Analisis (Data Riil Okt 2026) | Rekomendasi Tindakan bagi Mitra & Tim |
| :--- | :--- |
| Total penjualan Signature mencapai **1.037 cup** (Subtotal **Rp 35,27 juta** / Net **Rp 38,77 juta**), dipimpin oleh **The Lost Sheep** (363 cup) dan **Merry Gloss** (333 cup). | Menempatkan *The Lost Sheep* dan *Merry Gloss* sebagai menu unggulan utama pada halaman depan katalog web dan jawaban rekomendasi Chatbot AI. |
| Penjualan akhir pekan (*Weekend*) melonjak **+90,36%** dibanding hari kerja (50,44 vs 26,50 cup/hari), dengan puncak tertinggi konsisten pada hari **Sabtu** (rata-rata 63,80 cup/hari). | Menambah alokasi jadwal *shift* barista pada hari Sabtu dan menyiapkan bahan baku 2x lipat dibanding hari Senin–Kamis. |

## 4. Sumber Data dan Pelabelan
* **Data Primer UMKM (`DATA_RIIL_POS`):** Laporan penjualan harian kategori *Signature* periode 1–31 Oktober 2026 (119 baris) dari sistem kasir POS Himar Coffee.
* **Data Pelengkap (`SIMULASI_TERKALIBRASI`):** Data simulasi untuk kategori non-Signature dan fitur sistem web yang dikalibrasi dari pola lonjakan akhir pekan asli mitra.
* **Keterbatasan Data:** Data primer kasir baru mencakup 1 bulan dan 1 kategori tanpa stempel jam transaksi, sehingga belum menangkap pola musiman tahunan maupun pengaruh cuaca.

## 5. Evaluasi dan Perbandingan Model
*(Isi tabel perbandingan metrik MAE, RMSE, dan MAPE antara Random Forest Regressor vs Ridge Regression setelah notebook selesai dijalankan)*
