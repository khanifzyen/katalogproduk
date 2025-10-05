## Product Requirements Document (PRD): Aplikasi Katalog Produk "KatalogKu"

| **Versi** | **Tanggal**    | **Penulis**      | **Status** |
| :-------- | :------------- | :--------------- | :--------- |
| 1.0       | 5 Oktober 2025 | Gemini Assistant | Draf Awal  |

### 1. Pendahuluan dan Tujuan

**1.1. Latar Belakang**
Dokumen ini mendefinisikan persyaratan untuk "KatalogKu", sebuah aplikasi mobile *cross-platform* yang berfungsi sebagai katalog produk digital. Aplikasi ini dirancang untuk usaha kecil dan menengah (UKM) yang ingin menampilkan produk mereka secara profesional tanpa memerlukan sistem e-commerce yang kompleks.

**1.2. Masalah yang Diselesaikan**
Banyak pemilik usaha kecil masih mengandalkan pengiriman gambar produk secara manual melalui aplikasi pesan, yang tidak terorganisir dan tidak efisien. Aplikasi ini menyediakan etalase digital yang terstruktur, memudahkan calon pembeli untuk melihat produk dan memudahkan pemilik usaha untuk mengelola inventaris produk mereka.

**1.3. Tujuan Produk**
*   **Bagi Pengguna (Pembeli):** Menyediakan antarmuka yang bersih dan mudah digunakan untuk menjelajahi produk, melihat detail, dan memulai proses pembelian melalui WhatsApp.
*   **Bagi Admin (Pemilik Usaha):** Menyediakan platform yang mudah untuk mengelola (menambah, mengubah, menghapus) produk dan kategori secara mandiri.
*   **Tujuan Teknis:** Membangun aplikasi yang *scalable*, aman, dan mudah dipelihara menggunakan Flutter dengan arsitektur berlapis dan BLoC sebagai *state management*.

### 2. Target Pengguna (User Personas)

*   **Admin (Contoh: Budi, Pemilik Toko Kopi)**
    *   **Kebutuhan:** Ingin menampilkan biji kopi dan peralatannya dalam sebuah aplikasi. Butuh cara cepat untuk menambah produk baru, mengubah harga, dan menandai stok. Tidak memiliki keahlian teknis yang mendalam.
*   **Pengguna (Contoh: Rina, Mahasiswi)**
    *   **Kebutuhan:** Ingin melihat produk apa saja yang dijual oleh toko Budi. Butuh informasi detail seperti harga, deskripsi, dan foto produk yang jelas. Ingin cara yang mudah untuk memesan tanpa harus melalui proses pembayaran online yang rumit.

### 3. Fungsionalitas dan Fitur (User Stories)

#### 3.1. Fitur untuk Pengguna Umum

| ID   | Sebagai seorang... | Saya ingin...                                                                   | Supaya saya bisa...                                           | Prioritas |
| :--- | :----------------- | :------------------------------------------------------------------------------ | :------------------------------------------------------------ | :-------- |
| U-01 | Pengguna           | melihat daftar semua produk dengan gambar utama dan harga saat membuka aplikasi | mendapatkan gambaran umum produk yang tersedia.               | Tinggi    |
| U-02 | Pengguna           | memfilter produk berdasarkan kategori yang tersedia                             | lebih cepat menemukan produk yang saya cari.                  | Tinggi    |
| U-03 | Pengguna           | mengetuk sebuah produk untuk melihat halaman detailnya                          | melihat lebih banyak gambar, deskripsi lengkap, dan stok.     | Tinggi    |
| U-04 | Pengguna           | menambahkan produk ke dalam keranjang belanja                                   | mensimulasikan proses belanja dan mengumpulkan item.          | Sedang    |
| U-05 | Pengguna           | melihat isi keranjang belanja, mengubah jumlah, atau menghapus item             | mengelola pesanan saya sebelum menghubungi penjual.           | Sedang    |
| U-06 | Pengguna           | menekan tombol "Checkout" atau "Pesan via WhatsApp"                             | diarahkan ke aplikasi WhatsApp dengan pesan pesanan otomatis. | Tinggi    |

#### 3.2. Fitur Khusus Admin

| ID   | Sebagai seorang... | Saya ingin...                                                                | Supaya saya bisa...                                         | Prioritas |
| :--- | :----------------- | :--------------------------------------------------------------------------- | :---------------------------------------------------------- | :-------- |
| A-01 | Admin              | login ke dalam aplikasi menggunakan email dan password                       | mengakses fitur-fitur manajemen produk yang aman.           | Tinggi    |
| A-02 | Admin              | melihat daftar produk dengan tombol untuk "Update" dan "Delete"              | mengelola produk yang sudah ada dengan cepat.               | Tinggi    |
| A-03 | Admin              | menekan tombol "Tambah Produk" untuk membuka form produk baru                | menambahkan produk baru ke dalam katalog.                   | Tinggi    |
| A-04 | Admin              | mengisi detail produk (nama, deskripsi, harga, stok, kategori) di dalam form | memberikan informasi yang lengkap kepada pembeli.           | Tinggi    |
| A-05 | Admin              | mengunggah satu atau lebih gambar produk dari galeri atau kamera ponsel      | menampilkan produk secara visual.                           | Tinggi    |
| A-06 | Admin              | mengedit informasi produk yang sudah ada                                     | memperbarui harga, stok, atau deskripsi jika ada perubahan. | Tinggi    |
| A-07 | Admin              | menghapus produk dari katalog (dengan konfirmasi)                            | menghilangkan produk yang sudah tidak dijual lagi.          | Tinggi    |

