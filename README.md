# Haileyesus Mengistu

**Computer vision and real-time AI engineer · Addis Ababa, Ethiopia**

I build systems that see and react in real time — detection and pose-estimation pipelines, on-device inference on Jetson and RK3588 hardware, and the backend services that make the output useful. Lately I have been working on voice AI for emergency response: getting help to someone who cannot call for it themselves.

---

## Featured projects

| Project | What it is | Built with |
|---|---|---|
| **[livekit_emergency_agent](https://github.com/Haileyesus42/livekit_emergency_agent)** | Outbound voice-call pipeline that notifies emergency contacts on an SOS: geocoding, retry across contacts, answering-machine detection, SMS fallback, and an append-only audit trail. | Node · Express · Python · LiveKit · Telnyx · PostgreSQL · Redis |
| **[bdu_gate_security](https://github.com/Haileyesus42/bdu_gate_security)** | Gate verification system for student laptops. Gatekeepers scan an ID and a serial number; checks work offline and sync when connectivity returns. | Expo · React Native · FastAPI · SQLAlchemy · PaddleOCR-VL |
| **[crop_map](https://github.com/Haileyesus42/crop_map)** | Field-level crop monitoring for a pilot woreda in Amhara: event-sourced, bitemporal, with per-field NDVI/NDMI time series and a rule-based anomaly engine. | React · TypeScript · Express · SQLite · Leaflet · Google Earth Engine |
| **[land_map](https://github.com/Haileyesus42/land_map)** | Property-observation platform that tracks how buildings change over time, combining satellite change detection, field surveys, and permit records into one event log. | React · TypeScript · Express · SQLite · Leaflet |
| **[emergency_agent](https://github.com/Haileyesus42/emergency_agent)** | The original travel-safety prototype: SOS from web or Flutter, emergency briefing assembled from profile and trip data, voice and WhatsApp delivery. | FastAPI · Flutter · Twilio · VAPI |
| **[Farm_runPod](https://github.com/Haileyesus42/Farm_runPod)** | Containerised YOLOv8-pose streaming service for farm cameras — annotated MJPEG preview plus single-image inference, sized for a RunPod GPU pod. | Python · FastAPI · YOLOv8 · OpenCV · Docker |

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
