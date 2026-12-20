---
title: "Mengenal Jaringan 5G: Cara Kerja Spektrum Radio, Massive MIMO, dan Arsitektur 5G Core dari Kacamata Praktisi"
description: "Panduan komprehensif mengenal jaringan 5G dari fondasi teknisnya: perbedaan 1G hingga 5G NR, lapisan spektrum FR1 dan FR2 (mmWave), flexible numerology, Massive MIMO & beamforming, arsitektur RAN (RU/DU/CU), serta pemisahan 5G Core (NSA vs SA)."
pubDate: 2026-12-20
updatedDate: 2026-12-20
category: "Computer Networks"
tags:
  - 5G
  - Computer Networks
  - Wireless Communication
  - Massive MIMO
  - 5G Core
  - Network Slicing
  - Telecommunications
featured: false
draft: false
cover: "/images/articles/mengenal-jaringan-5g.svg"
coverAlt: "Diagram arsitektur jaringan 5G NR: lapisan spektrum FR1/FR2, Massive MIMO beamforming, dan 5G Core SBA"
seoTitle: "Mengenal Jaringan 5G: Spektrum, Massive MIMO & Arsitektur — MAS-AGUS"
seoDescription: "Memahami cara kerja jaringan 5G secara teknis: spektrum Low/Mid/mmWave, flexible numerology, Massive MIMO, pemisahan RU/DU/CU, serta 5G NSA vs SA."
focusKeyword: "Mengenal Jaringan 5G"
lang: "id"
translationSlug: "understanding-5g-networks-architecture-spectrum-and-mechanics"
---

> **Kolom Opini, Esai Kepakaran & Panduan Arsitektur Jaringan (Model 2)**  
> **Penulis:** Agus Sifaunajah (MAS-AGUS)  
> **Fokus Bahasan:** Fondasi Teknis Jaringan 5G *New Radio (NR)*, Karakteristik Fisika Spektrum FR1 & FR2, *Flexible Numerology*, *Massive MIMO & Beamforming*, Disagregasi RAN, serta Anatomi *5G Core*.

---

## Melampaui Angka Speedtest: Apa Sebenarnya Jaringan 5G Itu?

Ketika istilah **5G** (*Fifth Generation*) mulai ramai dibicarakan, narasi publik hampir selalu disederhanakan menjadi satu hal: *"internet seluler yang jauh lebih cepat daripada 4G."* Di banyak ruang kelas maupun diskusi teknis, saya sering mengingatkan mahasiswa dan rekan praktisi bahwa menyamakan 5G sekadar dengan angka *speedtest* adalah kekeliruan konseptual yang fatal.

Jika 4G LTE dirancang sebagai jalan tol satu jenis untuk lalu lintas *mobile broadband* (suara dan data konsumen), maka **5G New Radio (5G NR)** dirancang sejak awal oleh 3GPP sebagai **arsitektur jaringan terpadu yang mampu melayani karakteristik trafik yang saling bertolak belakang secara bersamaan**—mulai dari *streaming* video resolusi tinggi, kendali robotika industri yang tidak boleh terlambat satu kedipan mata, hingga jutaan sensor IoT berdaya baterai kecil.

Untuk memahami bagaimana hal itu bisa terjadi tanpa melanggar hukum fisika gelombang elektromagnetik, kita perlu membedah jaringan 5G dari empat lapisan utamanya: **evolusi modulasi, pembagian spektrum, rekayasa antena, dan desain ulang jaringan inti (*core network*)**. (Untuk melihat konteks adopsi mutakhir hingga 2026 dan proyeksi 6G, Anda juga dapat membaca kajian lanjutan saya pada artikel [Teknologi 5G dan 5G-Advanced Hingga Tahun 2026](/blog/evolusi-teknologi-5g-2026-dan-perspektif-masa-depan)).

---

## Dari 1G ke 5G: Apa yang Berubah Secara Fundamental?

