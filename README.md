# Notification API & Web Admin (`notification_api`)

Backend REST API berbasis **Python Flask** dan **MySQL** untuk mengelola data user, device (FCM token), serta pengiriman push notification melalui **Firebase Cloud Messaging (FCM HTTP v1)**. Proyek ini menggantikan pengiriman token manual dengan penyimpanan token otomatis di database dan dilengkapi halaman **Web Admin** sederhana.

## Gambaran Sistem & Fitur Utama

Backend ini melayani dua jenis client dengan autentikasi berbeda:
- **Web Admin (`/api/...`)**: Menggunakan header `X-API-Key` untuk melihat statistik, mengelola data user, mengecek daftar device terdaftar, mengirim notifikasi (ke satu user, semua user aktif, atau topic), dan memantau riwayat status baca.
- **Aplikasi Mobile Flutter (`/api/me/...`)**: Menggunakan `Authorization: Bearer <Firebase ID Token>` untuk sinkronisasi profil user, mendaftarkan FCM token HP secara otomatis, dan menandai notifikasi yang sudah dibaca.
- **Database MySQL (`kampus_notif`)**: Menyimpan data pada 4 tabel utama yang saling berelasi, yaitu `users`, `devices`, `notifications`, dan `notification_recipients`.

## Struktur Folder

```text
notification_api/
├── app.py               # File utama Flask & global error handler JSON
├── auth.py              # Decorator cek X-API-Key & verifikasi Firebase token
├── config.py            # Membaca konfigurasi dari file .env
├── db.py                # Koneksi MySQL (PyMySQL) & helper query
├── fcm.py               # Pengiriman push notification ke FCM HTTP v1
├── responses.py         # Helper format response JSON (ok / error)
├── routes/
│   ├── admin_api.py     # Endpoint REST API untuk Web Admin
│   ├── mobile_api.py    # Endpoint REST API untuk aplikasi Flutter
│   ├── helpers.py       # Fungsi validasi input & query builder
│   └── web.py           # Route halaman HTML Web Admin
├── templates/           # Template HTML (base, send, users, devices, history)
├── static/              # File CSS & JavaScript (api.js, style.css)
├── schema.sql           # Struktur tabel database MySQL
├── seed.sql             # Data user contoh (dummy)
├── requirements.txt     # Daftar library Python
├── Dockerfile           # Konfigurasi image Docker
├── docker-compose.yml   # Konfigurasi container Flask & MySQL
├── .dockerignore        # File yang dikecualikan saat build Docker
├── .env.example         # Contoh konfigurasi environment
├── .gitignore           # Daftar file rahasia yang tidak di-commit ke Git
└── README.md            # Dokumentasi proyek
```

## Cara Menjalankan (Laragon + Python)

### 1. Setup Database di Laragon & HeidiSQL
1. Buka **Laragon** lalu klik **Start All** (pastikan service MySQL berjalan di port `3306`).
2. Buka **HeidiSQL** lewat tombol **Database** di Laragon.
3. Pilih menu **File → Run SQL file...**, lalu jalankan `schema.sql` untuk membuat database `kampus_notif` beserta tabel-tabelnya.
4. Jalankan `seed.sql` dengan cara yang sama jika ingin menambahkan data user contoh.

### 2. Setup Virtual Environment & Install Library
Buka terminal di dalam folder `notification_api`, lalu jalankan perintah berikut:
```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Konfigurasi File `.env` & Firebase
1. Salin file `.env.example` menjadi `.env`:
   ```bash
   copy .env.example .env
   ```
2. Buka file `.env`, sesuaikan pengaturan database MySQL Laragon (default: user `root`, password kosong, database `kampus_notif`) dan isi `ADMIN_API_KEY` dengan teks acak rahasia:
   ```env
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_USER=root
   DB_PASSWORD=
   DB_NAME=kampus_notif

   ADMIN_API_KEY=ganti_dengan_api_key_rahasia

   HOST=0.0.0.0
   PORT=5000
   ```
3. Simpan file `service-account.json` dari Firebase Console ke dalam folder `notification_api/` (atau atur path-nya pada variabel `SERVICE_ACCOUNT_FILE` di `.env`).

### 4. Jalankan Server Flask
```bash
python app.py
```
Server akan aktif di `http://localhost:5000`. Buka `http://localhost:5000/api/health` di browser untuk memastikan server sudah berjalan normal.

## Alternatif Menjalankan dengan Docker Compose

Jika menggunakan Docker Desktop (tanpa Laragon dan `venv` manual):
1. Salin `.env.example` menjadi `.env` dan isi `ADMIN_API_KEY`.
2. Jalankan perintah berikut di terminal:
   ```bash
   docker compose up --build
   ```
3. API berjalan di `http://localhost:5000`, sedangkan MySQL container dapat diakses dari HeidiSQL melalui port `3307` (`127.0.0.1:3307`).

## Daftar Endpoint Admin

Semua endpoint di bawah ini (kecuali `/api/health`) memerlukan header `X-API-Key` yang nilainya sama dengan `ADMIN_API_KEY` di `.env`.

| Method | Endpoint | Keterangan |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Cek status server berjalan (tanpa autentikasi) |
| `GET` | `/api/stats` | Ringkasan jumlah user, device, notifikasi, dan belum dibaca |
| `GET` | `/api/users` | Ambil daftar user (mendukung filter `?search=`, `?prodi=`, `?role=`, `?angkatan=`) |
| `GET` | `/api/users/<id>` | Detail user beserta device dan statistik notifikasi |
| `PUT` | `/api/users/<id>` | Ubah data profil, role, atau status aktif user |
| `DELETE` | `/api/users/<id>` | Hapus data user |
| `GET` | `/api/prodi` | Ambil daftar prodi terdaftar |
| `GET` | `/api/devices` | Ambil daftar device (FCM token) beserta pemiliknya |
| `DELETE` | `/api/devices/<id>` | Hapus data device |
| `GET` | `/api/notifications` | Ambil riwayat semua notifikasi terkirim |
| `GET` | `/api/notifications/<id>` | Detail notifikasi beserta daftar penerima dan status baca |
| `POST` | `/api/notifications` | Kirim notifikasi baru via FCM dan simpan ke database |

## Cara Pengujian

### 1. Lewat Web Admin
1. Buka `http://localhost:5000` di browser.
2. Masukkan nilai `ADMIN_API_KEY` pada kolom input di bagian atas halaman lalu klik **Simpan**.
3. Gunakan menu **Kirim Notifikasi**, **Data User**, **Device**, dan **Riwayat** untuk menguji fitur secara langsung.

### 2. Lewat Postman
1. Buat collection baru di Postman dan tambahkan variabel `base_url` (`http://localhost:5000`) serta `api_key` (sesuai `.env`).
2. Atur **Authorization** collection menggunakan tipe **API Key** dengan Key `X-API-Key` dan Value `{{api_key}}` (Add to: `Header`).
3. Contoh payload JSON untuk menguji `POST {{base_url}}/api/notifications`:
   ```json
   {
     "target_type": "user",
     "user_id": 1,
     "title": "Pengumuman",
     "body": "Tes kirim notifikasi dari Postman",
     "data": { "kategori": "info" }
   }
   ```

## Catatan Keamanan

File `.env` dan `service-account.json` sudah didaftarkan di dalam `.gitignore` agar kredensial database, API key, dan kunci Firebase tidak ikut ter-upload ke repository GitHub. Gunakan `.env.example` sebagai template konfigurasi.