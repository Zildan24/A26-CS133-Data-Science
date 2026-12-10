# Data Dictionary — Himar Coffee Garut (Tim A26-CS133)

Dokumen ini mendefinisikan struktur skema relasional, tipe data, aturan integritas, serta makna bisnis dari dataset final **`Dataset_Himar_Coffee_Hybrid_Final.xlsx`** yang digunakan untuk analisis eksploratif (EDA), pemodelan prediktif *machine learning*, serta integrasi aplikasi web dan dasbor analitik **Himar Coffee Garut**.

---

## Ringkasan Arsitektur Dataset

File `Dataset_Himar_Coffee_Hybrid_Final.xlsx` terdiri dari **7 *sheet* relasional** dengan cakupan periode transaksi **1 Juli – 31 Desember 2026** (184 hari kalender):

| No. | Nama Sheet | Jenis Tabel | Jumlah Baris | Jumlah Kolom | Kunci Utama (PK) | Deskripsi Singkat |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| 1 | `Transaksi` | Tabel Fakta Utama | 10.169 | 21 | `ID_Transaksi` | Log transaksi penjualan gabungan (data riil POS Oktober 2026 & data simulasi terkalibrasi Juli–Desember 2026). |
| 2 | `Produk` | Tabel Master | 74 | 5 | `ID_Produk` | Katalog resmi seluruh 74 menu makanan dan minuman Himar Coffee Garut. |
| 3 | `Kategori` | Tabel Master | 11 | 2 | `ID_Kategori` | Daftar 11 pengelompokan kategori menu utama. |
| 4 | `Varian_Harga` | Tabel Master | 89 | 4 | `ID_Varian` | Daftar varian penyajian (`Cold`, `Hot`, `Single Price`) beserta harga satuan resmi. |
| 5 | `Event` | Tabel Referensi | 12 | 13 | `ID_Event` | Jadwal acara komunitas dan *live music* yang memengaruhi lonjakan trafik kedai. |
| 6 | `Pesanan` | Tabel Induk Web | 10.169 | 11 | `ID_Pesanan` | Tabel induk transaksi yang disinkronkan untuk kebutuhan database aplikasi web Full-Stack. |
| 7 | `Detail_Pesanan` | Tabel Rincian Web | 10.169 | 9 | `ID_Detail` | Tabel rincian item per pesanan yang terhubung dengan tabel `Pesanan` dan `Produk`. |

---

## 1. Sheet `Transaksi` (10.169 Baris × 21 Kolom)

Tabel fakta utama yang menyimpan catatan transaksi harian lintas kategori dan kanal penjualan.

