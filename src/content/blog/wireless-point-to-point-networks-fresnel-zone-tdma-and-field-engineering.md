---
title: "Wireless Point-to-Point (PtP) Networks: Fresnel Zone Engineering, TDMA Protocols, Alignment Best Practices, and Future Outlook"
description: "A practitioner's guide and expert essay on Wireless Point-to-Point (PtP) networking: Line of Sight & Fresnel Zone physics, 5 GHz vs. 60 GHz spectrum selection, TDMA protocols (MikroTik Nv2), transparent L2 Bridge configuration, and lightning protection."
pubDate: 2026-12-13
updatedDate: 2026-12-13
category: "Computer Networks"
tags:
  - Wireless Networking
  - Point-to-Point
  - MikroTik
  - Computer Networks
  - Fresnel Zone
  - TDMA
  - Network Architecture
featured: true
draft: false
cover: "/images/articles/wireless-point-to-point.svg"
coverAlt: "Engineering diagram of Wireless Point-to-Point link, Fresnel Zone clearance, RSSI/CCQ telemetry, and transparent Bridge mode"
seoTitle: "Wireless Point-to-Point (PtP) Networks: Practitioner Guide & Future — MAS-AGUS"
seoDescription: "Master Wireless Point-to-Point (PtP) engineering: Line of Sight, Fresnel Zone math, TDMA vs. CSMA/CA, MikroTik bridge/station-bridge setup, and 60 GHz hybrid links."
focusKeyword: "Wireless Point to Point Networks"
lang: "en"
translationSlug: "jaringan-wireless-point-to-point-rekayasa-fresnel-tdma-dan-implementasi"
---

> **Expert Opinion & Network Engineering Practitioner Guide (Model 2)**  
> **Author:** Agus Sifaunajah (MAS-AGUS)  
> **Core Focus:** Long-Range Wireless Backhaul Engineering, Line of Sight & Fresnel Zone Physics, TDMA Protocols, MikroTik Transparent Bridging, and Outdoor Infrastructure Protection.

---

## When Fiber Optic Trenches Are Blocked by Rivers and Highways

During field network deployments—whether interconnecting university campus buildings split by a provincial highway, linking rural district government offices, or bridging school branches under an educational foundation—one physical obstacle arises repeatedly: **trenching fiber optic cables across locations is blocked by road permits, wide rivers, or prohibitive pole-rental costs.**

At this physical impasse, **Wireless Point-to-Point (PtP) networking** emerges as an elegant engineering solution. By mounting a pair of directional radio dishes facing one another atop rooftops or steel towers, we can project a data link delivering hundreds of Megabits to multi-Gigabits per second across several kilometers of open air—without a single meter of physical cable spanning the gap.

Yet my field experience mentoring technicians reveals one pervasive misconception: **many assume deploying a PtP radio link is no different from plugging in a living-room Wi-Fi router.** As a result, links drop whenever tropical rain hits, latency spikes under load, or throughput collapses despite bars showing "full signal."

---

## Essential RF Physics: *Line of Sight* and the *Fresnel Zone*

Before opening any radio configuration console, a network engineer must respect electromagnetic wave physics:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│             LINE OF SIGHT (LoS) & FRESNEL ZONE ANATOMY (PtP)                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [Site A Antenna] ══════════════════════════════════════ [Site B Antenna]  │
│         \            . - ~ ~ ~ ~ ~ ~ ~ ~ - .            /                   │
│          \       . '     Visual LoS Line     ' .       /                    │
│           \    .         (Distance D = 5 km)     .    /                     │
│                ' .      Fresnel Radius (r)     . '                          │
│                    ' - _ _ _ _ _ _ _ _ _ _ - '                              │
│                                 ▲                                           │
│                         [Tree Top / Rooftop]                                │
│     *Golden Rule: At least 60%–80% of the First Fresnel Zone MUST be clear!*│
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1. Visual LoS vs. Radio LoS (Fresnel Zone)
Field technicians often say: *"I can see the tower at Site B with my bare eyes from Roof A—we're good to go!"* That is a classic fallacy. Radio waves do not travel like a razor-thin laser beam; they expand outward into a three-dimensional rugby-ball ellipse known as the **Fresnel Zone**.

If treetops, corrugated metal roofs, or water tanks intrude into that ellipse, RF waves reflect off the obstruction (*multipath interference*) and arrive out of phase, canceling out signal strength. Mathematically, the radius of the First Fresnel Zone at any point along a link is approximated by:

$$r = 17.32 \times \sqrt{\frac{d_1 \times d_2}{f \times D}}$$

