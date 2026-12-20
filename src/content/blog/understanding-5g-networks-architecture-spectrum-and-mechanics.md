---
title: "Understanding 5G Networks: Radio Spectrum Mechanics, Massive MIMO, and 5G Core Architecture from a Practitioner's Lens"
description: "A foundational practitioner's guide to 5G networks: evolution from 1G to 5G NR, FR1 and FR2 (mmWave) spectrum layers, flexible numerology, Massive MIMO & beamforming, disaggregated RAN (RU/DU/CU), and 5G Core (NSA vs SA)."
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
coverAlt: "5G NR end-to-end architecture diagram: FR1/FR2 spectrum layers, Massive MIMO beamforming, and 5G Core SBA"
seoTitle: "Understanding 5G Networks: Spectrum, Massive MIMO & Core — MAS-AGUS"
seoDescription: "Learn how 5G networks work under the hood: Low/Mid/mmWave spectrum trade-offs, flexible numerology, Massive MIMO, RU/DU/CU disaggregation, and 5G NSA vs SA."
focusKeyword: "Understanding 5G Networks"
lang: "en"
translationSlug: "mengenal-jaringan-5g-arsitektur-spektrum-dan-cara-kerja"
---

> **Expert Opinion, Practitioner Essay & Network Architecture Guide (Model 2)**  
> **Author:** Agus Sifaunajah (MAS-AGUS)  
> **Core Focus:** Technical Foundations of 5G *New Radio (NR)*, FR1 & FR2 Spectrum Physics, *Flexible Numerology*, *Massive MIMO & Beamforming*, RAN Disaggregation, and *5G Core* Anatomy.

---

## Beyond Speedtest Numbers: What Is a 5G Network Really?

Whenever **5G** (*Fifth Generation*) enters public conversation, the narrative is almost always reduced to a single slogan: *"mobile internet that is much faster than 4G."* In university lectures and engineering discussions alike, I frequently remind students and fellow practitioners that equating 5G merely with peak *speedtest* figures is a fundamental conceptual mistake.

Whereas 4G LTE was engineered as a single-purpose highway for consumer *mobile broadband* (voice and data), **5G New Radio (5G NR)** was designed by 3GPP from the ground up as a **unified network architecture capable of serving conflicting traffic profiles simultaneously**—ranging from ultra-high-definition video streaming and sub-millisecond industrial robotics control to millions of low-power IoT sensors.

To understand how this is achieved without violating the laws of electromagnetic physics, we need to examine 5G across four foundational layers: **modulation evolution, spectrum layering, antenna engineering, and core network redesign**. (For a macro view of 2026 deployments and the 6G roadmap, see my companion essay on [Evolution of 5G Technology to 2026 and Future Outlook](/en/blog/evolution-of-5g-technology-2026-and-future-outlook)).

---

## From 1G to 5G: What Fundamentally Changed?

Each cellular generation does more than just raise carrier frequencies; it transforms how signals are encoded over the air and how packets are routed through the core.

| Generation | Era | Primary Access Technology | Core Architecture | Primary Service Focus |
| :--- | :--- | :--- | :--- | :--- |
| **1G** | 1980s | Analog (FDMA / AMPS) | Analog *Circuit-Switched* | Analog voice calls |
| **2G** | 1990s | Digital (TDMA / GSM, CDMA) | Digital *Circuit-Switched* | Encrypted voice & SMS |
| **3G** | 2000s | WCDMA / HSPA | *Circuit + Packet Switched* | Early mobile internet access |
| **4G** | 2010s | OFDMA (LTE / LTE-Advanced) | *All-IP Packet Core (EPC)* | Video streaming & mobile apps |
| **5G** | 2020s | **5G NR (OFDMA + Flexible Numerology)** | **Cloud-Native Service-Based (5GC)** | **Unified eMBB, URLLC, and mMTC** |

The most radical shift in 5G happens on both ends simultaneously: an adaptive **air interface** and a **core network** engineered like modern distributed microservices—mirroring the service-isolation principles I explored in [Microservices Architecture: Principles, Trade-Offs, and Future Outlook](/en/blog/microservices-architecture-principles-trade-offs-and-future-outlook).

---

## Three 5G Spectrum Layers: Why No Single Frequency Does Everything

In radio engineering—much like designing outdoor links in [Wireless Point-to-Point Networks: Fresnel Zone, TDMA, and Field Engineering](/en/blog/wireless-point-to-point-networks-fresnel-zone-tdma-and-field-engineering)—there is an inescapable physical trade-off between **available bandwidth** and **propagation range and obstacle penetration**. Consequently, 5G NR divides its spectrum into two major ranges: **FR1 (Frequency Range 1 / Sub-6 GHz)** and **FR2 (Frequency Range 2 / Millimeter Wave)**.

