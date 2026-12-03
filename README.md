<div align="center">

# Youngjun Lee · 이영준

### Embedded Systems · Disaster Response R&D · UAV / Robotics · Systems Integration

**Computer Engineering @ Pai Chai University**  
**R&D Researcher @ ToBeUnicorn · Founder & Lab Lead @ PAICHAI NEXUS**

I build, integrate, and verify systems connecting **hardware, software, communications, geospatial data, and field operations**.

[![GitHub](https://img.shields.io/badge/GitHub-gxmzung-181717?logo=github)](https://github.com/gxmzung)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Youngjun_Lee-0A66C2?logo=linkedin)](https://www.linkedin.com/in/youngjoon-gamjeong/)

</div>

---

## About

I'm a computer engineering student and industry R&D practitioner working across **embedded systems, UAV/GCS telemetry, GNSS/RTK, disaster-response software, geospatial analysis, and systems integration**.

At **ToBeUnicorn**, my work spans forest-disaster monitoring, telemetry and device interfaces, GIS/terrain analysis, digital-twin integration, and control software. I also contribute to **Police Lab 3.0** software requirements and development planning. I founded **PAICHAI NEXUS**, a student-led interdisciplinary organization connecting engineering with design, healthcare, business, and other domains.

> **Designed ≠ Implemented ≠ Simulated ≠ Hardware-verified ≠ Field-validated.**  
> I document these boundaries explicitly and do not present prototypes as operationally proven systems.

---

## Current Research & Development

### Forest-Disaster Response Systems — ToBeUnicorn

Research and engineering work on integrated information flows among field equipment, communications, geographic data, and operator-facing software.

- **Telemetry & integration:** UAV/GCS and field-equipment data interfaces, GNSS/RTK, event/time ordering, and device status.
- **GIS & RF screening:** DEM-based terrain/LOS analysis, FSPL and link budgets, and relative relay-candidate assessment.
- **Monitoring & visualization:** disaster-response dashboard prototypes, map-based situational awareness, and digital-twin integration interfaces.
- **Verification:** synthetic-data experiments, automated tests, interface contracts, reproducible evidence, and explicit constraints.

**Evidence boundary:** Software tests and simulated analyses are not proof of field RF coverage, hardware interoperability, or operational deployment.

### Police Lab 3.0 — Software R&D Planning (In Progress)

Contributing to software-oriented **requirements definition, input/interface analysis, architecture planning, performance criteria, and verification planning** for police-technology R&D.

This section describes the **planning and requirements work currently documented**, not a completed acoustic-AI product or field-validated police system. Non-public technical details are intentionally omitted.

---

## Featured Engineering Projects

### Disaster Response, GIS & Digital Twin

| Project | Engineering focus | Evidence boundary |
| --- | --- | --- |
| [Landslide AI & GIS Analysis](https://github.com/gxmzung/forest-landslide-ai-analysis) | Python/FastAPI, GeoJSON, DEM, LOS, link budgets, relay comparisons | Software/synthetic-data verification; AI risk prediction not implemented |
| [Landslide Digital Twin](https://github.com/gxmzung/forest-landslide-digital-twin) | Telemetry, device state, GIS, DXF and monitoring interfaces | Local simulated prototype; field integration separately scoped |
| [Forest Disaster Dashboard](https://github.com/gxmzung/forest-front-wildfire) | React, TypeScript, MapLibre, operational-map UX | Prototype and simulated demo; not official user acceptance |
| [3D Terrain DXF Validation](https://github.com/gxmzung/forest-3d-terrain-dxf-validation) | Mesh/DXF generation, streaming validation and CSV coordinate checks | Independent synthetic-data testing; CAD import separately scoped |

### UAV, Embedded Systems & Mission Software

| Project | Engineering focus | Evidence boundary |
| --- | --- | --- |
| [VTOL Autonomy Lab](https://github.com/gxmzung/vtol-autonomy-lab) | PX4/MAVSDK mission logic, failsafe and fault injection | Research, simulation and software testing |
| [VTOL Mission Systems](https://github.com/gxmzung/vtol-mission-systems) | ROS 2/PX4 mission interfaces, telemetry fail-safe checks, offline CI | Research prototype; PX4/SITL and real-flight validation not claimed |
| [SiteLink Scout](https://github.com/gxmzung/sitelink-scout) | ESP32 Wi-Fi measurements, FastAPI, SQLite, React console | Prototype; field evidence and predictions distinguished |

### Applications & Interdisciplinary Work

| Project | Engineering focus | Evidence boundary |
| --- | --- | --- |
| [NEXUS Event Platform](https://github.com/gxmzung/nexus-event-platform) | QR attendance, voting, evaluation and event operations | Implemented code; operating-environment validation separately scoped |
| [SafeCampus SIM](https://github.com/gxmzung/paichai-safecampus-sim) | Evacuation, congestion and communication-failure simulation | Research design/in progress; not real P2P mesh communication |
| [BioDockLab](https://github.com/gxmzung/BioDockLab) | Bio × AI workflow, Raspberry Pi exhibition MVP, dashboards | Competition prototype; 2026 award |

Repositories document scope, implementation details, available test evidence, and limitations. **Planned features are not counted as completed capabilities.**

---

## GitHub Activity

<div align="center">

<a href="https://github.com/gxmzung">
  <img height="170" alt="GitHub contribution statistics and unofficial rank" src="https://github-stats-extended.vercel.app/api?username=gxmzung&show_icons=true&include_all_commits=true&theme=tokyonight&hide_border=true" />
</a>
<a href="https://github.com/gxmzung?tab=repositories">
  <img height="170" alt="Most used repository languages" src="https://github-stats-extended.vercel.app/api/top-langs/?username=gxmzung&layout=compact&langs_count=8&theme=tokyonight&hide_border=true" />
</a>

<img height="165" alt="GitHub contribution streak" src="https://streak-stats.demolab.com?user=gxmzung&theme=tokyonight&hide_border=true" />

</div>

<sub>Contributions are not coding hours. Language shares reflect repository contents, not proficiency; third-party rankings are unofficial and may be delayed.</sub>

---

## Engineering Experience

**Industry R&D — ToBeUnicorn**  
Disaster-response software integration, UAV/GCS and field telemetry, GNSS/RTK, GIS/terrain analysis, RF screening, digital-twin interfaces, testing and documentation. Current work also includes police-technology software requirements and development planning. Public descriptions exclude restricted source code, credentials, operational data, and non-public project details.

**Founder & Lab Lead — PAICHAI NEXUS**  
Founded and lead a student-driven interdisciplinary organization coordinating engineering, design, healthcare, business, and domain research. Activities include prototype development, academic projects, field interviews, event systems, and technical collaboration.

---

## Selected Achievements

- **2026 Future Career Exploration Program — BioDockLab:** Top Prize (최우수상)
- **2026 Smart ICT Makerthon — NEXUS NEST:** Top Prize (최우수상)
- **2026 Regional Social Venture Hackathon:** Excellence Award (우수상)
- **2026 Intelligent Innovation Idea Competition:** Encouragement Award (장려상)
- **24th Korea Robot Aircraft Competition:** Passed first preliminary round (not a final award)

---

## Technical Focus

| Domain | Tools and methods |
| --- | --- |
| **Core** | C, C++, Python, Linux |
| **Robotics / UAV** | ROS 2, PX4, MAVLink, MAVSDK |
| **Embedded / Communication** | UART, CAN, RS485, GNSS/RTK, NMEA, NTRIP, RTCM |
| **GIS / Geospatial** | GeoJSON, GeoPandas, Rasterio/GDAL, DEM, coordinate transformations |
| **RF / Telemetry Analysis** | LOS, FSPL, link budgets, Fresnel clearance, telemetry processing |
| **Backend / Data** | FastAPI, REST, WebSocket, Node.js, SQLite, PostgreSQL/PostGIS |
| **Frontend / Visualization** | React, TypeScript, MapLibre GL JS |
| **Numerical / AI Experiments** | SciPy, scikit-learn, PyTorch |
| **Engineering Workflow** | Git, CI, automated tests, simulation, interface and integration verification |

*Technologies reflect experience across different projects; experimental use is not the same as production expertise.*

---

## Engineering Principles

**Problem → Requirements → Architecture → Interfaces → Implementation → Failure Cases → Tests → Evidence**

I prioritize reproducible experiments, reliable data contracts, explicit failure handling, honest verification status, and clear communication across engineering disciplines.

---

## Contact

- **GitHub:** [github.com/gxmzung](https://github.com/gxmzung)
- **LinkedIn:** [youngjoon-gamjeong](https://www.linkedin.com/in/youngjoon-gamjeong/)

<sub>Project participation does not imply sole authorship. Company and collaborative research outputs are attributed within their permitted public disclosure boundaries.</sub>

