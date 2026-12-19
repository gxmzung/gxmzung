<div align="center">

# YoungJoon Lee · 이영준

### Embedded Systems × Intelligent Wireless Networks × Autonomous Systems

**Computer Engineering · Pai Chai University**  
**Senior Researcher · ToBeUnicorn | Founder & Lab Lead · PAICHAI NEXUS**

*Building systems that connect hardware, communications, software, and real-world constraints.*

[![GitHub](https://img.shields.io/badge/GitHub-gxmzung-181717?style=for-the-badge&logo=github)](https://github.com/gxmzung)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/youngjoon-gamjeong/)
[![Research Notes](https://img.shields.io/badge/Research_Notes-Tistory-FF5544?style=for-the-badge)](https://youngjunlee.tistory.com/)

</div>

---

## 01 / Research Profile

I am a computer engineering undergraduate and industry R&D researcher with a background in **electronic hardware, embedded systems, UAV telemetry, geospatial analysis, and systems integration**.

My research interests are converging on **intelligent wireless networking**, **UAV-assisted communications**, and **distributed / edge intelligence**. I focus on connecting theoretical models to reproducible experiments while distinguishing what has been designed, implemented, tested, and validated in the field.

> **Design ≠ Implementation ≠ Simulation ≠ Hardware verification ≠ Field validation.**  
> Every project should make its evidence level and limitations explicit.

<table>
<tr>
<td width="50%" valign="top">

**Research interests**

- Intelligent wireless & heterogeneous networks
- UAV-assisted communications and RF analysis
- Embedded / autonomous systems
- Distributed systems and edge intelligence
- Network optimization and reproducible evaluation

</td>
<td width="50%" valign="top">

**Engineering foundations**

- C / C++ / Python · Linux
- ROS 2 · PX4 · MAVLink · GNSS/RTK
- UART · CAN · RS485 · telemetry interfaces
- GIS · DEM · GeoPandas · Rasterio
- FastAPI · PostgreSQL/PostGIS · React
- PyTorch · CUDA · automated testing

</td>
</tr>
</table>

<sub>Research interests are not claims of established expertise. Tools reflect experience across projects, not uniform production proficiency.</sub>

---

## 02 / Selected Engineering & Research

### Autonomous systems · UAV verification

| Project | Technical contribution | Verified scope |
|:--|:--|:--|
| **[PX4 Fault-Aware Mission Verification](https://github.com/gxmzung/px4-fault-aware-mission-verification)** | C++20 mission-state model, command guards, telemetry health, deterministic fault injection | **71 test cases / 180 assertions** reported in repository; no PX4/SITL/flight validation |
| **[VTOL Mission Systems](https://github.com/gxmzung/vtol-mission-systems)** | ROS 2 mission interfaces, telemetry safety, offline evidence recorder | Unit/CI and synthetic DDS tests; live PX4 integration unverified |
| **[VTOL Autonomy Lab](https://github.com/gxmzung/vtol-autonomy-lab)** | Mission logic, failsafe scenarios and autonomy experiments | Research software; flight capability not claimed |

### Wireless · spatial systems · GPU experiments

| Project | Technical contribution | Verified scope |
|:--|:--|:--|
| **[SPATIALINK](https://github.com/gxmzung/sitelink-scout)** | Interdisciplinary architecture × wireless project; ESP32 scanning, FastAPI/SQLite, React | Software prototype and synthetic E2E; on-site RF measurements pending |
| **[AI GPU Optimization Lab](https://github.com/gxmzung/ai-gpu-lab)** | RTX 4060 / CUDA / PyTorch benchmarks; FP32, FP16 and BF16 experiments | Preliminary local benchmarks; not an AI inference or novel optimization claim |
| **[BioDockLab](https://github.com/gxmzung/BioDockLab)** | Bio × AI exhibition workflow and prototype engineering | Competition-stage prototype; operational validation not claimed |

<sub>SPATIALINK is collaborative research with Haeum Park (architecture). Individual responsibilities and actual contributions are documented in its repository.</sub>

### Additional public engineering work

[Telemetry Packet Parser (C)](https://github.com/gxmzung/telemetry-packet-parser-c) ·
[Field Diagnostics](https://github.com/gxmzung/fieldops-embedded-diagnostic-suite) ·
[Drone/GCS Telemetry Uplink](https://github.com/gxmzung/drone-gcs-telemetry-uplink) ·
[University Archive](https://github.com/gxmzung/University_Archive)

---

## 03 / Industry R&D

**ToBeUnicorn · Senior Researcher (2026–present)**

Work across disaster-response systems, embedded/telemetry interfaces, GNSS/RTK, GIS/terrain analysis, emergency communications, software integration, verification, and technical documentation. Related R&D also includes public-safety software planning and early-stage intelligent monitoring research.

**Raum System · Hardware Engineer (2023–2025)**

Experience in circuit and PCB engineering, BOM/Gerber preparation, SMT/assembly support, embedded hardware tests, and Linux/UART-based integration.

**PAICHAI NEXUS · Founder & Lab Lead**

Leading a student-led interdisciplinary engineering organization, coordinating research prototypes and collaboration across technical and nontechnical disciplines.

> **Disclosure boundary:** Industrial projects are described only at a high level here. Company-owned source code, customer data, deployment details, and non-public test results are not presented as personal open-source assets. Public availability of a repository does not itself establish publication authorization.

---

## 04 / How I Verify Engineering Work

```text
Problem & constraints
       ↓
Prior work & counter-evidence
       ↓
Research question & hypothesis
       ↓
Requirements & interface contracts
       ↓
Design alternatives & baseline
       ↓
Minimum implementation
       ↓
Failure injection & repeatable tests
       ↓
Measured results · limitations · next experiment
```

| Evidence level | Meaning |
|:--|:--|
| **Design** | Architecture or proposed method; not necessarily implemented |
| **Software tested** | Automated tests under documented software conditions |
| **Simulation / synthetic** | Controlled models or generated inputs, not field measurements |
| **Hardware verified** | Tested with identified physical equipment and recorded conditions |
| **Field validated** | Tested in the intended environment with defined acceptance criteria |

I document negative results, test environments, baseline comparisons, and unresolved risks. **Passing tests is not equivalent to operational readiness.**

---

## 05 / Education & Selected Recognition

**B.S. Computer Engineering (in progress)** · Pai Chai University · 2026–present

Selected 2026 activities include interdisciplinary engineering competitions, makerthon projects, research demonstrations, and student-led technical initiatives. Official award titles and ranks are maintained in the detailed CV and supporting records rather than inferred from repository names.

**Research direction:** Strengthening mathematical foundations in wireless communications, RF propagation, network optimization, and distributed intelligence through independently reproducible studies.

---

## 06 / GitHub & Contact

<div align="center">

<a href="https://github.com/gxmzung">
  <img height="155" alt="GitHub activity statistics" src="https://github-stats-extended.vercel.app/api?username=gxmzung&show_icons=true&theme=tokyonight&hide_border=true" />
</a>

</div>

<sub>Third-party GitHub statistics are unofficial; commits and language percentages do not measure research quality or proficiency.</sub>

**GitHub:** [github.com/gxmzung](https://github.com/gxmzung)  
**LinkedIn:** [youngjoon-gamjeong](https://www.linkedin.com/in/youngjoon-gamjeong/)  
**Technical notes:** [youngjunlee.tistory.com](https://youngjunlee.tistory.com/)  
**Curriculum Vitae:** Detailed CV available upon request; not published here without a separately reviewed public version.

---

<div align="center">

<sub>Engineering claims are scoped to available evidence. Collaborative work does not imply sole authorship. Last reviewed: 2026-12-20.</sub>

</div>