| Nama Kolom | Tipe Data | Nullable | Kunci / Relasi | Contoh Nilai | Deskripsi & Aturan Bisnis |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `Tanggal` | `datetime64` (`YYYY-MM-DD`) | Tidak | - | `2026-10-24` | Tanggal terjadinya transaksi penjualan (rentang `2026-07-01` s.d. `2026-12-31`). |
| `Waktu_Transaksi` | `string` (`HH:MM:SS`) | Tidak | - | `19:41:58` | Waktu pencatatan transaksi di kasir atau sistem pemesanan online. |
| `ID_Transaksi` | `string` | Tidak | **PK** | `SIM-TRX-000031` | Kode unik transaksi penjualan (10.169 nilai unik). |
| `ID_Produk` | `int64` | Tidak | **FK** $\rightarrow$ `Produk.ID_Produk` | `23` | Referensi ID numerik menu yang dibeli (1 s.d. 74). |
| `Nama_Produk` | `string` | Tidak | - | `The Lost Sheep` | Nama standar menu sesuai katalog master (74 menu unik). |
| `ID_Kategori` | `int64` | Tidak | **FK** $\rightarrow$ `Kategori.ID_Kategori` | `1` | Referensi ID kategori menu (1 s.d. 11). |
| `Nama_Kategori` | `string` | Tidak | - | `Signature Coffee` | Nama kategori menu sesuai katalog master (11 kategori unik). |
| `ID_Varian` | `int64` | Tidak | **FK** $\rightarrow$ `Varian_Harga.ID_Varian` | `1` | Referensi ID varian harga dan penyajian (1 s.d. 89). |
| `Varian` | `string` | Tidak | - | `Cold` | Pilihan penyajian atau skema harga: `Cold`, `Hot`, atau `Single Price`. |
| `Jumlah` | `int64` | Tidak | - | `2` | Kuantitas unit/cup yang dibeli pada baris transaksi tersebut ($\ge 1$). |
| `Harga_Satuan_Rp` | `int64` | Tidak | - | `35000` | Harga jual per unit produk dalam satuan Rupiah (Rp). |
| `Diskon_Rp` | `int64` | Tidak | - | `0` | Nominal potongan harga transaksi dalam Rupiah (bernilai `0` pada dataset final). |
| `Penjualan_Kotor_Rp` | `int64` | Tidak | - | `70000` | Nilai penjualan sebelum pajak ($\text{Jumlah} \times \text{Harga\_Satuan\_Rp} - \text{Diskon\_Rp}$). |
| `Pajak_Rp` | `int64` | Tidak | - | `7000` | Pajak restoran/PB1 sebesar 10% dari penjualan kotor ($\text{Penjualan\_Kotor\_Rp} \times 0,10$). |
| `Penjualan_Bersih_Rp` | `int64` | Tidak | - | `77000` | Total nilai akhir transaksi setelah pajak ($\text{Penjualan\_Kotor\_Rp} + \text{Pajak\_Rp}$). |
| `Kanal_Penjualan` | `string` | Tidak | - | `Outlet` | Saluran pemesanan: `Outlet`, `Website`, `GoFood`, `GrabFood`, atau `ShopeeFood`. |
| `Ada_Event` | `string` | Tidak | - | `Ya` | Penanda apakah pada tanggal transaksi berlangsung acara komunitas (`Ya` / `Tidak`). |
| `Nama_Event` | `string` | Ya (Null jika `Ada_Event = Tidak`) | **FK** $\rightarrow$ `Event.Nama_Event` | `Live Music Akustik` | Nama acara yang berlangsung pada hari tersebut (terisi pada 1.663 baris transaksi). |
| `Status_Transaksi` | `string` | Tidak | - | `Selesai` | Status penyelesaian transaksi (seluruh data valid berstatus `Selesai`). |
| `Metode_Pembayaran` | `string` | Tidak | - | `QRIS` | Metode pembayaran yang digunakan: `POS Kasir`, `QRIS`, `Tunai`, atau `Transfer/E-Wallet`. |
| `Label_Data` | `string` | Tidak | - | `DATA_RIIL_POS` | Penanda asal sumber data untuk menjaga transparansi:<br>• `DATA_RIIL_POS`: Data primer asli kasir POS Oktober 2026.<br>• `SIMULASI_TERKALIBRASI`: Data pelengkap 6 bulan yang dikalibrasi dari pola riil. |

---

## 2. Sheet `Produk` (74 Baris × 5 Kolom)

Tabel master katalog menu resmi Himar Coffee Garut.

| Nama Kolom | Tipe Data | Nullable | Kunci / Relasi | Contoh Nilai | Deskripsi & Aturan Bisnis |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `ID_Produk` | `int64` | Tidak | **PK** | `1` | Identitas unik produk (bilangan bulat 1 s.d. 74). |
| `ID_Kategori` | `int64` | Tidak | **FK** $\rightarrow$ `Kategori.ID_Kategori` | `1` | Penghubung produk ke tabel master kategori. |
| `Nama_Produk` | `string` | Tidak | - | `The Lost Sheep` | Nama resmi menu yang tampil pada aplikasi dan kasir POS. |
| `Deskripsi_Produk` | `string` | Tidak | - | `Perpaduan 60% kopi full-bodied...` | Deskripsi profil rasa, komposisi, dan penyajian produk. |
| `Direkomendasikan` | `bool` | Tidak | - | `True` | Flag penanda menu unggulan/rekomendasi kedai (`True` atau `False`). |

---

## 3. Sheet `Kategori` (11 Baris × 2 Kolom)

Tabel master pengelompokan kategori menu.

| Nama Kolom | Tipe Data | Nullable | Kunci / Relasi | Contoh Nilai | Deskripsi & Aturan Bisnis |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `ID_Kategori` | `int64` | Tidak | **PK** | `1` | Identitas unik kategori (bilangan bulat 1 s.d. 11). |
| `Nama_Kategori` | `string` | Tidak | - | `Signature Coffee` | Nama kategori menu (11 kategori: *Signature Coffee*, *Coffee Based*, *Mocktail Coffee*, *Milky Based*, *Tea Based*, *Juice & Squash*, *Main Course*, *Appetizer*, *Pastry & Bakery*, *Manual Brew*, dan *Beans / Merchandise*). |

---

## 4. Sheet `Varian_Harga` (89 Baris × 4 Kolom)

Tabel master pemetaan varian penyajian dan harga jual resmi tiap produk.

