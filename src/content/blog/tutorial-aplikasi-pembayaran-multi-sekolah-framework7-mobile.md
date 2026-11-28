---
title: "Membangun Aplikasi Pembayaran Multi-Sekolah Satu Yayasan dengan Laravel: Klien Mobile Hibrida & PWA Menggunakan Framework7 dan Konsumsi RESTful API (Bagian 6)"
description: "Panduan praktisi rekayasa sistem membangun aplikasi mobile Android, iOS, dan PWA untuk wali murid serta kasir lapangan menggunakan Framework7 v8, Dom7, Capacitor, dan konsumsi RESTful API Laravel Sanctum."
pubDate: 2026-11-29
updatedDate: 2026-11-29
category: "Rekayasa Sistem"
tags:
  - Framework7
  - Mobile Development
  - PWA
  - Laravel Sanctum
  - RESTful API
  - Capacitor
  - Tutorial Berseri
featured: true
draft: false
cover: "/images/articles/aplikasi-pembayaran-multi-sekolah-laravel-part6.svg"
coverAlt: "Mockup antarmuka aplikasi mobile Framework7 yang mengonsumsi RESTful API Laravel Sanctum untuk pembayaran multi-sekolah yayasan"
seoTitle: "Aplikasi Pembayaran Multi-Sekolah: Klien Mobile Framework7 & REST API (Bagian 6) — MAS-AGUS"
seoDescription: "Tutorial berseri Bagian 6: membangun klien mobile hibrida Framework7 untuk memeriksa tagihan siswa, melakukan pelunasan multi-pos via RESTful API Sanctum, dan kompilasi PWA/Capacitor."
focusKeyword: "Framework7 RESTful API Laravel Multi-Sekolah"
lang: "id"
translationSlug: "multi-school-payment-system-framework7-hybrid-mobile-client-part-6"
---

> **Dokumentasi Rekayasa Perangkat Lunak & Tutorial Berseri (Bagian 6 — Integrasi Mobile)**  
> **Penulis:** Agus Sifaunajah (MAS-AGUS)  
> **Prasyarat Pengetahuan:** Telah menyelesaikan [Bagian 1: Basis Data MySQL](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-database), [Bagian 2: Eloquent Multi-Tenant Scope](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-eloquent-scope), [Bagian 3: Billing Engine & Transaksi ACID](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-billing-transaksi), [Bagian 4: Kuitansi PDF, WA Gateway & Dasbor](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-pdf-wa-dashboard), dan [Bagian 5: RESTful API & Laravel Sanctum](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-rest-api).  
> **Target Luaran Sistem:** Aplikasi klien mobile hibrida (iOS Cupertino, Android Material, & PWA) berbasis **Framework7** yang terhubung langsung ke endpoint `/api/v1` dengan autentikasi Bearer Token, penyisipan header `X-School-Code`, pelunasan multi-pos, dan ketahanan *offline-first*.

---

## 1. Pendahuluan: Menjembatani Mesin Backend Laravel ke Genggaman Pengguna

Dalam lima episode terdahulu, kita telah merampungkan keseluruhan arsitektur server dan gerbang komunikasi terdistribusi untuk sistem pembayaran multi-sekolah yayasan:
* **Lapisan Data & Isolasi (Bagian 1–2)**: Skema MySQL 3NF presisi `DECIMAL(12, 2)` dengan isolasi otomatis *Multi-Tenant* via `SchoolScope` dan Trait `BelongsToSchool`.
* **Lapisan Transaksi & Pelaporan (Bagian 3–4)**: Mesin penagihan *cascading*, penguncian baris pesimistik `lockForUpdate()`, cetak kuitansi PDF berverifikasi, antrean WhatsApp Gateway non-blocking, serta dasbor konsolidasi yayasan.
* **Lapisan Interoperabilitas (Bagian 5)**: Gerbang [RESTful API Stateless (`/api/v1`) dengan Laravel Sanctum](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-rest-api) dan `Eloquent API Resources`.

