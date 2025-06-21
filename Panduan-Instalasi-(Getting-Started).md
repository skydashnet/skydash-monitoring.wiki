# Panduan Instalasi (Getting Started)

Halaman ini akan memandu Anda melalui proses instalasi dan konfigurasi proyek Skydash.NET di lingkungan lokal Anda, dari awal hingga aplikasi siap dijalankan.

## 1. Prasyarat (Prerequisites)

Sebelum memulai, pastikan sistem Anda telah terinstal perangkat lunak berikut:

* **Node.js**: Versi `18.x` atau yang lebih baru.
* **pnpm**: Manajer paket yang digunakan dalam proyek ini. Jika belum terinstal, jalankan `npm install -g pnpm`.
* **MySQL**: Server database untuk menyimpan semua data aplikasi. Anda bisa menggunakan XAMPP, Laragon, atau instalasi MySQL mandiri.

## 2. Instalasi Proyek

1.  **Kloning Repositori**
    Buka terminal atau Git Bash, lalu kloning repositori ini ke komputer Anda:
    ```bash
    git clone [https://github.com/OWNER/REPO_NAME.git](https://github.com/OWNER/REPO_NAME.git)
    cd REPO_NAME
    ```

2.  **Instalasi Dependensi**
    Proyek ini menggunakan *monorepo* yang dikelola oleh `pnpm`. Jalankan perintah berikut dari direktori root proyek untuk menginstal semua dependensi untuk *backend* dan *frontend* sekaligus:
    ```bash
    pnpm install
    ```
   

## 3. Konfigurasi Backend

1.  **Buat File `.env`**
    Masuk ke direktori `backend`, lalu buat salinan dari file `.env.example` dan beri nama `.env`.
    ```bash
    cd backend
    cp .env.example .env
    ```

2.  **Isi Variabel Lingkungan**
    Buka file `.env` yang baru saja Anda buat dengan editor teks, lalu isi variabel-variabel berikut sesuai dengan konfigurasi lokal Anda:

    ```env
    # Konfigurasi Database
    DB_HOST=localhost
    DB_USER=root
    DB_PASSWORD=
    DB_NAME=skydash_db
    DB_PORT=3306

    # Konfigurasi Server
    PORT=3000
    NODE_ENV=development

    # Kunci Rahasia JWT (Wajib diisi dengan string acak)
    JWT_SECRET=INI_RAHASIA_BANGET_JANGAN_SAMPE_BOCOR

    # Konfigurasi WhatsApp (Baileys)
    # Biarkan kosong jika tidak digunakan
    WA_DEVICE_ID=
    WA_DEVICE_TOKEN=
    ```
    > **Penting**: `JWT_SECRET` harus diisi dengan string yang panjang dan acak untuk keamanan sesi pengguna.

## 4. Setup Database

Aplikasi ini memerlukan beberapa tabel di database untuk bisa berfungsi.

1.  **Buat Database**
    Buat sebuah database baru di MySQL Anda dengan nama yang sama seperti yang Anda definisikan di `DB_NAME` pada file `.env` (contoh: `skydash_db`).

2.  **Impor Tabel**
    Struktur tabel dan data awal yang diperlukan dapat ditemukan di halaman Wiki berikut. Salin dan jalankan perintah SQL dari halaman tersebut di *database client* Anda (misalnya phpMyAdmin atau HeidiSQL).
    * **[[Struktur Database]]**

## 5. Konfigurasi Frontend

Secara *default*, frontend sudah dikonfigurasi untuk berkomunikasi dengan backend. File konfigurasi utama berada di `frontend/vite.config.js`. Anda bisa melihat pengaturan *proxy* di sana yang mengarahkan semua permintaan `/api` ke server backend.

```javascript
// frontend/vite.config.js
export default defineConfig({
  // ...
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:3000', // Pastikan port ini sama dengan PORT di .env backend
        changeOrigin: true,
      },
      '/ws': {
        target: 'ws://localhost:3000',
        ws: true,
      },
    },
  },
});