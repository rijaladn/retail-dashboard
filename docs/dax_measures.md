# DAX Measures & Data Model Documentation

Dokumentasi ini berisi rumus **DAX** dan logika pemodelan data yang digunakan pada dashboard `powerbi/retail_dashboard.pbix` (periode penuh tahun **2023**).

> **Catatan:** Jika nama tabel fakta di file `.pbix` kamu masih `RetailSales1`, sesuaikan `RetailSales` pada rumus di bawah dengan nama tabel aslimu.

---

## 1. Core KPI Measures (`_Measures`)

### Total Revenue
Menghitung total nilai transaksi penjualan.
```dax
Total Revenue = SUM(RetailSales[Total Amount])
```
* **Format:** Whole number with thousand separator (`#,##0`)
* **Hasil 2023:** `454,470`

### Total Transactions
Menghitung jumlah transaksi unik.
```dax
Total Transactions = DISTINCTCOUNT(RetailSales[Transaction ID])
```
* **Format:** Whole number with thousand separator (`#,##0`)
* **Hasil 2023:** `998`

### Total Quantity
Menghitung total unit produk yang terjual.
```dax
Total Quantity = SUM(RetailSales[Quantity])
```
* **Format:** Whole number with thousand separator (`#,##0`)
* **Hasil 2023:** `2,510`

### Average Order Value (AOV)
Menghitung rata-rata nilai belanja per transaksi.
```dax
Average Order Value = DIVIDE([Total Revenue], [Total Transactions], 0)
```
* **Format:** Decimal (`#,##0.00`) pada grafik *Age Group* / dibulatkan (`#,##0`) pada kartu KPI
* **Hasil 2023:** `455.38` (ditampilkan sebagai `455` pada KPI Card)

---

## 2. Dimension Table (`DimDate`)

Tabel dimensi tanggal digunakan untuk relasi **Star Schema** (*One-to-Many*, `DimDate[Date]` → `RetailSales[Date]`) agar pengurutan bulan (`Jan`–`Dec`) kronologis dan filter tahun `2023` konsisten di seluruh visual.

```dax
DimDate =
ADDCOLUMNS (
    CALENDAR ( MIN ( RetailSales[Date] ), MAX ( RetailSales[Date] ) ),
    "Year", YEAR ( [Date] ),
    "Month Number", MONTH ( [Date] ),
    "Month Name", FORMAT ( [Date], "mmm" ),
    "Quarter", "Q" & QUARTER ( [Date] )
)
```
* **Sorting:** Kolom `Month Name` diurutkan berdasarkan `Month Number` (*Sort by column*).

---

## 3. Power Query Transformation (`Age Group`)

Kolom kondisional untuk mengelompokkan usia pelanggan secara kronologis (`18-24` hingga `55+`):

```powerquery
if [Age] <= 24 then "18-24"
else if [Age] <= 34 then "25-34"
else if [Age] <= 44 then "35-44"
else if [Age] <= 54 then "45-54"
else "55+"
```

---

## 4. Data Validation Check (Excel / Power Query)

Rumus validasi untuk memastikan kolom `Total Amount` sesuai dengan perkalian jumlah unit dan harga satuan:

```excel
=IF([@Quantity]*[@[Price per Unit]]=[@[Total Amount]], "OK", "Check")
```
* **Hasil audit:** 0 *missing values*, 0 duplikat `Transaction ID`, seluruh nilai transaksi valid.