Setiap lompatan generasi seluler bukan sekadar menaikkan frekuensi, melainkan mengubah cara sinyal dikodekan dan cara paket data diarahkan.

| Generasi | Era | Teknologi Akses Utama | Arsitektur Inti | Fokus Layanan |
| :--- | :--- | :--- | :--- | :--- |
| **1G** | 1980-an | Analog (FDMA / AMPS) | *Circuit-Switched* Analog | Panggilan suara analog |
| **2G** | 1990-an | Digital (TDMA / GSM, CDMA) | *Circuit-Switched* Digital | Suara terenkripsi & SMS |
| **3G** | 2000-an | WCDMA / HSPA | *Circuit + Packet Switched* | Akses internet seluler awal |
| **4G** | 2010-an | OFDMA (LTE / LTE-Advanced) | *All-IP Packet Core (EPC)* | Video *streaming* & aplikasi *mobile* |
| **5G** | 2020-an | **5G NR (OFDMA + Flexible Numerology)** | **Cloud-Native Service-Based (5GC)** | **eMBB, URLLC, dan mMTC terpadu** |

Perubahan paling radikal di 5G terjadi pada dua sisi sekaligus: **antarmuka udara (*air interface*)** yang kini bersifat adaptif, dan **jaringan inti (*core*)** yang dibangun layaknya sistem mikroservis modern—mirip dengan filosofi pemisahan layanan pada arsitektur perangkat lunak yang saya bahas di [Arsitektur Microservices: Prinsip, Trade-Off, dan Perspektif Masa Depan](/blog/arsitektur-microservices-prinsip-trade-off-dan-perspektif-masa-depan).

---

## Tiga Lapisan Spektrum 5G: Mengapa Tidak Ada Satu Frekuensi yang Sempurna?

Dalam rekayasa radio—seperti yang juga kita temui saat merancang tautan *wireless* lapangan pada kajian [Jaringan Wireless Point-to-Point](/blog/jaringan-wireless-point-to-point-rekayasa-fresnel-tdma-dan-implementasi)—selalu berlaku hukum tukar-menukar (*trade-off*) antara **lebar pita (*bandwidth*)** dan **daya jangkau serta penetrasi hambatan**. Karena itu, standar 5G NR membagi spektrumnya ke dalam dua rentang besar: **FR1 (Frequency Range 1 / Sub-6 GHz)** dan **FR2 (Frequency Range 2 / Millimeter Wave)**.

```
┌────────────────────────────────────────────────────────────────────────────┐
│             PERBANDINGAN TIGA LAPISAN SPEKTRUM JARINGAN 5G                 │
├──────────────────────┬──────────────────────────┬──────────────────────────┤
│  LOW-BAND (< 1 GHz)  │  MID-BAND (1 – 6 GHz)    │  HIGH-BAND / mmWave      │
│  Contoh: 700 MHz     │  Contoh: 2.3 / 2.6 /     │  (> 24 GHz: 26 / 28 GHz) │
│                      │  3.5 GHz (C-Band)        │                          │
├──────────────────────┼──────────────────────────┼──────────────────────────┤
│  Jangkauan: Sangat   │  Jangkauan: Menengah     │  Jangkauan: Pendek       │
│  Luas (belasan km)   │  (radius 1–3 km urban)   │  (ratusan meter, LoS)    │
│  Penetrasi: Tembus   │  Penetrasi: Cukup baik   │  Penetrasi: Lemah        │
│  dinding & gedung    │  untuk area perkotaan    │  (terhalang kaca/hujan)  │
│  Kecepatan: Moderat  │  Kecepatan: Tinggi       │  Kecepatan: Ekstrem      │
│  (mirip 4G+ stabil)  │  (ratusan Mbps – 1 Gbps) │  (multi-Gbps > 3 Gbps)   │
└──────────────────────┴──────────────────────────┴──────────────────────────┘
```

