---
title: "Membuat Website Pribadi dengan AngularJS: Panduan Praktisi, Arsitektur MVC Klien, dan Refleksi Kritis di Era Modern"
description: "Panduan praktis membangun website portofolio pribadi Single Page Application (SPA) menggunakan AngularJS 1.8 tanpa build-step: implementasi $scope, ngRoute, $http, validasi formulir, dan catatan trade-off SEO."
pubDate: 2026-12-04
updatedDate: 2026-12-04
category: "Tutorials"
tags:
  - AngularJS
  - Frontend Development
  - Tutorials
  - JavaScript
  - Single Page Application
  - Web Architecture
featured: false
draft: false
cover: "/images/articles/website-pribadi-angularjs.svg"
coverAlt: "Diagram arsitektur MVC klien dan kode AngularJS 1.8 untuk pembuatan website pribadi tanpa build step"
seoTitle: "Membuat Website Pribadi dengan AngularJS: Panduan Praktisi — MAS-AGUS"
seoDescription: "Pelajari cara membuat website portofolio pribadi menggunakan AngularJS (1.x): struktur proyek, ngRoute SPA, $http JSON, validasi formulir, dan catatan kritis SEO."
focusKeyword: "Membuat Website Pribadi dengan AngularJS"
lang: "id"
translationSlug: "building-a-personal-website-with-angularjs-practitioner-guide"
---

> **Kolom Panduan Praktisi & Refleksi Arsitektural (Model 2)**  
> **Penulis:** Agus Sifaunajah (MAS-AGUS)  
> **Fokus Bahasan:** Rekayasa Antarmuka Klien (*Client-Side MVC*), AngularJS 1.8, Routing SPA (`ngRoute`), *Two-Way Data Binding*, dan Evaluasi Trade-Off Teknologi.

---

## Mengapa Masih Membahas AngularJS di Tengah Dominasi Framework Modern?

Di ruang kelas laboratorium pemrograman web maupun saat berdiskusi dengan mahasiswa tingkat akhir, ada satu pertanyaan kritis yang kerap muncul ketika saya menyinggung topik **AngularJS (versi 1.x)**: *"Pak Agus, bukankah Google sudah menghentikan dukungan resmi (End of Life) AngularJS sejak Desember 2021? Mengapa kita masih perlu mempelajari cara membangun website menggunakan AngularJS?"*

Sebagai akademisi sekaligus praktisi sistem informasi, saya selalu menjawab pertanyaan tersebut dengan kejujuran teknis yang objektif: **untuk proyek komersial baru berskala besar atau portal publik yang mengejar peringkat SEO puncak, Anda tidak disarankan memulai dari AngularJS 1.x—gunakanlah Angular modern, Vue, atau arsitektur Jamstack**. Hal ini sudah saya bedah secara mendalam dalam kajian [Evolusi Framework Angular: Dari Pelopor Dua Arah AngularJS Menuju Arsitektur Enterprise Modern](/blog/transformasi-dan-perkembangan-fitur-angularjs).

Namun, ada **tiga alasan pragmatis dan pedagogis** mengapa menguasai pembuatan website pribadi dengan AngularJS tetap memiliki nilai tinggi:
1. **Nol Hambatan Kompilasi (*Zero Build-Step*)**: Tidak seperti kerangka kerja modern yang menuntut instalasi Node.js, npm, Vite, atau Webpack seukuran ratusan megabita, AngularJS cukup dipanggil melalui satu baris `<script>` CDN di dalam berkas HTML biasa.
2. **Laboratorium Murni Pola MVC Sisi Klien**: Mahasiswa dapat melihat secara kasat mata bagaimana pola *Model-View-Controller* bekerja di dalam peramban—mulai dari `$scope`, direktif deklaratif (`ng-repeat`, `ng-model`), hingga layanan injeksi dependensi (`$http`). Pemahaman nalar arsitektur dasar ini jauh lebih berharga daripada sekadar menyalin sintaks modern dari AI, sebagaimana saya tekankan pada esai [Tantangan Dosen TI di Era Artificial Intelligence](/blog/tantangan-dosen-ti-di-era-artificial-intelligence).
3. **Pemeliharaan Sistem Warisan (*Legacy Maintenance*)**: Hingga hari ini, masih banyak dasbor intranet instansi daerah, portal kampus, dan aplikasi internal UMKM di Indonesia yang berjalan di atas AngularJS 1.x dan membutuhkan tenaga pengembang yang memahami cara kerjanya.

