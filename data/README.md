# Panduan Penggunaan Data & Artefak Analitik — Himar Coffee Garut (Tim A26-CS133)

Direktori ini berisi seluruh dataset (mentah, bersih, terintegrasi) serta artefak hasil analisis dan pemodelan prediktif yang siap digunakan oleh tim **Full-Stack Web** dan **Gen AI**.

---

## 1. Daftar File & Kegunaannya

| Nama File | Format | Sumber / Status | Target Pengguna & Kegunaan Utama |
| :--- | :---: | :--- | :--- |
| `Daily Sales Menu Report_HCIALDIPOSADMIN_17966048083127.xlsx` | Excel (`.xlsx`) | Data Mentah POS | Arsip laporan kasir asli kategori *Signature* (1–31 Okt 2026) untuk keperluan audit. |
| `Data Produk Himar Coffee.xlsx` | Excel (`.xlsx`) | Data Mentah Katalog | Arsip master menu asli mitra (74 produk, 11 kategori, 89 varian harga). |
| `data_signature_riil_clean.csv` | CSV | Data Riil Bersih | **Data Science / Dasbor:** Data transaksi riil POS Oktober 2026 yang sudah dibersihkan (119 baris) untuk analisis KPI riil. |
| `Dataset_Himar_Coffee_Hybrid_Final.xlsx` | Excel (`.xlsx`) | Dataset Relasional Final | **Full-Stack Developer:** Sumber utama *seeding* database (7 *sheet* relasional: `Transaksi`, `Produk`, `Kategori`, `Varian_Harga`, `Event`, `Pesanan`, `Detail_Pesanan`). |
| `knowledge_base_himar.json` | JSON | Artefak Analitik & Katalog | **Gen AI Engineer:** Basis pengetahuan terstruktur (katalog menu, harga, *best seller*, pola hari sibuk) untuk *context injection* / RAG Chatbot AI. |
| `prediksi_mingguan_himar.csv` | CSV | Artefak Model ML | **Full-Stack & Dasbor:** Hasil proyeksi permintaan harian (estimasi jumlah *cup* dan omset) untuk ditampilkan pada fitur jadwal & perencanaan stok. |

---

## 2. Panduan Penggunaan untuk Anggota Tim

### A. Untuk Tim Full-Stack Developer (Database & Web App)
1. **Inisialisasi Skema & Seeding Database:**
   Gunakan file `Dataset_Himar_Coffee_Hybrid_Final.xlsx` sebagai acuan tabel dan data awal (*seed*) pada database aplikasi:
   - **`Kategori` (`ID_Kategori`, `Nama_Kategori`):** Master 11 kategori menu.
   - **`Produk` (`ID_Produk`, `ID_Kategori`, `Nama_Produk`, `Deskripsi`):** Master 74 menu asli Himar Coffee.
   - **`Varian_Harga` (`ID_Varian`, `ID_Produk`, `Ukuran_Sajian`, `Harga_Rp`):** Master 89 varian harga & ukuran (`Regular`, `Large`, `Hot`, `Ice`, dll.).
   - **`Event` (`ID_Event`, `Nama_Event`, `Tanggal_Mulai`, `Tanggal_Selesai`):** Jadwal acara komunitas mitra.
   - **`Transaksi`, `Pesanan`, `Detail_Pesanan`:** Histori transaksi periode 1 Juli – 31 Desember 2026 (10.169 baris).
2. **Filter Data Riil vs Simulasi di Antarmuka:**
   Pada tabel `Transaksi`, gunakan kolom **`Label_Data`** jika ingin memisahkan tampilan analitik:
   - `DATA_RIIL_POS`: Transaksi asli kasir POS Oktober 2026.
   - `SIMULASI_TERKALIBRASI`: Data pelengkap terkalibrasi untuk kategori non-*Signature* dan transaksi web.
3. **Menampilkan Proyeksi Permintaan:**
   Baca file `prediksi_mingguan_himar.csv` untuk menampilkan estimasi pesanan harian (`Prediksi_Cup`) dan proyeksi pendapatan (`Prediksi_Omset_Rp`) pada halaman manajemen/admin.

### B. Untuk Tim Gen AI Engineer (Chatbot & Rekomendasi Menu)
1. **Integrasi Konteks Pengetahuan (`knowledge_base_himar.json`):**
   Muat file `knowledge_base_himar.json` ke dalam *system prompt* atau *retrieval pipeline* (RAG) agar chatbot menjawab pertanyaan pelanggan berdasarkan fakta bisnis mitra:
   - Informasi daftar menu lengkap, varian ukuran, dan harga aktual.
   - Rekomendasi menu terlaris (*The Lost Sheep* dan *Merry Gloss*) beserta informasi produk *Signature*.
   - Informasi jam/hari ramai pengunjung (lonjakan signifikan pada akhir pekan, khususnya hari Sabtu).
2. **Contoh Cara Memuat di Python:**
   ```python
   import json
   import pandas as pd

   # 1. Memuat knowledge base untuk konteks Gen AI
   with open("data/knowledge_base_himar.json", "r", encoding="utf-8") as f:
       kb_himar = json.load(f)

   # 2. Memuat hasil prediksi harian untuk endpoint API / dasbor
   df_prediksi = pd.read_csv("data/prediksi_mingguan_himar.csv")
