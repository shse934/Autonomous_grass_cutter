# 🌿 Autonomous Grass Cutting Robot (AGCR)

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat-square&logo=python)
![RaspberryPi](https://img.shields.io/badge/Raspberry%20Pi-5-red?style=flat-square&logo=raspberrypi)
![OpenCV](https://img.shields.io/badge/OpenCV-Vision-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Prototype%20Complete-brightgreen?style=flat-square)

> A low-cost, safety-aware autonomous lawn mowing robot built on Raspberry Pi 5 — featuring vision-based human detection, ultrasonic obstacle avoidance, zigzag path planning, and real-time coverage mapping.

---

## 🎥 Demo


https://github.com/user-attachments/assets/86653016-243e-4213-ab04-588f5197c9e7

---

## 📌 Overview

Commercial autonomous mowers rely on GPS, LIDAR, or magnetic wire perimeters — making them expensive and inaccessible. **AGCR** solves this using affordable hardware and lightweight algorithms:

- 🧭 **Zigzag path planning** for complete lawn coverage
- 👁️ **Vision-based human detection** with predictive trajectory analysis
- 📡 **Ultrasonic obstacle avoidance** for reactive safety
- 🗺️ **2D coverage map** tracking covered and uncovered areas in real time
- 📷 **Live camera feed** accessible via Wi-Fi dashboard

---

## ⚙️ System Architecture

```
┌─────────────────────────────────┐
│         Raspberry Pi 5          │
│   (Navigation + Vision + Map)   │
└────────────┬────────────────────┘
             │
    ┌────────┴────────┐
    │                 │
┌───▼───┐       ┌─────▼──────┐
│Sensors│       │  Actuators │
│-------│       │------------│
│Camera │       │Drive Motors│
│Ultrasc│       │Blade Motor │
│       │       │            │
└───────┘       └────────────┘
```

---

## 🤖 Key Features

### 1. Zigzag (Boustrophedon) Path Planning
- Systematic lane-by-lane traversal over a pre-supplied 2D grid map
- Nearest-neighbor backfill to cover any missed areas
- Time-based dead reckoning for position tracking (no wheel encoders)

### 2. Vision-Based Human Safety
- HOG + SVM people detector via OpenCV
- Predictive trajectory analysis — robot halts **before** collision
- Blade auto-stops when person detected, resumes when clear

### 3. Reactive Obstacle Avoidance
- Ultrasonic sensor via Arduino serial communication
- Immediate motor stop when obstacle detected within **20cm**
- Operates in parallel with vision system

### 4. Real-Time Coverage Map
```
=== COVERAGE MAP === 78.3%
Dist: 45cm | Person: No | Obstacle: No
+--------------------+
|####################|
|####################|
|########R...........|
|....................|
+--------------------+
Position: 90cm, 150cm
```

### 5. Live Wi-Fi Dashboard
- Flask-based video stream accessible from any device on the network
- Shows live camera feed with person detection overlay

---

## 🔧 Hardware

| Component | Details |
|-----------|---------|
| Processing Unit | Raspberry Pi 5 |
| Camera | Raspberry Pi Camera Module |
| Obstacle Detection | Ultrasonic Sensor (via Arduino) |
| Drive Motors | DC Geared Motors (Differential Drive) |
| Motor Driver | L298N (×2) |
| Blade Motor | DC Motor |
| Power | LiPo Battery Pack |

### GPIO Pin Mapping

| Component | Pins |
|-----------|------|
| Left Drive (ENA, IN1, IN2, ENB, IN3, IN4) | 18, 23, 24, 19, 25, 8 |
| Right Drive (ENA2, IN1_2, IN2_2, ENB2, IN3_2, IN4_2) | 12, 16, 20, 13, 21, 26 |
| Blade (ENA3, IN1_3, IN2_3) | 17, 27, 22 |

---

## 📐 Configuration

```python
LAWN_WIDTH_CM    = 200     # Lawn width in cm
LAWN_HEIGHT_CM   = 300     # Lawn height in cm
STRIP_WIDTH_CM   = 30      # Width of each mowing strip
ROBOT_SPEED_CMS  = 15      # Robot speed in cm/s
DRIVE_SPEED      = 0.7     # PWM duty cycle for driving
BLADE_SPEED      = 0.9     # PWM duty cycle for blade
TURN_SPEED       = 0.5     # PWM duty cycle for turning
TURN_90_TIME     = 1.2     # Time (s) for 90° turn
OBSTACLE_DIST_CM = 20      # Obstacle stop threshold
```

---

## 🚀 Future Work

- Replace HOG detector with YOLOv5-nano / MobileNet-SSD for better accuracy
- Add wheel encoders for improved position tracking
- Integrate Kalman filtering for smoother trajectory prediction
- Cloud-based mission logging and remote monitoring
- Solar-powered operation for extended runtime


---

## 🏷️ Tags

`Robotics` `Raspberry Pi` `OpenCV` `Python` `Autonomous Navigation` `Computer Vision` `Human Detection` `Path Planning` `Embedded Systems` `Mobile Robotics`
