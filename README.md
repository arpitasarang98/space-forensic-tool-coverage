<div align="center">

# 🛰️ Space-Forensic Tool Coverage

### Derivation Through Satellite System Profiling

**Bae Geun Cho · Arpita Dinesh Sarang · Jun-Ho Hong · Ki-Woong Park**\*, Member, IEEE

*IEEE Access* · Vol. 14 (2026) · pp. 72313–72330 · Open Access

[![DOI](https://img.shields.io/badge/DOI-10.1109%2FACCESS.2026.3686372-3FC6D8?style=flat-square)](https://doi.org/10.1109/ACCESS.2026.3686372)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-111726?style=flat-square)](https://creativecommons.org/licenses/by/4.0/)
[![Journal](https://img.shields.io/badge/Journal-IEEE%20Access-161D2E?style=flat-square)](https://ieeexplore.ieee.org/document/10.1109/ACCESS.2026.3686372)

**[📄 Read the paper](https://doi.org/10.1109/ACCESS.2026.3686372) &nbsp;·&nbsp; [🌐 View the project page](https://arpitasarang98.github.io/space-forensic-tool-coverage/) &nbsp;·&nbsp; [📚 Cite this work](#-cite-this-work)**

</div>

---

## 🗒️ Abstract

> The expanding commercialization of reusable launch vehicles is driving a rapid increase in satellite systems — and with it, a growing wave of cyber threats: ground station compromise, satellite link disruption, and terminal vulnerabilities. Conventional IT forensics, built for terrestrial environments, is nearly inapplicable in space: long propagation delays, restricted visibility, space-specific protocols like CCSDS, and embedded RTOS-based architectures demand a fundamentally different approach.
>
> This paper hierarchically profiles satellite systems across the **Space–Link–Ground** segment structure, codifies the artifacts each segment generates, and systematically maps them to specialized signal-analysis tools and general IT forensic tools through a profiling code. The result is a **forensic tool coverage model** that tells an investigator exactly which tools apply to which artifact, in which segment — validated through simulated scenarios based on the Viasat KA-SAT and Landsat-7/Terra intrusion incidents.

`Cyber Threat Analysis` `Forensic Tool Coverage` `Satellite Digital Forensics` `Segment-Based Forensic Structuring` `Space Infrastructure Security` `Space Cybersecurity`

---

## 🌌 Three Segments, One Artifact Flow

| Segment | Code | What it is | Example artifacts |
|---|---|---|---|
| **Space** | `SC` | Extreme environment, no physical access — RTOS-based embedded CPUs, CAN/RS422/SpaceWire buses | Status/event logs, TM-based state, dump files, camera images |
| **Link** | `LK` | The RF bridge between space and ground — TC uplink, TM downlink, CCSDS protocols | RF signals, I/Q captures, network packets |
| **Ground** | `GS` | Where most forensic evidence lives — Mission Operations Centre, antennas, control systems | RF logs, system/network logs, databases, storage |

---

## 🧩 Anatomy of a Profile Code

Every artifact gets a structured address — `Segment–Domain–Subsystem–Flow–Interface–Format`, then an underscore and the forensic tool that reads it:

```
SC – B/CDHS – OBC – DL[SC→LK→GS] – SbandRF – TMpkt _ Satdump
```

Operators get a simpler **short code** to react in seconds, which investigators expand into the full detailed code and tool set:

```
SC-DL-TM  →  SC-B/CDHS-OBC-DL[SC→LK→GS]-SbandRF/CCSDS-TMpkt  →  gr-satellites · Kaitai Struct · Wireshark
```

---

## 🛠️ Forensic Tool Coverage (condensed)

| Segment · Task | SatDump | gr-satellites | GNU Radio | Wireshark | Zeek | Kibana | PostgreSQL | pandas | Autopsy | KAPE | Volatility3 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Space · Telemetry decoding | ● | ● | ○ | ● | ○ | ○ | ○ | ● | ○ | ○ | ○ |
| Space · Orbit calculation | ● | ● | ○ | ○ | ○ | ○ | ● | ○ | ○ | ○ | ○ |
| Link · Signal recovery | ● | ● | ● | ● | ○ | ○ | ○ | ○ | ○ | ○ | ○ |
| Link · CCSDS frame analysis | ○ | ● | ○ | ● | ○ | ○ | ○ | ○ | ○ | ○ | ○ |
| Ground · Log correlation | ○ | ○ | ○ | ○ | ○ | ● | ○ | ● | ○ | ○ | ○ |
| Ground · Network forensics | ○ | ○ | ○ | ● | ● | ○ | ○ | ○ | ○ | ○ | ○ |
| Ground · Disk forensics | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ● | ● | ○ |
| Ground · Memory/binary | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ● |

● tool can directly parse/decode the artifact · ○ not natively supported for this task · condensed from Table 4; full appendix tables (8–11) cover 20+ tools per segment.

---

## 🎯 Tested Against Two Real Intrusions

<details>
<summary><b>Viasat KA-SAT</b> — Ground station intrusion, 2022</summary>
<br>
A modem OFFLINE cascade across a European beam, traced from short code <code>GS-DL-TM</code> through <code>GS-INT-VPN</code> to an external VPN intrusion that issued mass management commands and destroyed modem firmware.<br><br>
<b>35 days → ~8 days</b> — estimated full response time, real incident vs. modeled workflow.
</details>

<details>
<summary><b>Landsat-7 / Terra</b> — Ground station intrusion, 2007–2008</summary>
<br>
Attackers gained the ability to execute satellite commands via a compromised ground station. Detection time was never publicly disclosed — used as a case for proactive, real-time detection rather than quantitative comparison.<br><br>
<b>~197 days</b> — typical APT detection window this model targets shortening to hours/days.
</details>

---

## 📊 Simulated Performance (n=20, seed=42)

| Metric | Baseline | Proposed model | Improvement |
|---|---|---|---|
| Evidence collection time | 219.7s | 84.6s | 61% faster |
| Unnecessary tool invocation ratio | 0.595 | 0.033 | 94% fewer |
| Root cause correctly identified | 45% (9/20) | 85% (17/20) | +40 pts |

> ⚠️ These figures come from a simulated pipeline comparison using a Python scenario generator, not live satellite operations — real-world environments, security policy, and system performance may lower the actual improvement rate. The authors report this as a theoretical upper limit.

---

## 📚 Cite This Work

```bibtex
@article{cho2026spaceforensic,
  title     = {Space-Forensic Tool Coverage Derivation Through Satellite System Profiling},
  author    = {Cho, Bae Geun and Sarang, Arpita Dinesh and Hong, Jun-Ho and Park, Ki-Woong},
  journal   = {IEEE Access},
  volume    = {14},
  pages     = {72313--72330},
  year      = {2026},
  publisher = {IEEE},
  doi       = {10.1109/ACCESS.2026.3686372}
}
```

---

## 👥 Authors

| | | |
|---|---|---|
| **Bae Geun Cho** | SysCore Laboratory, Sejong University | Former Satellite Operations Engineer (iOPS); now with CES, a satellite imagery provider |
| **Arpita Dinesh Sarang** | SysCore Lab, Dept. of Computer and Information Security, Sejong University | Cyber threat intelligence for software infrastructures |
| **Jun-Ho Hong** | Sungshin Women's University | Assistant Professor, Convergence Security Engineering |
| **Ki-Woong Park** ✳️ | Dept. of Information Security, Sejong University | Full Professor · woongbak@sejong.ac.kr |

✳️ Corresponding author

---

## 🌐 Project Page Setup

```
git init
git add .
git commit -m "Add Space-Forensic project page"
git branch -M main
git remote add origin https://github.com/arpitasarang98/space-forensic-tool-coverage.git
git push -u origin main
```

Then: **Settings → Pages → Source: Deploy from a branch → Branch: `main`, folder: `/ (root)` → Save.**

Live at: **https://arpitasarang98.github.io/space-forensic-tool-coverage/**

---

## 📄 License

© 2026 The Authors. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

<sub>Funding: Institute of Information & Communications Technology Planning and Evaluation (IITP), funded by MSIT — Information Security Core Technology Development Program (Project Nos. RS-2026-25519773, RS-2024-00438551), Realistic Content Core Technology Development Program (Project No. RS-2023-00228996), Information Technology Research Center (ITRC) Program (Project No. IITP-2026-RS-2021-II211816); National Research Foundation of Korea (NRF), funded by MSIT — Basic Research Program (Project No. RS-2026-25481431).</sub>
