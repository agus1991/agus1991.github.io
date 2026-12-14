---
title: "Membedah Throughput pada Jaringan Wi-Fi: Mengapa Kecepatan Nyata Tidak Pernah Sama dengan Angka di Kotak Router?"
description: "Panduan praktisi dan esai kepakaran tentang throughput pada Wi-Fi: perbedaan PHY Data Rate vs Actual Goodput, overhead CSMA/CA dan sifat half-duplex, pengaruh Channel Width, MCS/SNR, efek klien lambat, pengujian iperf3, serta terobosan Wi-Fi 7 MLO."
pubDate: 2026-12-14
updatedDate: 2026-12-14
category: "Computer Networks"
tags:
  - Wi-Fi
  - Wireless Networking
  - Throughput
  - Computer Networks
  - MikroTik
  - Wi-Fi 7
  - iperf3
featured: true
draft: false
cover: "/images/articles/throughput-jaringan-wifi.svg"
coverAlt: "Grafik perbandingan PHY Link Rate teoretis vs Actual TCP Goodput pada jaringan Wi-Fi dan faktor overhead CSMA/CA"
seoTitle: "Membedah Throughput pada Wi-Fi: PHY Rate vs Kecepatan Nyata — MAS-AGUS"
seoDescription: "Pahami penyebab kecepatan Wi-Fi nyata lebih rendah dari iklan router: sifat half-duplex, overhead CSMA/CA, lebar kanal, efek klien lambat, uji iperf3, dan Wi-Fi 7."
focusKeyword: "Throughput pada WiFi"
lang: "id"
translationSlug: "understanding-wifi-throughput-phy-rate-vs-real-world-goodput"
---

> **Kolom Esai Kepakaran & Panduan Praktisi Rekayasa Jaringan (Model 2)**  
> **Penulis:** Agus Sifaunajah (MAS-AGUS)  
> **Fokus Bahasan:** Fisika *Throughput* Wi-Fi, *PHY Link Rate vs. Goodput*, Mekanisme *Airtime* & CSMA/CA, Strategi Penalaan *Access Point*, Pengujian Lokal `iperf3`, dan Masa Depan Wi-Fi 7.

---

## Keluhan Paling Klasik di Meja Helpdesk Jaringan

Hampir setiap bulan ketika saya berdiskusi dengan pengelola jaringan kampus, staf IT kantor dinas, maupun pengguna rumahan, saya selalu disodori pertanyaan bernada kecewa yang identik: *"Pak Agus, saya baru saja membeli router Wi-Fi 6 berlabel **AX3000** (3000 Mbps) dan berlangganan internet 500 Mbps. Mengapa ketika saya uji kecepatan di laptop tepat di sebelah router, hasilnya hanya mentok di 350 Mbps—bahkan di ruang rapat sebelah turun menjadi 60 Mbps?"*

Kekecewaan ini sesungguhnya bersumber dari **kesalahpahaman antara angka pemasaran (*PHY Data Rate*) dengan kapasitas transfer data bersih di lapisan aplikasi (*Actual Throughput / Goodput*)**.

Sebagai akademisi dan praktisi jaringan, saya selalu menegaskan bahwa **dalam komunikasi nirkabel Wi-Fi berbasis standar IEEE 802.11, Anda tidak akan pernah mendapatkan kecepatan nyata 100% sesuai angka di kotak kemasan router**. Jika Anda meraih 55% hingga 65% dari *PHY Link Rate* saat pengujian lokal, itu sudah merupakan performa yang sangat sehat secara fisika radio.

---

## Mengapa 35%–50% Kapasitas Wi-Fi "Menghilang" di Udara?

