# Demand Forecasting & ABC-XYZ Inventory Classification (Excel)

## Ringkasan Proyek
Proyek ini merupakan model analisis rantai pasok (*Supply Chain*) end-to-end berbasis Microsoft Excel yang menggabungkan **klasifikasi inventory ABC-XYZ** dan **peramalan permintaan dinamis (*Best-Fit Demand Forecasting*)** pada Store #1 (Januari 2013 - Juli 2017).

* **Sumber Data:** Corporacion Favorita Grocery Sales Datasets (Kaggle - agregasi bulanan untuk 33 kategori produk (*family*) pada Store #1 (Januari 2013 - Juli).
**Dataset Mentah: (https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data).**
* **Unduh FILE Excel Utama:** **[Demand_Forecasting_dan_ABC_XYZ_Analysis.xlsx](./Demand_Forecasting_dan_ABC_XYZ_Analysis.xlsx)**
* **Tools:** Microsoft Excel (Power Query, Dynamic Array Formulas, SUMIFS, AVERAGEIFS, STDEV.S, VLOOKUP, INDEX-MATCH, OFFSET, ABS, Data Validation, & Dynamic Charts).
## Cara menggunakan File Excel
1. Unduh File 'Demand_Forecasting_dan_ABC_XYZ_Analysis.xlsx'.
2. Buka di Microsoft Excel dan klik **Enable Content** jika muncul peringatan keamanan data.
3. Pada *sheet* **'Dashboard**, klik sel **Pilih Kategori ('B1')** untuk mengganti salah satu dari 33 kategori produk - seluruh tabel proyeksi, nilai MAPE, *Best-Fit Method*, Segmen ABC-XYZ, dan grafik tren akan diperbarui secara otomatis.
4. Anda juga dapat mengubah nilai **Periode MA ('I1')** dan **Alpha ('I2')** untuk mensimulasikan sensitifitas parameter peramalan (forecasting).
5. Buka *sheet* **'Inventory Policy** untuk melihat rekomendasi kebijakan stok otomatis (**Safety Stock, Reorder Point, EOQ, dan status 'ORDER NOW' vs 'SAFE'**). Anda dapat mengubah nilai pada kotak **Parameter Simulasi What-If ('Q5:Q7')** untuk menguji dampak keterlambatan pemasok (*Lead Time*), lonjakan permintaan, atau perubahan biaya simpan.
6. Buka *sheet* **'Inventory Aging'** untuk memantau sisa umur simpan stok (*Remaining Days*) dan nilai risiko barang kedaluwarsa (*Expired / Near-Expired*).

---

## Preview Model & Dashboard

### Interactive Best-Fit Forecasting Dashboard
![Dashboard Preview](images/dashboard_preview.png)

### Matriks Klasifikasi ABC-XYZ (33 Kategori Produk)
![ABC-XYZ Analysis](images/abc_xyz_matrix.png)

### Kebijakan Stok & Simulasi What-If ('Inventory Policy')
![ABC-XYZ Analysis](images/inventory_policy.png)

### Pemantauan Umur Stok & Kedaluwarsa ('Inventory Aging')
![ABC-XYZ Analysis](images/inventory_aging.png)

---

## Alur Kerja & Fitur Utama

### 1. Data Preparation (Power Query)
* Melakukan ekstraksi dan pembersihan lebih dari 3+ juta baris transaksi harian menjadi 1.848 baris data bulanan yang terstruktur (Total Sales dan Total Promo) untuk 33 kategori produk pada Toko 1.

### 2. Segmentasi Produk (ABC-XYZ Analysis)
Mengelompokkan seluruh 33 kategori produk ke dalam matriks 9 segmen berdasarkan **kontribusi volume (Prinsip Pareto ABC)** dan **volatilitas permintaan (*Coefficient of Variation* / XYZ)**:
* **Segmen AX, BX, CX (Permintaan Stabil, CV <= 25%):** Direkomendasikan menggunakan peramalan otomatis (*Exponential Smoothing / Moving Average*). Contoh: GROCERY I, CLEANING, DAIRY (akurasi peramalan >92%).
* **Segmen AY, BY, CY (Fluktuatif / Musiman, CV 25%-50%):** Direkomendasikan menggunakan model kausal / musiman (*Regression* dengan variable promosi). Contoh: BEVERAGE.
* **Segmen AZ, BZ (Volume Tinggi, Volatilitas Tinggi, CV > 50%):** Memerlukan kolaborasi lintas departemen (*Collaborative Forecast*) dan penetapan *Safety Stock* tinggi. Contoh: POULTRY, MEATS.
* **Segmen CZ (Permintaan Sporadis):** Dikelola menggunakan kebijakan *Min-Max Stock* atau *Make-to-Order*. Contoh: PET SUPPLIES.

### 3. Interactive Best-Fit Forecasting Dashboard
* **Kontrol Dinamis:** Dilengkapi tombol *dropdown* kategori produk (33 kategori), tampilan otomatis segmen ABC-XYZ, serta input parameter fleksibel untuk **Periode Moving Average** dan **Alpha ($\alpha$) Exponential Smoothing**.
* **Komparasi 4 Metode & Evaluasi MAPE:** Membandingkan performa *Moving Average*, *Single Exponential Smoothing*, *Linear Regression* (variabel promosi), dan **Holt-Winters Seasonal ('FORECAST.ETS')** untuk menangkap siklus musiman tahunan. Pada kategori musiman seperti 'GROCERY I', metode *Holt-Winters (ETS)* mencatatkan akurasi tertinggi sebesar **94,6% (MAPE 5,4%)**.
* **Pemilihan Otomatis:** Menampilkan metode pemenang (*Best-Fit Method*) beserta grafik tren aktual vs prediksi secara otomatis setiap kali kategori diubah.

### 4. Master Data & Matriks Kebijakan Stok (Master_SKU & Service_Level_Matrix)
* **'Master_SKU':** Tabel referensi unik 33 kategori produk yang menyimpan parameter operasional seperti *Unit Cost*, *Supplier Lead Time & Std. Deviation*, *Ordering Cost*, *Holding Cost (%)*, *Stock on Hand*, dan *Expiry Date*.
* **'Service_Level_Matrix':** Pemetaan otomatis setiap segmen **ABC-XYZ** ke target *Service Level* (85%–99%) dan nilai statistik **Z-Score** ('NORM.S.INV').

### 5. Perhitungan Safety Stock, ROP, EOQ & Simulasi What-If ('Inventory_Policy')
* Menghitung cadangan pengaman (**Safety Stock**), titik pemesanan ulang (**Reorder Point / ROP**), dan kuantitas pesan ekonomis (**EOQ**) berdasarkan fluktuasi permintaan serta keterlambatan pemasok.
* Dilengkapi indikator otomatis **'ORDER NOW' vs 'SAFE'**, KPI total modal kerja tertahan, serta **Panel Simulasi What-If** untuk menguji skenario keterlambatan *lead time*, lonjakan permintaan, dan perubahan biaya simpan.

### 6. Pemantauan Umur Stok & Kedaluwarsa ('Inventory_Aging')
* Mengklasifikasikan seluruh stok fisik berdasarkan sisa umur simpan (*Remaining Days*) ke dalam status **'EXPIRED / DEAD STOCK'**, **'NEAR EXPIRED (<=30 Hari)'**, **'WATCHLIST (31–90 Hari)'**, dan **'SAFE (>90 Hari)'**, lengkap dengan perhitungan total nilai inventaris berisiko.

## Catatan Analisis Bisnis (*Business Acumen*)
* Pada dataset public ini, kolom Harga satuan (*unit price*) tidak tersedia sehingga klasifikasi ABC menggunakan pendekatan volume unit (yang mencampurkan satuan berat/gram pada produk segar dan satuan pcs pada produk kemasan). Dalam implementasi ERP perusahaan nyata, variable ABC menggunakan nilai omzet/HPP (Qty x Unit Price), sementara variable XYZ dan peramalan operasional tetap menggunakan kuantitas unit (Qty).
* Untuk menjembatani keterbatasan data publik (yang tidak menyertakan harga satuan dan waktu pengiriman pemasok), ditambahkan tabel **'Master_SKU'** guna menyimulasikan parameter biaya (*Unit Cost, Ordering Cost, Holding Cost*) serta *Supplier Lead Time* agar model dapat menghasilkan keputusan operasional *Safety Stock, ROP, EOQ,* dan valuasi risiko kedaluwarsa secara realistis.
