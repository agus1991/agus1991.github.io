---
title: "Panduan Pemula CI/CD dengan GitHub Actions: Automasi Deploy Project CodeIgniter 4 ke Shared Hosting via FTP"
description: "Panduan langkah demi langkah memahami CI/CD menggunakan GitHub Actions untuk proyek CodeIgniter 4 ke shared hosting via FTP (lftp), lengkap dengan bedah baris demi baris file deploy.yml untuk pemula."
pubDate: 2026-12-20
updatedDate: 2026-12-20
category: "Software Engineering"
tags:
  - CI/CD
  - GitHub Actions
  - CodeIgniter 4
  - Shared Hosting
  - FTP
  - PHP 8.3
  - DevOps
featured: false
draft: false
cover: "/images/articles/cicd-github-codeigniter4-ftp.svg"
coverAlt: "Diagram alur CI/CD GitHub Actions untuk proyek CodeIgniter 4 ke Shared Hosting menggunakan lftp mirror"
seoTitle: "CI/CD GitHub Actions CodeIgniter 4 ke Shared Hosting FTP — MAS-AGUS"
seoDescription: "Pelajari cara kerja CI/CD GitHub Actions untuk deploy CodeIgniter 4 ke shared hosting via lftp. Dilengkapi contoh deploy.yml dan penjelasan lengkap untuk pemula."
focusKeyword: "CI/CD GitHub Actions CodeIgniter 4 FTP"
lang: "id"
translationSlug: "cicd-github-actions-codeigniter-4-shared-hosting-ftp-deployment"
---

> **Kolom Praktisi, Tutorial Terstruktur & Pengenalan DevOps (Model 2)**  
> **Penulis:** Agus Sifaunajah (MAS-AGUS)  
> **Fokus Bahasan:** Memahami Alur *Continuous Integration / Continuous Deployment (CI/CD)*, Keamanan Struktur Direktori CodeIgniter 4 di *Shared Hosting*, Konfigurasi *GitHub Secrets*, dan Bedah Tuntas Skrip `deploy.yml` Berbasis `lftp`.

---

## Mengapa Developer Pemula Perlu Mengenal CI/CD (Bahkan di Shared Hosting)?

Di kelas pemrograman web maupun saat mendampingi proyek mahasiswa, saya masih sangat sering melihat pola kerja klasik: setiap kali selesai memperbaiki *bug* atau menambah fitur di laptop, pengembang membuka aplikasi FileZilla, mencari folder mana saja yang tadi diubah, lalu melakukan *drag-and-drop* secara manual ke *shared hosting*.

Cara manual tersebut menyimpan tiga risiko besar:
1. **Human Error**: Ada file yang lupa terunggah, atau justru file sensitif seperti `.env`, folder `.git`, dan skrip pengujian (`tests/`) ikut terunggah ke server publik.
2. **Ketergantungan Vendor di Lokal**: Mengunggah ribuan file kecil di folder `vendor/` lewat koneksi internet rumahan sangat lambat dan rentan putus di tengah jalan.
3. **Tidak Ada Jejak Rilis yang Konsisten**: Sulit memastikan apakah kode yang berjalan di server benar-benar sama persis dengan kode terbaru di repositori GitHub.

Di sinilah **CI/CD (*Continuous Integration / Continuous Deployment*)** berperan. Dengan **GitHub Actions**, begitu Anda menjalankan `git push` ke GitHub, server virtual milik GitHub akan otomatis mengambil kode Anda, menginstal dependensi Composer secara bersih, menyesuaikan konfigurasi *path* untuk server hosting, lalu menyinkronkan file yang berubah saja ke *shared hosting* melalui FTP.

---

## Memahami Arsitektur Pemisahan Folder CodeIgniter 4 di Shared Hosting

Sebelum membedah kode YAML-nya, ada satu konsep keamanan penting yang wajib dipahami pemula. Pada proyek CodeIgniter 4 standar, struktur foldernya terlihat seperti ini:

```text
project-lokal/
├── app/
├── public/          <-- Hanya folder ini yang boleh diakses browser
│   └── index.php
├── system/
├── writable/
├── vendor/
└── .env
```

Jika seluruh folder proyek ditaruh begitu saja di dalam `public_html/`, orang luar berpotensi mengakses file internal atau konfigurasi jika aturan `.htaccess` gagal bekerja. Oleh karena itu, praktik terbaik (*best practice*) di *shared hosting* adalah **memisahkan inti aplikasi ke folder di luar `public_html`** (dalam contoh ini bernama `audit_news`), dan hanya menaruh isi folder `public/` ke dalam `public_html/`:

