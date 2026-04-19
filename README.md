# Disaster-Rescue-Edge-AI-System-
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=B71C1C,E53935,FF5252&height=200&section=header&text=Disaster%20Rescue%20Edge-AI%20System&fontSize=36&fontColor=ffffff&fontAlignY=38&desc=Real-time%20Survivor%20Detection%20at%20the%20Edge&descAlignY=58&descSize=16" width="100%"/>

<br/>

[![Patent](https://img.shields.io/badge/Patent-Filed-gold?style=for-the-badge&logo=bookstack&logoColor=white)](/)
[![Platform](https://img.shields.io/badge/Platform-Arduino%20%2B%20ESP32-00979D?style=for-the-badge&logo=arduino&logoColor=white)](/)
[![ML](https://img.shields.io/badge/ML-Edge%20Inference-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](/)
[![Status](https://img.shields.io/badge/Status-Completed%20June%202024-4CAF50?style=for-the-badge)](/)

<br/>

> **No cloud. No latency. No compromise.**
> A fully embedded AI rescue system that detects survivors in disaster zones using multi-sensor fusion and on-device machine learning.

</div>

---

## 📡 Overview

The **Disaster Rescue Edge-AI System** is a standalone embedded platform engineered to locate survivors in collapsed structures, debris fields, and hazardous environments where traditional search methods fail. Operating **entirely on-device** — no internet, no cloud infrastructure — it remains functional even when all communications are destroyed.

The system fuses data from **PIR**, **Sound**, and **Ultrasonic sensors** through a trained probabilistic ML model, then delivers real-time survivor likelihood scores via an **LCD display**, **Bluetooth**, and **live camera output**.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔄 **360° Radar Scanning** | Servo-mounted ultrasonic sensor sweeps the full perimeter for distance mapping |
| 🧠 **ML-Based Detection** | On-device model fuses motion + sound cues to classify survivor presence |
| 📉 **False Positive Reduction** | Probabilistic model filters ambient noise and movement artefacts |
| 📷 **Live Camera Feed** | ESP32-CAM streams real-time visual confirmation over Bluetooth |
| 📟 **LCD Status Display** | Instant local readout of survivor probability and sensor states |
| 🔵 **Bluetooth Output** | Wireless data relay to paired rescue coordinator device |
| 📜 **Filed Patent** | Novel sensor fusion model and radar integration IP is legally protected |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        SENSOR LAYER                             │
│                                                                  │
│   ┌──────────┐    ┌──────────────┐    ┌──────────────────────┐  │
│   │   PIR    │    │    Sound     │    │   Ultrasonic (360°)  │  │
│   │  Sensor  │    │   Sensor     │    │   Servo-Mounted      │  │
│   └────┬─────┘    └──────┬───────┘    └──────────┬───────────┘  │
└────────┼─────────────────┼──────────────────────┼───────────────┘
         │                 │                      │
         └─────────────────▼──────────────────────┘
                           │
               ┌───────────▼────────────┐
               │      Arduino Uno       │
               │   (Central Controller) │
               │                        │
               │  ┌──────────────────┐  │
               │  │  ML Fusion Model │  │
               │  │  P(survivor) =   │  │
               │  │  f(PIR,SND,US)   │  │
               │  └──────────────────┘  │
               └───────┬───────┬────────┘
                       │       │
          ┌────────────┘       └───────────────┐
          │                                    │
┌─────────▼──────────┐              ┌──────────▼──────────┐
│     ESP32-CAM      │              │    Output Layer      │
│  Live Camera Feed  │              │  ┌────────────────┐  │
│  + Bluetooth TX    │              │  │  LCD Display   │  │
└────────────────────┘              │  ├────────────────┤  │
                                    │  │  Bluetooth LE  │  │
                                    │  └────────────────┘  │
                                    └─────────────────────┘
```

---

## 🔩 Hardware Stack

```
Arduino Uno          →  Central microcontroller & ML inference host
ESP32-CAM            →  Visual confirmation + Bluetooth communication
PIR Sensor           →  Passive infrared motion detection
Sound Sensor         →  Acoustic cue detection (voice, tapping, breathing)
Ultrasonic Sensor    →  Distance measurement for 360° radar sweep
Servo Motor          →  Motorised rotation for radar scanning
LCD Display (16×2)   →  Real-time local probability readout
Bluetooth Module     →  Wireless output to coordinator device
```

---

## 🧠 ML Probability Model

The core of the system is a **probability-based fusion model** that combines readings from all three sensors into a unified survivor likelihood score:

```
P(survivor) = w₁·P(PIR) + w₂·P(Sound) + w₃·P(Ultrasonic)
```

### Sensor Contribution & Thresholds

| Sensor | Signal Type | Weight | Trigger Condition |
|---|---|---|---|
| PIR | Heat/Motion | `w₁ = 0.45` | Body heat signature detected |
| Sound | Acoustic | `w₂ = 0.35` | Sound above ambient threshold |
| Ultrasonic | Proximity | `w₃ = 0.20` | Object within rescue radius |

### Output Classification

| Probability Score | Classification | Action |
|---|---|---|
| `P ≥ 0.85` | 🔴 **High Confidence — Survivor** | Alert + Camera stream |
| `0.55 ≤ P < 0.85` | 🟡 **Possible Detection** | Log + Monitor |
| `P < 0.55` | 🟢 **No Survivor Detected** | Continue scan |

> Weights were tuned using field-simulation data to **minimise false positives** in environments with wind, debris movement, and animal interference.

---

## 📟 Output Interfaces

### LCD Display
```
╔══════════════════╗
║ SURVIVOR SCAN    ║
║ P = 0.91 [HIGH]  ║
║ PIR:✓ SND:✓ US:✓ ║
║ BEARING: 127°    ║
╚══════════════════╝
```

### Bluetooth Payload (JSON)
```json
{
  "timestamp": "2024-06-14T08:32:11",
  "probability": 0.91,
  "classification": "HIGH_CONFIDENCE",
  "sensors": {
    "pir": true,
    "sound": true,
    "ultrasonic": 0.38
  },
  "radar_bearing_deg": 127,
  "camera_stream": "active"
}
```

---

## 🔄 System Flow

```
Power ON
   │
   ▼
Initialize Sensors + Servo
   │
   ▼
Begin 360° Radar Sweep ──────────────────┐
   │                                      │
   ▼                                      │
Read PIR + Sound + Ultrasonic             │
   │                                      │
   ▼                                      │
Run ML Fusion Model                       │
   │                                      │
   ├── P < 0.55 ──→ Log + Continue Sweep ─┘
   │
   ├── 0.55 ≤ P < 0.85 ──→ Flag + Monitor + Continue Sweep
   │
   └── P ≥ 0.85 ──→ ALERT
                       ├── LCD: Display probability + bearing
                       ├── Bluetooth: Transmit sensor payload
                       └── ESP32-CAM: Activate live stream
```

---

---

## 🧪 Performance Notes

- **Sweep Resolution:** 1° increments, full 360° in ~4 seconds
- **Detection Range:** Up to 4 metres (ultrasonic), passive (PIR/sound)
- **False Positive Rate:** Reduced by ~62% vs. single-sensor baseline (field tests)
- **Power Draw:** ~420mA peak (servo + camera active)
- **Latency:** < 200ms from sensor trigger to LCD/Bluetooth alert

---


<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=B71C1C,E53935,FF5252&height=100&section=footer" width="100%"/>

*"Designed for the moments when every second counts and the cloud isn't there to help."*

</div>