Where $r$ is the radius (meters), $d_1$ and $d_2$ are distances from the obstruction to each antenna (km), $D$ is total link distance (km), and $f$ is operating frequency (GHz). **Practitioner's rule of thumb: at least 60% to 80% of the First Fresnel Zone must remain completely unobstructed.** Otherwise, you must elevate tower height at one or both ends.

### 2. Choosing Between 2.4 GHz, 5 GHz, and 60 GHz
* **2.4 GHz**: Longer wavelengths tolerate slight foliage better, but the band is heavily polluted by consumer Wi-Fi routers and Bluetooth devices (*high noise floor*). Avoid 2.4 GHz for primary backhauls.
* **5 GHz (The Mid-to-Long Range Standard)**: Offers wider channels (20/40/80 MHz) and cleaner spectrum for links spanning 1 km to 30+ km using high-gain directional dishes such as MikroTik LHG, DynaDish, or Ubiquiti PowerBeam.
* **60 GHz (mmWave / *Wireless Wire*)**: The modern choice for short hops (100 meters to ~1.5 km) demanding **1 Gbps to 2+ Gbps full-duplex** fiber-like throughput. Its spectrum is virtually interference-free, though links exceeding 1 km are susceptible to heavy tropical *rain fade*.

---

## Why PtP Links Demand *TDMA*, Not Standard Wi-Fi

Standard Wi-Fi (IEEE 802.11 CSMA/CA) relies on *"Listen Before Talk."* Inside a small office, that works cleanly. Across 5 kilometers of open sky, propagation delay prevents distant radios from hearing one another reliably (*the hidden node problem*). Packet collisions explode, ping jitter spikes into hundreds of milliseconds, and throughput collapses.

Professional PtP backhauls therefore disable legacy CSMA/CA and enforce **TDMA (*Time Division Multiple Access*)** protocols—such as **Nv2** on [MikroTik RouterOS](/en/blog/evolution-of-mikrotik-1996-2026-routing-and-network-infrastructure) or Ubiquiti **airMAX**. Under TDMA, the Master radio acts as a precision conductor assigning microsecond transmit time slots, eliminating air-interface collisions and preserving crisp latency under heavy packet-per-second (PPS) loads.

---

## Practical Setup: Engineering a Transparent L2 Bridge in MikroTik

When interconnecting buildings—as analyzed in [Understanding Computer Network Topologies](/en/blog/understanding-computer-network-topologies-and-future-outlook)—a common beginner mistake is enabling *Routing/NAT* on the radio interfaces, creating messy *Double NAT* and breaking Layer 2 isolation.

Best practice is turning the PtP link into a **"virtual transparent Ethernet cable" (*Layer 2 Transparent Bridge*)** using **`bridge`** (Site A) and **`station-bridge`** (Site B) so *IEEE 802.1Q VLAN trunks* traverse seamlessly:

```routeros
# =====================================================================
# SITE A CONFIGURATION (MASTER / AP BRIDGE) — MIKROTIK ROUTEROS
# =====================================================================
/interface bridge add name=bridge-ptp
/interface bridge port add bridge=bridge-ptp interface=ether1
/interface bridge port add bridge=bridge-ptp interface=wlan1

/interface wireless security-profiles
add name=ptp-aes mode=dynamic-keys authentication-types=wpa2-psk \
    wpa2-pre-shared-key="SecretPtPKey_2026!"

/interface wireless
set [ find default-name=wlan1 ] disabled=no mode=bridge \
    band=5ghz-a/n/ac channel-width=20/40mhz-Ce frequency=5745 \
    ssid="LINK-PTP-BLDG-A-B" wireless-protocol=nv2 \
    nv2-preshared-key="SecretPtPKey_2026!" nv2-security=enabled \
    security-profile=ptp-aes tx-power-mode=card-rates
```

```routeros
# =====================================================================
# SITE B CONFIGURATION (SLAVE / STATION BRIDGE) — MIKROTIK ROUTEROS
# =====================================================================
/interface bridge add name=bridge-ptp
/interface bridge port add bridge=bridge-ptp interface=ether1
/interface bridge port add bridge=bridge-ptp interface=wlan1

/interface wireless
set [ find default-name=wlan1 ] disabled=no mode=station-bridge \
    band=5ghz-a/n/ac ssid="LINK-PTP-BLDG-A-B" \
    wireless-protocol=nv2 nv2-preshared-key="SecretPtPKey_2026!" \
    nv2-security=enabled
```