```text
/home/user-hosting/
├── audit_news/      <-- Berisi app/, system/, vendor/, writable/, .env (TERLINDUNGI)
└── public_html/     <-- Berisi isi folder public/ seperti index.php, css/, js/ (PUBLIK)
```

Karena `index.php` kini berada di dalam `public_html/` (bukan lagi di `public/`), ia perlu diberi tahu bahwa folder `app/` berada di `../audit_news/app/Config/Paths.php`. Skrip `deploy.yml` kita nanti akan melakukan penyesuaian ini secara otomatis!

---

## Persiapan Wajib: Mengisi *GitHub Secrets*

Jangan pernah menuliskan *username*, *password*, atau alamat server FTP langsung di dalam file `deploy.yml`, karena file tersebut tersimpan di repositori Git (terutama jika repositori bersifat *public*).

Simpan kredensial Anda di menu repositori GitHub: **Settings → Secrets and variables → Actions → New repository secret**, lalu tambahkan empat *secret* berikut:

| Nama Secret | Contoh Isi / Keterangan |
| :--- | :--- |
| `FTP_SERVER` | Alamat host FTP dari penyedia hosting (misal `ftp.domainanda.com` atau IP server). |
| `FTP_USERNAME` | Username akun FTP yang memiliki akses ke direktori root hosting. |
| `FTP_PASSWORD` | Kata sandi akun FTP tersebut. |
| `FTP_PORT` | Port FTP server (misal `21` atau `2121`; jika tidak diisi, skrip otomatis memakai `2121`). |

---

## Kode Lengkap `.github/workflows/deploy.yml`

Buat folder `.github/workflows/` di dalam proyek CodeIgniter 4 Anda, lalu simpan skrip berikut sebagai file `deploy.yml`:

```yaml
name: CI -> Deploy to My website in shared hosting
on:
  push:
    branches: [ main, development ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          extensions: intl, mbstring, mysqli

      - name: Install Composer dependencies
        run: composer install --no-dev --optimize-autoloader --no-interaction

      - name: Adjust public/index.php path for shared hosting
        run: |
          sed -i "s|../app/Config/Paths.php|../audit_news/app/Config/Paths.php|g" public/index.php

      - name: Upload to server via FTP (lftp)
        env:
          FTP_SERVER: ${{ secrets.FTP_SERVER }}
          FTP_USERNAME: ${{ secrets.FTP_USERNAME }}
          FTP_PASSWORD: ${{ secrets.FTP_PASSWORD }}
          FTP_PORT: ${{ secrets.FTP_PORT }}
        run: |
          sudo apt-get update && sudo apt-get install -y lftp
          PORT="${FTP_PORT:-2121}"
          lftp -u "$FTP_USERNAME","$FTP_PASSWORD" -p "$PORT" "$FTP_SERVER" << 'EOF'
          set dns:order "inet inet6"
          set ftp:ssl-allow false
          set ftp:passive-mode true
          set ftp:fix-pasv-address true
          set net:max-retries 5
          set net:reconnect-interval-base 3
          set net:timeout 30
          mkdir -p audit_news
          mkdir -p public_html
          mirror -R --parallel=1 --only-newer --verbose \
            --exclude ^\.git \
            --exclude ^\.github \
            --exclude ^public/ \
            --exclude ^tests/ \
            --exclude ^build/ \
            --exclude ^builds$ \
            --exclude \.ps1$ \
            --exclude \.bat$ \
            --exclude \.log$ \
            --exclude \.md$ \
            --exclude \.txt$ \
            --exclude ^phpunit\.dist\.xml$ \
            --exclude ^env$ \
            ./ ./audit_news
          mirror -R --parallel=1 --only-newer --verbose \
            ./public ./public_html
          bye
          EOF
```

---

## Bedah Baris demi Baris: Penjelasan Lengkap untuk Pemula

Agar Anda tidak sekadar menyalin-tempel (*copy-paste*) tanpa mengerti apa yang terjadi di balik layar, mari kita bedah setiap blok skrip di atas.

### 1. Nama Workflow dan Pemicu (*Trigger*)

```yaml
name: CI -> Deploy to My website in shared hosting
on:
  push:
    branches: [ main, development ]
```

