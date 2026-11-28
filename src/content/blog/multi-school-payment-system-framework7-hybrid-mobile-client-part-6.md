---
title: "Building a Multi-School Payment System for Educational Foundations with Laravel: Hybrid Mobile & PWA Client Using Framework7 and RESTful API Integration (Part 6)"
description: "A systems engineering practitioner guide on building a cross-platform Android, iOS, and PWA mobile client for parents and field cashiers using Framework7 v8, Dom7, Capacitor, and Laravel Sanctum RESTful APIs."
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
coverAlt: "Framework7 hybrid mobile application interface mockup consuming Laravel Sanctum RESTful APIs for multi-school payments"
seoTitle: "Multi-School Payment System: Framework7 Mobile Client & REST API (Part 6) — MAS-AGUS"
seoDescription: "Step-by-step tutorial Part 6: building a Framework7 hybrid mobile client to query student bills, process multi-item payments via Sanctum RESTful APIs, and package as PWA/Capacitor."
focusKeyword: "Framework7 RESTful API Laravel Multi-School"
lang: "en"
translationSlug: "tutorial-aplikasi-pembayaran-multi-sekolah-framework7-mobile"
---

> **Software Engineering Documentation & Serial Tutorial (Part 6 — Mobile Integration)**  
> **Author:** Agus Sifaunajah (MAS-AGUS)  
> **Prerequisites:** Completion of [Part 1: MySQL Database Architecture](/en/blog/multi-school-payment-system-laravel-database-architecture-part-1), [Part 2: Eloquent Multi-Tenant Scope](/en/blog/multi-school-payment-system-laravel-eloquent-multi-tenant-part-2), [Part 3: Billing Engine & ACID Transactions](/en/blog/multi-school-payment-system-laravel-billing-engine-acid-payments-part-3), [Part 4: PDF Receipts, WA Gateway & Executive Dashboard](/en/blog/multi-school-payment-system-laravel-pdf-whatsapp-dashboard-part-4), and [Part 5: Stateless RESTful API & Laravel Sanctum](/en/blog/multi-school-payment-system-laravel-restful-api-sanctum-part-5).  
> **Target Deliverables:** A native-feeling hybrid mobile client (iOS Cupertino, Android Material, & PWA) engineered with **Framework7**, wired directly to our `/api/v1` endpoints with Bearer Token authentication, `X-School-Code` tenant header injection, multi-item bill settlement, and offline-first resilience.

---

## 1. Introduction: Bringing the Laravel Backend Engine to Mobile Devices

Across the previous five installments, we engineered the entire server-side architecture and distributed gateway for a multi-school educational foundation payment platform:
* **Data & Isolation Layer (Parts 1–2)**: A 3NF MySQL relational schema utilizing `DECIMAL(12, 2)` precision, paired with automated multi-tenant isolation via `SchoolScope` and the `BelongsToSchool` Trait.
* **Transactions & Reporting Layer (Parts 3–4)**: Cascading scholarship rate resolvers, pessimistic row locking (`lockForUpdate()`), verifiable PDF receipts, asynchronous WhatsApp notification queues, and consolidated foundation executive dashboards.
* **Interoperability Layer (Part 5)**: A production-hardened [Stateless RESTful API (`/api/v1`) with Laravel Sanctum](/en/blog/multi-school-payment-system-laravel-restful-api-sanctum-part-5) and `Eloquent API Resources`.

Yet, regardless of how elegant a backend API is, its real-world impact is realized only when it reaches the smartphones of end users. In my consultancy experience with educational foundations and regional agencies, two frontline user groups depend heavily on mobile access:
1. **Field Cashiers & Traveling Treasurers**: Staff visiting school branches or parent-teacher assemblies who must process tuition settlements swiftly without lugging heavy laptops.
2. **Parents & Guardians**: Families seeking to inspect outstanding balances across Kindergarten, Elementary, Junior High, and Senior High units, select specific items to settle, and download official PDF receipts immediately.

