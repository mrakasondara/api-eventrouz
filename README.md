# Eventrouz Backend API

Layanan backend REST API untuk platform pemesanan tiket event **Eventrouz**. Aplikasi ini menangani manajemen event, pengelolaan tiket harian (_single-day_) maupun paket multi-hari (_multi-day package_), reservasi stok saat proses _checkout_, integrasi pembayaran dengan Midtrans, hingga validasi dan _check-in_ tiket.

---

## Fitur Utama

-   **Manajemen Event & Tiket:** Pengelolaan data event, kategori tiket, tiket harian (_single-day_), serta paket multi-hari (_multi-day package_) lengkap dengan validasi jadwal/tanggal.
-   **Reservasi Stok & Checkout:** Mekanisme penguncian dan pengurangan kuota tiket secara aman di dalam transaksi database untuk mencegah _overselling_.
-   **Integrasi Pembayaran Midtrans:** Pembuatan transaksi pembayaran, pemrosesan status pembayaran (_pending_, _settlement_, _expire_, _cancel_, dll.), serta sinkronisasi status pesanan secara otomatis.
-   **Penerbitan E-Ticket & Check-In:** Pembuatan tiket elektronik setelah pembayaran terkonfirmasi serta endpoint untuk verifikasi dan _check-in_ di lokasi acara.
-   **Dukungan CORS & Tunneling:** Konfigurasi lintas _origin_ yang mendukung pengembangan lokal maupun akses melalui _tunnel_ (seperti Ngrok).

---

## Tech Stack

-   **Framework:** Laravel (PHP)
-   **ORM:** Eloquent ORM
-   **Database:** MySQL (atau database relasional lain sesuai konfigurasi `.env`)
-   **Storage:** Appwrite (atau database relasional lain sesuai konfigurasi `.env`)
-   **Payment Gateway:** Midtrans

---

## Prasyarat

Sebelum memulai instalasi, pastikan lingkungan pengembangan telah memiliki:

-   PHP (sesuai versi minimum yang dibutuhkan proyek Laravel ini)
-   Composer
-   Server database relasional (misalnya MySQL via XAMPP / Herd-lite)
-   Platform Storage
-   Akun dan kredensial API Midtrans (Sandbox atau Production)

---

## Instalasi & Menjalankan Server

1. **Masuk ke direktori backend dan instal seluruh dependensi PHP:**

    ```bash
    composer install
    ```

2. **Salin template berkas lingkungan dan buat kunci aplikasi:**

    ```bash
    cp .env.example .env
    php artisan key:generate
    ```

3. **Sesuaikan konfigurasi pada berkas `.env`:**
   Atur koneksi database, kredensial Midtrans, dan URL frontend aplikasi:

    ```env
    APP_NAME=Eventrouz
    APP_ENV=local
    APP_URL=http://localhost:8000

    DB_CONNECTION=mysql
    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_DATABASE=eventrouz
    DB_USERNAME=root
    DB_PASSWORD=

    MIDTRANS_SERVER_KEY=your_midtrans_server_key
    MIDTRANS_CLIENT_KEY=your_midtrans_client_key
    MIDTRANS_IS_PRODUCTION=false
    MIDTRANS_IS_SANITIZED=true
    MIDTRANS_IS_3DS=true

    APPWRITE_ENDPOINT=your_appwrite_endpoint
    APPWRITE_PROJECT_ID=your_appwrite_project_id
    APPWRITE_API_KEY=your_appwrite_api_key
    APPWRITE_BUCKET_ID=your_appwrite_bucket_id

    ```

4. **Jalankan migrasi database (serta seeder bila tersedia):**

    ```bash
    php artisan migrate
    # php artisan db:seed
    ```

5. **Jalankan server pengembangan lokal:**
    ```bash
    php artisan serve
    ```
    Server API secara default akan berjalan di `http://localhost:8000`.

---

## Arsitektur & Alur Utama

-   **Relasi Eloquent:** Mengelola keterkaitan antar-entitas utama seperti `Event`, `Ticket` / `TicketPackage`, `Order` / `OrderItem`, `Payment`, dan `IssuedTicket` / `User` melalui relasi _one-to-many_ dan _many-to-many_.
-   **Alur Checkout & Reservasi Stok:**
    1. Memvalidasi ketersediaan stok tiket serta kesesuaian pilihan tanggal (termasuk paket multi-hari).
    2. Menyimpan data pesanan (_order_) dan melakukan reservasi stok di dalam transaksi database agar integritas data terjaga.
    3. Menginisiasi transaksi ke Midtrans dan menyimpan referensi pembayaran.
    4. Memperbarui status pesanan dan menerbitkan e-ticket setelah status pembayaran terkonfirmasi berhasil.
-   **Konfigurasi CORS & Tunnel:** Berkas `config/cors.php` dikonfigurasi untuk mengizinkan permintaan dari origin frontend (termasuk URL _tunnel_ seperti Ngrok) beserta header yang diperlukan (seperti `Content-Type`, `Authorization`, dan `ngrok-skip-browser-warning`).

---

## 📁 Struktur Proyek

```text
├── app/
│   ├── Http/
│   │   ├── Controllers/    # Controller endpoint API & webhook/callback pembayaran
│   │   ├── Middleware/       # Middleware autentikasi, otorisasi peran, dll.
│   │   └── Requests/         # Form Request untuk validasi input request
│   └── Models/               # Model Eloquent & definisi relasi antar tabel
├── config/
│   └── cors.php              # Konfigurasi CORS (allowed_origins, allowed_headers, dll.)
├── database/
│   ├── factories/            # Factory untuk pembuatan data pengujian
│   ├── migrations/           # Skema migrasi tabel event, tiket, order, pembayaran, dll.
│   └── seeders/              # Seeder untuk data awal aplikasi
├── routes/
│   └── api.php               # Definisi seluruh rute REST API
├── .env.example              # Template konfigurasi variabel lingkungan
└── README.md                 # Dokumentasi proyek backend
```

---

## Ringkasan Endpoint API

> **Catatan:** Keseluruhan endpoint API dapat diakses pada halaman dokumentasi <a href='https://api-eventrouz.wasmer.app/docs/api#/'>Dokumentasi API</a>

| Metode | Endpoint                       | Deskripsi                                                       |
| :----- | :----------------------------- | :-------------------------------------------------------------- |
| `GET`  | `/api/v1/events`               | Mengambil daftar event beserta detail tiket/paket yang tersedia |
| `POST` | `/api/v1/orders`               | Membuat pesanan baru dan melakukan reservasi tiket              |
| `POST` | `/api/v1/payment/notification` | Menerima _webhook_ / notifikasi status pembayaran dari Midtrans |
| `GET`  | `/api/v1/orders`               | Mengambil riwayat pesanan dan daftar e-ticket pengguna          |
| `POST` | `/api/v1/tickets/check-in`     | Memvalidasi dan melakukan _check-in_ tiket pada saat acara      |