* **`name`**: Label yang akan muncul di tab **Actions** pada halaman GitHub Anda.
* **`on: push: branches: [ main, development ]`**: Bagian ini menentukan *kapan* robot GitHub harus bekerja. Artinya, setiap kali Anda melakukan `git push` ke cabang `main` atau `development`, proses *build* dan *deploy* akan berjalan otomatis.

### 2. Menentukan Mesin Virtual (*Runner*)

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

* **`jobs: build`**: Mendefinisikan satu rangkaian pekerjaan bernama `build`.
* **`runs-on: ubuntu-latest`**: GitHub akan menyalakan sebuah komputer virtual Linux (Ubuntu versi terbaru) sementara di *cloud* khusus untuk menjalankan langkah-langkah di bawahnya. Setelah selesai, komputer sementara ini otomatis dimatikan dan dihapus.

### 3. Mengambil Kode & Menyiapkan Lingkungan PHP 8.3

```yaml
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          extensions: intl, mbstring, mysqli
```

* **`actions/checkout@v4`**: Langkah wajib pertama agar mesin virtual Ubuntu tadi mengunduh (*clone*) seluruh *source code* proyek dari repositori GitHub Anda.
* **`shivammathur/setup-php@v2`**: Aksi komunitas tepercaya untuk memasang PHP versi **8.3** beserta tiga ekstensi wajib CodeIgniter 4:
  * `intl`: Untuk format angka, tanggal, dan lokalisasi bahasa.
  * `mbstring`: Untuk pemrosesan string multibyte (UTF-8).
  * `mysqli`: Driver untuk koneksi ke database MySQL/MariaDB.

### 4. Menginstal Dependensi Composer Khusus Produksi

```yaml
      - name: Install Composer dependencies
        run: composer install --no-dev --optimize-autoloader --no-interaction
```

Biasanya folder `vendor/` tidak ikut disimpan di GitHub (masuk `.gitignore`). Maka mesin CI bertugas mengunduhnya lewat Composer dengan tiga *flag* penting:
* **`--no-dev`**: Tidak menginstal pustaka pengembangan seperti PHPUnit atau Faker, sehingga ukuran folder `vendor/` jauh lebih kecil dan aman.
* **`--optimize-autoloader`**: Mengompilasi peta kelas (*classmap*) agar PHP bisa menemukan file *class* jauh lebih cepat di server produksi.
* **`--no-interaction`**: Memastikan Composer tidak berhenti menunggu pertanyaan konfirmasi dari pengguna.

### 5. Mengubah Path `public/index.php` Secara Otomatis

```yaml
      - name: Adjust public/index.php path for shared hosting
        run: |
          sed -i "s|../app/Config/Paths.php|../audit_news/app/Config/Paths.php|g" public/index.php
```

Inilah trik otomatisasi yang sangat menghemat waktu:
* Perintah Linux **`sed -i`** bertugas mencari teks `../app/Config/Paths.php` di dalam file `public/index.php` dan menggantinya langsung menjadi `../audit_news/app/Config/Paths.php`.
* Dengan cara ini, **kode di laptop dan GitHub Anda tetap standar** (bisa dijalankan langsung dengan `php spark serve`), tetapi salinan yang dikirim ke server otomatis sudah disesuaikan dengan struktur folder `audit_news` dan `public_html`.

### 6. Mengunggah File ke Shared Hosting Menggunakan `lftp`

```yaml
      - name: Upload to server via FTP (lftp)
        env:
          FTP_SERVER: ${{ secrets.FTP_SERVER }}
          FTP_USERNAME: ${{ secrets.FTP_USERNAME }}
          FTP_PASSWORD: ${{ secrets.FTP_PASSWORD }}
          FTP_PORT: ${{ secrets.FTP_PORT }}
```

Blok `env:` mengambil nilai rahasia dari *GitHub Secrets* dan memasukkannya ke variabel lingkungan Linux dengan aman (GitHub otomatis menyensor nilai *secret* jika tercetak di log).

Selanjutnya, mari kita pahami isi blok `run: |`:

