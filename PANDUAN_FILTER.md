# 🔍 PANDUAN FITUR FILTER & SIMPAN DATA TERFILTER

## ✨ Fitur Baru: Simpan Hanya Data Yang Terfilter

Aplikasi ini sekarang dapat **menyimpan HANYA data yang muncul setelah pencarian**, sambil **TETAP MEMPERTAHANKAN KOP/HEADER ASLI** dari file Excel!

---

## 🎯 Cara Kerja

### 1️⃣ Upload File Excel
```
File Excel Anda:
┌─────────────────────────────────────┐
│  PERUSAHAAN ABC                     │  ← Kop Surat (baris 1)
│  Jl. Merdeka No. 123                │  ← Kop Surat (baris 2)
│                                      │  ← Baris kosong (baris 3)
├─────────┬─────────┬─────────┬───────┤
│  Nama   │  Kota   │  Email  │  Tlp  │  ← Header Data (baris 4)
├─────────┼─────────┼─────────┼───────┤
│  Ahmad  │ Jakarta │ a@.com  │ 081   │  ← Data (baris 5)
│  Budi   │ Kupang  │ b@.com  │ 082   │  ← Data (baris 6)
│  Citra  │ Bandung │ c@.com  │ 083   │  ← Data (baris 7)
│  Dewi   │ Kupang  │ d@.com  │ 084   │  ← Data (baris 8)
└─────────┴─────────┴─────────┴───────┘
```

### 2️⃣ Cari Data (Contoh: "Kupang")
Ketik "Kupang" di kotak pencarian:

**Hasil yang tampil:**
```
┌─────────┬─────────┬─────────┬───────┐
│  Nama   │  Kota   │  Email  │  Tlp  │
├─────────┼─────────┼─────────┼───────┤
│  Budi   │ Kupang  │ b@.com  │ 082   │  ← Hanya ini
│  Dewi   │ Kupang  │ d@.com  │ 084   │  ← Dan ini
└─────────┴─────────┴─────────┴───────┘
```

### 3️⃣ Klik "Simpan Excel"
Aplikasi akan:
1. ✅ Mendeteksi bahwa ada filter aktif
2. ✅ Menampilkan konfirmasi:
   ```
   Anda akan menyimpan 2 baris yang terfilter.
   
   Total data asli: 4 baris
   Data terfilter: 2 baris
   
   Kop/header asli akan tetap disertakan.
   
   Lanjutkan?
   ```
3. ✅ Jika Anda klik "OK", file yang tersimpan:

```
File Excel yang tersimpan:
┌─────────────────────────────────────┐
│  PERUSAHAAN ABC                     │  ← Kop tetap ada!
│  Jl. Merdeka No. 123                │  ← Kop tetap ada!
│                                      │  ← Baris kosong tetap ada!
├─────────┬─────────┬─────────┬───────┤
│  Nama   │  Kota   │  Email  │  Tlp  │  ← Header tetap ada!
├─────────┼─────────┼─────────┼───────┤
│  Budi   │ Kupang  │ b@.com  │ 082   │  ← HANYA data Kupang
│  Dewi   │ Kupang  │ d@.com  │ 084   │  ← HANYA data Kupang
└─────────┴─────────┴─────────┴───────┘
```

---

## 🎨 Format Excel Tetap Terjaga

### Yang TETAP DIPERTAHANKAN:
- ✅ **Kop surat** (semua baris di atas header data)
- ✅ **Merge cells** (sel yang digabung)
- ✅ **Warna** (background color)
- ✅ **Border** (garis tabel)
- ✅ **Alignment** (rata kiri/kanan/tengah)
- ✅ **Font** (ukuran dan jenis font)
- ✅ **Struktur** (baris kosong, spacing, dll)

---

## 📋 Contoh Penggunaan

### Contoh 1: Filter Data Karyawan Jakarta
```
1. Upload file: daftar_karyawan.xlsx
2. Ketik di search: "Jakarta"
3. Klik "Simpan Excel"
4. Hasilnya: karyawan_jakarta.xlsx
   → Hanya karyawan Jakarta
   → Kop perusahaan tetap ada
   → Format tetap sama
```

### Contoh 2: Filter Transaksi Bulan Januari
```
1. Upload file: transaksi_2024.xlsx
2. Ketik di search: "Januari"
3. Klik "Simpan Excel"
4. Hasilnya: transaksi_januari.xlsx
   → Hanya transaksi Januari
   → Kop/header perusahaan tetap
```

### Contoh 3: Filter Produk Tertentu
```
1. Upload file: inventori.xlsx
2. Ketik di search: "Laptop"
3. Klik "Simpan Excel"
4. Hasilnya: inventori_laptop.xlsx
   → Hanya produk laptop
   → Format tabel tetap rapi
```

