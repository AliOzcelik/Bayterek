# Bayterek Vision: Edge Object Detection and Face Recognition

The system runs real-time object detection and face recognition on a **battery-powered ESP32-CAM** and a **Raspberry Pi 5 with the AI HAT+ 2 (Hailo-10H)**.

- **Camera:** sleeps until motion, then streams a short burst of frames.
- **Pi:** detects objects and faces on the Hailo, identifies people on the CPU, and decides how long the camera stays awake.
- **Results:** go to MQTT, SQLite and a local web dashboard.

> **Status:** design phase.
> - The object detection design is final.
> - Face recognition decisions F1–F6 are **proposed** and awaiting confirmation (see [Proposed decisions](#proposed-decisions-face-recognition)).
> - No code yet.

---

## Architecture

![Architecture diagram](architecture.svg)

**Reading the diagram**
- Solid arrows are the data path.
- Dashed blue arrows are control paths: the burst keep-alive loop and the pull-OTA update.
- The dashed grey box is the Python fallback backend.

The system is organized in five lanes:

| Lane | Runs on | Responsibility |
|---|---|---|
| **Camera node** | ESP32-CAM | PIR wake, capture HD JPEG, push frames over WebSocket, obey `extend` / `sleep`, pull OTA |
| **Ingest** | Pi, Python asyncio | WebSocket server, burst controller, latest-frame buffer, `Detector.infer()` interface |
| **Detection** | Pi, C++ core + Hailo-10H | JPEG decode, letterbox, YOLO26n + SCRFD on the Hailo, output decoding |
| **Tracking + faces** | Pi, Python (CPU) | ByteTrack, confirmation, face quality gate, alignment, ArcFace, gallery matching |
| **Outputs** | Pi | MQTT events, SQLite, USB SSD storage, FastAPI + HTML dashboard |

---

## How it works

1. **Wake.** The PIR sensor (AM312 on GPIO13) wakes the ESP32 from deep sleep and the camera powers up.
2. **Connect.** Wi-Fi joins with a static IP on a fixed channel (~0.5 s), and a WebSocket opens to the Pi.
3. **Stream.**
   - The first 2–3 frames are discarded while auto-exposure settles.
   - HD JPEG frames then stream at ~10 fps. Each frame carries a binary header: `cam_id, seq, timestamp, RSSI, battery voltage`.
4. **Detect (every frame).**
   - The C++ core decodes the JPEG and letterboxes a 640×640 copy.
   - The Hailo-10H runs **YOLO26n** (objects) and **SCRFD** (faces) through its model scheduler.
   - Both outputs are decoded and mapped back to HD coordinates.
5. **Track.**
   - Detections are filtered (conf ≥ 0.4, class allow-list) and tracked with **ByteTrack**.
   - An object is confirmed when seen in 3 of 5 frames.
   - Faces are linked to the person track that contains them.
6. **Recognize (a few times per person).**
   - A quality gate (size, yaw, blur) keeps the best 3–5 face crops per track.
   - Each crop is aligned to 112×112 from the HD frame and embedded by **ArcFace** on the CPU.
   - The embeddings are matched against the gallery with a threshold, a margin and voting across the shots.
   - Result: the track becomes `identified` (with a name) or `unknown`.
7. **Publish.**
   - Object and identity events go to MQTT and SQLite.
   - The best frame and the face crops go to the USB SSD.
   - The dashboard updates live over SSE.
8. **Control the burst.** While a track is alive or a face is still being identified, the Pi sends `extend` (capped at 30 s). After 2 s with no detections it sends `sleep`.
9. **Update and sleep.** Before sleeping, the ESP checks the Pi for newer firmware (pull OTA), then powers the camera down and deep-sleeps.

**Why this split:**
- Detection runs on every frame on the Hailo, where it is nearly free.
- Recognition runs only a handful of times per person on the CPU. Someone in view for 30 s costs ~3–5 embeddings instead of ~300.

---

## Components

### Camera node: ESP32-CAM
- **Camera:** OV2640, HD 1280×720 at ~10 fps, JPEG quality 10–12, `fb_count=2` in PSRAM, `GRAB_LATEST`.
- **Power:**
  - 18650 cell with a low-quiescent regulator.
  - Camera PWDN during deep sleep.
  - Battery voltage measured through the ADC.
- **Transport:**
  - WebSocket push, with binary frames (header + raw JPEG).
  - The same socket carries JSON control messages back from the Pi.
- **Firmware:**
  - ESP-IDF with Arduino as a component, built with PlatformIO.
  - Watchdog, plus reconnect with backoff.
- **Updates:**
  - The first flash is over USB via the ESP32-CAM-MB adapter.
  - After that, pull-OTA from the Pi with A/B app slots and rollback.

### Pi: ingest (Python asyncio)
- WebSocket server and burst controller.
- Keeps only the latest frame per camera (drop, don't buffer).
- `Detector.infer(jpeg) → objects + faces`, an interface with two interchangeable backends selected by config.

### Pi: detection (C++ core + Hailo-10H)
- **C++ core** (pybind11 module, primary): libjpeg-turbo decode → downscale + letterbox → HailoRT async with two models → YOLO26 decode (NMS-free) → SCRFD decode (anchors, `distance2bbox`/`distance2kps`, NMS) → un-letterbox.
- **Python backend** (backup): the same pipeline on the `hailo_platform` API.
- **Hailo-10H models:** `yolo26n.hef` (38.6 mAP, ~234 fps) and `scrfd_2.5g.hef` (76.5 mAP, ~494 fps), both from the Hailo Model Zoo for `hailo10h`.

### Pi: tracking and face recognition (Python, CPU)
- **Tracking:** ByteTrack on persons and objects, 3-of-5 confirmation, 30 s cooldown.
- **Track states:** `new → collecting → identified | unknown`. Identified tracks are re-checked every N seconds.
- **Quality gate:**
  - Face short side ≥ 60–80 px.
  - Detection score.
  - Yaw estimated from the landmarks.
  - Laplacian blur.
- **Alignment:** InsightFace `norm_crop` to 112×112 (the function is copied in; the full package isn't needed).
- **Embedding:** ArcFace `w600k_mbf` ONNX on ONNX Runtime CPU, 2–3 threads, in a worker with a small queue.
- **Matching:**
  - Cosine similarity against the gallery, starting threshold ~0.4 (tuned on your data).
  - A top-1 vs top-2 margin.
  - Averaging over the track's best shots.

### Pi: outputs
- **MQTT** (Mosquitto): object and identity events, e.g. `{time, cam_id, class, conf, track_id, name, score}`.
- **SQLite:** events, tracks, boxes and the face gallery (embeddings + normalized mean).
- **USB SSD:** best frame per track and face crops as raw JPEG, deleted after 48 h.
- **FastAPI:**
  - REST history and SSE live events.
  - Enrollment.
  - The 48 h cleanup task.
  - OTA firmware hosting.
- **HTML dashboard:** live view during bursts, history, battery level and enrollment from `unknown` tracks.

---

## Key design decisions

| Area | Decision | Why |
|---|---|---|
| Transport | WebSocket push | The camera connects to the Pi, carries metadata, and gets reverse control on the same socket |
| Power | PIR wake + burst + deep sleep | Continuous streaming gives only ~8–10 h on one 18650 |
| Network | Existing router, static IP, fixed channel | Cuts the Wi-Fi join from ~2 s to ~0.5 s |
| Object model | YOLO26n (hailo10h HEF) | Pre-compiled, NMS-free, far faster than the camera |
| Runtime | HailoRT C++ via pybind11, Python backup | Heavy path in C++, drop-in fallback by config |
| Tracking | ByteTrack + 3-of-5 confirmation | Cheap, needs no ReID model, suppresses OV2640 noise |
| Storage | Best frames on a USB SSD, 48 h retention | The AI HAT+ 2 occupies PCIe, and an SSD is more robust than SD |
| Viewing | FastAPI REST + SSE dashboard | Lightweight, same stack as OTA and enrollment |
| Firmware | ESP-IDF + Arduino, PlatformIO, pull-OTA | Full power/Wi-Fi control, and updates work with a sleeping device |
| Zigbee | Not for images | 802.15.4 is too slow for JPEG. It suits only a future sensor/actuator layer via Zigbee2MQTT |

### Proposed decisions: face recognition

These are proposed and **awaiting confirmation**.

| # | Proposal | Alternatives |
|---|---|---|
| F1 | Camera at **HD 1280×720 ~10 fps** (VGA gives ~40 px faces at 2 m) | VGA, UXGA ~5 fps, adaptive VGA→HD |
| F2 | **SCRFD on full frames**, in parallel with YOLO | Cascade on person boxes only |
| F3 | **scrfd_2.5g** | scrfd_10g for small or distant faces |
| F4 | **ArcFace w600k_mbf on the CPU** | w600k_r50 on the CPU; Hailo `arcface_mobilefacenet` / `arcface_r50` HEFs (re-enroll required) |
| F5 | **Enroll from ESP32-CAM captures** via the dashboard | Uploaded photos |
| F6 | **Gallery in SQLite** | `.npy` file |

---

## Hardware

| Node | Parts |
|---|---|
| Camera | ESP32-CAM (AI-Thinker, PSRAM), ESP32-CAM-MB programmer, AM312 PIR, 18650 + holder, charge/protection board, low-Iq regulator, ADC divider |
| Pi | Raspberry Pi 5 16 GB, AI HAT+ 2 (Hailo-10H), active cooler, official 27 W PSU, USB SSD, microSD with Raspberry Pi OS Trixie 64-bit |
| Optional | Zigbee USB coordinator for sensors and actuators |

## Software stack

**Camera**
- ESP-IDF, Arduino-ESP32 (as a component), `esp32-camera`, `esp_websocket_client`, PlatformIO.

**Pi**
- **Base:** Raspberry Pi OS Trixie, plus `hailo-h10-all`.
  - Do **not** install `hailo-all`; it is the Hailo-8 stack and conflicts.
- **Inference:** HailoRT 5.x (C++ and `hailo_platform`), pybind11, libjpeg-turbo, ONNX Runtime, OpenCV, NumPy.
- **Services:** ByteTrack, Mosquitto, SQLite, FastAPI, systemd.

**Model tooling (x86-64 Linux, only for custom models)**
- Hailo Dataflow Compiler 5.x.
- Ultralytics export: `format="hailo"`, `name="hailo10h"`.

---

## Performance targets

| Metric | Target |
|---|---|
| Wake → first detection | ~1–1.5 s (Wi-Fi join dominates) |
| Per-frame latency (steady state) | ~100 ms end to end |
| Hailo load | YOLO26n + SCRFD at 10 fps, a small fraction of capacity |
| Embeddings per person | ~3–5 per track |
| Wi-Fi load | ~6–8 Mbps during a burst (HD) |
| Battery | Weeks to months, depending on event frequency |

---

## Pitfalls and cautions

**Hardware and models**
- Hailo-8 HEFs do not load on the Hailo-10H. Every model must be compiled for `hailo10h`.

**Pipeline correctness**
- Always undo the letterbox before using boxes and landmarks.
- Watch RGB/BGR order between the decoder and OpenCV.
- Enroll with exactly the same detector, alignment and embedding model used at runtime.

**Licensing and security**
- InsightFace pretrained weights are for **non-commercial** use only.
- There is no liveness or anti-spoofing, so a printed photo passes. Do **not** use this for access control.

**Privacy**
- Face crops and embeddings are biometric data.
- Everything stays on the Pi, and crops are deleted after 48 h.
- Check local data-protection rules (e.g. KVKK/GDPR) before enrolling other people.

---

## Roadmap

- [ ] Confirm face decisions F1–F6
- [ ] Specify the frame header, the control messages, MQTT topics, the SQLite schema and the FastAPI endpoints
- [ ] Bring up the Pi with `hailo-h10-all`, and validate `yolo26n.hef` and `scrfd_2.5g.hef` with the output decoders
- [ ] Build the Hailo SCRFD + YOLO26 module (C++ core with the Python backup)
- [ ] Write the ESP firmware: wake, fast Wi-Fi join, WebSocket burst, sleep, OTA
- [ ] Build the face pipeline: tracker states, quality gate, alignment, ArcFace worker, gallery
- [ ] Build the dashboard: live view, history, enrollment, battery
- [ ] Measure battery life and latency; tune the match threshold on genuine/impostor pairs

## Documentation

- `PROJECT.md` / `PROJECT.html`: the full design record, with every option considered and the rationale.
- `architecture.svg`: the architecture diagram.

## References

- [Raspberry Pi AI software docs](https://raspberrypi.com/documentation/computers/ai.html)
- [Hailo Model Zoo](https://github.com/hailo-ai/hailo_model_zoo): Hailo-10H [object detection](https://github.com/hailo-ai/hailo_model_zoo/blob/master/docs/public_models/HAILO10H/HAILO10H_object_detection.rst), [face detection](https://github.com/hailo-ai/hailo_model_zoo/blob/master/docs/public_models/HAILO10H/HAILO10H_face_detection.rst) and [face recognition](https://github.com/hailo-ai/hailo_model_zoo/blob/master/docs/public_models/HAILO10H/HAILO10H_face_recognition.rst)
- [Ultralytics Hailo export](https://docs.ultralytics.com/integrations/hailo)
- [InsightFace](https://github.com/deepinsight/insightface)
