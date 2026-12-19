<div align="center">

# YoungJoon Lee · 이영준

### Embedded Systems · Intelligent Wireless Networks · UAV / Robotics · Disaster Response R&D

**Computer Engineering @ Pai Chai University**  
**Senior Researcher @ ToBeUnicorn · Founder & Lab Lead @ PAICHAI NEXUS**

*From electronic circuits and embedded devices to networked autonomous systems — designing, integrating, and verifying the complete system.*

[![GitHub](https://img.shields.io/badge/GitHub-gxmzung-181717?style=for-the-badge&logo=github)](https://github.com/gxmzung)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-YoungJoon_Lee-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/youngjoon-gamjeong/)
[![Technical Blog](https://img.shields.io/badge/Technical_Blog-Tistory-FF5544?style=for-the-badge)](https://youngjunlee.tistory.com/)
[![CV](https://img.shields.io/badge/Curriculum_Vitae-Available_on_Request-334155?style=for-the-badge)](#curriculum-vitae--contact)

</div>

---

## About Me

I am a computer engineering undergraduate and industry R&D practitioner with experience spanning **electronic hardware, embedded systems, UAV/GCS telemetry, GNSS/RTK, geospatial computing, heterogeneous communications, and system integration**.

My engineering background began with **circuit design, PCB development, hardware testing, and production engineering**. I now work on connecting field devices, communication networks, computational models, backend services, and operator-facing software.

My longer-term research interests are **intelligent wireless networking, UAV-assisted communications, distributed / edge intelligence, and network optimization**. These are research directions—not claims of established expertise.

> **Designed ≠ Implemented ≠ Software-tested ≠ Simulated ≠ Hardware-verified ≠ Field-validated.**  
> I distinguish planned features, experimental models, working code, and measured evidence.

---

## Research Interests & Technical Direction

| Research area | Current focus |
|:--|:--|
| **Intelligent Wireless Networks** | Heterogeneous networks, telemetry reliability, RF propagation, coverage and resource constraints |
| **UAV-Assisted Communications** | Mission-state verification, GCS interfaces, communication relay concepts and failure handling |
| **Embedded & Autonomous Systems** | C/C++, embedded Linux, device protocols, ROS 2/PX4 research interfaces |
| **Distributed Systems & Edge AI** | Data contracts, networked sensing, reproducible GPU experiments and future edge inference |
| **Geospatial Engineering** | DEM, terrain analysis, coordinate systems, LOS and map-based decision support |

<sub>Future interests include 6G / AI-native networking, NTN and semantic communications. These are not presented as completed research contributions.</sub>

---

## Current Industrial R&D

### Forest-Disaster Response & Emergency Communications · ToBeUnicorn

Engineering work involving field equipment, UAV/GCS telemetry, GNSS/RTK, GIS, communication interfaces, and disaster monitoring software.

- **Telemetry & integration:** device identity, timestamps, equipment state, UAV/GCS interfaces and heterogeneous data paths.
- **Terrain & communications:** DEM, line-of-sight, Fresnel clearance, FSPL and link-budget screening.
- **Monitoring systems:** React/MapLibre interfaces, backend API integration, map-based operational views and digital-twin concepts.
- **Verification:** software tests, synthetic data, interface contracts, failure handling and technical documentation.

**Evidence boundary:** software tests and propagation models do not demonstrate actual field coverage, hardware interoperability or operational acceptance.

### Other Industrial Research Contributions

| Area | Contribution | Current boundary |
|:--|:--|:--|
| **Aerial relay / deployment research** | Terrain, accessibility, environmental constraints, aerostat physics and RF modeling | Computational / software validation; no claim of field RF verification |
| **Police Lab 3.0** | Software requirements, interface analysis, architecture and verification planning | Planning work; not a deployed police technology |
| **Water-infrastructure monitoring** | NVR/video data acquisition, connectivity checks and AI-analysis integration preparation | Data/integration work; no claim of deployed AI surveillance |
| **Optical security / smart glasses** | Experimental software, imaging concepts, OCR workflow and test planning | Early-stage research; optical effectiveness not established |

<sub>Company/customer projects are summarized only at a high level. Non-public source code, equipment details, operational data and restricted results are excluded.</sub>

---

## Featured Engineering Projects

### 01 · UAV, Robotics & Mission Verification

| Project | Engineering focus | Evidence boundary |
|:--|:--|:--|
| **[PX4 Fault-Aware Mission Verification](https://github.com/gxmzung/px4-fault-aware-mission-verification)** | C++20 state machine, command guards, telemetry health, deterministic fault injection | Repository reports **71 tests / 180 assertions**; no PX4/SITL/HITL/flight tests |
| **[VTOL Mission Systems](https://github.com/gxmzung/vtol-mission-systems)** | ROS 2 mission scaffolds, telemetry fail-safe, synthetic DDS recorder and offline CI | Software / mock tests; live PX4 SITL unverified |
| **[VTOL Autonomy Lab](https://github.com/gxmzung/vtol-autonomy-lab)** | PX4/MAVSDK mission logic and fault scenarios | Research software; not flight validated |
| **[Drone/GCS Telemetry Uplink](https://github.com/gxmzung/drone-gcs-telemetry-uplink)** | Telemetry integration and communication workflow | Refer to repository for exact implementation and test scope |

### 02 · Wireless, Embedded & Systems Engineering

| Project | Engineering focus | Evidence boundary |
|:--|:--|:--|
| **[SPATIALINK](https://github.com/gxmzung/sitelink-scout)** | Architecture × wireless research; ESP32, FastAPI, SQLite, React | Software/synthetic E2E; campus RF field study pending |
| **[Telemetry Packet Parser — C](https://github.com/gxmzung/telemetry-packet-parser-c)** | Binary telemetry parsing in C | Repository-level implementation and tests |
| **[Field Operations Diagnostic Suite](https://github.com/gxmzung/fieldops-embedded-diagnostic-suite)** | Embedded diagnostics and interface tooling | See repository verification documentation |
| **[AI GPU Optimization Lab](https://github.com/gxmzung/ai-gpu-lab)** | RTX 4060 / PyTorch CUDA; FP32/FP16/BF16 and repeatability experiments | Preliminary local benchmark, not end-to-end AI inference or a novel algorithm |

### 03 · Disaster Response, GIS & Digital Twin

| Project | Engineering focus | Evidence boundary |
|:--|:--|:--|
| **[Forest Disaster Dashboard](https://github.com/gxmzung/forest-front-wildfire)** | React, TypeScript, MapLibre, incident/asset maps, degraded-state handling | Software prototype; institutional user acceptance not claimed |
| **Landslide AI & GIS Analysis** | DEM/GIS, terrain analysis and communication screening | Private research repository; synthetic/software verification, not validated AI risk prediction |
| **Landslide Digital Twin** | Telemetry, device state, GIS and digital-twin interfaces | Private prototype; field integration unverified |
| **3D Terrain DXF Validation** | Terrain mesh/DXF and coordinate validation | Private prototype; CAD and field validation separately scoped |

<sub>Private projects are listed descriptively, without nonfunctional repository links or a claim that company-owned code is publicly licensed.</sub>

### 04 · Applications & Interdisciplinary Engineering

| Project | Engineering focus | Evidence boundary |
|:--|:--|:--|
| **[BioDockLab](https://github.com/gxmzung/BioDockLab)** | Bio × AI workflow, research dashboard, exhibition prototype | Competition-stage prototype; biological/model validity not established |
| **[Paejae Pick 2.0](https://github.com/gxmzung/paejae-pick-2-app)** | Campus information application and collaborative development | Academic project; deployment status separately scoped |
| **NEXUS NEST** | IoT safety, embedded sensing and digital-twin concepts | Interdisciplinary makerthon prototype |
| **CampusCall** | Demand-responsive campus mobility, dispatch and fleet planning | Competition planning / feasibility; not autonomous-vehicle deployment |
| **SMART FLOW** | Arduino Mega 2560, nutrient sensing and automated hydroponic control | Undergraduate engineering design project |

**Attribution:** SPATIALINK is collaborative work with Haeum Park (architecture). Company and student-team projects do not imply sole authorship. Individual contributions should be read alongside each project's documentation.

---

## Professional & Leadership Experience

<table>
<tr><td width="27%"><b>2026–Present</b></td><td><b>Senior Researcher · ToBeUnicorn</b><br/>Government-funded R&D, UAV/telemetry interfaces, geospatial and communication modeling, software integration, testing and technical documentation.</td></tr>
<tr><td><b>2023–2025</b></td><td><b>Hardware Engineer · Raum System</b><br/>Circuit/PCB design, BOM and Gerber preparation, SMT/assembly support, hardware verification, embedded Linux/UART integration. Participated in KF-21 AESA-related hardware engineering activities.</td></tr>
<tr><td><b>2026–Present</b></td><td><b>Founder & Lab Lead · PAICHAI NEXUS</b><br/>Interdisciplinary student R&D organization, engineering coordination, prototypes, academic projects and technical collaboration.</td></tr>
</table>

---

## Awards & Honors · 2026

| Recognition | Project / activity | Result |
|:--|:--|:--|
| Future Career Exploration & Planning Program | **BioDockLab** | **최우수상** |
| 4th Smart ICT Convergence Makerthon | **NEXUS NEST** | **최우수상** |
| S.T.E.P. Startup Competition | **CampusCall** | **최우수상** |
| Career Development Roadmap Activity Report | Career planning | **최우수상** |
| Regional Community Problem-Solving & Social Venture Hackathon | Social venture project | **우수상** |
| Intelligent Innovation Idea Competition | Smart campus / city concept | **장려상** |
| 2nd National University Student Social Enterprise Best Practice Competition | Social enterprise case | **장려상** |

### Competition Milestones

- **24th Korea Robot Aircraft Competition (AAM Tech Challenge):** passed first-round technical review — not a final award.
- **Korea Student UAM Olympiad:** qualified for final round; did not participate in finals.
- **17th LH Land & Urban Technology Competition:** passed first screening; did not participate in second round.

<sub>Award labels use the Korean ranks reported in existing profile and CV records. Formal English event titles and award-certificate wording may be standardized against the original certificates.</sub>

---

## Technical Toolkit

| Domain | Technologies & methods |
|:--|:--|
| **Programming** | C, C++, Python, TypeScript, SQL |
| **Embedded / Hardware** | Embedded Linux, ESP32, Arduino Mega 2560, UART, CAN, RS485, circuit/PCB design, SMT |
| **Robotics / UAV** | ROS 2, PX4, MAVLink, MAVSDK, mission-state and fault models |
| **Wireless / Positioning** | GNSS/RTK, NMEA, NTRIP, RTCM, LPWA, heterogeneous interfaces |
| **GIS / RF** | DEM, GeoJSON, GeoPandas, Rasterio/GDAL, LOS, FSPL, Fresnel clearance, link budgets |
| **Backend / Data** | FastAPI, Node.js, REST, WebSocket, SQLite, PostgreSQL/PostGIS |
| **Frontend** | React, TypeScript, MapLibre GL JS |
| **AI / Numerical** | PyTorch, CUDA, SciPy, scikit-learn |
| **Engineering Operations** | Git/GitHub, Docker, CI, automated tests, Linux, AWS EC2, technical documentation |

<sub>Applied or experimental use of a tool is not equivalent to production expertise or independently validated research.</sub>

---

## Engineering & Research Methodology

```text
Problem & operational constraints
             ↓
Prior work + counter-evidence
             ↓
Research question / hypothesis
             ↓
Requirements / measurable KPI
             ↓
Architecture / interfaces / baseline
             ↓
Minimum implementation
             ↓
Fault cases / automated tests
             ↓
Simulation / hardware / field evidence
             ↓
Results / limitations / next iteration
```

| Verification level | What it actually establishes |
|:--|:--|
| **Design only** | Architecture or planned feature; not an implementation claim |
| **Software verified** | Automated tests under documented inputs and environment |
| **Simulation / synthetic** | Model or generated-data behavior, not field performance |
| **Hardware verified** | Identified physical devices tested under recorded conditions |
| **Field validated** | Measured results in intended operational conditions against acceptance criteria |

I prioritize reproducibility, traceable requirements, explicit failure handling, baseline comparison, negative-result reporting, and honest maturity boundaries.

---

## GitHub Activity

<div align="center">

<a href="https://github.com/gxmzung">
  <img height="170" alt="GitHub contribution statistics" src="https://github-stats-extended.vercel.app/api?username=gxmzung&show_icons=true&include_all_commits=true&theme=tokyonight&hide_border=true" />
</a>
<a href="https://github.com/gxmzung?tab=repositories">
  <img height="170" alt="Repository language statistics" src="https://github-stats-extended.vercel.app/api/top-langs/?username=gxmzung&layout=compact&langs_count=8&theme=tokyonight&hide_border=true" />
</a>

<img height="165" alt="GitHub contribution streak" src="https://streak-stats.demolab.com?user=gxmzung&theme=tokyonight&hide_border=true" />

</div>

<sub>Contribution counts are not coding hours. Language proportions are not proficiency measures. Third-party statistics may be incomplete or delayed.</sub>

---

## Curriculum Vitae & Contact

- **Curriculum Vitae:** Detailed academic CV maintained separately; a public redacted version can be linked after review.
- **GitHub:** [github.com/gxmzung](https://github.com/gxmzung)
- **LinkedIn:** [YoungJoon Lee](https://www.linkedin.com/in/youngjoon-gamjeong/)
- **Technical blog:** [youngjunlee.tistory.com](https://youngjunlee.tistory.com/)

<div align="center">

---

<sub>Engineering evidence over inflated claims · Individual and collaborative contributions distinguished · Updated December 2026</sub>

</div>