Dari kacamata operator dan perancang jaringan, **Mid-Band (khususnya pita 2.6 GHz dan 3.5 GHz)** adalah *sweet spot* atau titik keseimbangan terbaik untuk 5G di kawasan perkotaan. Sementara **Low-Band (700 MHz)** bertindak sebagai "payung cakupan" (*coverage layer*) agar sinyal tidak terputus di dalam ruangan atau pedesaan, dan **mmWave (FR2)** hanya ditempatkan pada titik keramaian ekstrem seperti stadion, bandara, atau kawasan industri tertutup.

---

## Rahasia Kecepatan & Latensi Rendah: *Flexible Numerology* dan *Massive MIMO*

Mengapa 5G bisa jauh lebih responsif daripada 4G meskipun sama-sama menggunakan teknik modulasi dasar *OFDM*? Jawabannya terletak pada dua terobosan di lapisan fisik (*Physical Layer*):

### 1. *Flexible Numerology* (Skalabilitas *Subcarrier Spacing*)
Pada jaringan 4G LTE, jarak antar-subpembawa frekuensi (*Subcarrier Spacing / SCS*) dipatok kaku di angka **15 kHz** dengan durasi satu slot waktu **1 milidetik**. Pada 5G NR, SCS dibuat fleksibel: **15 kHz, 30 kHz, 60 kHz, 120 kHz**, hingga **240 kHz**.

Secara matematis, ketika lebar *subcarrier* digandakan (misalnya dari 15 kHz ke 60 kHz atau 120 kHz pada mmWave), **durasi satu slot simbol di udara menyusut secara proporsional** (dari 1 ms menjadi 0,25 ms atau 0,125 ms). Ditambah mekanisme *mini-slot* yang tidak harus menunggu batas frame penuh untuk mengirim paket darurat, lapisan radio 5G mampu memangkas latensi akses udara hingga di bawah **1–4 milidetik**.

### 2. *Massive MIMO* dan *Beamforming* Aktif
Menara 4G konvensional umumnya menggunakan konfigurasi antena **2T2R** atau **4T4R** yang memancarkan sinyal secara lebar ke seluruh sektor—sebagian besar energi radio terbuang ke ruang kosong atau menjadi interferensi bagi pengguna lain.

Sebaliknya, antena 5G modern mengadopsi **Massive MIMO** (*Multiple-Input Multiple-Output*) dengan puluhan hingga ratusan elemen antena terintegrasi (**64T64R** atau **128T128R**). Dengan algoritma pemrosesan sinyal digital, menara **gNodeB** melakukan **Beamforming**: menyatukan fase gelombang dari puluhan elemen antena tersebut menjadi berkas sinyal sempit yang diarahkan tepat mengikuti posisi perangkat pengguna (*User Equipment*). Dampaknya dua kali lipat: kekuatan sinyal di penerima meningkat drastis (*signal-to-noise ratio* membaik), dan beberapa pengguna di lokasi berbeda dalam satu sektor dapat dilayani secara paralel pada frekuensi yang sama (*Multi-User MIMO*).

---

## Anatomi Arsitektur 5G: Dari RAN Terdisagregasi hingga *5G Core*

Selain perubahan di udara, 5G merombak total arsitektur *back-end* jaringan seluler. Jika Anda terbiasa memahami pemisahan *control plane* dan *data plane* pada *router* modern atau konsep topologi pada [Mengenal Topologi Jaringan Komputer dan Perspektif Masa Depan](/blog/mengenal-topologi-jaringan-komputer-dan-perspektif-masa-depan), arsitektur 5G menerapkan prinsip yang sangat serupa.