Dalam panduan praktisi ini, saya akan memandu Anda membangun sebuah **Website Pribadi & Portofolio Akademik** berbasis AngularJS 1.8 secara terstruktur, rapi, dan dapat langsung dijalankan di server lokal (Laragon, XAMPP, atau ekstensi Live Server).

---

## Arsitektur Website Pribadi Single Page Application (SPA)

Sebelum menuliskan baris kode, mari kita pahami terlebih dahulu bagaimana AngularJS mengorkestrasi perpindahan halaman tanpa memuat ulang peramban (*full page reload*):

```
┌─────────────────────────────────────────────────────────────────────────────┐
│               ARSITEKTUR WEBSITE PRIBADI ANGULARJS (1.8 SPA)                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  [index.html (App Shell)] ──> Memuat angular.min.js + angular-route.min.js  │
│         │                                                                   │
│         ├── Rute #/          ──> [views/home.html]     (ProfileController)  │
│         ├── Rute #/projects  ──> [views/projects.html] (ProjectsController) │
│         └── Rute #/contact   ──> [views/contact.html]  (ContactController)  │
│                                         │                                   │
│                                         ▼ $http.get('data/portfolio.json')  │
│                                 [data/portfolio.json]                       │
│                                 (Sumber Data Terpisah dari Tampilan HTML)   │
└─────────────────────────────────────────────────────────────────────────────┘
```

Dengan memisahkan data ke dalam berkas `data/portfolio.json`, Anda tidak perlu menyentuh kode HTML setiap kali ingin menambahkan proyek baru atau memperbarui daftar publikasi.

---

## Langkah 1: Menyiapkan Struktur Direktori Proyek

Buat sebuah folder baru di direktori web server lokal Anda (misalnya `D:\laragon8\www\web-pribadi-angularjs`) dengan susunan berkas berikut:

```text
web-pribadi-angularjs/
├── index.html
├── css/
│   └── style.css
├── data/
│   └── portfolio.json
├── js/
│   └── app.js
└── views/
    ├── home.html
    ├── projects.html
    └── contact.html
```

---

## Langkah 2: Menyusun Sumber Data Terstruktur (`data/portfolio.json`)

Dalam rekayasa perangkat lunak yang baik, kita memisahkan lapisan data (*Model*) dari lapisan tampilan (*View*). Buat berkas `data/portfolio.json`:

```json
{
  "profile": {
    "name": "Agus Sifaunajah",
    "title": "Akademisi & Arsitek Sistem Informasi",
    "bio": "Dosen Sistem Informasi dan praktisi rekayasa perangkat lunak yang berfokus pada tata kelola SPBE, arsitektur REST API, dan infrastruktur jaringan.",
    "email": "agus.syifa@unwaha.ac.id",
    "location": "Jombang, Jawa Timur"
  },
  "projects": [
    {
      "id": 1,
      "title": "Sistem Pembayaran Multi-Sekolah Yayasan",
      "category": "Laravel & MySQL",
      "year": 2026,
      "summary": "Arsitektur multi-tenant single-database dengan Eloquent Global Scope, transaksi ACID, dan integrasi RESTful API."
    },
    {
      "id": 2,
      "title": "Gateway Interoperabilitas Data SPBE",
      "category": "REST API",
      "year": 2024,
      "summary": "Middleware pertukaran data terdistribusi berbasis JSON dan JWT untuk menghapus duplikasi entri data pada OPD daerah."
    },
    {
      "id": 3,
      "title": "Desain Jaringan Redundan Multi-WAN Kampus",
      "category": "MikroTik",
      "year": 2025,
      "summary": "Implementasi policy routing, failover otomatis, dan WireGuard tunnel antar-gedung menggunakan RouterOS v7."
    }
  ]
}
```

---

## Langkah 3: Membangun Cangkang Utama (`index.html`)

Buka berkas `index.html`. Perhatikan dua atribut kunci di dalamnya: `ng-app="personalSiteApp"` yang menginisialisasi kendali AngularJS pada dokumen, serta `<div ng-view></div>` yang menjadi wadah dinamis tempat tampilan rute disuntikkan:

```html
<!DOCTYPE html>
<html lang="id" ng-app="personalSiteApp">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Website Pribadi — AngularJS SPA</title>
  <link rel="stylesheet" href="css/style.css" />

  <!-- AngularJS 1.8.3 & ngRoute via CDN (Zero Build-Step) -->
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-route.min.js"></script>
</head>
<body>
  <header class="navbar">
    <div class="container nav-inner">
      <a href="#!/" class="brand">MAS-AGUS</a>
      <nav class="nav-links">
        <a href="#!/">Beranda</a>
        <a href="#!/projects">Proyek</a>
        <a href="#!/contact">Kontak</a>
      </nav>
    </div>
  </header>

  <main class="container main-content">
    <!-- Konten view akan dirender secara dinamis di sini -->
    <div ng-view></div>
  </main>

  <footer class="footer">
    <div class="container">
      <p>&copy; 2026 Website Pribadi • Dibangun dengan AngularJS 1.8</p>
    </div>
  </footer>

  <script src="js/app.js"></script>
</body>
</html>
```

Tambahkan gaya dasar yang bersih pada `css/style.css` agar tampilan nyaman dibaca:

```css
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: system-ui, -apple-system, sans-serif; background: #f8fafc; color: #1e293b; line-height: 1.6; }
.container { max-width: 900px; margin: 0 auto; padding: 0 20px; }
.navbar { background: #0f172a; color: #f8fafc; padding: 16px 0; }
.nav-inner { display: flex; justify-content: space-between; align-items: center; }
.brand { font-weight: 800; font-size: 1.2rem; color: #fb7185; text-decoration: none; }
.nav-links a { color: #cbd5e1; text-decoration: none; margin-left: 20px; font-weight: 500; }
.nav-links a:hover { color: #ffffff; }
.main-content { padding: 40px 20px; min-height: 75vh; }
.card { background: #ffffff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 20px; margin-bottom: 16px; }
.badge { display: inline-block; background: #ffe4e6; color: #be123c; font-size: 0.75rem; font-weight: 700; padding: 3px 10px; border-radius: 999px; }
.input-field { width: 100%; padding: 10px 12px; border: 1px solid #cbd5e1; border-radius: 8px; margin-bottom: 12px; font-size: 1rem; }
.btn { background: #e11d48; color: #ffffff; border: none; padding: 10px 18px; border-radius: 8px; cursor: pointer; font-weight: 600; }
.btn:disabled { background: #94a3b8; cursor: not-allowed; }
.footer { text-align: center; padding: 24px 0; color: #64748b; font-size: 0.9rem; border-top: 1px solid #e2e8f0; }
```

---

## Langkah 4: Konfigurasi Modul, Routing, & Controllers (`js/app.js`)

Sekarang kita rancang otak aplikasi di `js/app.js`. Kita menggunakan *Dependency Injection* khas AngularJS untuk menyuntikkan `$routeProvider`, `$scope`, dan layanan `$http` ke dalam setiap *Controller*:

```javascript
// js/app.js
var app = angular.module('personalSiteApp', ['ngRoute']);

// 1. Konfigurasi Routing SPA
app.config(['$routeProvider', function ($routeProvider) {
  $routeProvider
    .when('/', {
      templateUrl: 'views/home.html',
      controller: 'HomeController'
    })
    .when('/projects', {
      templateUrl: 'views/projects.html',
      controller: 'ProjectsController'
    })
    .when('/contact', {
      templateUrl: 'views/contact.html',
      controller: 'ContactController'
    })
    .otherwise({
      redirectTo: '/'
    });
}]);

// 2. Service Terpusat untuk Mengambil Data JSON (Menghindari Duplikasi $http)
app.factory('PortfolioService', ['$http', function ($http) {
  var cachedData = null;

  return {
    getData: function () {
      if (cachedData) {
        return Promise.resolve(cachedData);
      }
      return $http.get('data/portfolio.json').then(function (response) {
        cachedData = response.data;
        return cachedData;
      });
    }
  };
}]);

// 3. Controller Beranda
app.controller('HomeController', ['$scope', 'PortfolioService', function ($scope, PortfolioService) {
  $scope.profile = {};
  $scope.loading = true;

  PortfolioService.getData().then(function (data) {
    $scope.profile = data.profile;
    $scope.loading = false;
    $scope.$applyAsync();
  });
}]);

// 4. Controller Daftar Proyek dengan Fitur Pencarian Real-Time
app.controller('ProjectsController', ['$scope', 'PortfolioService', function ($scope, PortfolioService) {
  $scope.projects = [];
  $scope.searchQuery = '';
  $scope.selectedCategory = '';

  PortfolioService.getData().then(function (data) {
    $scope.projects = data.projects;
    $scope.$applyAsync();
  });
}]);

// 5. Controller Formulir Kontak dengan Validasi Reaktif
app.controller('ContactController', ['$scope', function ($scope) {
  $scope.form = { name: '', email: '', message: '' };
  $scope.submitted = false;

  $scope.sendMessage = function (isValid) {
    if (!isValid) return;
    $scope.submitted = true;
    // Pada produksi, kirim payload ini ke endpoint REST API backend
    console.log('Pesan terkirim:', $scope.form);
  };
}]);
```

