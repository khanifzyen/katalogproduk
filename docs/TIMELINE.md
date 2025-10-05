### Timeline Proyek: Aplikasi Katalog Produk "KatalogKu"

**Estimasi Total Waktu: 8 Minggu (4 Sprint)**

---

### **Sprint 0: Persiapan & Fondasi (Durasi: ~2-3 hari sebelum Sprint 1)**

Ini adalah sprint persiapan teknis untuk memastikan semua alat dan fondasi siap sebelum pengembangan fitur dimulai.

**Tujuan:** Menyiapkan lingkungan pengembangan dan backend.

**Tugas Utama:**
1.  **Inisiasi Proyek:**
    *   Buat proyek Flutter baru.
    *   Inisialisasi Git repository.
2.  **Setup Supabase:**
    *   Buat proyek baru di Supabase.
    *   Implementasi skema database yang ada di PRD (tabel `categories`, `products`, `product_images`, `profiles`).
    *   Konfigurasi Supabase Storage dengan membuat *bucket* untuk foto produk (misal: `product_photos`).
3.  **Struktur Aplikasi:**
    *   Buat struktur direktori untuk *Layered Architecture* (presentation, domain, data).
    *   Tambahkan dependensi utama di `pubspec.yaml` (flutter_bloc, equatable, dartz, supabase_flutter, url_launcher, image_picker, flutter_dotenv, dll.).
    *   Siapkan manajemen environment variable dengan `flutter_dotenv` (buat file `.env.example` dan tambahkan `.env` ke `.gitignore`).
4.  **Koneksi Awal:**
    *   Hubungkan aplikasi Flutter dengan proyek Supabase menggunakan kredensial dari file `.env`.
    *   Lakukan tes koneksi sederhana untuk memastikan bisa mengambil data.

---

### **Sprint 1: Autentikasi Admin & Tampilan Dasar Produk (Durasi: 2 Minggu)**

**Tujuan:** Admin dapat login, dan semua pengguna dapat melihat daftar serta detail produk.

**Tugas Utama:**
1.  **UI & BLoC Autentikasi:**
    *   Buat UI untuk halaman Login.
    *   Implementasikan `AuthBloc` untuk menangani state (initial, loading, authenticated, unauthenticated, error).
    *   Hubungkan UI Login dengan Supabase Auth melalui `AuthBloc`.
2.  **UI Tampilan Produk:**
    *   Buat UI untuk halaman daftar produk (Home) yang menampilkan grid/list produk.
    *   Buat UI untuk halaman detail produk.
3.  **BLoC & Data Produk:**
    *   Implementasikan `ProductBloc` untuk mengambil daftar produk dan detail produk.
    *   Hubungkan UI daftar produk dan detail produk dengan `ProductBloc` untuk menampilkan data dari Supabase.
4.  **Navigasi:**
    *   Implementasikan navigasi dasar antara halaman daftar produk dan detail produk.
5.  **Fitur Tambahan:**
    *   Buat UI untuk filter berdasarkan kategori.
    *   Implementasikan logika filter di dalam `ProductBloc`.

---

### **Sprint 2: Manajemen Produk oleh Admin (CRUD) (Durasi: 2 Minggu)**

**Tujuan:** Admin dapat menambah, mengubah, dan menghapus produk dari dalam aplikasi.

**Tugas Utama:**
1.  **Proteksi & Keamanan:**
    *   Implementasikan **Row Level Security (RLS)** di Supabase untuk memastikan hanya admin yang bisa melakukan operasi `INSERT`, `UPDATE`, `DELETE` pada tabel produk.
2.  **UI Form Produk:**
    *   Buat UI untuk form tambah dan update produk.
3.  **Fungsionalitas Tambah Produk:**
    *   Implementasikan logika untuk memilih gambar dari galeri atau kamera (`image_picker`).
    *   Buat fungsi untuk meng-upload gambar ke Supabase Storage.
    *   Kembangkan `AdminProductBloc` untuk menangani proses pembuatan produk baru (upload gambar, lalu simpan data ke tabel `products` dan `product_images`).
4.  **Fungsionalitas Update & Delete:**
    *   Implementasikan logika untuk mengisi form dengan data produk yang sudah ada saat mode edit.
    *   Hubungkan fungsi update dan delete ke `AdminProductBloc`.
    *   Tambahkan dialog konfirmasi sebelum menghapus produk.
5.  **Integrasi UI Admin:**
    *   Tampilkan tombol "Tambah", "Edit", dan "Hapus" secara kondisional hanya jika pengguna yang login memiliki peran 'admin'.

---

### **Sprint 3: Keranjang Belanja & Checkout (Durasi: 2 Minggu)**

**Tujuan:** Pengguna dapat menambahkan produk ke keranjang belanja dan melakukan "checkout" ke WhatsApp.

**Tugas Utama:**
1.  **UI Keranjang Belanja:**
    *   Buat UI untuk halaman keranjang belanja (menampilkan item, jumlah, subtotal, total).
    *   Tambahkan ikon keranjang di *app bar* yang menunjukkan jumlah item.
2.  **BLoC Keranjang Belanja:**
    *   Implementasikan `CartBloc` untuk mengelola state keranjang (tambah item, hapus item, update jumlah).
    *   (Opsional) Gunakan `hydrated_bloc` untuk menyimpan state keranjang bahkan setelah aplikasi ditutup.
3.  **Integrasi Keranjang:**
    *   Tambahkan tombol "Tambah ke Keranjang" di halaman detail produk dan hubungkan ke `CartBloc`.
4.  **Fungsionalitas Checkout:**
    *   Buat tombol "Pesan via WhatsApp" di halaman keranjang.
    *   Implementasikan logika untuk memformat detail pesanan dari `CartBloc` menjadi sebuah string pesan.
    *   Gunakan `url_launcher` untuk membuka WhatsApp dengan nomor tujuan dan pesan yang sudah diformat.

---

### **Sprint 4: Finalisasi, Pengujian & Refinement (Durasi: 2 Minggu)**

**Tujuan:** Memastikan aplikasi stabil, bebas dari bug kritis, dan memiliki pengalaman pengguna yang baik sebelum dirilis.

**Tugas Utama:**
1.  **Pengujian End-to-End:**
    *   Lakukan pengujian manual untuk semua alur pengguna (sebagai pengguna biasa dan sebagai admin).
    *   Pastikan semua fitur dari PRD berfungsi sesuai harapan.
2.  **Perbaikan Bug:**
    *   Identifikasi dan perbaiki bug yang ditemukan selama pengujian.
3.  **UI/UX Refinement:**
    *   Tambahkan *loading indicator* saat data sedang dimuat.
    *   Buat halaman atau pesan untuk *empty state* (misal: saat tidak ada produk, keranjang kosong).
    *   Implementasikan penanganan error yang informatif untuk pengguna (misal: "Gagal memuat produk, coba lagi").
    *   Poles tampilan visual agar lebih konsisten.
4.  **Persiapan Rilis:**
    *   Buat ikon aplikasi dan *splash screen*.
    *   Lakukan *code cleanup* dan optimasi performa.
    *   Siapkan *build* aplikasi untuk versi rilis (Android App Bundle/APK atau iOS Archive).