Namun, sebagus apa pun API di atas kertas, nilainya baru benar-benar dirasakan ketika ia hadir di layar ponsel pintar pengguna akhir. Dalam pengalaman saya mendampingi yayasan pendidikan dan instansi daerah, ada dua aktor lapangan yang sangat bergantung pada aplikasi mobile:
1. **Kasir Keliling / Petugas Pemungut Lapangan**: Petugas yang mendatangi unit sekolah cabang atau acara pertemuan wali murid untuk melayani pembayaran secara cepat tanpa harus membuka laptop berat.
2. **Wali Murid**: Orang tua yang ingin memantau tagihan SPP putra-putrinya di unit TK, SD, SMP, maupun SMA secara mandiri, memilih pos yang hendak dibayar, dan langsung mengunduh kuitansi PDF resmi.

Di sinilah pilihan pragmatis saya jatuh pada **Framework7**—sebagaimana alasan filosofis dan arsitektural yang telah saya paparkan dalam artikel [Mengenal Framework7: Membangun Aplikasi Mobile Hibrida dan PWA Berkinerja Tinggi](/blog/mengenal-framework-7-aplikasi-mobile-hibrida). Dengan standar web terbuka (HTML5, CSS3, JavaScript), satu basis kode Framework7 dapat berjalan instan sebagai **Progressive Web App (PWA)** sekaligus dikemas menjadi paket **Android APK / iOS IPA** melalui Capacitor.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│        ARSITEKTUR END-TO-END: FRAMEWORK7 CLIENT ↔ LARAVEL SANCTUM API       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  [KLIEN MOBILE FRAMEWORK7]                                                  │
│  ├─ UI Engine   : iOS Cupertino / Android Material (60 fps CSS3)            │
│  ├─ DOM Engine  : Dom7 (< 5 KB) & Virtual List                              │
│  ├─ API Wrapper : apiClient.js (Inject Bearer Token + X-School-Code)        │
│  └─ Offline     : Service Worker Cache + IndexedDB                          │
│         │                                                                   │
│         │ HTTPS JSON (POST /auth/token, GET /bills, POST /payments)         │
│         ▼                                                                   │
│  [GERBANG API LARAVEL (BAGIAN 5)]                                           │
│  ├─ Middleware  : throttle:api -> auth:sanctum -> resolve.api.tenant        │
│  ├─ Services    : PaymentService (ACID lockForUpdate) -> WA Queue Job       │
│  └─ Database    : MySQL 8.0 InnoDB (Isolated via SchoolScope)               │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Langkah 1: Inisialisasi Proyek Framework7 + Vite

Pastikan Node.js (versi 18+) telah terpasang di mesin pengembangan Anda. Kita dapat menginisialisasi proyek Framework7 menggunakan CLI resmi atau bundler Vite agar struktur proyek modular dan ringan:

```bash
npm create framework7@latest yayasan-pay-mobile
```

Saat wizard interaktif muncul, pilih konfigurasi yang paling ringkas dan berkinerja tinggi:
* **App type**: *Simple web app / PWA (atau Capacitor for Android/iOS)*
* **Framework**: *Framework7 Core (Vanilla JS)* — agar bebas dari beban *virtual DOM overhead* berlebih, atau *Vue/React* jika tim Anda sudah terbiasa dengannya. Pada tutorial ini, kita menggunakan **Framework7 Core dengan Component Templates (`.f7`)** yang sangat bersih dan cepat.
* **Bundler**: *Vite*

Masuk ke direktori proyek dan jalankan server pengembangan:

```bash
cd yayasan-pay-mobile
npm install
npm run dev
```

---

## 3. Langkah 2: Membangun HTTP API Client Multi-Tenant (`src/js/apiClient.js`)

Ini adalah modul terpenting di sisi klien. Sebagaimana kita rancang pada **Bagian 5**, backend Laravel kita bersifat *stateless* dan mengandalkan dua header krusial:
1. `Authorization: Bearer <Sanctum_Token>`
2. `X-School-Code: <Kode_Unit_Sekolah>` (khusus bagi admin yayasan yang berpindah antar-unit, atau identifikasi tenant eksplisit).

Buat berkas `src/js/apiClient.js` untuk membungkus seluruh permintaan HTTP agar kita tidak pernah mengulang penyisipan header di setiap halaman:

```javascript
// src/js/apiClient.js
const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://127.0.0.1:8000/api/v1';

class ApiClient {
  getToken() {
    return localStorage.getItem('sanctum_token');
  }

  getSchoolCode() {
    return localStorage.getItem('active_school_code') || '';
  }

  setSession(token, user, schoolCode = '') {
    localStorage.setItem('sanctum_token', token);
    localStorage.setItem('auth_user', JSON.stringify(user));
    if (schoolCode) {
      localStorage.setItem('active_school_code', schoolCode);
    }
  }

  clearSession() {
    localStorage.removeItem('sanctum_token');
    localStorage.removeItem('auth_user');
    localStorage.removeItem('active_school_code');
  }

  async request(endpoint, options = {}) {
    const token = this.getToken();
    const schoolCode = this.getSchoolCode();

    const headers = {
      'Accept': 'application/json',
      'Content-Type': 'application/json',
      ...(options.headers || {}),
    };

    if (token) {
      headers['Authorization'] = `Bearer ${token}`;
    }

    if (schoolCode) {
      headers['X-School-Code'] = schoolCode;
    }

    const response = await fetch(`${API_BASE_URL}${endpoint}`, {
      ...options,
      headers,
    });

    const payload = await response.json().catch(() => ({}));

    // Tangani token kedaluwarsa atau dicabut secara terpusat
    if (response.status === 401) {
      this.clearSession();
      window.dispatchEvent(new CustomEvent('auth:expired'));
      throw new Error(payload.message || 'Sesi berakhir. Silakan masuk kembali.');
    }

    if (!response.ok) {
      const firstValidationError = payload.errors
        ? Object.values(payload.errors).flat()[0]
        : null;
      throw new Error(firstValidationError || payload.message || 'Terjadi kesalahan pada server.');
    }

    return payload;
  }

  login(email, password, deviceName = 'Framework7-Mobile-Client') {
    return this.request('/auth/token', {
      method: 'POST',
      body: JSON.stringify({ email, password, device_name: deviceName }),
    });
  }

  getStudentBills(nis, status = 'unpaid') {
    const query = status ? `?status=${encodeURIComponent(status)}` : '';
    return this.request(`/students/${encodeURIComponent(nis)}/bills${query}`, {
      method: 'GET',
    });
  }

  submitPayment(studentId, paymentMethod, allocations, notes = '') {
    return this.request('/payments', {
      method: 'POST',
      body: JSON.stringify({
        student_id: studentId,
        payment_method: paymentMethod,
        notes,
        allocations,
      }),
    });
  }
}

export const apiClient = new ApiClient();
```

> [!CAUTION]
> **Catatan Keamanan Penyimpanan Token:**  
> Untuk versi PWA yang berjalan di browser publik, idealnya backend menggunakan mekanisme cookie `HttpOnly` Sanctum SPA jika satu domain induk. Namun, untuk aplikasi mobile hibrida lintas-domain yang dikemas via Capacitor (Android/iOS), saat menaikkan aplikasi ke produksi, gantilah `localStorage` di atas dengan **Capacitor Preferences / Secure Storage Plugin** agar token tersimpan di *Keystore* Android atau *Keychain* iOS yang terenkripsi oleh perangkat keras.

---

## 4. Langkah 3: Halaman Autentikasi & Pengunci Konteks Tenant (`src/pages/login.f7`)

Mari kita rancang layar masuk (*Login Screen*) menggunakan komponen *native* Framework7. Perhatikan bagaimana kita menyertakan input opsional **Kode Unit Sekolah (`X-School-Code`)** bagi pengurus yayasan atau membiarkannya otomatis terkunci pada `school_id` milik kasir unit:

```html
<!-- src/pages/login.f7 -->
<template>
  <div class="page no-navbar no-toolbar no-swipeback" data-name="login">
    <div class="page-content login-screen-content">
      <div class="login-screen-title">YayasanPay Mobile</div>
      <p class="text-align-center text-color-gray padding-horizontal">
        Portal Kasir Lapangan &amp; Wali Murid Terpadu
      </p>

      <form id="login-form">
        <div class="list">
          <ul>
            <li class="item-content item-input">
              <div class="item-inner">
                <div class="item-title item-label">Email Akun</div>
                <div class="item-input-wrap">
                  <input type="email" name="email" placeholder="kasir.smp@yayasan.ac.id" required />
                </div>
              </div>
            </li>
            <li class="item-content item-input">
              <div class="item-inner">
                <div class="item-title item-label">Kata Sandi</div>
                <div class="item-input-wrap">
                  <input type="password" name="password" placeholder="Masukkan kata sandi" required />
                </div>
              </div>
            </li>
            <li class="item-content item-input">
              <div class="item-inner">
                <div class="item-title item-label">Kode Unit (Opsional Admin Yayasan)</div>
                <div class="item-input-wrap">
                  <input type="text" name="school_code" placeholder="Contoh: SMP-IT" />
                </div>
              </div>
            </li>
          </ul>
        </div>

        <div class="block">
          <button type="submit" class="button button-fill button-large color-deeporange">
            Masuk ke Sistem
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script>
import { apiClient } from '../js/apiClient.js';

export default (props, { $f7, $on, $f7router }) => {
  $on('pageInit', () => {
    const formEl = document.getElementById('login-form');

    formEl.addEventListener('submit', async (e) => {
      e.preventDefault();
      const formData = $f7.form.convertToData('#login-form');

      $f7.dialog.preloader('Mengautentikasi ke Sanctum API...');

      try {
        const res = await apiClient.login(formData.email, formData.password);
        apiClient.setSession(
          res.data.access_token,
          res.data.user,
          formData.school_code?.trim().toUpperCase()
        );

        $f7.dialog.close();
        $f7.toast.create({
          text: `Selamat datang, ${res.data.user.name}`,
          closeTimeout: 2000,
        }).open();

        $f7router.navigate('/bills/', { clearPreviousHistory: true });
      } catch (err) {
        $f7.dialog.close();
        $f7.dialog.alert(err.message, 'Gagal Masuk');
      }
    });
  });

  return $render;
};
</script>
```

---

## 5. Langkah 4: Pencarian Tagihan & Pelunasan Multi-Pos (`src/pages/bills.f7`)

Sekarang kita bangun layar utama kasir lapangan dan wali murid. Halaman ini mengonsumsi dua endpoint inti dari **Bagian 5**:
1. `GET /api/v1/students/{nis}/bills?status=unpaid` untuk menampilkan tagihan aktif beserta rincian periode dan sisa tunggakan.
2. `POST /api/v1/payments` untuk mengeksekusi transaksi ACID (`PaymentService::processPayment`) lengkap dengan dukungan pelunasan sebagian (*cicilan*) maupun gabungan banyak tagihan dalam satu ketukan tombol!

Perhatikan bagaimana kita menerapkan **sanitasi teks** (`escapeHtml`) sebelum menyisipkan data ke dalam DOM untuk menutup celah Cross-Site Scripting (XSS):