```
┌────────────────────────────────────────────────────────────────────────────┐
│                   ANATOMI END-TO-END JARINGAN 5G STANDALONE                │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│   [UE / Perangkat]                                                         │
│         │  (5G NR Radio)                                                   │
│         ▼                                                                  │
│   ┌──────────────────────────────────────────┐                             │
│   │ 5G RAN (gNodeB Terdisagregasi)           │                             │
│   │  • RU (Radio Unit)  : RF & Antena MIMO   │                             │
│   │  • DU (Dist. Unit)  : Real-time MAC/PHY  │                             │
│   │  • CU (Central Unit): Kontrol & Paket    │                             │
│   └───────────────────┬──────────────────────┘                             │
│                       │  Fiber Backhaul (10–100 Gbps)                      │
│                       ▼                                                    │
│   ┌──────────────────────────────────────────────────────────────────┐     │
│   │ 5G CORE (5GC) — Service-Based Architecture & CUPS                │     │
│   ├──────────────────────────────┬───────────────────────────────────┤     │
│   │ CONTROL PLANE (Terpusat)     │ USER PLANE (Dapat di-Edge / MEC)  │     │
│   │ • AMF (Access & Mobility)    │ • UPF (User Plane Function)       │     │
│   │ • SMF (Session Management)   │   Mengalirkan paket data langsung │     │
│   │ • AUSF / UDM (Autentikasi)   │   ke server lokal / internet      │     │
│   └──────────────────────────────┴───────────────────────────────────┘     │
└────────────────────────────────────────────────────────────────────────────┘
```

### 1. Pemisahan RAN: RU, DU, dan CU
Di 5G, fungsi *base station* (**gNodeB**) tidak lagi harus berupa satu kotak perangkat keras tertutup di kaki menara. Fungsinya dipecah menjadi tiga komponen:
* **RU (*Radio Unit*)**: Menangani konversi sinyal digital ke radio frekuensi (*RF*) dan antena di puncak menara.
* **DU (*Distributed Unit*)**: Menangani pemrosesan lapisan *PHY/MAC/RLC* yang sensitif terhadap waktu (*real-time*).
* **CU (*Central Unit*)**: Menangani kontrol koneksi dan lalu lintas paket yang toleran terhadap sedikit penundaan, sehingga bisa ditempatkan secara terpusat di *data center* regional.

Pemisahan ini membuka jalan bagi **Open RAN**, di mana operator dapat memadukan perangkat keras radio dari vendor A dengan perangkat lunak DU/CU berbasis server standar x86/ARM dari vendor B.

### 2. CUPS dan Perbedaan *NSA* vs *SA*
Di dalam **5G Core (5GC)**, 3GPP menerapkan prinsip **CUPS (*Control and User Plane Separation*)**. Fungsi kendali sesi (**AMF** dan **SMF**) dipisahkan dari fungsi pengaliran paket data pengguna (**UPF**). Keuntungan praktisnya sangat besar: **UPF** dapat diletakkan sedekat mungkin dengan pengguna (*Multi-Access Edge Computing / MEC*), misalnya di kawasan industri atau rumah sakit, sehingga paket data tidak perlu menempuh perjalanan bolak-balik ratusan kilometer ke *data center* pusat di ibu kota.

Di sinilah letak perbedaan krusial antara dua mode implementasi 5G:
* **5G Non-Standalone (NSA)**: Antena radio sudah 5G NR, tetapi masih menumpang pada *Core Network* 4G (**EPC**). Ponsel harus terhubung ganda (*Dual Connectivity*) ke 4G dan 5G sekaligus. Kecepatan unduh memang naik, tetapi latensi rendah sejati dan *Network Slicing* belum tersedia.
* **5G Standalone (SA)**: Antena 5G NR terhubung langsung ke **5G Core (5GC)** berbasis *cloud-native*. Mode inilah yang mengaktifkan seluruh kapabilitas asli 5G.

---

## Tiga Skenario Layanan Utama (IMT-2020) dan *Network Slicing*

Organisasi telekomunikasi internasional (ITU-R) mendefinisikan tiga profil layanan utama di atas arsitektur 5G:

1. **eMBB (*Enhanced Mobile Broadband*)**: Berfokus pada kapasitas dan kecepatan tinggi untuk konsumen—seperti *streaming* 4K/8K, konferensi video imersif, *cloud gaming*, serta layanan *Fixed Wireless Access (FWA)* sebagai alternatif internet rumah di area yang belum terjangkau kabel optik.
2. **URLLC (*Ultra-Reliable Low-Latency Communications*)**: Berfokus pada keandalan ekstrem (target reliabilitas **99,999%**) dan latensi sangat rendah (< 5 ms). Diperlukan untuk otomasi lini produksi pabrik, kendaraan otonom terkoordinasi, dan tele-bedah medis.
3. **mMTC (*Massive Machine-Type Communications*)**: Berfokus pada kepadatan koneksi masif (secara teoretis hingga **1 juta perangkat per kilometer persegi**) dengan konsumsi daya sangat hemat untuk sensor pertanian pintar, meteran air/listrik otomatis, dan pelacakan logistik.

Ketiga profil yang saling bertolak belakang itu dijalankan secara simultan melalui **Network Slicing**: teknik virtualisasi jaringan *end-to-end* (dari radio hingga *core*) yang memotong satu infrastruktur fisik menjadi beberapa jaringan virtual terisolasi, masing-masing dengan jaminan *Service Level Agreement (SLA)* tersendiri.

---

## Mitos vs Fakta Teknis 5G di Lapangan

Sebagai praktisi jaringan yang kerap mendampingi implementasi infrastruktur kampus maupun daerah, saya melihat ada beberapa kesalahpahaman umum seputar 5G yang perlu diluruskan:

* **Mitos 1: "Sinyal 5G otomatis lebih kuat menembus tembok dibanding 4G."**  
  **Fakta:** Kekuatan tembus dinding ditentukan oleh **frekuensi**, bukan oleh label generasinya. 5G yang berjalan di pita 3.5 GHz atau mmWave justru memiliki redaman dinding jauh lebih besar dibanding 4G di pita 850/900 MHz. Itulah mengapa kepadatan menara (*small cell*) dan ketersediaan pita 700 MHz sangat menentukan kualitas 5G di dalam gedung.
* **Mitos 2: "5G akan membuat Wi-Fi dan kabel fiber optik menjadi usang."**  
  **Fakta:** Justru sebaliknya. Setiap menara 5G berkapasitas multi-gigabit **mutlak membutuhkan jaringan *backhaul* serat optik** berkapasitas besar di belakangnya. Di dalam gedung perkantoran atau kampus padat, Wi-Fi modern tetap menjadi mitra yang jauh lebih ekonomis untuk trafik lokal—seperti yang saya bedah aspek *goodput*-nya pada artikel [Membedah Throughput pada Jaringan Wi-Fi](/blog/membedah-throughput-pada-jaringan-wifi-panduan-praktisi).
* **Mitos 3: "Ponsel 5G pasti jauh lebih boros baterai."**  
  **Fakta:** Konsumsi baterai berlebih umumnya terjadi pada fase transisi **5G NSA**, karena modem ponsel harus mempertahankan dua koneksi radio aktif (4G LTE sebagai jangkar kontrol + 5G NR untuk data) secara bersamaan. Pada jaringan **5G SA** yang matang dengan fitur penghematan daya *Connected-mode DRX*, efisiensi energinya membaik secara signifikan.

---

## Penutup: Memahami 5G Sebagai Fondasi Ekosistem Digital

Mengenal jaringan 5G pada akhirnya bukan tentang menghafal angka kecepatan puncak di brosur pemasaran. Bagi mahasiswa teknik informatika, insinyur jaringan, maupun pengambil keputusan infrastruktur, 5G adalah contoh nyata bagaimana rekayasa fisika radio (*Massive MIMO*, *flexible numerology*) dipadukan dengan arsitektur perangkat lunak modern (*cloud-native 5G Core*, *CUPS*, dan *Network Slicing*).

Ketika kita memahami cara kerja ketiga lapisan spektrumnya serta ketergantungannya pada infrastruktur *fiber optic backhaul*, kita dapat merancang sistem dan aplikasi masa depan dengan ekspektasi yang realistis—memanfaatkan keunggulannya pada mobilitas, kepadatan sensor, dan latensi rendah, tanpa terjebak pada mitos pemasaran.
