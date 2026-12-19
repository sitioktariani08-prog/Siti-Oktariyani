# NusaTrip — Aplikasi Travel & Tour Booking (Laravel Fullstack)

Platform manajemen agen travel, paket wisata, reservasi kursi, jadwal keberangkatan, dan **Boarding Pass E-Itinerary** berbasis **Laravel** dengan dukungan **SQLite** (default siap pakai) dan **MySQL (XAMPP)**, dirancang dengan antarmuka **Ocean Blue Icon-Rail** (`Outfit` + `DM Sans`, palet `#0c1e35`, `#2563eb`, `#0ea5e9`, `#f2f7fd`).

---

## ✨ Fitur Utama

- **Autentikasi Reversed Split-Screen (`/login`, `/register`)**: Form bersih di kiri & panel destinasi laut biru di kanan.
  - **Admin**: `admin` / `admin123`
  - **Agent**: `agent` / `agent123`
- **Beranda & Booking Wisata (`/booking`)**:
  - Hero banner ocean gradient + 4 kartu KPI (`Paket Tersedia`, `Kursi Terbooking`, `Sudah Berangkat`, `Dana Masuk`).
  - Kalkulator harga otomatis (**Dewasa** 100%, **Anak** 65%, **VIP** +Rp 350.000/pax).
  - Cek ketersediaan kursi real-time (`/paket/{id}/kuota`) & validasi anti-overbooking di dalam `DB::transaction`.
  - Aksi 1-klik **Tandai Berangkat**, **Edit**, **Boarding Pass**, dan **Hapus**.
- **Landscape Boarding Pass & E-Itinerary (`/booking/{id}`)**:
  - Tampilan tiket perjalanan landscape siap cetak (`@media print`) dengan rute asal → destinasi, rincian pax, pemandu, DP/Lunas, dan barcode visual.
- **Katalog Paket Wisata (`/paket`)**:
  - Kartu *postcard* dengan cover gradien sesuai wilayah (`Domestik`, `Bahari`, `Internasional`), bar keterisian kursi, filter wilayah & jenis (`Open Trip` / `Private Trip`), CRUD lengkap.
- **Jadwal Keberangkatan (`/jadwal`)**:
  - Papan keberangkatan dikelompokkan per bulan dengan badge hitung mundur (`Hari Ini`, `X hari lagi`, `Selesai`), manifest kursi, dan tautan booking langsung.

---

## 🚀 Cara Menjalankan di CMD (Windows)

```cmd
cd /d "C:\Users\salsabilla baha\.gemini\antigravity\scratch\nusatrip-travel-laravel"
php artisan serve
```

Buka **`http://127.0.0.1:8000`** di browser.

### Opsi MySQL (XAMPP / phpMyAdmin)
Import `database\db_nusatrip.sql` ke MySQL lalu sesuaikan `.env`:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=db_nusatrip
DB_USERNAME=root
DB_PASSWORD=
```