### 4. Persyaratan Non-Fungsional

*   **Platform:** Aplikasi harus berjalan di Android dan iOS.
*   **Performa:** Waktu muat daftar produk harus cepat (< 3 detik). Navigasi antar halaman harus mulus.
*   **Keamanan:** Akses ke fitur admin (CRUD Produk) harus dilindungi oleh autentikasi. Kunci API Supabase dengan hak tulis tidak boleh diekspos di sisi klien. Operasi tulis harus dilakukan melalui *server-side logic* (misal: Supabase Edge Functions atau RLS).
*   **Usability:** Antarmuka harus bersih, intuitif, dan mudah dipahami oleh pengguna non-teknis.

### 5. Arsitektur dan Teknologi

*   **Frontend:** Flutter
*   **Backend & Database:** Supabase (PostgreSQL, Auth, Storage)
*   **State Management:** BLoC (Business Logic Component)
*   **Arsitektur:** Layered Architecture (Presentation, Domain, Data)
*   **Manajemen Konfigurasi:** `flutter_dotenv` untuk mengelola kunci API dan kredensial lingkungan.

### 6. Skema Database

Berikut adalah skema database yang akan digunakan dalam Supabase.

#### Tabel 1: `categories`
Menyimpan kategori produk.
| Nama Kolom   | Tipe Data     | Keterangan        |
| :----------- | :------------ | :---------------- |
| `id`         | `bigint` (PK) | ID unik kategori. |
| `name`       | `text`        | Nama kategori.    |
| `created_at` | `timestampz`  | Waktu pembuatan.  |

#### Tabel 2: `products`
Menyimpan detail produk.
| Nama Kolom    | Tipe Data     | Keterangan                  |
| :------------ | :------------ | :-------------------------- |
| `id`          | `uuid` (PK)   | ID unik produk.             |
| `name`        | `text`        | Nama produk.                |
| `description` | `text`        | Deskripsi produk.           |
| `price`       | `numeric`     | Harga produk.               |
| `stock`       | `integer`     | Jumlah stok.                |
| `category_id` | `bigint` (FK) | Merujuk ke `categories.id`. |
| `created_at`  | `timestampz`  | Waktu pembuatan.            |
| `updated_at`  | `timestampz`  | Waktu update terakhir.      |

#### Tabel 3: `product_images`
Menyimpan URL gambar untuk setiap produk.
| Nama Kolom   | Tipe Data     | Keterangan                        |
| :----------- | :------------ | :-------------------------------- |
| `id`         | `bigint` (PK) | ID unik gambar.                   |
| `product_id` | `uuid` (FK)   | Merujuk ke `products.id`.         |
| `image_url`  | `text`        | URL publik dari Supabase Storage. |
| `is_primary` | `boolean`     | Penanda gambar utama/thumbnail.   |
| `created_at` | `timestampz`  | Waktu upload.                     |

#### Tabel 4: `profiles`
Menyimpan peran pengguna untuk membedakan admin.
| Nama Kolom   | Tipe Data       | Keterangan                  |
| :----------- | :-------------- | :-------------------------- |
| `id`         | `uuid` (PK, FK) | Merujuk ke `auth.users.id`. |
| `username`   | `text`          | Nama tampilan admin.        |
| `role`       | `text`          | Peran (misal: 'admin').     |
| `updated_at` | `timestampz`    | Waktu update terakhir.      |

### 7. Alur Pengguna (User Flow)

*   **Alur Pembelian:**
    1.  Buka Aplikasi -> Lihat Daftar Produk.
    2.  Pilih Kategori -> Daftar Produk terfilter.
    3.  Klik Produk -> Lihat Halaman Detail.
    4.  Klik "Tambah ke Keranjang".
    5.  Buka Keranjang -> Lihat Ringkasan Pesanan.
    6.  Klik "Pesan via WhatsApp" -> Aplikasi WhatsApp terbuka dengan template pesan berisi detail pesanan.
*   **Alur Manajemen Produk (Admin):**
    1.  Buka Aplikasi -> Navigasi ke Halaman Login.
    2.  Masukkan Email & Password -> Login Berhasil.
    3.  Melihat Daftar Produk (dengan tombol Edit/Hapus).
    4.  Klik "Tambah Produk Baru" -> Form terbuka.
    5.  Isi data, upload gambar -> Simpan.
    6.  Produk baru muncul di daftar.

### 8. Di Luar Cakupan (Out of Scope) untuk Versi 1.0

*   Sistem pembayaran online (Payment Gateway).
*   Sistem registrasi untuk pengguna umum.
*   Fitur pencarian produk (Search Bar).
*   Sistem rating dan ulasan produk.
*   Notifikasi push.

---