```
┌────────────────────────────────────────────────────────────────────────────┐
│               COMPARISON OF THE THREE 5G SPECTRUM LAYERS                   │
├──────────────────────┬──────────────────────────┬──────────────────────────┤
│  LOW-BAND (< 1 GHz)  │  MID-BAND (1 – 6 GHz)    │  HIGH-BAND / mmWave      │
│  Example: 700 MHz    │  Example: 2.3 / 2.6 /    │  (> 24 GHz: 26 / 28 GHz) │
│                      │  3.5 GHz (C-Band)        │                          │
├──────────────────────┼──────────────────────────┼──────────────────────────┤
│  Range: Very Wide    │  Range: Medium           │  Range: Short            │
│  (tens of km)        │  (1–3 km urban radius)   │  (hundreds of m, LoS)    │
│  Penetration: Strong │  Penetration: Moderate   │  Penetration: Weak       │
│  (walls & indoors)   │  for urban density       │  (blocked by glass/rain) │
│  Throughput: Modest  │  Throughput: High        │  Throughput: Extreme     │
│  (stable 4G+-like)   │  (hundreds Mbps–1 Gbps)  │  (multi-Gbps > 3 Gbps)   │
└──────────────────────┴──────────────────────────┴──────────────────────────┘
```

From an operator and network architect's perspective, **Mid-Band (particularly 2.6 GHz and 3.5 GHz)** represents the urban *sweet spot*, balancing wide channels with practical cell radii. Meanwhile, **Low-Band (700 MHz)** acts as the foundational *coverage umbrella* for rural areas and indoor reception, and **mmWave (FR2)** is reserved for ultra-dense hotspots such as stadiums, airports, and closed industrial campuses.

---

## The Mechanics of Speed and Low Latency: *Flexible Numerology* and *Massive MIMO*

Why is 5G far more responsive than 4G even though both rely on *OFDM* modulation? The answer lies in two physical-layer breakthroughs:

### 1. *Flexible Numerology* (Scalable *Subcarrier Spacing*)
In 4G LTE, *Subcarrier Spacing (SCS)* is fixed rigidly at **15 kHz** with a 1-millisecond slot duration. In 5G NR, SCS scales dynamically across **15 kHz, 30 kHz, 60 kHz, 120 kHz**, and **240 kHz**.

Mathematically, doubling the subcarrier spacing (for instance, from 15 kHz to 60 kHz or 120 kHz in mmWave) **proportionally shrinks the time duration of each air-interface slot** (from 1 ms down to 0.25 ms or 0.125 ms). Combined with *mini-slot* scheduling—which allows urgent packets to be transmitted immediately without waiting for a full frame boundary—5G NR trims radio-access latency down to **1–4 milliseconds**.

### 2. *Massive MIMO* and Active *Beamforming*
Conventional 4G base stations typically use **2T2R** or **4T4R** antennas that broadcast energy broadly across an entire sector, wasting RF power into empty space and generating interference for neighboring users.

Modern 5G base stations (**gNodeB**) deploy **Massive MIMO** (*Multiple-Input Multiple-Output*) arrays packing dozens of active antenna elements (**64T64R** or **128T128R**). Using digital signal processing, the gNodeB performs **Beamforming**: aligning the phase of waves from those elements into narrow, directional beams that track individual *User Equipment (UE)*. This delivers a double benefit: dramatically higher signal-to-noise ratio at the receiver and spatial multiplexing that serves multiple users simultaneously on the same frequency (*Multi-User MIMO*).

---

## Anatomy of 5G Architecture: From Disaggregated RAN to *5G Core*

Beyond the air interface, 5G completely restructures the cellular backend. If you are familiar with separating control and data planes in modern routers or the segmentation principles in [Understanding Computer Network Topologies and Future Outlook](/en/blog/understanding-computer-network-topologies-and-future-outlook), 5G applies the exact same architectural discipline at national scale.

```
┌────────────────────────────────────────────────────────────────────────────┐
│                   END-TO-END ANATOMY OF A 5G STANDALONE NETWORK            │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│   [UE / Device]                                                            │
│         │  (5G NR Radio)                                                   │
│         ▼                                                                  │
│   ┌──────────────────────────────────────────┐                             │
│   │ 5G RAN (Disaggregated gNodeB)            │                             │
│   │  • RU (Radio Unit)  : RF & MIMO Array    │                             │
│   │  • DU (Dist. Unit)  : Real-time MAC/PHY  │                             │
│   │  • CU (Central Unit): Control & Packets  │                             │
│   └───────────────────┬──────────────────────┘                             │
│                       │  Fiber Backhaul (10–100 Gbps)                      │
│                       ▼                                                    │
│   ┌──────────────────────────────────────────────────────────────────┐     │
│   │ 5G CORE (5GC) — Service-Based Architecture & CUPS                │     │
│   ├──────────────────────────────┬───────────────────────────────────┤     │
│   │ CONTROL PLANE (Centralized)  │ USER PLANE (Edge / MEC Capable)   │     │
│   │ • AMF (Access & Mobility)    │ • UPF (User Plane Function)       │     │
│   │ • SMF (Session Management)   │   Routes user traffic directly to │     │
│   │ • AUSF / UDM (Auth & Data)   │   local edge servers or internet  │     │
│   └──────────────────────────────┴───────────────────────────────────┘     │
└────────────────────────────────────────────────────────────────────────────┘
```