Berbeda dengan kabel Ethernet (yang bersifat *Full-Duplex* di mana sepasang kabel khusus mengirim data dan sepasang lain menerima data secara bersamaan dalam jalur tertutup), Wi-Fi bekerja di atas **media udara terbuka yang bersifat *Half-Duplex* dan *Shared Medium***.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│             PERJALANAN DATA DARI PHY RATE MENUJU ACTUAL GOODPUT             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  [1. ANGKA KOTAK "AX3000"] ──> Penjumlahan 2.4 GHz (574) + 5 GHz (2402)     │
│         │                      (Satu klien umumnya hanya konek ke 1 pita!)    │
│         ▼                                                                   │
│  [2. PHY LINK RATE KLIEN]  ──> Misal Laptop 2x2 80 MHz = 1.201 Mbps         │
│         │                                                                   │
│         ├─ (-) Sifat Half-Duplex (Mengirim & Menerima Bergantian)           │
│         ├─ (-) Overhead CSMA/CA (Waktu Tunggu, DIFS/SIFS, Beacon, ACK)      │
│         ├─ (-) Header Enkapsulasi MAC + Enkripsi WPA2/WPA3                  │
│         ▼                                                                   │
│  [3. ACTUAL TCP GOODPUT]   ──> Kecepatan Nyata Terukur: ~620 – 750 Mbps     │
└─────────────────────────────────────────────────────────────────────────────┘
```

Ada tiga pencuri utama kapasitas *throughput* di udara:
1. **Penjumlahan Dua Pita oleh Pemasaran**: Label "AC1200" atau "AX3000" menjumlahkan kapasitas teoretis pita 2.4 GHz dan 5 GHz secara bersamaan. Padahal, perangkat ponsel atau laptop Anda umumnya hanya terhubung ke satu pita pada satu waktu (misal pita 5 GHz dengan *PHY Link Rate* maksimal 1.201 Mbps untuk antena MIMO 2x2 pada lebar kanal 80 MHz).
2. **Sifat *Half-Duplex***: Pada satu kanal frekuensi, Access Point (AP) dan klien harus bergantian berbicara—tidak bisa mengirim dan menerima serentak di frekuensi yang sama.
3. **Overhead Protokol CSMA/CA (*Listen Before Talk*)**: Sebelum mengirim satu paket data, perangkat Wi-Fi wajib mendengarkan apakah udara sedang sepi, menunggu jeda acak (*Backoff Timer*), mengirim paket, lalu menunggu balasan tanda terima (**ACK Frame**) dari penerima. Selain itu, AP terus-menerus memancarkan sinyal **Beacon** setiap ~100 milidetik untuk mengumumkan keberadaan SSID—yang seluruhnya memakan porsi waktu udara (*airtime*).

---

## Lima Faktor Penentu *Throughput* Nyata di Lapangan

Dalam praktik optimasi jaringan kampus dan kantor, naik-turunnya *throughput* Wi-Fi ditentukan oleh lima variabel teknis berikut:

### 1. Lebar Kanal (*Channel Width*): Jangan Asal Melebarkan ke 80/160 MHz!
Secara teoretis, menggandakan lebar kanal dari 20 MHz $\to$ 40 MHz $\to$ 80 MHz $\to$ 160 MHz akan menggandakan *PHY Data Rate*. Namun, ada hukum fisika yang sering dilupakan: **setiap kali lebar kanal digandakan, tingkat kebisingan (*noise floor*) naik 3 dB dan jangkauan sinyal berkurang**.
* Di pita **2.4 GHz**, hanya ada 3 kanal yang tidak saling tumpang tindih (Kanal 1, 6, dan 11). Memaksa memakai lebar 40 MHz di gedung kantor atau perumahan padat justru memicu tabrakan interferensi parah yang menghancurkan *throughput*. **Aturan wajib praktisi: kunci pita 2.4 GHz pada lebar 20 MHz.**
* Di pita **5 GHz**, gunakan **40 MHz** untuk area kantor dengan banyak AP rapat (*high density*), atau **80 MHz** jika ruang spektrum masih bersih.

### 2. Indeks Modulasi (*MCS Index / QAM*) dan *Signal-to-Noise Ratio (SNR)*
Semakin tinggi *SNR* (selisih kekuatan sinyal terhadap kebisingan latar), semakin padat data yang bisa dimampatkan dalam satu gelombang radio—misalnya **1024-QAM** pada Wi-Fi 6. Begitu Anda berjalan menjauh melewati dua dinding beton, sinyal melemah dari -50 dBm ke -78 dBm; radio otomatis menurunkan modulasi ke 64-QAM, 16-QAM, hingga QPSK, yang memangkas *throughput* secara drastis.

### 3. Kemampuan Antena Klien (*Spatial Streams / MIMO*)
Membeli Access Point enterprise kelas 4x4 MIMO tidak akan membuat satu buah ponsel pintar melesat dua kali lipat lebih cepat jika ponsel tersebut (seperti hampir seluruh ponsel modern) hanya memiliki **2 antena (2x2 MIMO)**. Keunggulan AP 4x4 baru terasa saat melayani banyak klien secara paralel melalui **MU-MIMO** dan **OFDMA**.

### 4. Efek "Klien Lambat" (*Airtime Hogging*)
Ini adalah biang keladi kemacetan Wi-Fi di ruang rapat atau aula kampus. Bayangkan sebuah AP modern melayani 10 laptop cepat bersinyal kuat (-50 dBm), lalu masuk 1 perangkat lawas (802.11n) bersinyal sangat lemah (-84 dBm) yang hanya mampu berkomunikasi pada kecepatan dasar 6 Mbps. Karena durasi pengiriman 1 megabita data pada kecepatan 6 Mbps memakan *airtime* puluhan kali lebih lama dibanding kecepatan 600 Mbps, **satu klien lambat tersebut menyita hampir seluruh waktu udara AP dan menyeret turun *throughput* semua orang di ruangan itu!**

### 5. Kualitas *Backhaul* Kabel di Belakang Access Point
Sering kali saya mendapati AP Wi-Fi 6 berkecepatan tinggi dipasang di plafon, tetapi ditarik menggunakan kabel UTP berkualitas rendah yang hanya tersambung pada *link* **100 Mbps Fast Ethernet** (bukan 1 Gbps atau 2.5 Gbps), atau terhubung ke tautan nirkabel jarak jauh yang belum optimal sebagaimana yang saya bahas pada kajian [Jaringan Wireless Point-to-Point (PtP)](/blog/jaringan-wireless-point-to-point-rekayasa-fresnel-tdma-dan-implementasi). Secepat apa pun radio Wi-Fi Anda, *throughput* akhirnya tidak akan pernah melampaui leher botol kabel UTP di belakangnya!

---

## Cara Menguji *Throughput* Wi-Fi Secara Akurat (Jangan Hanya Pakai Speedtest!)

Menguji performa Wi-Fi dengan membuka situs *Speedtest* internet memiliki kelemahan fatal: hasil yang muncul bercampur dengan kepadatan jalur ISP, latensi server tujuan, dan pembatasan *bandwidth* (*Queue*) di router.

Untuk mengukur **throughput murni jaringan Wi-Fi lokal**, praktisi jaringan menggunakan perkakas sumber terbuka **`iperf3`**:

1. Jalankan mode server pada komputer/server yang terhubung langsung ke switch menggunakan **kabel LAN Gigabit**:

```bash
iperf3 -s
```

2. Dari laptop atau ponsel yang terhubung ke Access Point Wi-Fi, jalankan pengujian multi-aliran (*4 parallel streams*) selama 15 detik:

```bash
iperf3 -c 192.168.10.2 -P 4 -t 15
```

Jika Anda ingin menguji arah unduhan (*AP ke klien*), tambahkan bendera `-R` (*reverse mode*):

```bash
iperf3 -c 192.168.10.2 -P 4 -t 15 -R
```

Dari hasil `iperf3` inilah Anda dapat membedakan secara ilmiah: jika `iperf3` lokal tembus **680 Mbps** namun *Speedtest* internet hanya **100 Mbps**, artinya jaringan Wi-Fi Anda sudah prima dan hambatan murni berada pada jalur langganan ISP atau aturan *Simple Queue/Queue Tree* di router.

---

## Panduan Praktis Optimasi *Throughput* (Khususnya di Lingkungan Kampus & Kantor)

Berdasarkan pengalaman saya mengelola jaringan nirkabel terpusat—termasuk menggunakan **CAPsMAN** pada [MikroTik RouterOS](/blog/perkembangan-mikrotik-1996-2026)—empat langkah penalaan berikut paling efektif mendongkrak *throughput* nyata:

| Parameter Optimasi | Pengaturan yang Disarankan | Dampak Langsung pada *Throughput* |
| :--- | :--- | :--- |
| **Lebar Kanal 2.4 GHz & 5 GHz** | Kunci 2.4 GHz di `20 MHz`; 5 GHz di `40/80 MHz` | Mencegah interferensi antar-AP (*co-channel*) |
| **Daya Pancar (*TX Power*)** | Turunkan ke tingkat sedang (14–17 dBm) di dalam gedung | Mengurangi *hidden node* & memicu klien pindah ke AP terdekat |
| **Batas Sinyal (*Min RSSI*)** | Tolak / putus klien di bawah `-78 dBm` s.d `-80 dBm` | Menghilangkan efek "klien lambat" penyita *airtime* |
| **Isolasi Siaran (*Multicast/Broadcast*)** | Pisahkan segmen via VLAN & aktifkan *Client Isolation* | Mengurangi trafik sampah di udara pada jaringan tamu |

---

## Perspektif Masa Depan: Terobosan *Throughput* pada Wi-Fi 7 (802.11be)

Menatap tahun **2026 dan seterusnya**, standar **Wi-Fi 7 (IEEE 802.11be)** hadir menjawab langsung keterbatasan fisika yang selama ini membelenggu *throughput* nirkabel:

1. ***Multi-Link Operation (MLO)***: Inovasi paling revolusioner sejak kelahiran Wi-Fi. Jika pada Wi-Fi 6 satu perangkat hanya bisa terhubung ke 2.4 GHz *atau* 5 GHz dalam satu waktu, **MLO** memungkinkan perangkat terhubung dan mengirim paket secara **serentak di pita 5 GHz dan 6 GHz** (*link aggregation* di udara), memotong latensi secara drastis dan mendongkrak *throughput* gabungan mendekati kecepatan kabel serat optik.
2. **Modulasi *4096-QAM* & Kanal *320 MHz* (di Pita 6 GHz)**: Meningkatkan kepadatan data 20% lebih tinggi dibanding 1024-QAM pada Wi-Fi 6.
3. ***Preamble Puncturing***: Pada generasi lama, jika sebuah kanal lebar 160 MHz terganggu sedikit interferensi pada salah satu sub-kanal 20 MHz-nya, seluruh kanal harus menyusut drastis. Dengan *Preamble Puncturing*, Wi-Fi 7 cukup "melubangi" blok 20 MHz yang terganggu tersebut dan tetap memanfaatkan sisa 140 MHz secara penuh!

---

## Penutup: *Airtime* Adalah Mata Uang yang Paling Berharga

Dalam rekayasa jaringan nirkabel, **kecepatan tinggi tidak pernah lahir dari memasang satu Access Point berdaya pancar raksasa di sudut ruangan**. Justru sebaliknya: desain sel mikro (*multi-AP* berdaya pancar terukur), manajemen lebar kanal yang disiplin, perlindungan *backhaul* kabel Gigabit/SFP+, serta kontrol *airtime* terhadap klien bersinyal lemah adalah kunci sesungguhnya untuk menghadirkan *throughput* Wi-Fi yang cepat, stabil, dan adil bagi seluruh pengguna.

---

## Catatan Kaki & Rujukan Terkait

1. **IEEE 802.11ax (Wi-Fi 6) & IEEE 802.11be (Wi-Fi 7) Standards**: Spesifikasi teknis mengenai OFDMA, 1024/4096-QAM, *Multi-Link Operation (MLO)*, dan *Preamble Puncturing*.
2. **iperf3 Official Documentation**: Panduan pengukuran kapasitas *throughput* TCP dan UDP pada jaringan lokal dan WAN di [software.es.net/iperf](https://software.es.net/iperf/).
3. **MikroTik CAPsMAN & `wifi-qcom` Documentation**: Panduan manajemen nirkabel terpusat dan konfigurasi *Access List* RSSI pada [help.mikrotik.com](https://help.mikrotik.com/docs/).
4. **Jejaring Kajian Relevan MAS-AGUS Knowledge Hub**:
   - Rekayasa tautan nirkabel jarak jauh antar-gedung: [Jaringan Wireless Point-to-Point (PtP): Rekayasa Zona Fresnel, Protokol TDMA, dan Implementasi](/blog/jaringan-wireless-point-to-point-rekayasa-fresnel-tdma-dan-implementasi).
   - Ekosistem perangkat keras & CAPsMAN RouterOS v7: [Perkembangan MikroTik: Dari Solusi Routing Berbasis PC hingga Ekosistem Jaringan Terintegrasi (1996–2026)](/blog/perkembangan-mikrotik-1996-2026).
   - Perancangan topologi gedung & segmentasi VLAN: [Mengenal Topologi Jaringan Komputer dan Perspektif Masa Depan](/blog/mengenal-topologi-jaringan-komputer-dan-perspektif-masa-depan).
   - Pengamanan infrastruktur seluler & nirkabel masa depan: [Teknologi 5G dan 5G-Advanced Hingga Tahun 2026 & Horizon Era 6G](/blog/evolusi-teknologi-5g-2026-dan-perspektif-masa-depan).
