# 📊 Excel Web Manager - Ayo Masuk Kerja

Aplikasi web untuk mengelola data Excel tanpa database, berjalan 100% di browser.

## 🎯 Fitur Utama

### ✅ Input Data
- Upload file Excel (.xlsx, .xls)
- Tampilan tabel interaktif mirip Excel
- Edit data langsung di sel
- Tambah/hapus baris
- **Live search** - pencarian otomatis saat mengetik
- Export ke Excel
- Export ke PDF
- Cetak langsung

### ✅ Buat Data
- Form builder dinamis
- Tambah kolom sesuai kebutuhan
- Input data via form
- Kelola dalam tabel interaktif
- Live search
- Export & cetak

## 🚀 Cara Menggunakan

### 1. Buka Aplikasi
- Buka file `index.html` di browser
- Klik tombol "Masuk Aplikasi"

### 2. Pilih Menu
Klik tombol **+** di pojok kanan bawah, pilih:
- **Input Data** - untuk upload dan edit Excel
- **Buat Data** - untuk buat tabel dari awal

### 3. Input Data dari Excel
1. Klik "Input Data"
2. Upload file Excel
3. Data otomatis tampil dalam tabel
4. Edit dengan klik langsung pada sel
5. Gunakan kotak pencarian untuk cari data
6. Tambah/hapus baris sesuai kebutuhan
7. Simpan hasil sebagai Excel atau PDF

### 4. Buat Data Baru
1. Klik "Buat Data"
2. Tambahkan nama kolom (contoh: Nama, Email, Telepon)
3. Klik "Buat Data"
4. Isi formulir yang muncul
5. Klik "Simpan Data" untuk menambah ke tabel
6. Kelola data dalam tabel
7. Export sebagai Excel atau PDF

## 🔍 Fitur Live Search

**Cara menggunakan:**
1. Ketik kata kunci di kotak "Cari data..."
2. Tabel otomatis terfilter saat mengetik
3. Tidak perlu klik tombol apapun
4. Pencarian dilakukan di semua kolom
5. Tidak case-sensitive (huruf besar/kecil sama saja)
6. Mendukung pencarian sebagian kata

**Contoh:**
- Ketik "john" → muncul semua baris mengandung "john", "John", "johnson", dll
- Ketik "2024" → muncul semua baris dengan tahun 2024
- Ketik "@gmail" → muncul semua email Gmail

## ⌨️ Keyboard Shortcuts

- **Ctrl/Cmd + S** - Simpan Excel
- **Ctrl/Cmd + P** - Print
- **Enter** di sel - Selesai edit (keluar dari sel)

## 📁 Struktur File

```
excel-web-app/
│
├── index.html              # Landing page
├── dashboard.html          # Dashboard utama
│
├── css/
│   └── style.css          # Styling lengkap
│
└── js/
    ├── utils.js           # Helper functions
    ├── excel-reader.js    # Baca Excel
    ├── excel-writer.js    # Tulis Excel
    ├── table-manager.js   # Kelola tabel
    ├── form-builder.js    # Form builder
    ├── export-pdf.js      # Export PDF
    └── app.js             # Main controller
```

## 🛠️ Teknologi

- **HTML5** - Struktur
- **CSS3** & **Bootstrap 5** - Styling
- **JavaScript ES6** - Logic
- **jQuery** - DOM manipulation
- **SheetJS** - Excel processing
- **DataTables** - Tabel interaktif & live search
- **jsPDF** & **html2canvas** - PDF export

## 💡 Tips Penggunaan

### Edit Data
- Klik pada sel untuk mengedit
- Tekan Enter untuk selesai edit
- Data tersimpan otomatis saat keluar dari sel

### Tambah Baris
- Klik tombol "Tambah Baris"
- Baris baru muncul di akhir tabel
- Isi data pada sel yang kosong

### Hapus Baris
- Klik icon 🗑️ di kolom Aksi
- Konfirmasi penghapusan
- Baris akan dihapus dari tabel

### Cari Data
- Ketik langsung di kotak pencarian
- Tidak perlu klik tombol
- Hasil muncul otomatis
- Hapus teks pencarian untuk lihat semua data