Perhatikan bagaimana kita membuat `PortfolioService` menggunakan pola *Factory*. Dengan caching sederhana di memori (`cachedData`), perpindahan antar-halaman antara Beranda dan Proyek tidak akan memicu permintaan HTTP berulang ke server.

---

## Langkah 5: Membuat Templat Tampilan (`views/*.html`)

Buat ketiga berkas tampilan di dalam folder `views/`. Perhatikan bagaimana direktif `ng-model` dan `filter` memungkinkan pencarian proyek secara instan tanpa menulis satu baris kode *event listener* DOM manual:

### A. `views/home.html`
```html
<section class="card">
  <p ng-if="loading">Memuat profil...</p>
  <div ng-if="!loading">
    <span class="badge">{{ profile.location }}</span>
    <h1 style="margin: 12px 0 6px;">{{ profile.name }}</h1>
    <h3 style="color: #475569; font-weight: 500; margin-bottom: 14px;">{{ profile.title }}</h3>
    <p>{{ profile.bio }}</p>
    <div style="margin-top: 20px;">
      <a href="#!/projects" class="btn" style="text-decoration: none;">Lihat Portofolio Proyek</a>
    </div>
  </div>
</section>
```

### B. `views/projects.html`
```html
<section>
  <h2 style="margin-bottom: 16px;">Portofolio &amp; Riset Terpilih</h2>

  <!-- Two-Way Data Binding untuk Pencarian & Filter Instan -->
  <div class="card">
    <input
      type="text"
      class="input-field"
      ng-model="searchQuery"
      placeholder="Cari proyek berdasarkan judul atau teknologi..."
    />
    <select class="input-field" ng-model="selectedCategory" style="margin-bottom: 0;">
      <option value="">Semua Kategori</option>
      <option value="Laravel &amp; MySQL">Laravel &amp; MySQL</option>
      <option value="REST API">REST API</option>
      <option value="MikroTik">MikroTik</option>
    </select>
  </div>

  <!-- Iterasi Proyek dengan Filter Ganda -->
  <div
    class="card"
    ng-repeat="p in projects | filter:searchQuery | filter:{category: selectedCategory}"
  >
    <span class="badge">{{ p.category }} • {{ p.year }}</span>
    <h3 style="margin: 10px 0 6px;">{{ p.title }}</h3>
    <p style="color: #475569;">{{ p.summary }}</p>
  </div>
</section>
```

### C. `views/contact.html`
```html
<section class="card">
  <h2 style="margin-bottom: 12px;">Hubungi Saya</h2>

  <div ng-if="submitted" style="background: #dcfce7; color: #166534; padding: 14px; border-radius: 8px;">
    Terima kasih, <strong>{{ form.name }}</strong>! Pesan Anda telah dicatat oleh sistem.
  </div>

  <form name="contactForm" ng-submit="sendMessage(contactForm.$valid)" ng-if="!submitted" novalidate>
    <label>Nama Lengkap</label>
    <input type="text" name="name" class="input-field" ng-model="form.name" required />

    <label>Alamat Email</label>
    <input type="email" name="email" class="input-field" ng-model="form.email" required />

    <label>Pesan</label>
    <textarea name="message" rows="4" class="input-field" ng-model="form.message" required></textarea>

    <button type="submit" class="btn" ng-disabled="contactForm.$invalid">
      Kirim Pesan
    </button>
  </form>
</section>
```

---

## Catatan Kritis Praktisi: Keamanan XSS dan Dilema SEO