```html
<!-- src/pages/bills.f7 -->
<template>
  <div class="page" data-name="bills">
    <div class="navbar">
      <div class="navbar-bg"></div>
      <div class="navbar-inner">
        <div class="title">Pembayaran Tagihan</div>
        <div class="right">
          <a href="#" class="link icon-only" id="btn-logout" title="Keluar">
            <i class="f7-icons">square_arrow_right</i>
          </a>
        </div>
      </div>
    </div>

    <!-- Bottom Toolbar: Ringkasan Total & Tombol Eksekusi -->
    <div class="toolbar toolbar-bottom">
      <div class="toolbar-inner padding-horizontal">
        <div>
          <small class="text-color-gray display-block">Total Terpilih</small>
          <strong id="total-selected-label" class="text-color-blue">Rp 0</strong>
        </div>
        <button id="btn-pay-now" class="button button-fill color-green" disabled>
          Bayar Sekarang
        </button>
      </div>
    </div>

    <div class="page-content">
      <!-- Form Pencarian NIS Siswa -->
      <div class="block-title">Cari Data Siswa</div>
      <div class="list list-strong-ios list-inset-ios">
        <ul>
          <li class="item-content item-input">
            <div class="item-inner">
              <div class="item-title item-label">Nomor Induk Siswa (NIS)</div>
              <div class="item-input-wrap display-flex align-items-center">
                <input type="text" id="input-nis" placeholder="Contoh: SMP-2001" />
                <button id="btn-search-nis" class="button button-small button-fill margin-left">
                  Cari
                </button>
              </div>
            </div>
          </li>
        </ul>
      </div>

      <!-- Identitas Siswa -->
      <div id="student-card" class="card display-none">
        <div class="card-content card-content-padding">
          <div class="font-weight-bold" id="student-name-display">-</div>
          <div class="text-color-gray" id="student-nis-display">-</div>
        </div>
      </div>

      <!-- Daftar Tagihan Interaktif -->
      <div class="block-title">Daftar Tagihan Aktif</div>
      <div class="list media-list list-strong-ios list-inset-ios" id="bills-container">
        <ul>
          <li class="item-content">
            <div class="item-inner text-color-gray">
              Masukkan NIS siswa untuk memuat tagihan dari server.
            </div>
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<script>
import { apiClient } from '../js/apiClient.js';

// Helper sanitasi output untuk mencegah celah XSS
const escapeHtml = (unsafe) => {
  return String(unsafe ?? '')
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#039;');
};

export default (props, { $f7, $on, $f7router }) => {
  let currentStudent = null;
  let loadedBills = [];

  const formatRupiah = (num) => 'Rp ' + Number(num).toLocaleString('id-ID');

  const recalculateTotal = () => {
    const checkboxes = document.querySelectorAll('.bill-checkbox:checked');
    let total = 0;

    checkboxes.forEach((cb) => {
      const billId = cb.value;
      const amountInput = document.querySelector(`.bill-amount-input[data-bill-id="${billId}"]`);
      total += Number(amountInput?.value || 0);
    });

    document.getElementById('total-selected-label').textContent = formatRupiah(total);
    document.getElementById('btn-pay-now').disabled = total <= 0;
  };

  const renderBills = (bills) => {
    const container = document.querySelector('#bills-container ul');

    if (!bills.length) {
      container.innerHTML = `
        <li class="item-content">
          <div class="item-inner text-color-green">
            Tidak ada tunggakan tagihan aktif untuk siswa ini.
          </div>
        </li>`;
      recalculateTotal();
      return;
    }

    container.innerHTML = bills.map((bill) => {
      const title = escapeHtml(bill.payment_type);
      const period = bill.period?.month ? ` (Bulan ${bill.period.month}/${bill.period.year})` : '';
      const remaining = Number(bill.remaining_balance);

      return `
        <li>
          <label class="item-checkbox item-content">
            <input type="checkbox" class="bill-checkbox" value="${bill.bill_id}" />
            <i class="icon icon-checkbox"></i>
            <div class="item-inner">
              <div class="item-title-row">
                <div class="item-title">${title}${period}</div>
                <div class="item-after">${escapeHtml(bill.status)}</div>
              </div>
              <div class="item-subtitle">Sisa Kewajiban: ${formatRupiah(remaining)}</div>
              <div class="item-text margin-top-half">
                <input
                  type="number"
                  class="bill-amount-input"
                  data-bill-id="${bill.bill_id}"
                  value="${remaining}"
                  max="${remaining}"
                  min="1000"
                  style="border:1px solid #cbd5e1; border-radius:6px; padding:4px 8px; width:150px;"
                />
              </div>
            </div>
          </label>
        </li>`;
    }).join('');

    document.querySelectorAll('.bill-checkbox, .bill-amount-input').forEach((el) => {
      el.addEventListener('change', recalculateTotal);
      el.addEventListener('input', recalculateTotal);
    });

    recalculateTotal();
  };

  $on('pageInit', () => {
    // Redirect otomatis jika sesi API kedaluwarsa
    window.addEventListener('auth:expired', () => {
      $f7router.navigate('/login/', { clearPreviousHistory: true });
    });

    document.getElementById('btn-search-nis').addEventListener('click', async () => {
      const nis = document.getElementById('input-nis').value.trim();
      if (!nis) return $f7.dialog.alert('Silakan masukkan NIS siswa terlebih dahulu.');

      $f7.dialog.preloader('Mengambil data tagihan...');
      try {
        const res = await apiClient.getStudentBills(nis, '');
        currentStudent = res.student;
        loadedBills = res.data.filter((b) => b.status !== 'paid');

        document.getElementById('student-card').classList.remove('display-none');
        document.getElementById('student-name-display').textContent = currentStudent.full_name;
        document.getElementById('student-nis-display').textContent = `NIS: ${currentStudent.nis}`;

        renderBills(loadedBills);
        $f7.dialog.close();
      } catch (err) {
        $f7.dialog.close();
        $f7.dialog.alert(err.message, 'Pencarian Gagal');
      }
    });

    document.getElementById('btn-pay-now').addEventListener('click', async () => {
      if (!currentStudent) return;

      const allocations = [];
      document.querySelectorAll('.bill-checkbox:checked').forEach((cb) => {
        const billId = Number(cb.value);
        const amount = Number(
          document.querySelector(`.bill-amount-input[data-bill-id="${billId}"]`).value
        );
        if (amount > 0) allocations.push({ bill_id: billId, amount });
      });

      $f7.dialog.confirm('Konfirmasi pencatatan pelunasan via REST API?', 'Konfirmasi Bayar', async () => {
        $f7.dialog.preloader('Memproses transaksi ACID...');
        try {
          const res = await apiClient.submitPayment(
            currentStudent.id,
            'qris',
            allocations,
            'Pelunasan melalui Klien Mobile Framework7'
          );

          $f7.dialog.close();
          const trx = res.data;

          $f7.dialog.alert(
            `Kuitansi: <strong>${escapeHtml(trx.receipt_number)}</strong><br>` +
            `Total: <strong>${formatRupiah(trx.total_amount)}</strong><br><br>` +
            `<a href="${escapeHtml(trx.receipt_pdf_url)}" class="external" target="_blank">Unduh Kuitansi PDF Resmi</a>`,
            'Pembayaran Berhasil!'
          );

          // Segarkan daftar tagihan setelah pelunasan
          document.getElementById('btn-search-nis').click();
        } catch (err) {
          $f7.dialog.close();
          $f7.dialog.alert(err.message, 'Transaksi Ditolak');
        }
      });
    });

    document.getElementById('btn-logout').addEventListener('click', () => {
      apiClient.clearSession();
      $f7router.navigate('/login/', { clearPreviousHistory: true });
    });
  });

  return $render;
};
</script>
```

