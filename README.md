# 🚗 Quanser QCar — Autonomous Lane Following & V2V Communication

<p align="center">
  <img src="images/car_front.jpg" alt="Quanser QCar" width="600"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Quanser%20QCar-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Language-Python-yellow?style=for-the-badge&logo=python"/>
  <img src="https://img.shields.io/badge/Camera-CSI%20Camera-green?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Communication-UDP-orange?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Vision-OpenCV-red?style=for-the-badge&logo=opencv"/>
  <img src="https://img.shields.io/badge/Status-Completed%20✅-brightgreen?style=for-the-badge"/>
</p>

---

## 📌 Project Overview

This project implements **Autonomous Lane Following** and **Vehicle-to-Vehicle (V2V) Communication** on a **Quanser QCar** platform. The car uses a **CSI Camera** and **Computer Vision (OpenCV)** to detect a **yellow lane path** and follow it autonomously. Two QCars communicate in real-time using **UDP Protocol** — one acts as the **Leader** and the other as the **Follower**.

---

## 🎥 Demo Video
line following 


v2v commuincation 

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     WINDOWS LAPTOP                          │
│   MobaXterm (SSH) ──► Run Python Scripts                    │
└────────────────────────┬────────────────────────────────────┘
                         │ WiFi (Windows Mobile Hotspot)
          ┌──────────────┴──────────────┐
          │                             │
┌─────────▼──────────┐       ┌──────────▼─────────┐
│   LEADER QCar      │       │   FOLLOWER QCar     │
│  ┌──────────────┐  │       │  ┌──────────────┐  │
│  │  CSI Camera  │  │       │  │  CSI Camera  │  │
│  │  OpenCV      │  │       │  │  OpenCV      │  │
│  │  P Controller│  │       │  │  P Controller│  │
│  │  Low Pass    │  │       │  │  Low Pass    │  │
│  │  Filter      │  │       │  │  Filter      │  │
│  └──────────────┘  │       │  └──────────────┘  │
│   Transmits UDP ───┼───────┼──► Receives UDP    │
└────────────────────┘       └────────────────────┘
          │                             │
          └──────────┬──────────────────┘
                     │
              Yellow Lane Path 🟡
```

---

## ⚙️ Modes of Operation

### 1. 🕹️ Manual Mode
The QCar is controlled manually using a **Gamepad Controller**.

| Control | Function |
|--------|----------|
| Joystick / Analog Stick | Steering control |
| Trigger / Buttons | Speed control |
| Manual Driver Input | Full vehicle movement |

**Hardware Used:** Quanser QCar, Gamepad Controller, Motor Drive System, LED Indicators

---

### 2. 🤖 Autonomous Lane Following Mode
The car detects and follows a **yellow lane** using Camera + OpenCV.

**Algorithms Used:**
- Computer Vision Based Lane Detection
- Line Detection / Path Tracking Algorithm
- Proportional (P) Control Algorithm
- Low Pass Filter Algorithm
- Speed Control Logic:
  - Straight path → Higher speed (`0.088 m/s`)
  - Curve path → Lower speed (`0.065 m/s`)

---

### 3. 📡 V2V Communication Mode (Leader–Follower)

**Leader Vehicle:**
- Follows yellow lane autonomously
- Transmits speed & steering signals to follower via **UDP**
- Manual override available via Gamepad

**Follower Vehicle:**
- Receives real-time signals from Leader via **UDP**
- Follows lane independently using own camera
- Maintains a **3-second gap delay** for safe distance
- Auto-stops when leader signal is lost

---



### 📊 Speed Observations

| Speed Value | Observation |
|------------|-------------|
| `> 0.088 m/s` | Car lost lane due to fast response ❌ |
| `< 0.088 m/s` | Moved slowly / sometimes stuck ⚠️ |
| **`0.088 m/s`** | **Best stable speed ✅** |

---

## 🛠️ Hardware & Software Specifications

| Parameter | Value |
|-----------|-------|
| Platform | Quanser QCar |
| Camera | CSI Camera |
| Software | MobaXterm (SSH) |
| Language | Python |
| Loop Time | 0.0167 sec |
| Frequency | 60 Hz |
| Communication | UDP Protocol |
| Gap Delay | 3 sec |
| Straight Speed | 0.088 m/s |
| Curve Speed | 0.065 m/s |

---

## 🔌 Connection Setup

### Step 1 — Network Setup
```
1. Enable "Mobile Hotspot" on Windows Laptop
2. Connect Quanser QCar to this hotspot via WiFi
3. Note the IP address of the QCar from hotspot settings
```

### Step 2 — SSH into QCar using MobaXterm
```bash
# Open MobaXterm → New Session → SSH
Host: <QCar IP Address>
Username: <your username>
Port: 22
```

### Step 3 — Run the Project
```bash
# Autonomous Lane Following
python3 autonomous_follower.py

# V2V Leader Mode
python3 v2v_leader.py

# V2V Follower Mode
python3 v2v_follower.py
```

---

## 📁 Repository Structure

```
quanser-qcar-lane-following/
│
├── README.md
├── src/
│   ├── autonomous_follower.py
│   ├── v2v_leader.py
│   ├── v2v_follower.py
│   └── manual_control.py
├── images/
│   ├── car_front.jpg
│   └── setup.jpg
├── demo/
│   └── demo_video_link.md
├── docs/
│   ├── algorithm_flowchart.png
│   └── presentation.pptx
└── results/
    └── speed_test_results.md
```

---

## 📈 Key Results

- ✅ Autonomous QCar follower system **successfully implemented**
- ✅ V2V communication established using **UDP protocol**
- ✅ **Yellow lane** detected using OpenCV image processing
- ✅ **P Controller + Low Pass Filter** gave best stable performance
- ✅ Optimal speed: **0.088 m/s** for smooth line following
- ✅ Safe follower gap maintained with **3-second delay**

---

## 🚀 Future Work

- [ ] Upgrade from P Controller to **PID Controller**
- [ ] Add **obstacle detection** using LiDAR or Ultrasonic sensors
- [ ] Implement **multi-car convoy** (more than 2 vehicles)
- [ ] Add **GPS-based navigation**
- [ ] Migrate communication from UDP to **ROS2 topics**

---

## 📚 References

- [Quanser QCar Documentation](https://www.quanser.com/products/qcar/)
- [OpenCV Python Docs](https://docs.opencv.org/)
- [UDP Socket Programming in Python](https://docs.python.org/3/library/socket.html)
- [MobaXterm SSH Client](https://mobaxterm.mobatek.net/)

---