Setelah aplikasi berjalan mulus di peramban lokal Anda (ingat: buka melalui server HTTP lokal seperti `http://localhost/web-pribadi-angularjs`, **bukan** lewat protokol `file:///` karena browser memblokir `$http.get` lokal akibat kebijakan CORS), ada dua catatan rekayasa yang wajib Anda camkan:

### 1. Kebersihan Keamanan Sisi Klien (*Strict Contextual Escaping*)
Secara bawaan, ekspresi `{{ variabel }}` di AngularJS otomatis melakukan *HTML escaping* sehingga aman dari injeksi skrip sederhana. Namun, sebagaimana saya ingatkan dalam esai [Menghadapi Badai Siber: Refleksi Kritis Infrastruktur Digital Indonesia](/blog/menghadapi-badai-siber-refleksi-kritis-infrastruktur-digital-indonesia), jangan pernah mem-bypass proteksi `$sce.trustAsHtml()` untuk merender input pengguna yang tidak disanitasi. Selain itu, karena AngularJS 1.x sudah tidak menerima tambalan keamanan resmi (*EOL*), hindari memakainya untuk mengelola data sensitif atau transaksi finansial publik tanpa lapisan perlindungan tambahan.

### 2. Realitas SEO dan Google AdSense pada Website Pribadi
Di sinilah banyak pengembang muda terjebak. AngularJS bekerja dengan pola **Client-Side Rendering (CSR)**: server hanya mengirim `<div ng-view></div>` kosong, lalu JavaScript di peramban baru mengambil `portfolio.json` dan merakit teks halaman.

Akibatnya:
* **Kecepatan Pemuatan Awal (*Time to First Byte / FCP*)**: Perangkat ponsel spesifikasi rendah harus mengunduh dan mengeksekusi bundel `angular.min.js` sebelum konten terbaca.
* **Risiko Indeksasi Mesin Pencari**: Untuk website pribadi yang mengandalkan artikel blog, trafik organik Google, dan monetisasi AdSense, arsitektur CSR murni jauh tertinggal dibandingkan **Static Site Generation (SSG)** yang menghasilkan HTML utuh sejak waktu kompilasi—alasan utama mengapa situs **MAS-AGUS Knowledge Hub** ini dibangun di atas [Arsitektur Jamstack dan Astro](/blog/mengoptimalkan-performa-web-dengan-jamstack-dan-astro).

---

## Penutup: Dari Eksperimen Deklaratif Menuju Kedewasaan Arsitektur

Membangun website pribadi menggunakan AngularJS adalah latihan intelektual yang sangat memuaskan. Dalam kurang dari seratus baris kode, tanpa instalasi bundler yang rumit, Anda dapat menyaksikan keajaiban *Two-Way Data Binding*, pemisahan *Controller-Service*, serta *Single Page Application* yang responsif.

Jadikan pengalaman membangun prototipe AngularJS ini sebagai batu loncatan untuk memahami mengapa industri berevolusi menuju arsitektur modern—baik menuju pengetikan ketat Angular modern, reaktivitas ringan Vue, maupun kecepatan HTML statis Astro untuk publikasi konten publik.

---

## Catatan Kaki & Tautan Terkait

1. **Dokumentasi Arsip Resmi AngularJS**: Referensi API direktif, `$scope`, dan `ngRoute` tersedia pada [AngularJS Legacy Documentation](https://docs.angularjs.org/api).
2. **Jejaring Kajian Relevan MAS-AGUS Knowledge Hub**:
   - Memahami perjalanan sejarah dan perombakan AngularJS ke Angular modern: [Evolusi Framework Angular: Dari Pelopor Dua Arah AngularJS Menuju Arsitektur Enterprise Modern](/blog/transformasi-dan-perkembangan-fitur-angularjs).
   - Mengapa website publik & blog modern lebih unggul memakai SSG: [Mengoptimalkan Performa Web Modern: Dari Monolitik Menuju Arsitektur Jamstack dan Astro](/blog/mengoptimalkan-performa-web-dengan-jamstack-dan-astro).
   - Alternatif reaktif modern yang lahir dari inspirasi direktif AngularJS: [Evolusi Framework Vue.js: Dari Eksperimen Kreatif Menuju Standar Antarmuka Reaktif Modern](/blog/transformasi-dan-perkembangan-fitur-vuejs).
   - Perspektif pedagogi komputasi di perguruan tinggi: [Tantangan Dosen TI di Era Artificial Intelligence](/blog/tantangan-dosen-ti-di-era-artificial-intelligence).