For this presentation tier, my pragmatic engineering choice is **Framework7**—for the architectural reasons detailed in [Introduction to Framework7: Building High-Performance Hybrid Mobile Apps and PWAs](/en/blog/introduction-to-framework7-building-hybrid-mobile-apps-and-pwa). Built on open web standards (HTML5, CSS3, JavaScript), a single Framework7 codebase runs instantaneously as an installable **Progressive Web App (PWA)** while packaging cleanly into native **Android APK / iOS IPA** binaries via Capacitor.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│        END-TO-END ARCHITECTURE: FRAMEWORK7 CLIENT ↔ LARAVEL SANCTUM API     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  [FRAMEWORK7 MOBILE CLIENT]                                                 │
│  ├─ UI Engine   : iOS Cupertino / Android Material (60 fps CSS3)            │
│  ├─ DOM Engine  : Dom7 (< 5 KB) & Virtual List                              │
│  ├─ API Wrapper : apiClient.js (Injects Bearer Token + X-School-Code)       │
│  └─ Offline     : Service Worker Cache + IndexedDB                          │
│         │                                                                   │
│         │ HTTPS JSON (POST /auth/token, GET /bills, POST /payments)         │
│         ▼                                                                   │
│  [LARAVEL API GATEWAY (PART 5)]                                             │
│  ├─ Middleware  : throttle:api -> auth:sanctum -> resolve.api.tenant        │
│  ├─ Services    : PaymentService (ACID lockForUpdate) -> WA Queue Job       │
│  └─ Database    : MySQL 8.0 InnoDB (Isolated via SchoolScope)               │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Step 1: Project Initialization with Framework7 + Vite

Ensure Node.js (v18+) is installed on your workstation. Scaffold a new Framework7 project using the official CLI with Vite for fast bundling:

```bash
npm create framework7@latest foundation-pay-mobile
```

When prompted by the interactive wizard, choose the leanest configuration:
* **App type**: *Simple web app / PWA (or Capacitor for Android/iOS)*
* **Framework**: *Framework7 Core (Vanilla JS)* — avoiding unnecessary virtual DOM overhead, utilizing Framework7's clean `.f7` single-file component templates.
* **Bundler**: *Vite*

Navigate into the project directory and start the dev server:

```bash
cd foundation-pay-mobile
npm install
npm run dev
```

---

## 3. Step 2: Engineering the Multi-Tenant HTTP API Client (`src/js/apiClient.js`)

This module acts as the communication backbone on the mobile tier. As established in **Part 5**, our Laravel API is strictly *stateless* and relies on two essential HTTP headers:
1. `Authorization: Bearer <Sanctum_Token>`
2. `X-School-Code: <Branch_Code>` (for Foundation Admins switching across branches, or explicit tenant scoping).

