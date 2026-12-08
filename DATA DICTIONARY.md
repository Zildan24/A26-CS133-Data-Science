# Kamus Data (Data Dictionary) — Himar Coffee Garut (A26-CS133)

Dokumen ini menjelaskan struktur, sumber, dan batasan dataset yang digunakan dalam pengembangan dasbor analitik dan model prediktif Himar Coffee Garut.

## 1. Sumber Data & Pelabelan (`Label_Data`)
* **`DATA_RIIL_POS`**: Data penjualan primer kategori *Signature Beverages* periode 1–31 Oktober 2026 dari sistem kasir POS mitra (`Daily Sales Menu Report`).
* **`SIMULASI_TERKALIBRASI`**: Data transaksi pelengkap yang dibangkitkan berdasarkan katalog menu riil Himar Coffee dan pola lonjakan akhir pekan asli mitra.

## 2. Tabel Utama: `Transaksi`
| Nama Kolom | Tipe Data | Sumber | Contoh Nilai | Deskripsi |
| :--- | :--- | :--- | :--- | :--- |
| `Tanggal` | Date | POS Mitra / Simulasi | `2026-10-31` | Tanggal terjadinya transaksi penjualan |
| `ID_Produk` | String | Katalog Mitra | `PRD-001` | Kode unik identitas produk |
| `Nama_Produk` | String | Katalog Mitra | `The Lost Sheep` | Nama menu yang sudah dinormalisasi |
| `Nama_Kategori` | String | Katalog Mitra | `Signature Coffee` | Kategori induk menu |
| `Jumlah` | Integer | POS Mitra / Simulasi | `38` | Kuantitas porsi (cup/pcs) yang terjual |
| `Harga_Satuan_Rp` | Integer | Katalog Mitra | `35000` | Harga jual per item sebelum pajak |
| `Penjualan_Kotor_Rp` | Integer | POS Mitra / Simulasi | `1330000` | Subtotal penjualan (`Jumlah * Harga_Satuan_Rp`) |
| `Penjualan_Bersih_Rp` | Integer | POS Mitra / Simulasi | `1463000` | Total akhir setelah pajak restoran 10% |
| `Kanal_Penjualan` | String | Simulasi Sistem | `Outlet` | Saluran pemesanan (`Outlet`, `GoFood`, `ShopeeFood`, `Website`) |
| `Ada_Event` | String | Jadwal Event Mitra | `Ya` / `Tidak` | Penanda apakah terdapat acara komunitas pada tanggal tersebut |
| `Label_Data` | String | Tim Data Science | `DATA_RIIL_POS` | Penanda keaslian sumber baris data |