---

## 6. Langkah 5: Ketahanan PWA Offline & Kompilasi APK via Capacitor

Di wilayah pinggiran atau area gedung sekolah yang memiliki sinyal seluler kurang stabil—sebuah tantangan kesenjangan infrastruktur yang pernah saya ulas pada [Kesenjangan Penerapan ICT di Pemerintah Pusat dan Daerah](/blog/kesenjangan-penerapan-ict-di-pemerintah-pusat-dan-daerah)—aplikasi mobile tidak boleh lumpuh total saat aset tampilan dimuat ulang.

### A. Mengaktifkan PWA & Caching Aset
Dengan menambahkan plugin `vite-plugin-pwa`, seluruh aset antarmuka Framework7 (HTML, CSS, font ikon, dan berkas JS) akan ter-*cache* secara permanen di peramban ponsel. Kasir maupun wali murid dapat membuka aplikasi seketika tanpa menunggu pengunduhan ulang aset, sementara permintaan data tagihan tetap ditarik segar dari RESTful API Laravel.

### B. Kompilasi ke Paket Native Android / iOS (Capacitor)
Jika yayasan menghendaki distribusi aplikasi terpasang (*installable*) di ponsel petugas loket atau Google Play Store, tambahkan **Capacitor** pada proyek Framework7 Anda:

```bash
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init "YayasanPay Mobile" "id.ac.yayasan.pay" --web-dir=dist
npm run build
npx cap add android
npx cap sync android
```

> [!IMPORTANT]
> **Konfigurasi CORS di Sisi Laravel (`config/cors.php`):**  
> Saat aplikasi Framework7 berjalan di dalam WebView Capacitor Android atau iOS, *origin* permintaan HTTP berasal dari `http://localhost` (Android) atau `capacitor://localhost` (iOS). Pastikan Anda mendaftarkan keduanya di dalam `allowed_origins` pada berkas `config/cors.php` di proyek Laravel Bagian 5 agar permintaan tidak diblokir oleh kebijakan *Cross-Origin Resource Sharing*!

```php
// config/cors.php pada Backend Laravel
'paths' => ['api/*', 'sanctum/csrf-cookie'],
'allowed_methods' => ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
'allowed_origins' => [
    'https://pay.yayasan.ac.id',
    'http://localhost',
    'capacitor://localhost',
],
'allowed_headers' => ['Content-Type', 'Authorization', 'X-School-Code', 'Accept'],
```

