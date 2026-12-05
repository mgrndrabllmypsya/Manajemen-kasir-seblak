# 🍜 Manajemen Kasir Seblak

Aplikasi web kasir (Point of Sale) dan manajemen usaha seblak. Dibuat agar mudah dipakai langsung dari HP saat melayani pembeli, mulai dari pencatatan pesanan, pembayaran, hingga stok dan laporan penjualan.

## ✨ Fitur

- **Dua jenis pemesanan**
  - Menu paket (harga tetap)
  - Custom / prasmanan (pembeli memilih sendiri isian seblaknya)
- **Pembayaran fleksibel**
  - Bayar langsung atau bayar nanti (utang / piutang)
  - Metode tunai atau QRIS
- **Manajemen stok** bahan dan produk
- **Laporan penjualan**
- **Tampilan ramah HP**: sederhana dan responsif untuk operasional harian
- **Autentikasi** dengan password ter-hash (`password_hash()`)

## 🛠️ Teknologi

| Komponen | Keterangan |
|----------|------------|
| Bahasa | PHP Native |
| Database | MySQL (12 tabel) |
| Arsitektur | MVC manual |
| Lingkungan lokal | Laragon |

## 📦 Instalasi

### Prasyarat

- [Laragon](https://laragon.org/) (atau XAMPP / stack Apache + PHP + MySQL lainnya)
- PHP 7.4 atau lebih baru
- MySQL / MariaDB

### Langkah

1. **Clone repositori** ke folder web server:

   ```bash
   cd C:\laragon\www
   git clone https://github.com/mgrndrabllmypsya/Manajemen-kasir-seblak.git seblak
   ```

2. **Buat database** lewat phpMyAdmin, lalu impor file `.sql` yang ada di repositori.

3. **Atur koneksi database** di file konfigurasi proyek (host, nama database, user, dan password MySQL).

4. **Buat akun login.** Password harus berupa hash. Buat file PHP sementara:

   ```php
   <?php echo password_hash('password_anda', PASSWORD_DEFAULT);
   ```

   Jalankan lewat browser, salin hasilnya ke kolom password di tabel `users` melalui phpMyAdmin, lalu **hapus file sementara tersebut**.

5. **Jalankan** aplikasi di browser:

   ```
   http://localhost/seblak
   ```

## 👤 Hak Akses

Aplikasi ini dirancang untuk **satu pengguna** (tanpa pemisahan peran admin, owner, dan kasir). Operator mengelola semua transaksi sendiri.

## 🗺️ Rencana Pengembangan

- [ ] Integrasi pesanan ShopeeFood
- [ ] Pemisahan peran pengguna (admin / kasir)

## 📄 Lisensi

Tambahkan lisensi sesuai kebutuhan (misalnya MIT).

## 🙋 Pembuat

**mgrndrabllmypsya**
