# 📝 Panduan Sample File Excel

## Format Excel yang Benar

Agar aplikasi dapat membaca file Excel dengan baik, pastikan file Anda memiliki struktur seperti ini:

### Contoh Struktur Tabel

| No | Nama Lengkap | Email | Telepon | Alamat | Kota |
|----|--------------|-------|---------|--------|------|
| 1 | John Doe | john@email.com | 081234567890 | Jl. Merdeka No. 1 | Jakarta |
| 2 | Jane Smith | jane@email.com | 081234567891 | Jl. Sudirman No. 2 | Bandung |
| 3 | Bob Johnson | bob@email.com | 081234567892 | Jl. Thamrin No. 3 | Surabaya |

## Aturan Penting

### ✅ DO (Lakukan)
1. **Baris pertama = Header**
   - Gunakan baris pertama untuk nama kolom
   - Contoh: Nama, Email, Telepon, dll

2. **Format konsisten**
   - Setiap kolom punya tipe data yang sama
   - Jangan campur angka dan teks di kolom yang sama

3. **Hindari sel kosong di header**
   - Setiap kolom harus punya nama
   - Jangan ada kolom tanpa header

4. **Gunakan sheet pertama**
   - Data diletakkan di sheet pertama
   - Atau rename sheet yang ingin dibaca menjadi sheet pertama

### ❌ DON'T (Jangan)
1. **Jangan gabung sel (merge cells)**
   - Akan membuat aplikasi bingung membaca data

2. **Jangan gunakan formula kompleks**
   - Formula akan dibaca sebagai hasil, bukan formula

3. **Jangan ada baris kosong di tengah**
   - Baris kosong dianggap akhir data

4. **Jangan ada karakter aneh di nama kolom**
   - Hindari: @, #, $, %, &, dll

## Contoh File Excel

### File yang BAIK ✅

**employees.xlsx**
```
Sheet1:
| ID | Nama | Jabatan | Gaji | Tanggal Masuk |
|----|------|---------|------|---------------|
| 001 | Ahmad | Manager | 10000000 | 01/01/2020 |
| 002 | Siti | Staff | 5000000 | 15/03/2021 |
| 003 | Budi | Supervisor | 7500000 | 20/06/2022 |
```

### File yang BURUK ❌

**bad_file.xlsx**
```
Sheet1:
[Baris 1 kosong]
[Baris 2] LAPORAN KARYAWAN
[Baris 3 kosong]
[Baris 4] | ID | Nama | | Jabatan |  <-- ada kolom kosong
[Baris 5] | 001 | Ahmad | Manager | <-- data tidak lengkap
[Baris 6 kosong]  <-- baris kosong di tengah
[Baris 7] | 002 | Siti | Staff |
```

## Tips untuk File Besar

Jika file Excel Anda punya lebih dari 5000 baris:

1. **Pisah menjadi beberapa file**
   - File 1: Data 2020-2021
   - File 2: Data 2022-2023
   - Dst.

2. **Hapus kolom yang tidak perlu**
   - Hanya simpan kolom yang akan digunakan

3. **Hapus baris duplikat**
   - Gunakan fitur Remove Duplicates di Excel

4. **Simpan sebagai .xlsx** (bukan .xls)
   - Format .xlsx lebih efisien

## Download Sample Files

Anda bisa membuat sample file sendiri dengan struktur di atas, atau gunakan template berikut:

### Template Daftar Kontak
| Nama | Telepon | Email | Perusahaan | Jabatan |
|------|---------|-------|------------|---------|
| ... | ... | ... | ... | ... |

### Template Inventori
| Kode Barang | Nama Barang | Stok | Harga | Lokasi |
|-------------|-------------|------|-------|--------|
| ... | ... | ... | ... | ... |

### Template Penjualan
| Tanggal | Nama Customer | Produk | Jumlah | Total |
|---------|---------------|--------|--------|-------|
| ... | ... | ... | ... | ... |

### Template Kehadiran
| Tanggal | Nama | Jam Masuk | Jam Keluar | Status |
|---------|------|-----------|------------|--------|
| ... | ... | ... | ... | ... |

## Setelah Upload

Setelah file berhasil diupload:
1. Cek apakah semua kolom muncul dengan benar
2. Cek apakah data terisi semua
3. Coba search untuk test
4. Edit beberapa sel untuk test
5. Jika ada masalah, download ulang dan cek format Excel

## Butuh Bantuan?

Jika file Excel Anda tetap tidak bisa dibaca:
1. Buka file di Microsoft Excel
2. Save As → pilih format .xlsx
3. Pastikan tidak ada warning saat save
4. Coba upload ulang ke aplikasi

**Happy organizing your data!** 📊