| Nama Kolom | Tipe Data | Nullable | Kunci / Relasi | Contoh Nilai | Deskripsi & Aturan Bisnis |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `ID_Varian` | `int64` | Tidak | **PK** | `1` | Identitas unik varian harga (bilangan bulat 1 s.d. 89). |
| `ID_Produk` | `int64` | Tidak | **FK** $\rightarrow$ `Produk.ID_Produk` | `1` | Referensi ke produk induk pada tabel `Produk`. |
| `Varian` | `string` | Tidak | - | `Cold` | Jenis penyajian atau tipe harga (`Cold`, `Hot`, atau `Single Price`). |
| `Harga_Satuan_Rp` | `int64` | Tidak | - | `35000` | Harga resmi untuk kombinasi produk dan varian terkait (Rp). |

---

## 5. Sheet `Event` (12 Baris × 13 Kolom)

Tabel jadwal penyelenggaraan acara komunitas dan *live music* di Himar Coffee Garut.

| Nama Kolom | Tipe Data | Nullable | Kunci / Relasi | Contoh Nilai | Deskripsi & Aturan Bisnis |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `ID_Event` | `string` | Tidak | **PK** | `EVT-001` | Kode unik acara (`EVT-001` s.d. `EVT-012`). |
| `Nama_Event` | `string` | Tidak | - | `Live Music Akustik` | Judul acara komunitas yang diselenggarakan di kedai. |
| `Tanggal` | `string` (`YYYY-MM-DD`) | Tidak | - | `2026-07-11` | Tanggal pelaksanaan acara. |
| `Waktu_Mulai` | `string` (`HH:MM:SS`) | Tidak | - | `19:00:00` | Jam dimulainya acara. |
| `Waktu_Selesai` | `string` (`HH:MM:SS`) | Tidak | - | `22:00:00` | Jam berakhirnya acara. |
| `Deskripsi` | `string` | Tidak | - | `Penampilan musik akustik...` | Keterangan singkat konsep dan aktivitas acara. |
| `Lokasi` | `string` | Tidak | - | `Himar Coffee Garut` | Lokasi penyelenggaraan acara. |
| `Harga_Tiket_Rp` | `int64` | Tidak | - | `25000` | Harga tiket masuk atau *voucher* acara dalam Rupiah. |
| `Kuota_Tiket` | `int64` | Tidak | - | `80` | Kapasitas maksimal peserta/tiket yang disediakan. |
| `Tiket_Terjual` | `int64` | Tidak | - | `65` | Jumlah tiket yang berhasil terjual. |
| `Status_Event` | `string` | Tidak | - | `SELESAI` | Status pelaksanaan acara (`SELESAI` atau `TERJADWAL`). |
| `Sisa_Tiket` | `int64` | Tidak | - | `15` | Sisa kuota tiket yang belum terjual ($\text{Kuota\_Tiket} - \text{Tiket\_Terjual}$). |
| `Label_Data` | `string` | Tidak | - | `SIMULASI_TERKALIBRASI` | Penanda bahwa jadwal *event* merupakan data skenario operasional terkalibrasi. |

---

## 6. Sheet `Pesanan` (10.169 Baris × 11 Kolom)

Tabel induk pesanan yang disiapkan untuk skema basis data aplikasi web (sinkron 1:1 dengan `Transaksi`).

| Nama Kolom | Tipe Data | Nullable | Kunci / Relasi | Contoh Nilai | Deskripsi & Aturan Bisnis |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `ID_Pesanan` | `string` | Tidak | **PK** (`= Transaksi.ID_Transaksi`) | `SIM-TRX-000031` | Kode unik transaksi pesanan. |
| `Tanggal_Pesanan` | `datetime64` | Tidak | - | `2026-07-01` | Tanggal pemesanan dibuat. |
| `Waktu_Pesanan` | `string` (`HH:MM:SS`) | Tidak | - | `09:41:58` | Waktu pemesanan dibuat. |
| `Tipe_Pesanan` | `string` | Tidak | - | `Dine-In / Takeaway` | Klasifikasi layanan pesanan (`Dine-In / Takeaway` atau `Delivery / Online`). |
| `Kanal_Pesanan` | `string` | Tidak | - | `Outlet` | Kanal masuknya pesanan (`Outlet`, `Website`, `GoFood`, `GrabFood`, `ShopeeFood`). |
| `Status_Pesanan` | `string` | Tidak | - | `Selesai` | Status siklus hidup pesanan (`Selesai`). |
| `Metode_Pembayaran` | `string` | Tidak | - | `Transfer/E-Wallet` | Metode pembayaran pesanan. |
| `Total_Kotor_Rp` | `int64` | Tidak | - | `46000` | Total nilai pesanan sebelum pajak (Rp). |
| `Pajak_Rp` | `int64` | Tidak | - | `4600` | Nominal pajak 10% (Rp). |
| `Total_Bersih_Rp` | `int64` | Tidak | - | `50600` | Total pembayaran akhir termasuk pajak (Rp). |
| `Label_Data` | `string` | Tidak | - | `SIMULASI_TERKALIBRASI` | Penanda sumber data (`DATA_RIIL_POS` atau `SIMULASI_TERKALIBRASI`). |