### 1. RAN Disaggregation: RU, DU, and CU
In 5G, a base station (**gNodeB**) no longer has to be a monolithic proprietary box at the tower base. Its functions are split into three modular components:
* **RU (*Radio Unit*)**: Handles RF conversion and the Massive MIMO antenna array at the tower top.
* **DU (*Distributed Unit*)**: Executes time-critical *PHY/MAC/RLC* processing near the cell site.
* **CU (*Central Unit*)**: Manages non-real-time control and packet routing, allowing it to be centralized in regional data centers.

This split enables **Open RAN**, allowing operators to pair radio hardware from Vendor A with cloud-native DU/CU software running on standard x86/ARM servers from Vendor B.

### 2. CUPS and *NSA* vs *SA* Deployment Modes
Inside the **5G Core (5GC)**, 3GPP enforces **CUPS (*Control and User Plane Separation*)**. Session signaling (**AMF** and **SMF**) is decoupled from packet forwarding (**UPF**). Practically, this means the **UPF** can be placed right at the network edge (*Multi-Access Edge Computing / MEC*)—such as inside a factory or hospital—so mission-critical traffic never needs to make a long round-trip to a central capital-city data center.

This brings us to the crucial difference between the two 5G deployment modes:
* **5G Non-Standalone (NSA)**: Uses 5G NR radios anchored to a legacy 4G **EPC** core via *Dual Connectivity*. Download speeds increase, but ultra-low latency and native *Network Slicing* remain unavailable.
* **5G Standalone (SA)**: Connects 5G NR radios directly to a cloud-native **5G Core (5GC)**, unlocking the full specification of 5G.

---

## Three Core Service Pillars (IMT-2020) and *Network Slicing*

The International Telecommunication Union (ITU-R) defines three primary usage scenarios for 5G:

1. **eMBB (*Enhanced Mobile Broadband*)**: High-capacity consumer connectivity—4K/8K video, cloud gaming, and *Fixed Wireless Access (FWA)* bringing broadband to homes without fiber-to-the-home drops.
2. **URLLC (*Ultra-Reliable Low-Latency Communications*)**: Extreme reliability (**99.999%** target) and sub-5 ms latency for industrial automation, coordinated autonomous vehicles, and remote medical procedures.
3. **mMTC (*Massive Machine-Type Communications*)**: Massive connection density (theoretically up to **1 million devices per square kilometer**) with ultra-low power consumption for smart agriculture, utility metering, and logistics tracking.

All three conflicting workloads run concurrently over **Network Slicing**: end-to-end virtualization (spanning RAN, transport, and core) that partitions a single physical infrastructure into isolated logical networks, each backed by its own *Service Level Agreement (SLA)*.

---

## Technical Myths vs Field Realities

From my experience advising campus and regional infrastructure deployments, three common misconceptions about 5G deserve clarification:

* **Myth 1: "5G signals automatically penetrate walls better than 4G."**  
  **Reality:** Wall penetration is governed by **frequency**, not generation label. 5G operating on 3.5 GHz or mmWave experiences significantly higher building attenuation than 4G on 850/900 MHz. Indoor 5G quality therefore depends heavily on *small-cell* density and low-band 700 MHz availability.
* **Myth 2: "5G will make Wi-Fi and fiber optic cables obsolete."**  
  **Reality:** Quite the opposite. Every multi-gigabit 5G cell site **requires high-capacity fiber optic backhaul** behind it. Inside dense offices and university campuses, modern Wi-Fi remains far more cost-effective for local traffic—as I detail in [Understanding Wi-Fi Throughput: PHY Rate vs Real-World Goodput](/en/blog/understanding-wifi-throughput-phy-rate-vs-real-world-goodput).
* **Myth 3: "5G always drains smartphone batteries much faster."**  
  **Reality:** Excessive battery drain primarily occurs during the **5G NSA** transition phase, where the phone's modem must maintain two active radio connections simultaneously (4G LTE as the control anchor plus 5G NR for data). Mature **5G SA** networks with *Connected-mode DRX* power-saving schedules substantially improve energy efficiency.

---

## Closing Thoughts: Understanding 5G as a Digital Infrastructure Foundation

Understanding 5G networks is ultimately not about memorizing peak throughput figures from marketing brochures. For computer science students, network engineers, and infrastructure decision-makers, 5G demonstrates how radio physics (*Massive MIMO*, *flexible numerology*) converges with modern software architecture (*cloud-native 5G Core*, *CUPS*, and *Network Slicing*).

Once we grasp how its three spectrum layers behave and how deeply cellular towers still rely on *fiber optic backhaul*, we can design next-generation applications with realistic engineering expectations—leveraging 5G where mobility, sensor density, and low latency truly matter.
