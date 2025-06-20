````markdown
# Getting Started

> Panduan cepat untuk menjalankan SkydashNET di lingkungan pengembangan lokal.

---

## 📑 Daftar Isi

- [Prasyarat](Getting%20Started/Prasyarat)
- [Instalasi](Getting%20Started/Instalasi)
- [Konfigurasi Awal](Getting%20Started/Konfigurasi%20Awal)

---

## Prasyarat

Pastikan Anda sudah menginstal komponen berikut sebelum memulai:

- Node.js (v18 atau lebih tinggi)
- pnpm sebagai manajer paket
- Server database MySQL
- Perangkat MikroTik yang dapat diakses dari server backend

Lihat detail di [Prasyarat](Getting%20Started/Prasyarat).

## Instalasi

Ikuti langkah-langkah instalasi untuk mengunduh dan mengatur semua dependensi:

1. Clone repositori:
   ```bash
   git clone https://github.com/username/skydash-monitoring.git
   cd skydash-monitoring
````

2. Instal semua dependensi (backend & frontend):

   ```bash
   pnpm install
   ```

Lihat panduan lengkap di [[Instalasi](https://chatgpt.com/c/Getting%20Started/Instalasi)](Getting%20Started/Instalasi).

## Konfigurasi Awal

Atur variabel lingkungan dan database:

1. Salin file `.env.example` ke `.env` di direktori `backend` dan sesuaikan:

   ```env
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=password_anda
   DB_NAME=skydashnet_db
   JWT_SECRET=your_jwt_secret
   ```
2. Buat database dan import skema tabel:

   ```sql
   CREATE DATABASE IF NOT EXISTS `skydashnet_db`;
   USE `skydashnet_db`;
   -- import skema tabel sesuai dokumentasi database
   ```

Detail konfigurasi database ada di [[database](https://github.com/skydashnet/skydash-monitoring/wiki/database)]

---

*Last updated: 2025-06-20*

```
```