---

## ⚡ Tips & Best Practices

### 1. Sebelum Filter & Save
✅ **Cek preview** - Pastikan data yang tampil sudah benar
✅ **Hitung jumlah** - Lihat berapa baris yang akan disimpan
✅ **Test dulu** - Coba dengan pencarian sederhana

### 2. Saat Filter
✅ **Gunakan kata kunci spesifik** - "Kupang" lebih baik dari "K"
✅ **Case insensitive** - "kupang" sama dengan "KUPANG"
✅ **Partial match** - "kup" akan cocok dengan "Kupang"

### 3. Setelah Save
✅ **Buka file** - Cek hasilnya di Excel
✅ **Verifikasi kop** - Pastikan kop masih utuh
✅ **Cek data** - Pastikan hanya data yang diinginkan

---

## 🔄 Perbandingan: Filter vs No Filter

### Tanpa Filter (Save All):
```
Search: [kosong]
Data tampil: SEMUA (4 baris)
Klik "Simpan Excel"
→ Simpan SEMUA data + kop
```

### Dengan Filter (Save Filtered):
```
Search: "Kupang"
Data tampil: TERFILTER (2 baris)
Klik "Simpan Excel"
→ Konfirmasi muncul
→ Simpan HANYA 2 baris + kop
```

---

## ⚠️ Catatan Penting

### KOP/HEADER Selalu Disertakan
- Kop surat SELALU ikut tersimpan
- Tidak peduli berapa baris data yang terfilter
- Format kop tetap PERSIS seperti aslinya

### Data Yang Tersimpan
- ✅ **Jika ada filter**: Hanya data yang tampil
- ✅ **Jika tidak ada filter**: Semua data
- ✅ **Kop**: SELALU ikut (baik filter atau tidak)

### Konfirmasi Otomatis
Aplikasi akan otomatis menampilkan konfirmasi jika:
- Ada pencarian aktif
- Jumlah data terfilter < total data
- Sebelum menyimpan file

---

## 💡 Kasus Penggunaan Real

### Kasus 1: Laporan Per Cabang
```
Situasi: 
- File master punya data semua cabang
- Butuh laporan khusus cabang Kupang

Solusi:
1. Upload file master
2. Search: "Kupang"
3. Save → dapat file khusus Kupang
4. Kop perusahaan tetap ada
```

### Kasus 2: Data Per Bulan
```
Situasi:
- File tahunan ada 12 bulan
- Butuh laporan Januari saja

Solusi:
1. Upload file tahunan
2. Search: "Januari" atau "01/2024"
3. Save → dapat file Januari saja
4. Header laporan tetap utuh
```

### Kasus 3: Kategori Produk
```
Situasi:
- File inventori punya banyak kategori
- Butuh data elektronik saja

Solusi:
1. Upload file inventori
2. Search: "Elektronik"
3. Save → dapat file elektronik
4. Logo dan kop toko tetap ada
```

---

## 🎓 FAQ

### Q: Apakah kop akan hilang saat filter?
**A:** TIDAK! Kop SELALU disertakan saat save.

### Q: Bagaimana jika saya tidak search?
**A:** Semua data akan tersimpan (seperti biasa).

### Q: Apakah merge cells tetap terjaga?
**A:** YA! Semua formatting tetap terjaga.

### Q: Bisa undo jika salah save?
**A:** File asli tidak berubah. File baru dibuat. Anda bisa upload ulang file asli.

### Q: Apakah bisa filter lebih dari 1 kata?
**A:** YA! Ketik "Jakarta 2024" akan cari kedua kata tersebut.

---

## 🚀 Workflow Recommended

```
┌─────────────────────┐
│ 1. Upload Excel     │
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│ 2. Preview Data     │ ← Cek semua data muncul
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│ 3. Ketik Pencarian  │ ← Misal: "Kupang"
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│ 4. Cek Hasil        │ ← Pastikan benar
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│ 5. Klik Simpan      │ ← Konfirmasi muncul
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│ 6. Buka File Hasil  │ ← Verifikasi
└─────────────────────┘
```

---

## ✅ Checklist Sebelum Save Filtered Data

- [ ] Data sudah terfilter dengan benar
- [ ] Jumlah baris sesuai yang diinginkan
- [ ] Kop/header terlihat di preview
- [ ] Sudah cek konfirmasi yang muncul
- [ ] Siap menyimpan hanya data terfilter

---

**Happy Filtering!** 🎯

Sekarang Anda bisa dengan mudah membuat laporan khusus dari file master tanpa harus manual copy-paste di Excel!