---

## 7. Sheet `Detail_Pesanan` (10.169 Baris × 9 Kolom)

Tabel rincian item produk pada setiap pesanan untuk kebutuhan relasi *one-to-many* di sistem web.

| Nama Kolom | Tipe Data | Nullable | Kunci / Relasi | Contoh Nilai | Deskripsi & Aturan Bisnis |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `ID_Detail` | `string` | Tidak | **PK** | `DTL-000001` | Kode unik baris rincian item pesanan (`DTL-000001` s.d. `DTL-010169`). |
| `ID_Pesanan` | `string` | Tidak | **FK** $\rightarrow$ `Pesanan.ID_Pesanan` | `SIM-TRX-000031` | Referensi ke kode induk pesanan. |
| `ID_Produk` | `int64` | Tidak | **FK** $\rightarrow$ `Produk.ID_Produk` | `23` | Referensi ke ID produk pada tabel master `Produk`. |
| `Nama_Produk` | `string` | Tidak | - | `Choco Milky` | Nama menu yang dipesan. |
| `Varian` | `string` | Tidak | - | `Hot` | Varian penyajian menu yang dipilih (`Cold`, `Hot`, `Single Price`). |
| `Jumlah` | `int64` | Tidak | - | `2` | Kuantitas item yang dipesan. |
| `Harga_Satuan_Rp` | `int64` | Tidak | - | `23000` | Harga per unit item dalam Rupiah. |
| `Subtotal_Rp` | `int64` | Tidak | - | `46000` | Total harga item sebelum pajak ($\text{Jumlah} \times \text{Harga\_Satuan\_Rp}$). |
| `Label_Data` | `string` | Tidak | - | `SIMULASI_TERKALIBRASI` | Penanda sumber data (`DATA_RIIL_POS` atau `SIMULASI_TERKALIBRASI`). |

---

## 8. Fitur Turunan (*Engineered Features*) untuk Pemodelan Machine Learning

Selain kolom mentah pada dataset di atas, proses pelatihan model prediksi permintaan (`RandomForestRegressor`) menghasilkan fitur-fitur turunan berikut secara dinamis pada tingkat agregasi harian:

| Nama Fitur | Tipe Data | Rumus / Definisi Pembentukan | Tujuan Analitik |
| :--- | :--- | :--- | :--- |
| `DayOfWeek` | `int64` (`0`–`6`) | Indeks hari dalam seminggu (`0` = Senin, ..., `5` = Sabtu, `6` = Minggu). | Menangkap siklus fluktuasi trafik mingguan. |
| `Is_Saturday` | `int64` (`0` / `1`) | Bernilai `1` jika `DayOfWeek == 5` (Sabtu), selain itu `0`. | Mengisolasi lonjakan puncak hari Sabtu (~1,95x rata-rata harian). |
| `Is_Weekend` | `int64` (`0` / `1`) | Bernilai `1` jika hari Sabtu atau Minggu (`DayOfWeek` $\in \{5, 6\}$). | Membedakan pola perilaku belanja akhir pekan vs hari kerja. |
| `Is_Payday` | `int64` (`0` / `1`) | Bernilai `1` jika tanggal kalender berada pada rentang tanggal gajian (`25`–`31` atau `1`–`5`). | Menangkap efek kenaikan daya beli konsumen pada awal/akhir bulan. |
| `Ada_Event` | `int64` (`0` / `1`) | Bernilai `1` jika terdapat jadwal acara komunitas pada tanggal tersebut. | Mengukur dampak langsung penyelenggaraan acara terhadap volume pesanan. |
| `Lag_1_Cup` | `float64` | Total penjualan cup pada $H-1$ (hari sebelumnya). | Menangkap momentum permintaan jangka sangat pendek (*autoregressive*). |
| `Rolling_7_Cup` | `float64` | Rata-rata bergerak (*moving average*) penjualan 7 hari terakhir sebelum hari-$H$. | Menangkap tren tingkat permintaan mingguan terkini (*baseline trend*). |
