---
title: "Unveiling Tanenbaum: Chapter 2 – The Physical Layer: Signals, Media, and Transmission Infrastructure"
linkTitle: "Unveiling Tanenbaum: Ch. 2"
date: 2026-12-08T01:00:00-03:00
draft: false
series: ["Desvendando Tanenbaum"]
tags:
  - computer-networks
  - tanenbaum
  - physical-layer
  - data-transmission
  - optical-fiber
  - digital-modulation
  - multiplexing
  - pstn
  - cellular-networks
  - satellites
summary: "A complete technical guide to the Physical Layer from Tanenbaum (6th ed.): guided and wireless media, Fourier, Nyquist, Shannon, modulation, multiplexing, PSTN, 1G–5G cellular networks, HFC/DOCSIS, satellites, and spectrum policy."
---

> **Academic Disclaimer and Credits:** This article is an in-depth educational synthesis based on **Chapter 2 ("The Physical Layer")** of *Computer Networks* (6th Edition), by **Andrew S. Tanenbaum, Nick Feamster, and David J. Wetherall** (pp. 57–124). It organizes the chapter's topics with structured explanations, visual diagrams, and comparison tables for study and engineering review, without replacing the original textbook.

## Chapter Roadmap and Position in the Stack

Starting from the five-layer hybrid reference model introduced in Chapter 1, we begin our bottom-up journey at the **physical layer** — the material and theoretical foundation of computer networks. Its core problem is defining the electrical, optical, electromagnetic, and timing interfaces required to transmit a raw stream of bits from one machine to another over real physical channels.

This layer addresses how digital information is converted into analog signals (voltages, light pulses, radio waves), transported under fundamental physical constraints (bandwidth, attenuation, distortion, and thermal noise), shared across multiple streams via multiplexing, and deployed at scale in global access and long-haul infrastructures (public telephony, cellular networks, cable TV, and satellites).

> **What remains open for Chapter 3 (Data Link Layer):** The physical layer delivers only a raw bitstream with no integrity guarantees — bits may arrive flipped by noise or interference, and the number of received bits may differ from the number sent. Framing, block-level error detection and correction, flow control, and retransmissions between adjacent nodes belong to the data link layer.

---

## 1. Guided Transmission Media

In guided media, the signal is confined along a physical path (metallic wire or glass fiber). Selecting a medium involves trade-offs across bandwidth (Hz, MHz, GHz), delay, cost, and ease of installation and maintenance. Links may operate in **simplex** (one-way), **half-duplex** (two-way, one direction at a time), or **full-duplex** (simultaneous two-way) modes.

### Persistent Storage (Physical Media)
Writing data onto magnetic tapes or disks and physically transporting them remains surprisingly competitive in raw throughput.

