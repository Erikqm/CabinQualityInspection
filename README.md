#  CabinQualityInspection

> **Note:** This repository was created to document a real-world project built during my professional experience. The source code is confidential and cannot be shared for ethical reasons.

---

## Context

During a tractor assembly line, one of the critical steps involved welding the cabin structure — approximately **200 welded items** in total. Around **60 items** were welded manually, while the remaining were handled by an industrial robot.

---

## Problem

The 60 manually welded items required thorough inspection to ensure correct configuration — detecting **missing components** or **forgotten weld beads** before the cabin advanced to the next stage of assembly.

---

## Solution

A camera was mounted above the robotic welding station, taking advantage of the manipulator's natural cabin rotations to capture every angle. A **computer vision pipeline powered by AI** was built to inspect the cabin in real time — without adding any extra time to the existing production process.

---

## Data Flow

```
MES System (cabin ID)
        │
        ▼
Computer Vision System
        │
        ├─► Capture Thread (RTSP stream)
        │
        └─► Processing Thread
                │
                ▼
        Face Identification Model (YOLO Nano)
        Determines which side of the cabin is visible
                │
                ▼
        Face-Specific Component Model (YOLO Medium)
        Detects ~10 expected present + ~10 expected absent classes
                │
                ▼
        Bounding Box Rendering
        Red = Missing component | Green = Present component
                │
                ▼
        Stability Filter
        Prediction accepted only after 5 consecutive frames with the same class
        (eliminates transient / unstable detections)
                │
                ▼
        Rolling Frame Buffer
        Stores last 5 stable frames per class
                │
                ▼
        [After all faces inspected]
        Large Validation Model (YOLO Large, high-res)
        Confirms or corrects inferences from the previous step
                │
                ▼
        Results sent to MES System + persisted to database
        Results accessible via front-end dashboard
```

---

##  Architecture

| Component | Role |
|---|---|
| 📷 IP Camera | Captures cabin frames via RTSP stream |
| 🖥️ Computer (NVIDIA GPU) | Runs all inference and processing |
| 📺 Monitor / TV | Displays real-time results on the shop floor |

---

## Communication Protocols

| Protocol | Usage |
|---|---|
| **RTSP** | Video stream from the IP camera |
| **MQTT** | Messaging between systems |

---

## Tech Stack

| Technology | Role |
|---|---|
| **Python** | Core language |
| **YOLOv11 Nano** | Face identification (low-res, fast) |
| **YOLOv11 Medium** | Real-time component detection |
| **YOLOv11 Large** | High-res final validation pass |
| **OpenCV** | Frame capture and image processing |
| **Multithreading** | Parallel capture and inference pipeline |
| **SQL Server** | Result persistence |

---

## Performance

The entire pipeline runs at **30 FPS**, ensuring fully real-time inspection with **zero impact on line throughput**.

---

## Results Preview

> *Screenshots and demo videos cannot be shared due to confidentiality.*

---

*This project was developed to solve a real manufacturing quality challenge using computer vision and AI — combining industrial robotics context with modern deep learning techniques.*
