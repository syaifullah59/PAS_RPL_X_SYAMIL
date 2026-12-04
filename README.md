# PAS Praktik RPL — Kelas X

- Nama : Syamil Azzhawahiri Syaifullah
- Kelas : X RPL

## Judul Proyek
Database dan Halaman Daftar Barang Koperasi

## Fungsi Proyek
Menampilkan data barang beserta kategorinya dari database `db_koperasi_x`.

## Cara Menjalankan
1. Salin folder proyek ke `C:\xampp\htdocs\`.
2. Jalankan Apache dan MySQL di XAMPP Control Panel.
3. Impor database (lihat bagian berikut).
4. Buka `http://localhost/PAS_RPL_X_Nama_NIS/` di browser.

## Cara Mengimpor Database
1. Buka `http://localhost/phpmyadmin`.
2. Pilih menu **Import**, lalu pilih file `database.sql`.
3. Klik **Import** (atau **Go**). Database `db_koperasi_x` akan terbentuk.

## Penjelasan Singkat
- **Relasi Tabel:** Tabel `kategori` (induk) dan `barang` (anak) memiliki relasi *one-to-many*. Satu kategori dapat memiliki banyak barang melalui kolom `barang.id_kategori` (Foreign Key) yang merujuk ke `kategori.id_kategori` (Primary Key).
- **Urutan Pembuatan Tabel:** Tabel induk `kategori` harus dibuat dan diisi terlebih dahulu sebelum tabel anak `barang` agar referensi *foreign key* valid dan tidak ditolak oleh MySQL.
- **Fungsi JOIN:** Perintah `JOIN` menggabungkan data dari tabel `barang` dan `kategori` berdasarkan kecocokan `id_kategori`, sehingga halaman web dapat menampilkan nama kategori (`Alat Tulis`, `Makanan`, `Minuman`), bukan sekadar angka ID-nya.