1. **`sudo apt-get update && sudo apt-get install -y lftp`**: Menginstal program `lftp` (klien FTP baris perintah yang sangat tangguh untuk sinkronisasi file).
2. **`PORT="${FTP_PORT:-2121}"`**: Jika Anda tidak mengatur `FTP_PORT` di GitHub Secrets, nilainya otomatis menggunakan `2121`.
3. **Konfigurasi Koneksi `lftp`**:
   * `set dns:order "inet inet6"`: Memprioritaskan IPv4 agar koneksi ke *shared hosting* tidak lambat karena *timeout* IPv6.
   * `set ftp:ssl-allow false`: Mematikan negosiasi SSL/TLS (berguna jika *shared hosting* memakai sertifikat *self-signed* yang sering ditolak `lftp`). *Catatan: Jika hosting Anda mendukung FTPS resmi dengan sertifikat valid, Anda dapat mengaturnya menjadi `true`.*
   * `set ftp:passive-mode true` & `set ftp:fix-pasv-address true`: Mengaktifkan mode pasif FTP dan memperbaiki alamat IP balasan server agar tidak terblokir *firewall* (seperti konsep *stateful firewall* yang saya bahas pada artikel [Firewall dalam Jaringan Komputer](/blog/firewall-dalam-jaringan-komputer-arsitektur-stateful-dan-perspektif-masa-depan)).
   * `set net:max-retries 5`, `reconnect-interval-base 3`, `timeout 30`: Memberikan toleransi koneksi ulang otomatis jika jaringan hosting sempat tersendat.
4. **Membuat Folder Tujuan**:
   * `mkdir -p audit_news` dan `mkdir -p public_html` memastikan kedua folder target tersedia di server tanpa menimbulkan error jika folder sudah ada.
5. **Perintah `mirror` Pertama (Mengunggah Inti CodeIgniter 4 ke `audit_news`)**:
   * `mirror -R`: *Reverse mirror* — menyinkronkan file dari **lokal (runner GitHub)** ke **remote (server FTP)**.
   * `--parallel=1`: Mengunggah 1 file pada satu waktu (aman agar tidak terkena batas koneksi simultan dari *shared hosting*).
   * `--only-newer`: Hanya mengunggah file yang lebih baru atau berubah, sehingga proses *deploy* berikutnya jauh lebih cepat.
   * `--verbose`: Menampilkan daftar file yang sedang diunggah di log GitHub Actions agar mudah dipantau.
   * **Daftar `--exclude`**: Menyaring file yang **dilarang atau tidak perlu** masuk ke server produksi:
     * `^\.git` dan `^\.github`: Riwayat Git dan skrip workflow tidak boleh ada di server.
     * `^public/`: Folder `public/` tidak dimasukkan ke `audit_news` karena akan dikirim terpisah ke `public_html`.
     * `^tests/`, `^build/`, `^builds$`, `^phpunit\.dist\.xml$`: File pengujian dan artefak *build* lokal.
     * `\.ps1$`, `\.bat$`, `\.log$`, `\.md$`, `\.txt$`: Skrip Windows, catatan log, dan dokumentasi Markdown/teks.
     * `^env$`: Template file `env` bawaan CI4 dikecualikan agar tidak menimpa konfigurasi produksi.
6. **Perintah `mirror` Kedua (`./public ./public_html`)**:
   * Mengirim isi folder `public/` (termasuk `index.php` yang sudah di-*rewrite* oleh `sed`, file `.htaccess`, CSS, JS, dan gambar) ke dalam `public_html/`.
7. **`bye`**: Menutup sesi FTP dengan bersih.

---

## Catatan Penting Saat Menjalankan Pertama Kali

Sebagai penutup untuk Anda yang baru pertama kali mencoba skrip ini:
* **Siapkan `.env` di Server Secara Manual**: Karena `^env$` dikecualikan, unggah atau buat file `.env` secara manual satu kali di dalam folder `audit_news/.env` di *File Manager* cPanel/hosting Anda (isi dengan `CI_ENVIRONMENT = production` serta kredensial database produksi).
* **Pastikan Folder `writable/` Dapat Ditulisi**: Setelah *deploy* pertama selesai, cek melalui *File Manager* hosting bahwa folder `audit_news/writable/` (beserta subfoldernya seperti `cache`, `logs`, `session`) memiliki izin akses (*permission*) `755` atau `775` agar CodeIgniter 4 dapat menyimpan *session* dan *log* dengan lancar.

Dengan alur `deploy.yml` ini, setiap pembaruan kode di GitHub langsung teruji dependensinya dan terpasang rapi ke *shared hosting* hanya dalam hitungan menit—tanpa lagi repot mengunggah file satu per satu secara manual.