---

## 7. Penutup: Ekosistem End-to-End yang Utuh dan Siap Produksi

Dengan tuntasnya **Bagian 6** ini, perjalanan rekayasa perangkat lunak seri aplikasi pembayaran multi-sekolah kita telah mencapai siklus **End-to-End Full-Stack** yang paripurna:

1. **[Bagian 1 — Basis Data MySQL](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-database)**: Normalisasi 3NF, tipe presisi `DECIMAL(12, 2)`, dan integritas referensial `ON DELETE RESTRICT`.
2. **[Bagian 2 — Multi-Tenant Eloquent Global Scope](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-eloquent-scope)**: Isolasi data lintas unit otomatis melalui `SchoolScope` dan Trait `BelongsToSchool`.
3. **[Bagian 3 — Billing Engine & Transaksi Kasir ACID](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-billing-transaksi)**: Kalkulasi tarif beasiswa bertingkat, pencatatan cicilan, serta `lockForUpdate()`.
4. **[Bagian 4 — Kuitansi PDF, WA Gateway & Dasbor Eksekutif](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-pdf-wa-dashboard)**: Penerbitan kuitansi resmi, antrean notifikasi non-blocking, dan analitik yayasan terpadu.
5. **[Bagian 5 — RESTful API & Laravel Sanctum](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-rest-api)**: Lapisan API *stateless* terversi (`/api/v1`) dengan Bearer Token, API Resources, dan Rate Limiting.
6. **Bagian 6 (Artikel Ini — Klien Mobile Framework7)**: Antarmuka mobile hibrida Android, iOS, dan PWA yang mengonsumsi RESTful API secara aman, ringan, dan responsif.

Arsitektur *decoupled* ini membuktikan bahwa fondasi rekayasa sistem yang disiplin memungkinkan sebuah institusi pendidikan berkembang secara bertahap—dari sekadar pencatatan kasir web internal hingga layanan mobile terintegrasi tanpa pernah merombak ulang logika inti bisnisnya.

---

## Catatan Kaki & Tautan Terkait

1. **Dokumentasi Resmi Framework7**: Referensi komponen UI Cupertino/Material, Dom7, dan Router tersedia di [Framework7 Documentation](https://framework7.io/docs/).
2. **Dokumentasi Resmi Capacitor**: Panduan kompilasi aplikasi web menuju Android dan iOS di [Capacitor by Ionic](https://capacitorjs.com/docs).
3. **Artikel Pengantar Framework7**: [Mengenal Framework7: Membangun Aplikasi Mobile Hibrida dan PWA Berkinerja Tinggi Berbasis Standar Web](/blog/mengenal-framework-7-aplikasi-mobile-hibrida).
4. **Seri Lengkap Aplikasi Pembayaran Multi-Sekolah Laravel**:
   - [Bagian 1: Analisis Kebutuhan dan Perancangan Basis Data MySQL](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-database)
   - [Bagian 2: Migrasi Skema, Model Eloquent, dan Multi-Tenant Global Scope](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-eloquent-scope)
   - [Bagian 3: Billing Generation Engine, Tarif Beasiswa, dan Transaksi Kasir ACID](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-billing-transaksi)
   - [Bagian 4: Kuitansi PDF Dinamis, Integrasi WhatsApp Gateway, dan Dasbor Eksekutif](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-pdf-wa-dashboard)
   - [Bagian 5: Arsitektur RESTful API, Laravel Sanctum, dan Integrasi Klien Terdistribusi](/blog/tutorial-aplikasi-pembayaran-multi-sekolah-laravel-rest-api)
5. **Kajian Infrastruktur & Keamanan MAS-AGUS Knowledge Hub**:
   - [Menghadapi Badai Siber: Refleksi Kritis atas Kerentanan Infrastruktur Digital Indonesia](/blog/menghadapi-badai-siber-refleksi-kritis-infrastruktur-digital-indonesia)
   - [Transformasi Digital dalam Sistem Informasi: Mengatasi Sistem Silo Melalui Tata Kelola SPBE dan Integrasi REST API](/blog/transformasi-digital-dalam-sistem-informasi)
