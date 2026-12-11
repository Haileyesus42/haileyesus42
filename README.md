# Haileyesus Mengistu

**Computer vision and real-time AI engineer · Addis Ababa, Ethiopia**

I build systems that see and react in real time — detection and pose-estimation pipelines, on-device inference on Jetson and RK3588 hardware, and the backend services that make the output useful. Lately I have been working on voice AI for emergency response: getting help to someone who cannot call for it themselves.

Before that, nine computer-vision systems built for institutional clients — driver-drowsiness monitoring, fall detection in a rehabilitation ward, container inspection with a robot dog, and city-scale satellite analysis. They are described below; the code and data stay with the clients.

---

## Featured projects

| Project | What it is | Built with |
|---|---|---|
| **[bahir-dar-3d](https://haileyesus42.github.io/bahir-dar-3d/)** | LOD1 3D city model of Bahir Dar: 3,864 OSM footprints extruded to mapped or estimated heights, rendered interactively in the browser, with a roadmap to LOD2 from satellite stereo. | Python · Three.js · OpenStreetMap · GIS |
| **[electrical-distribution-fault-detection](https://github.com/Haileyesus42/electrical-distribution-fault-detection)** | Fault detection and localisation across an electrical distribution network, aimed at shortening outage response. | Power distribution |
| **[bdu_gate_security](https://github.com/Haileyesus42/bdu_gate_security)** | Gate verification system for student laptops. Gatekeepers scan an ID and a serial number; checks work offline and sync when connectivity returns. | Expo · React Native · FastAPI · SQLAlchemy · PaddleOCR-VL |
| **[crop_map](https://github.com/Haileyesus42/crop_map)** | Field-level crop monitoring for a pilot woreda in Amhara: event-sourced, bitemporal, with per-field NDVI/NDMI time series and a rule-based anomaly engine. | React · TypeScript · Express · SQLite · Leaflet · Google Earth Engine |
| **[land_map](https://github.com/Haileyesus42/land_map)** | Property-observation platform that tracks how buildings change over time, combining satellite change detection, field surveys, and permit records into one event log. | React · TypeScript · Express · SQLite · Leaflet |
| **[emergency_agent](https://github.com/Haileyesus42/emergency_agent)** | The original travel-safety prototype: SOS from web or Flutter, emergency briefing assembled from profile and trip data, voice and WhatsApp delivery. | FastAPI · Flutter · Twilio · VAPI |
| **[Farm_runPod](https://github.com/Haileyesus42/Farm_runPod)** | Containerised YOLOv8-pose streaming service for farm cameras — annotated MJPEG preview plus single-image inference, sized for a RunPod GPU pod. | Python · FastAPI · YOLOv8 · OpenCV · Docker |
| **[6D-Pose-estimation-using-Arcu-Markers](https://github.com/Haileyesus42/6D-Pose-estimation-using-Arcu-Markers)** | Real-time 6-DoF pose estimation of ArUco markers with OpenCV: position, distance, and roll/pitch/yaw overlaid on the live feed. | Python · OpenCV · ArUco |

---

## Selected institutional work

Designed and built as part of institutional projects; the source code and data stay with the client. I am happy to walk through architecture, models, and results in a conversation.

| Project | Scope | Domain |
|---|---|---|
| **ADASONE — drowsiness monitoring** | In-cabin camera pipeline that detects driver fatigue and alerts in real time | Automotive safety |
| **Fall detection & staff monitoring — Jaguriti Rehab Facility** | Detects patient falls and monitors staff response across a rehabilitation ward | Healthcare |
| **Freight container inspection with a robot dog** | Quadruped-mounted vision for real-time container inspection in a yard | Logistics |
| **Game-stat extraction — Call of Duty** | Pulls live match statistics out of gameplay video as it is played | Media analytics |
| **Red-light violation detection** | Flags vehicles crossing on red from intersection camera feeds | Traffic enforcement |
| **Solar-panel counting — SkyFi imagery, Durban** | Detects and counts rooftop PV installations city-wide from satellite imagery | Remote sensing |
| **New-building & construction detection** | Change detection over satellite time series to surface new structures | Cadastral monitoring |
| **Vision-based crop mapping — Sentinel** | Field delineation and crop classification from Sentinel-1/2 imagery | Agriculture |
| **Power-distribution GIS mapping** | Extracts poles and lines from imagery into a geographic network model | Utilities |

---

## What I work with

**Vision** — PyTorch, Ultralytics YOLO, OpenCV, InsightFace, PaddleOCR, ArUco/pose estimation, TensorRT, ONNX Runtime

**Deployment** — Jetson, RK3588, Docker, RunPod, LiveKit

**Backend** — Python/FastAPI, Node/Express, TypeScript, PostgreSQL, Redis, SQLite

**Mobile & web** — React Native (Expo), Flutter, React

---

## How I build

- **Real-time first.** A pipeline that is accurate but late is not useful; frame drops, queue depth, and latency budgets are design inputs, not afterthoughts.
- **Offline is a requirement, not a fallback.** Field hardware loses connectivity, so the local path has to stand on its own and sync later.
- **Auditability.** Incident and verification systems record what happened and when, in append-only logs, so behaviour can be reconstructed afterwards.
- **Honest documentation.** READMEs state what is a prototype, what is synthetic data, and what is not implemented yet.

---

## Contact

- Email: [haileyesusmengistu42@gmail.com](mailto:haileyesusmengistu42@gmail.com)
- GitHub: [@Haileyesus42](https://github.com/Haileyesus42)

Open to collaboration on computer vision, edge inference, and real-time systems.