### Export Excel
- Klik "Simpan Excel"
- File otomatis terdownload
- Nama file: data_YYYYMMDD_HHMM.xlsx

### Export PDF
- Klik "Export PDF"
- Tabel dikonversi ke PDF
- Layout otomatis landscape
- Nama file: data_YYYYMMDD_HHMM.pdf

### Cetak
- Klik "Cetak" atau tekan Ctrl+P
- Print preview muncul
- Pilih printer atau save as PDF
- Layout otomatis disesuaikan

## ⚠️ Catatan Penting

### File Excel
- Format yang didukung: **.xlsx** dan **.xls**
- Sheet yang dibaca: **sheet pertama**
- Baris pertama dianggap sebagai **header**

### Keamanan Data
- Semua data diproses di **browser Anda**
- **Tidak** ada upload ke server
- **Tidak** ada penyimpanan di cloud
- Data hilang saat tutup browser (kecuali di-download)

### Performa
- File kecil (<1000 baris): Sangat cepat
- File sedang (1000-5000 baris): Cepat
- File besar (>5000 baris): Bisa lambat di browser lama

### Browser yang Disarankan
- ✅ Google Chrome (terbaru)
- ✅ Mozilla Firefox (terbaru)
- ✅ Microsoft Edge (terbaru)
- ⚠️ Safari (sebagian fitur mungkin tidak optimal)
- ❌ Internet Explorer (tidak didukung)

## 🐛 Troubleshooting

### File tidak terbuka
- Pastikan format .xlsx atau .xls
- Coba buka file di Excel terlebih dahulu
- Pastikan file tidak corrupt
- Coba file Excel lain

### Tabel tidak muncul
- Refresh halaman (F5)
- Clear browser cache
- Coba browser lain
- Check console untuk error (F12)

### Search tidak bekerja
- Pastikan ada data di tabel
- Coba hapus dan ketik ulang
- Refresh halaman

### Export PDF gagal
- Cek koneksi internet (untuk load library)
- Coba dengan data lebih sedikit
- Gunakan Chrome atau Firefox
- Disable browser extensions

### Print layout rusak
- Gunakan orientation landscape
- Adjust margin di print settings
- Preview sebelum print
- Coba browser lain

## 📝 Contoh Penggunaan

### Use Case 1: Daftar Kehadiran Karyawan
1. Buat Data → Tambah kolom: Nama, Tanggal, Status, Keterangan
2. Isi data kehadiran via form
3. Edit jika ada perubahan
4. Export PDF untuk arsip
5. Print untuk ditempel

### Use Case 2: Edit Data Penjualan
1. Input Data → Upload file Excel penjualan
2. Gunakan search untuk cari produk tertentu
3. Edit harga atau jumlah langsung di tabel
4. Tambah baris untuk produk baru
5. Simpan Excel yang sudah diupdate

### Use Case 3: Database Kontak
1. Buat Data → Tambah kolom: Nama, Telepon, Email, Alamat
2. Input kontak satu per satu via form
3. Gunakan search untuk cari kontak cepat
4. Export Excel untuk backup
5. Print jika perlu hardcopy

## 🎓 Untuk Developer

### Modifikasi
File utama yang bisa dimodifikasi:
- `css/style.css` - Ubah tampilan
- `js/app.js` - Ubah behavior
- `dashboard.html` - Ubah layout

### Extend Fitur
Bisa ditambahkan:
- Multi-sheet support
- Chart visualization  
- Formula calculation
- CSV import
- Cloud storage integration
- Dark mode
- Auto-save

### Library Versions
- Bootstrap: 5.3.0
- jQuery: 3.7.0
- DataTables: 1.13.4
- SheetJS: 0.20.0
- jsPDF: 2.5.1
- html2canvas: 1.4.1

## 📄 License

Free to use for personal and commercial projects.

## 👨‍💻 Support

Jika ada pertanyaan atau masalah:
1. Baca dokumentasi ini dengan lengkap
2. Check troubleshooting section
3. Open browser console (F12) untuk lihat error
4. Contact developer

## 🎉 Selamat Menggunakan!

**Ayo Masuk Kerja** - Kelola data Excel dengan mudah dan cepat! 🚀