### Three Golden Rules When Aligning Dishes in the Field:
1. **Never Crank *TX Power* to Maximum**: Maxing out transmit power introduces amplifier distortion, degrading modulation rates (dropping from 256-QAM down to 16-QAM). Tune TX power so received signal rests comfortably between **-48 dBm and -62 dBm** (signals hotter than -40 dBm can saturate and deafen the receiver!).
2. **Verify *Chain Balance* (Horizontal vs. Vertical)**: On dual-polarization MIMO 2x2 dishes, keep `Chain 0` and `Chain 1` within **3 dB** of each other. A wide gap (e.g., -55 dBm vs. -68 dBm) signals physical dish misalignment or partial grazing along the Fresnel boundary.
3. **Target *CCQ (Client Connection Quality)* > 90%**: CCQ measures true delivered efficiency against theoretical modulation capacity. A strong signal (-50 dBm) paired with 45% CCQ indicates severe co-channel interference—run a Spectral Scan immediately and migrate to a cleaner channel.

---

## Critical Practitioner Notes: Air-Interface Security & Lightning Protection

In tropical climates prone to intense thunderstorms, physical grounding and cybersecurity are inseparable:

1. **Grounding & Outdoor Shielded Cabling (FTP/STP)**: Metal dishes atop steel masts attract lightning-induced surges. Always deploy outdoor-rated **shielded FTP/STP Cat6** cabling with grounded metallic RJ45 connectors, and install an *Ethernet Surge Protector (arrester)* prior to entering your server rack.
2. **Isolate Management Interfaces**: Never place radio management IPs on the same flat subnet as student or guest Wi-Fi. Confine antenna administration to a dedicated **Management VLAN** protected by *Default Deny* firewall rules on the `input` chain—as detailed in [Network Firewalls: Stateful Inspection & Zero Trust](/en/blog/network-firewalls-stateful-inspection-ngfw-and-future-zero-trust).

---

## Future Perspectives for Wireless PtP Backhauls (2026 & Beyond)

As edge bandwidth demands climb, PtP engineering is evolving rapidly:

1. **Hybrid *Dual-Band* Links (60 GHz + 5 GHz Automated Failover)**: Modern dishes integrate both 60 GHz and 5 GHz radios in a single enclosure. In clear weather, traffic surges across multi-Gigabit 60 GHz channels; the instant tropical *rain fade* attenuates 60 GHz, traffic shifts seamlessly to the 5 GHz backup radio in milliseconds without dropping active TCP sessions.
2. **Wi-Fi 7 (802.11be) & *Multi-Link Operation (MLO)***: Brings 4096-QAM modulation and multi-band aggregation to short-range outdoor bridges in dense urban corridors.
3. **Convergence of *Free-Space Optics (FSO)* and LEO Satellites**: License-free optical laser links delivering 10+ Gbps with virtually zero RF eavesdropping risk are maturing for high-security campuses, complementing Low Earth Orbit (LEO) satellites to close [The ICT Implementation Divide Between Central and Local Governments](/en/blog/ict-implementation-divide-between-central-and-local-governments).

---

## Epilogue: Reliability in the Air Starts with Discipline on Paper

Engineering a resilient Wireless Point-to-Point link is never about buying the most expensive dish or cranking wattage to maximum. Dependability stems from meticulous link-budget math, respecting the Fresnel Zone, patient tower alignment, and disciplined management-plane security.

When those engineering fundamentals align, a pair of radios in open air performs with the quiet reliability of buried fiber—bridging physical divides and bringing equitable connectivity to schools, public agencies, and communities.

---

## References & Related Resources

1. **MikroTik Documentation — Wireless, Nv2 TDMA, & 60 GHz Wireless Wire**: Technical configuration guides for `bridge/station-bridge` links and RF tuning at [help.mikrotik.com](https://help.mikrotik.com/docs/).
2. **IEEE 802.11 & ITU-R P.526 Recommendations**: Standards governing Free Space Path Loss, RF propagation, and Fresnel Zone clearance.
3. **Relevant Articles in the MAS-AGUS Knowledge Hub**:
   - Hardware & RouterOS v7 ecosystem: [The Evolution of MikroTik (1996–2026)](/en/blog/evolution-of-mikrotik-1996-2026-routing-and-network-infrastructure).
   - Physical vs. logical network design: [Understanding Computer Network Topologies and Future Perspectives](/en/blog/understanding-computer-network-topologies-and-future-outlook).
   - Hardening routers & VLAN isolation: [Network Firewalls: Stateful Inspection, NGFW, and the Zero Trust Future](/en/blog/network-firewalls-stateful-inspection-ngfw-and-future-zero-trust).
   - Bridging regional infrastructure gaps: [The ICT Implementation Divide Between Central and Local Governments](/en/blog/ict-implementation-divide-between-central-and-local-governments).
