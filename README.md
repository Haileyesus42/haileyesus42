# Haileyesus Mengistu

**Computer vision and real-time AI engineer · Addis Ababa, Ethiopia**

I build systems that see and react in real time — detection and pose-estimation pipelines, on-device inference on Jetson and RK3588 hardware, and the backend services that make the output useful. Lately that has included a 3D city model of Bahir Dar, a Fidel keyboard for Amharic input, and verified payments for kiosks.

Before that, nine computer-vision systems built for institutional clients — driver-drowsiness monitoring, fall detection in a rehabilitation ward, container inspection with a robot dog, and city-scale satellite analysis. They are described below; the code and data stay with the clients.

---

## Featured projects

| Project | What it is | Built with |
|---|---|---|
| **[bahir-dar-3d](https://haileyesus42.github.io/bahir-dar-3d/)** | 3D city model of Bahir Dar: 94,406 footprints on Copernicus terrain, dusk lighting, window-lit facades, live traffic, place labels and a cinema fly-through. Live demo + 3D Tiles export. | Python · Three.js · OpenStreetMap · 3D Tiles |
| **[3D-keyboard](https://github.com/Haileyesus42/3D-keyboard)** | Fidel Keyboard — a free, offline Android keyboard that turns Latin typing into Ge'ez script. No server, no API key, no internet permission. | React Native · Expo · Kotlin · Android IME |
| **[confirm-cherry](https://github.com/Haileyesus42/confirm-cherry)** | Kiosk Pay — verified payments for Ethiopian kiosks, bakeries and small shops: cashier QR, owner reports, Amharic-first, tamper-proof records. | JavaScript · payments · audit log |
| **[traffic-intelligence-service](https://github.com/Haileyesus42/traffic-intelligence-service)** | Bahir Dar traffic intelligence and enforcement backend: camera registry, PostgreSQL, encrypted RTSP credentials, detection pipeline. | Python · FastAPI · PostgreSQL |
| **[livekit_emergency_agent](https://github.com/Haileyesus42/livekit_emergency_agent)** | Outbound emergency-call pipeline: voice agent dispatch, retry across contacts, answering-machine detection, SMS fallback, audit trail. | Node · Python · LiveKit · Telnyx |
| **[emergency-microservice](https://github.com/Haileyesus42/emergency-microservice)** | Safety-critical SOS intake and durable orchestration, separate from the rest of the platform. | Python · FastAPI · PostgreSQL |
| **[bdu_gate_security](https://github.com/Haileyesus42/bdu_gate_security)** | Offline-first gate verification for student laptops; checks run locally and sync when connectivity returns. | Expo · React Native · FastAPI · PaddleOCR-VL |
| **[crop_map](https://github.com/Haileyesus42/crop_map)** | Field-level crop monitoring for a pilot woreda in Amhara: event-sourced NDVI/NDMI series with an anomaly engine. | React · TypeScript · Express · Google Earth Engine |
| **[count-things-ai](https://github.com/Haileyesus42/count-things-ai)** | CountAI — an AI photo-counting app for workers in Ethiopia, English and Amharic. | Android · Kotlin |
| **[6D-Pose-estimation-using-Arcu-Markers](https://github.com/Haileyesus42/6D-Pose-estimation-using-Arcu-Markers)** | Real-time 6-DoF pose of ArUco markers: position, distance and roll/pitch/yaw overlaid on the live feed. | Python · OpenCV · ArUco |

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

**Mobile & web** — React Native (Expo), Android (Kotlin), Flutter, React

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

Portfolio: https://haileyesus42.github.io

Open to collaboration on computer vision, edge inference, and tools for Ethiopian users.