> **Source Example:** A $60 \times 60 \times 60\text{ cm}$ box carrying 1,000 Ultrium tapes (800 TB / 6.4 petabits in the textbook's calculation) delivered overnight across the US achieves an effective bandwidth exceeding **70 Gbps** — or over **1,700 Gbps** for a one-hour trip. Its bottleneck is **latency** (hours or days), making it unsuitable for interactive Web, gaming, or video calls.

### Twisted Pair (UTP and Shielded)
Two insulated copper wires (~1 mm) are twisted helically to cancel electromagnetic interference, since parallel wires act as antennas. Signals are carried as the **voltage difference** between both wires, improving noise immunity.
- **100 Mbps Ethernet** uses 2 of the 4 pairs (one per direction).
- **1 Gbps Ethernet** uses all 4 pairs simultaneously in both directions, requiring local echo cancellation.
- Through **Cat 5e / Cat 6**, cabling is predominantly **UTP** (*Unshielded Twisted Pair*); **Cat 7** adds individual pair shielding and an overall outer shield.

### Coaxial Cable and Power Lines
- **Coaxial cable:** A stiff copper core surrounded by insulation, a braided cylindrical conductor, and a plastic sheath, supporting up to **6 GHz** with strong noise immunity. The two main impedances are **50 ohms** (digital transmission) and **75 ohms** (analog transmission and cable TV, historically matching 300-ohm dipole antennas via a 4:1 ratio).
- **Power lines:** Superimpose MHz-range data signals over 50–60 Hz residential AC wiring, reaching at least **500 Mbps**. Because household wiring is untwisted and appliances switching on/off create transient noise, transmissions must avoid licensed bands (such as amateur radio).

### Optical Fiber
An optical transmission system consists of a light source (**LED** or **semiconductor laser**), a transmission medium (silica glass core surrounded by lower-refractive-index glass cladding and a protective jacket), and a detector (**photodiode**). Light stays trapped in the core through **total internal reflection** whenever it strikes the core/cladding boundary above the critical angle.

![Optical Fiber: Total Internal Reflection and Propagation Modes](/images/tanenbaum-cap-2/fibra-optica-reflexao.svg)

- **Multimode fiber:** Core diameter $> 50\ \mu\text{m}$; multiple light rays bounce at different angles (modes), causing modal dispersion; typical reach up to ~15 km.
- **Single-mode fiber:** Core diameter of $8\text{–}10\ \mu\text{m}$ (a few wavelengths), acting as a straight waveguide; achieves **100 Gbps over 100 km without amplification**.
- **Three infrared operating bands** (25,000–30,000 GHz each): **0.85 µm** (higher attenuation, short distances, GaAs lasers), **1.30 µm**, and **1.55 µm** (loss $< 5\%$ per km; 1.55 µm supports erbium-doped optical amplifiers — EDFA). Attenuation is expressed in dB/km: a power factor of 2 corresponds to $10\log_{10} 2 = 3\text{ dB}$.
- **Splicing and tuning:** Mechanical connectors lose 10–20% of light; mechanical splices (~5 min) lose ~10%; fusion splices are nearly seamless. Wavelength tuning relies on **Fabry-Perot** or **Mach-Zehnder** interferometers.
- **Electronic bottleneck & trade-offs:** Photodiode response time limits a single channel to ~100 Gbps, motivating parallel optical channels. In the field, buried fiber (~1 m deep) faces backhoes and rodents; undersea cables face trawlers and giant squid. Fiber is also fragile under tight bends, inherently unidirectional, and requires pricier interfaces than copper.

| Criterion | Twisted Pair (UTP Cat 5e/6/7) | Coaxial Cable (50 / 75 ohms) | Optical Fiber (Single-mode / Multimode) |
|---|---|---|---|
| **Physical principle** | Differential voltage across twisted copper wires | Central copper core + cylindrical braided shield | Light pulses confined by total internal reflection |
| **Typical bandwidth** | Tens to hundreds of MHz | Up to 6 GHz | 25,000–30,000 GHz per infrared band (0.85 / 1.30 / 1.55 µm) |
| **Repeater spacing** | A few km (~100 m in LANs) | Greater than twisted pair | ~50 km long-haul (up to 100 km at 100 Gbps single-mode) |
| **Noise / EMI immunity** | Moderate (improved with shielding in Cat 7) | Excellent noise immunity | Complete (immune to surges, EMI, and chemical corrosion) |
| **Primary application** | Telephone local loops (Cat 3), Ethernet LANs | HFC cable TV / DOCSIS networks (75 ohms) | Long-haul backbones, FTTH/PON, high-speed LANs |

---

## 2. Wireless Transmission and Spectrum Propagation

Beyond supporting mobile devices, wireless links overcome geographic obstacles (mountains, forests, swamps) where cabling is impractical. Modern digital wireless networking traces its roots to the **ALOHA** project (1970s, Norman Abramson, University of Hawaii).

### The Electromagnetic Spectrum
Moving electrons radiate electromagnetic waves propagating in vacuum at the speed of light ($c \approx 3 \times 10^8\text{ m/s}$, or ~30 cm/ns; roughly $2/3$ as fast in copper or fiber). Frequency ($f$) and wavelength ($\lambda$) obey:

$$
\lambda f = c
$$

As a rule of thumb, with $\lambda$ in meters and $f$ in MHz, $\lambda f \approx 300$ (e.g., $100\text{ MHz} \Rightarrow \lambda \approx 3\text{ m}$; $1,000\text{ MHz} \Rightarrow \lambda \approx 0.3\text{ m}$). The ITU classifies bands from **LF** (*Low Frequency*) to **THF** (*Tremendously High Frequency*). Radio, microwave, infrared, and visible light can be modulated for data; ultraviolet, X-rays, and gamma rays are hard to modulate, fail to penetrate buildings, and are biologically hazardous.

![Electromagnetic Spectrum and Wireless Propagation Modes](/images/tanenbaum-cap-2/espectro-propagacao.svg)

### Spread Spectrum and UWB
While narrowband signals ($\Delta f / f \ll 1$) maximize spectral efficiency, spread-spectrum schemes trade bandwidth for resilience against interference and multipath fading:
- **FHSS (*Frequency Hopping Spread Spectrum*):** Hops across frequencies hundreds of times per second using a pseudo-random sequence; ideal for crowded ISM bands and jamming resistance.
- **DSSS (*Direct Sequence Spread Spectrum*):** Multiplies data bits by a higher-rate code sequence to spread energy across a wide band, enabling simultaneous sharing (foundation of CDMA, 3G, GPS, and legacy 802.11b).
- **UWB (*Ultra-WideBand*):** Emits very short, ultra-low-power pulses spanning at least **500 MHz** (or 20% of center frequency), delivering hundreds of Mbps over short distances beneath the noise floor while enabling high-precision ranging.

### Propagation Behavior Across the Spectrum
- **Radio (VLF, LF, MF, HF, VHF):** Omnidirectional waves that penetrate buildings. Whereas guided media attenuate by a fixed fraction per unit distance (e.g., 20 dB per 100 m in twisted pair), free-space radio drops roughly **6 dB each time distance doubles**. VLF/LF/MF travel as **ground waves** (up to ~1,000 km; AM radio uses MF). HF and VHF refract off the **ionosphere** (100–500 km altitude), enabling intercontinental reach.
- **Microwaves (> 100 MHz):** Travel nearly in straight lines and can be focused with parabolic dishes. Earth's curvature requires line-of-sight repeaters (~80 km apart for 100 m towers). They suffer **multipath fading** and, above **4 GHz**, rain absorption (carriers keep ~10% spare channels).
- **Infrared:** Short-range, inexpensive, directional (remote controls), blocked by solid objects.
- **Free-space optics (Laser):** Point-to-point rooftop links offering high bandwidth, low cost, and license-free operation.

> **Source Example:** At a European conference, a rooftop laser link worked flawlessly at night but failed every morning at 9 AM: solar heating generated thermal convection currents above the roof, deflecting the laser beam off the photodetector.

---

## 3. From Waveforms to Bits: Theory, Modulation, and Multiplexing

### Fourier Analysis, Nyquist, and Shannon Limits
Any periodic signal $g(t)$ with period $T$ and fundamental frequency $f = 1/T$ can be decomposed by a **Fourier Series** into a sum of harmonic sines and cosines:

$$
g(t) = \frac{1}{2}c + \sum_{n=1}^{\infty} a_n \sin(2\pi n f t) + \sum_{n=1}^{\infty} b_n \cos(2\pi n f t)
$$

Physical channels act as low-pass filters with cutoff frequency $f_c$ (the $-3\text{ dB}$ half-power point). Harmonics above $f_c$ are attenuated, rounding square pulses. In the textbook's classic example, sending ASCII `"b"` (`01100010`) over a ~3 kHz voice line at 9,600 bps (first harmonic at 1,200 Hz) allows only 2 harmonics through; at 38,400 bps, zero harmonics pass.

Two theorems establish the mathematical ceiling of channel capacity:

1. **Nyquist Theorem (noiseless channel):** For bandwidth $B$ (Hz) and $V$ discrete signal levels (requiring $2B$ samples/s):
   $$
   \text{Max data rate} = 2B \log_2 V \text{ bits/s}
   $$
   *(A noiseless 3 kHz channel with binary signaling $V=2$ is capped at 6,000 bps.)*

2. **Shannon Capacity (noisy channel):** Relates $B$ to the signal-to-noise ratio $S/N$ (in decibels, $\text{SNR}_{\text{dB}} = 10\log_{10}(S/N)$):
   $$
   C = B \log_2\left(1 + \frac{S}{N}\right) \text{ bits/s}
   $$
   *(Source example: an ADSL line with $B \approx 1\text{ MHz}$ and $\text{SNR} = 40\text{ dB}$, i.e., $S/N = 10,000$, has a theoretical ceiling just above 13 Mbps — specified in practice up to 12 Mbps.)*

### Digital Modulation: Baseband and Passband
Modulation encodes bits into observable physical changes. **Baseband** transmission uses line codes near 0 Hz; **passband** modulation shifts data onto a carrier by varying amplitude (**ASK**), frequency (**FSK**), phase (**BPSK / QPSK**), or both amplitude and phase (**QAM**).

![Digital Modulation: Line Codes and Constellation Diagrams](/images/tanenbaum-cap-2/codigos-linha-constelacao.svg)

- **NRZ (*Non-Return-to-Zero*):** Positive voltage = 1, negative = 0; simple, but long runs of identical bits cause clock drift and DC imbalance.
- **NRZI (*NRZ Inverted*):** A transition encodes 1; no transition encodes 0 (used in USB).
- **Manchester:** XORs the clock with data; guarantees clock recovery on every bit, at the cost of double bandwidth (100% overhead; classic Ethernet).
- **Bipolar / AMI (*Alternate Mark Inversion*):** `0` = 0 V; `1` alternates $+V$ and $-V$ to preserve DC balance.
- **4B/5B, 8B/10B, and Scrambling:** Map bit blocks to ensure transitions with modest overhead (20% for 4B/5B), or XOR data with a pseudo-random sequence (zero bandwidth overhead) to spread spectral energy.
- **QPSK and QAM Constellations:** QPSK (4 phases) carries 2 bits/symbol; QAM-16 carries 4 bits/symbol; QAM-64 carries 6 bits/symbol. **Gray coding** ensures adjacent constellation points differ by only 1 bit, minimizing bit errors under noise.

### Multiplexing: FDM, OFDM, TDM, CDMA, and WDM
To share a single physical medium among multiple flows without destructive interference, the physical layer uses five primary techniques:

![Multiplexing: FDM, OFDM, TDM, and WDM](/images/tanenbaum-cap-2/multiplexacao-fdm-ofdm-tdm-wdm.svg)

- **FDM:** Splits spectrum into sub-bands separated by **guard bands**.
- **OFDM:** Uses many mathematically orthogonal subcarriers (each peak aligns with its neighbors' nulls), eliminating guard bands; powers Wi-Fi 802.11, 4G, DOCSIS 3.1, and ADSL (as DMT).
- **TDM vs. STDM:** TDM assigns fixed synchronous time slots (T1/E1, SONET, GSM); **STDM** (*Statistical TDM*) allocates capacity on demand (packet switching).
- **WDM / DWDM:** Optical FDM over fiber. DWDM narrows channel spacing down to 12.5 GHz, supporting up to **320 channels per fiber** with all-optical amplifiers every 1,000 km.
- **CDMA:** Assigns each station an orthogonal bipolar ($\pm 1$) **chip sequence** of length $m$ (e.g., Walsh codes):
  $$
  S \cdot T \equiv \frac{1}{m} \sum_{i=1}^{m} S_i T_i = 0, \qquad S \cdot S = 1, \qquad S \cdot \overline{S} = -1
  $$
  Signals add linearly on the channel; the receiver recovers a station's bit via the normalized inner product with that station's chip sequence.

---

## 4. The Public Switched Telephone Network — PSTN

Stringing private cables across public streets is expensive and generally illegal, so long-haul data networks historically relied on the **PSTN**, originally engineered for ~3,100 Hz analog voice. The combined length of all local loops worldwide equals roughly a thousand round trips to the Moon.

### The Local Loop: Modems, ADSL, and Optical Fiber (PON)
- **Telephone modems:** Limited to 3,100 Hz; reach **56 kbps** (vs. 33.6 kbps between two analog modems) because the ISP end connects digitally to the end office, eliminating quantization noise on one local loop (8,000 samples/s $\times$ 7 data bits + 1 control bit in the US = 56,000 bps).
- **xDSL / ADSL:** Partitions 1.1 MHz of twisted pair into **256 subchannels of 4,312.5 Hz** via DMT/OFDM. An analog splitter near the **NID** (*Network Interface Device*) separates voice (**POTS**, 0–4 kHz) from data (> 26 kHz) routed to the **DSLAM** at the end office. Evolved from ADSL/ADSL2+ (up to 24 Mbps) to VDSL2 (200/100 Mbps) and **G.fast** with bonding and FTTdp (~1 Gbps at 100 m).
- **FTTX / PON (*Passive Optical Network*):** Includes FTTN, FTTdp, FTTC, and **FTTH**. Up to ~100 homes share a fiber to the central office via unpowered passive optical splitters. **GPON** broadcasts encrypted downstream traffic (2.4 Gbps) and coordinates upstream traffic (1.2 or 2.4 Gbps up to 20 km) using synchronized time slots.

### Digital Trunks (PCM, T1/E1, SONET) and Switching
At the end office, a **codec** digitizes voice via **PCM** (*Pulse Code Modulation*): 8,000 samples/s (every $125\ \mu\text{s}$) quantized into 8-bit logarithmic samples ($\mu$-law or A-law companding, ITU G.711), yielding **64 kbps**.
- **T1 and E1:** **T1** multiplexes 24 8-bit channels + 1 framing bit = 193 bits every $125\ \mu\text{s}$ (**1.544 Mbps**). European **E1** combines 32 channels (30 data + 2 signaling) = **2.048 Mbps**.
- **SONET / SDH:** Transmits synchronous **810-byte frames** (9 rows $\times$ 90 columns: 3 columns of section/line overhead + 87 columns of *Synchronous Payload Envelope* — SPE) every $125\ \mu\text{s}$, defining **STS-1 / OC-1 = 51.84 Mbps** gross (49.536 Mbps payload), scaling up to **OC-768 / STM-256 = 39,813.12 Mbps**.

![PSTN: ADSL Architecture and Circuit vs. Packet Switching](/images/tanenbaum-cap-2/pstn-adsl-comutacao.svg)

| Criterion | Circuit Switching | Packet Switching |
|---|---|---|
| **Call setup** | Required (prior establishment) | Not needed |
| **Dedicated physical path** | Yes | No |
| **Every packet follows same route** | Yes | No |
| **Packets arrive in order** | Yes | No |
| **Switch failure is fatal** | Yes | No |
| **Available bandwidth** | Fixed | Dynamic |
| **When congestion can occur** | At setup time | On every packet |
| **Potentially wasted bandwidth** | Yes | No |
| **Store-and-forward transmission** | No | Yes |
| **Traditional billing** | Per minute | Per byte |

---

## 5. Cellular Networks, Cable Networks, and Satellites

![Cellular Networks, HFC/DOCSIS Spectrum, and Satellite Orbits](/images/tanenbaum-cap-2/celulas-hfc-satelites.svg)

### Mobile Telephone Networks (1G to 5G)
To cope with scarce licensed spectrum, cellular networks divide geography into **cells** (modeled as hexagons) with **frequency reuse** across non-adjacent clusters and subdivision into **microcells** in dense areas. Mobility relies on **handoff** (*hard handoff* breaks before making; *soft handoff* connects to the new base station before releasing the old one) and **paging** to locate devices.

- **1G (Analog voice):** AMPS (1983, US), 10–20 km cells, 30 kHz channels.
- **2G (Digital voice — GSM):** Added compression, encryption, and SMS. Managed by **BSC**, **MSC**, **HLR**, and **VLR**, GSM combines FDM and TDM: at 900 MHz it uses 124 pairs of 200 kHz simplex channels, each split into 8 TDM slots (4.615 ms frame; 26 frames = 120 ms multiframe), yielding 13 kbps net voice.
- **3G (Digital voice and data — WCDMA):** Wideband CDMA (3.84 Mchips/s over 5 MHz channels). On the asynchronous uplink, it uses pseudo-random sequences and **fast power control (1,500 times/s)** to overcome the near-far problem, while facilitating *soft handoff*.
- **4G LTE (All-packet switching):** Eliminates circuit switching, operating over the IP-based **EPC** (*Evolved Packet Core*: S-GW, MME, P-GW, HSS) with **eNodeB** towers and voice over **VoLTE**.
- **5G:** Combines smaller cells, **millimeter waves (mmWave, 20–300 GHz)** with highly directional antennas, **Massive MIMO / FD-MIMO**, and **network slicing** powered by SDN and NFV, targeting up to 20 Gbps and ultra-low latency.

### Cable Networks: HFC and DOCSIS
Legacy one-way community antenna TV networks evolved into **HFC (*Hybrid Fiber Coax*)**: optical fiber trunks to neighborhood fiber nodes and shared coaxial drops to homes, coordinated by the **CMTS** (*Cable Modem Termination System*) at the headend.
- **Frequency allocation (US):** 5–42 MHz (upstream), 54–550 MHz (6 MHz TV channels and FM radio), and 550–750+ MHz (downstream).
- **DOCSIS:** Evolved through **DOCSIS 3.1** (OFDM, > 1 Gbps downstream) and symmetric Full Duplex. A 6 MHz channel delivers ~27 Mbps net with QAM-64 and ~39 Mbps net with QAM-256.
- **Shared medium:** Unlike dedicated PSTN twisted pairs, neighbors on the same fiber node share coaxial capacity (operators perform node splits from ~500 down to ~70 homes). Downstream is contention-free (204-byte packets); upstream is noisier and split into TDM **minislots** contested via CDMA or ALOHA with binary exponential backoff. Because all modems hear cable traffic, bidirectional encryption is mandatory.

### Communication Satellites (GEO, MEO, and LEO)
Satellites act as orbital repeaters carrying **transponders** (operating as *bent pipes* or with onboard regeneration) for remote regions, mobile coverage, and wide-area broadcast. Low-cost **VSAT** terminals (antennas $\le 1\text{ m}$, ~1 W) typically communicate with each other via a high-gain ground hub.

| Criterion | GEO (Geostationary) | MEO (Medium Earth Orbit) | LEO (Low Earth Orbit) |
|---|---|---|---|
| **Approximate altitude** | ~35,800 km (equatorial) | ~5,000–15,000 km (GPS: 20,200 km) | Below 2,000 km |
| **Round-trip latency** | ~270 ms (540 ms via VSAT hub) | 35–85 ms | 40–150 ms (~50 ms typical) |
| **Satellites for global coverage** | 3 (excluding poles) | ~10 (~30 for GPS) | Dozens to hundreds (66 Iridium, 48 Globalstar) |
| **Tracking** | Fixed antenna (stationary in sky) | Slow tracking (~6 h orbit) | Fast motion; frequent orbital handoffs |
| **Typical use** | Satellite TV, rural VSATs | Navigation (GPS) | Mobile voice & Internet backbone (OneWeb, Iridium) |

---

## 6. Access Network Comparison and Physical-Layer Policy

Physical-layer architectures are shaped not only by physics, but also by field reliability, deployment economics, and government regulation:
- **Reliability comparison:** FCC MBA measurements show cable and DSL reaching at least "two nines" (99% availability), narrowing the historical gap with traditional telephony's "five nines"; satellite and metropolitan wireless remain less reliable.
- **Spectrum allocation:** Coordinated globally by **ITU-R**, yet governed nationally (e.g., FCC in the US) via multi-billion-dollar auctions (5G bands at 24–49 GHz and C-band 3.7–4.2 GHz) alongside unlicensed bands such as **ISM** (902–928 MHz, 2.4 GHz), **U-NII** (5 GHz), **60 GHz** (oxygen absorption limits range), and TV *white spaces* (~700 MHz). Technologies like **LTE-U** require fair coexistence with Wi-Fi.
- **Cellular and telephone policy:** Unified 1G standardization in the US enabled immediate nationwide roaming, whereas European fragmentation was only resolved with 2G GSM. The 1984 AT&T breakup created **LATAs**, **LECs**, and **IXCs**, later opened to cross-competition by the 1996 Telecommunications Act alongside virtual carriers (**MVNOs**). Contemporary regulatory issues include **SS7** signaling insecurities and the legal distinction between voice and SMS.

---

## 7. Physical Layer Technical Glossary

| # | Technical Term | Definition Faithful to Source | Textbook Example or Application |
|---|---|---|---|
| 1 | **Bandwidth** | Range of frequencies passed without severe attenuation (Hz), or max data rate (bits/s). | Voice phone line capped at 3,100 Hz; ADSL channel at ~1 MHz. |
| 2 | **SNR (*Signal-to-Noise Ratio*)** | Ratio of signal power ($S$) to thermal noise power ($N$), in dB ($10\log_{10} S/N$). | Short ADSL line with 40 dB SNR ($S/N = 10,000$). |
| 3 | **Baud Rate** | Number of physical signal changes or symbols transmitted per second. | 2,400-baud modem carrying multiple bits per symbol. |
| 4 | **QAM** | Passband modulation varying amplitude and phase jointly on a constellation. | QAM-16, QAM-64, and QAM-256 in DOCSIS and ADSL. |
| 5 | **OFDM** | Multiplexing across narrow, orthogonal subcarriers without guard bands. | Wi-Fi 802.11, 4G LTE, DOCSIS 3.1, and ADSL (DMT). |
| 6 | **CDMA** | Spread-spectrum access where stations share a band using orthogonal chip codes. | 3G cellular networks (WCDMA) and GPS. |
| 7 | **PCM** | Analog voice digitization at 8,000 samples/s ($125\ \mu\text{s}$) with 8-bit log quantization (64 kbps). | PSTN end-office codecs (ITU G.711). |
| 8 | **SONET** | Synchronous optical TDM standard using 810-byte frames every $125\ \mu\text{s}$ (OC-1 = 51.84 Mbps). | Long-haul optical carrier trunks. |
| 9 | **HFC** | Cable architecture pairing optical fiber trunks to neighborhood nodes with shared coax drops. | Broadband Internet access via DOCSIS. |
| 10 | **Handoff (Handover)** | Transferring an active mobile session between base stations as the user moves. | *Soft handoff* in 3G CDMA and *hard handoff* in FDM systems. |

---

> **Closing Synthesis:** The physical layer establishes that all digital communication depends on translating bits into analog signals over guided or unguided media within unbreakable mathematical limits set by Fourier, Nyquist, and Shannon. Line codes, multilevel modulation (QAM), multiplexing (FDM, OFDM, TDM, CDMA, WDM), and global access infrastructures (PSTN/ADSL/PON, 1G–5G, HFC/DOCSIS, and satellites) optimize these physical channels under economic and regulatory constraints. Because the physical layer provides no guarantees of bit integrity, framing, or flow control, those challenges directly motivate the **Data Link Layer** in Chapter 3.