Create `src/js/apiClient.js` to centralize header injection and `401 Unauthorized` session interception:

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

    // Handle expired or revoked Sanctum tokens centrally
    if (response.status === 401) {
      this.clearSession();
      window.dispatchEvent(new CustomEvent('auth:expired'));
      throw new Error(payload.message || 'Session expired. Please sign in again.');
    }

    if (!response.ok) {
      const firstValidationError = payload.errors
        ? Object.values(payload.errors).flat()[0]
        : null;
      throw new Error(firstValidationError || payload.message || 'A server error occurred.');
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
> **Token Storage Security Note:**  
> For public browser PWAs sharing a parent domain, `HttpOnly` Sanctum cookies are preferable. However, for cross-origin hybrid apps packaged with Capacitor (Android/iOS), replace `localStorage` in production with the **Capacitor Preferences / Secure Storage Plugin** so tokens reside inside hardware-backed Android Keystore or iOS Keychain enclaves.

---

## 4. Step 3: Authentication Screen & Tenant Context (`src/pages/login.f7`)

Let us build the native-styled Login Screen using Framework7 components. Notice the optional **School Branch Code (`X-School-Code`)** field for foundation executives, while branch cashiers remain automatically scoped to their assigned `school_id`:

```html
<!-- src/pages/login.f7 -->
<template>
  <div class="page no-navbar no-toolbar no-swipeback" data-name="login">
    <div class="page-content login-screen-content">
      <div class="login-screen-title">FoundationPay Mobile</div>
      <p class="text-align-center text-color-gray padding-horizontal">
        Unified Field Cashier &amp; Guardian Portal
      </p>

      <form id="login-form">
        <div class="list">
          <ul>
            <li class="item-content item-input">
              <div class="item-inner">
                <div class="item-title item-label">Account Email</div>
                <div class="item-input-wrap">
                  <input type="email" name="email" placeholder="cashier.smp@foundation.edu" required />
                </div>
              </div>
            </li>
            <li class="item-content item-input">
              <div class="item-inner">
                <div class="item-title item-label">Password</div>
                <div class="item-input-wrap">
                  <input type="password" name="password" placeholder="Enter password" required />
                </div>
              </div>
            </li>
            <li class="item-content item-input">
              <div class="item-inner">
                <div class="item-title item-label">Branch Code (Optional for Foundation Admin)</div>
                <div class="item-input-wrap">
                  <input type="text" name="school_code" placeholder="e.g., SMP-IT" />
                </div>
              </div>
            </li>
          </ul>
        </div>

        <div class="block">
          <button type="submit" class="button button-fill button-large color-deeporange">
            Sign In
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

      $f7.dialog.preloader('Authenticating via Sanctum API...');

      try {
        const res = await apiClient.login(formData.email, formData.password);
        apiClient.setSession(
          res.data.access_token,
          res.data.user,
          formData.school_code?.trim().toUpperCase()
        );

        $f7.dialog.close();
        $f7.toast.create({
          text: `Welcome, ${res.data.user.name}`,
          closeTimeout: 2000,
        }).open();

        $f7router.navigate('/bills/', { clearPreviousHistory: true });
      } catch (err) {
        $f7.dialog.close();
        $f7.dialog.alert(err.message, 'Sign-In Failed');
      }
    });
  });

  return $render;
};
</script>
```

---

## 5. Step 4: Bill Lookup & Multi-Item Settlement (`src/pages/bills.f7`)

Next, we construct the primary billing interface consuming our two core endpoints from **Part 5**:
1. `GET /api/v1/students/{nis}/bills?status=unpaid` to display active invoices and remaining balances.
2. `POST /api/v1/payments` to commit ACID transactions (`PaymentService::processPayment`), supporting both partial installments and bundled multi-item settlements in a single tap!

Notice how we enforce **output sanitization** (`escapeHtml`) prior to DOM rendering to neutralize Cross-Site Scripting (XSS) vectors:

```html
<!-- src/pages/bills.f7 -->
<template>
  <div class="page" data-name="bills">
    <div class="navbar">
      <div class="navbar-bg"></div>
      <div class="navbar-inner">
        <div class="title">Tuition &amp; Fee Settlement</div>
        <div class="right">
          <a href="#" class="link icon-only" id="btn-logout" title="Sign Out">
            <i class="f7-icons">square_arrow_right</i>
          </a>
        </div>
      </div>
    </div>

    <!-- Bottom Toolbar: Selected Total & Commit Action -->
    <div class="toolbar toolbar-bottom">
      <div class="toolbar-inner padding-horizontal">
        <div>
          <small class="text-color-gray display-block">Selected Total</small>
          <strong id="total-selected-label" class="text-color-blue">Rp 0</strong>
        </div>
        <button id="btn-pay-now" class="button button-fill color-green" disabled>
          Pay Now
        </button>
      </div>
    </div>

    <div class="page-content">
      <!-- Student NIS Lookup -->
      <div class="block-title">Find Student</div>
      <div class="list list-strong-ios list-inset-ios">
        <ul>
          <li class="item-content item-input">
            <div class="item-inner">
              <div class="item-title item-label">Student ID (NIS)</div>
              <div class="item-input-wrap display-flex align-items-center">
                <input type="text" id="input-nis" placeholder="e.g., SMP-2001" />
                <button id="btn-search-nis" class="button button-small button-fill margin-left">
                  Search
                </button>
              </div>
            </div>
          </li>
        </ul>
      </div>

      <!-- Student Profile Banner -->
      <div id="student-card" class="card display-none">
        <div class="card-content card-content-padding">
          <div class="font-weight-bold" id="student-name-display">-</div>
          <div class="text-color-gray" id="student-nis-display">-</div>
        </div>
      </div>

      <!-- Interactive Invoice List -->
      <div class="block-title">Active Invoices</div>
      <div class="list media-list list-strong-ios list-inset-ios" id="bills-container">
        <ul>
          <li class="item-content">
            <div class="item-inner text-color-gray">
              Enter a Student ID (NIS) to fetch invoices from the API.
            </div>
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<script>
import { apiClient } from '../js/apiClient.js';

// Output sanitization helper against XSS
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
            No outstanding invoices remain for this student.
          </div>
        </li>`;
      recalculateTotal();
      return;
    }

    container.innerHTML = bills.map((bill) => {
      const title = escapeHtml(bill.payment_type);
      const period = bill.period?.month ? ` (Month ${bill.period.month}/${bill.period.year})` : '';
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
              <div class="item-subtitle">Remaining Balance: ${formatRupiah(remaining)}</div>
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
    window.addEventListener('auth:expired', () => {
      $f7router.navigate('/login/', { clearPreviousHistory: true });
    });

    document.getElementById('btn-search-nis').addEventListener('click', async () => {
      const nis = document.getElementById('input-nis').value.trim();
      if (!nis) return $f7.dialog.alert('Please enter a Student ID (NIS) first.');

      $f7.dialog.preloader('Fetching student invoices...');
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
        $f7.dialog.alert(err.message, 'Lookup Failed');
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

      $f7.dialog.confirm('Confirm payment settlement via REST API?', 'Confirm Payment', async () => {
        $f7.dialog.preloader('Processing ACID transaction...');
        try {
          const res = await apiClient.submitPayment(
            currentStudent.id,
            'qris',
            allocations,
            'Settled via Framework7 Mobile Client'
          );

          $f7.dialog.close();
          const trx = res.data;

          $f7.dialog.alert(
            `Receipt: <strong>${escapeHtml(trx.receipt_number)}</strong><br>` +
            `Total: <strong>${formatRupiah(trx.total_amount)}</strong><br><br>` +
            `<a href="${escapeHtml(trx.receipt_pdf_url)}" class="external" target="_blank">Download Official PDF Receipt</a>`,
            'Payment Successful!'
          );

          document.getElementById('btn-search-nis').click();
        } catch (err) {
          $f7.dialog.close();
          $f7.dialog.alert(err.message, 'Transaction Rejected');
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

## 6. Step 5: Offline-First PWA Caching & Capacitor Packaging

In suburban or rural school campuses suffering from intermittent 4G cellular coverage—an infrastructure challenge examined in [The ICT Implementation Divide Between Central and Local Governments](/en/blog/ict-implementation-divide-between-central-and-local-governments)—mobile apps must not stall completely while reloading static UI assets.

### A. Enabling PWA Asset Caching
By integrating `vite-plugin-pwa`, the entire Framework7 shell (HTML, CSS, icon fonts, and JS bundles) is cached persistently on the device. Cashiers and parents open the interface instantaneously, while live billing payloads stream freshly from the Laravel RESTful API.

### B. Packaging Native Android / iOS Binaries with Capacitor
To distribute an installable native app to field cashiers or app stores, attach **Capacitor**:

```bash
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init "FoundationPay Mobile" "edu.foundation.pay" --web-dir=dist
npm run build
npx cap add android
npx cap sync android
```

> [!IMPORTANT]
> **Laravel CORS Configuration (`config/cors.php`):**  
> When Framework7 executes inside a Capacitor WebView on Android or iOS, HTTP requests originate from `http://localhost` (Android) or `capacitor://localhost` (iOS). Ensure both origins are explicitly whitelisted under `allowed_origins` inside `config/cors.php` in your Part 5 Laravel backend!

```php
// config/cors.php on Laravel Backend
'paths' => ['api/*', 'sanctum/csrf-cookie'],
'allowed_methods' => ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
'allowed_origins' => [
    'https://pay.foundation.edu',
    'http://localhost',
    'capacitor://localhost',
],
'allowed_headers' => ['Content-Type', 'Authorization', 'X-School-Code', 'Accept'],
```

---

## 7. Conclusion: A Complete End-to-End Production Ecosystem

With the completion of **Part 6**, our multi-school foundation payment series achieves a complete **End-to-End Full-Stack** engineering lifecycle:

1. **[Part 1 — MySQL Database Architecture](/en/blog/multi-school-payment-system-laravel-database-architecture-part-1)**: 3NF normalization, `DECIMAL(12, 2)` precision, and `ON DELETE RESTRICT` integrity.
2. **[Part 2 — Multi-Tenant Eloquent Global Scopes](/en/blog/multi-school-payment-system-laravel-eloquent-multi-tenant-part-2)**: Automated branch isolation via `SchoolScope` and `BelongsToSchool`.
3. **[Part 3 — Billing Engine & ACID Cashier Transactions](/en/blog/multi-school-payment-system-laravel-billing-engine-acid-payments-part-3)**: Cascading scholarship resolvers, partial installments, and `lockForUpdate()`.
4. **[Part 4 — PDF Receipts, WA Gateway & Executive Dashboard](/en/blog/multi-school-payment-system-laravel-pdf-whatsapp-dashboard-part-4)**: Accounting-grade PDFs, non-blocking queues, and consolidated foundation telemetry.
5. **[Part 5 — Stateless RESTful API & Laravel Sanctum](/en/blog/multi-school-payment-system-laravel-restful-api-sanctum-part-5)**: Versioned `/api/v1` endpoints with Bearer Tokens, API Resources, and Rate Limiting.
6. **Part 6 (This Article — Framework7 Mobile Client)**: Hybrid Android, iOS, and PWA mobile client consuming the RESTful API securely, responsively, and reliably.

This cleanly decoupled architecture proves that disciplined systems engineering allows educational institutions to scale organically—from internal web bookkeeping to distributed mobile ecosystems—without ever rewriting their core financial engine.

---

## References & Related Resources

1. **Framework7 Official Documentation**: UI component specifications, Dom7, and Router guides at [Framework7 Documentation](https://framework7.io/docs/).
2. **Capacitor Official Documentation**: Compiling open web apps into native Android and iOS binaries at [Capacitor by Ionic](https://capacitorjs.com/docs).
3. **Framework7 Introductory Essay**: [Introduction to Framework7: Building High-Performance Hybrid Mobile Apps and PWAs with Open Web Standards](/en/blog/introduction-to-framework7-building-hybrid-mobile-apps-and-pwa).
4. **Complete Multi-School Payment System Series**:
   - [Part 1: Requirements Analysis and MySQL Relational Database Architecture](/en/blog/multi-school-payment-system-laravel-database-architecture-part-1)
   - [Part 2: Schema Migrations, Eloquent Modeling, and Multi-Tenant Global Scopes](/en/blog/multi-school-payment-system-laravel-eloquent-multi-tenant-part-2)
   - [Part 3: Billing Generation Engine, Scholarship Rates, and ACID Cashier Transactions](/en/blog/multi-school-payment-system-laravel-billing-engine-acid-payments-part-3)
   - [Part 4: Dynamic PDF Receipts, WhatsApp Gateway Integration, and Executive Dashboards](/en/blog/multi-school-payment-system-laravel-pdf-whatsapp-dashboard-part-4)
   - [Part 5: Stateless RESTful API Architecture, Laravel Sanctum, and Distributed Client Integration](/en/blog/multi-school-payment-system-laravel-restful-api-sanctum-part-5)
5. **Infrastructure & Security Studies in MAS-AGUS Knowledge Hub**:
   - [Facing the Cyber Storm: Critical Practitioner Reflections on Digital Infrastructure](/en/blog/facing-the-cyber-storm-critical-reflections-on-digital-infrastructure)
   - [Digital Transformation in Information Systems: Dismantling Silos Through REST APIs](/en/blog/digital-transformation-in-information-systems-public-service-integration)
