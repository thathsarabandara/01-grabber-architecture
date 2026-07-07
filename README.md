# 📐 Grabber — System Architecture & Central Hub

> **The Single Source of Truth** for the Grabber AI-Powered Industrial Robotic Arm Platform.
> This repository houses the blueprints, service contracts, system-wide governance, and serves as the master navigation index for the entire multi-repo workspace.

[![Platform](https://img.shields.io/badge/Platform-IoT%20%7C%20Cloud%20%7C%20AI-blueviolet)]()
[![Format](https://img.shields.io/badge/Docs-Markdown%20%2B%20Mermaid-informational)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

---

## 🧭 Project Overview

**Grabber** is a smart 4-Degree-of-Freedom (4DOF) robotic arm system capable of precise physical manipulation, real-time remote teleoperation, dynamic visual feedback, and autonomous sorting utilizing edge artificial intelligence. The ecosystem consists of **13 interconnected repositories** spanning embedded programming, cross-platform mobile apps, reactive web dashboards, microservice gateways, authentication layers, computer vision pipelines, and Docker/Kubernetes environments.

---

## 🎨 System Architecture

Below is the minimalistic, light-themed system architecture diagram showing the relationship between clients, gateways, microservices, brokers, databases, and physical edge hardware.

![Grabber Architecture Diagram](images/architecture.png)

### Core Data & Control Flows
1. **Control Path**: User interacts with client (Web/Mobile) ➔ Node.js API Gateway verifies token ➔ Robot Service checks ownership & joint limits ➔ Commands published to Mosquitto MQTT Broker ➔ ESP32 picks up MQTT message ➔ PCA9685 translates to PWM signals ➔ Servos actuate.
2. **Telemetry Path**: ESP32 publishes joint angles & sensor health ➔ Mosquitto MQTT Broker distributes telemetry ➔ Telemetry Service captures data ➔ Redis caches current state & broadcasts to connected WebSockets ➔ Client UIs display real-time updates.
3. **Camera Stream Path**: ESP32-CAM streams MJPEG frames ➔ Telemetry Service proxies stream to dashboard ➔ AI Service pulls frames for live inference (YOLOv8 target coordinates / hand landmarks) ➔ coordinates sent back to Robot Service to trigger automatic pick actions.

---

## 🔌 Circuit Diagram

Below is the hardware wiring diagram showing the physical connections between the ESP32 development board, the PCA9685 16-channel PWM driver, the dual analog joysticks, the external 5V power supply, and the 4 servo motors powering the arm joints.

![Grabber Circuit Diagram](images/circuit.png)

---

## 🗂️ Workspace Repositories Navigation

Use this index to quickly navigate between the different layers of the Grabber system:

| Group | Repository Folder | Core Tech Stack | Purpose & Scope |
| :--- | :--- | :--- | :--- |
| **Core Platform** | [01-grabber-architecture](https://github.com/thathsarabandara/01-grabber-architecture) | Markdown, Mermaid | System blueprints, MQTT schemas, database definitions, and dev roadmaps. |
| **Core Platform** | [02-grabber-firmware](https://github.com/thathsarabandara/02-grabber-firmware) | C++, Arduino, ESP32 | ESP32-CAM drivers, PCA9685 controllers, servo kinematics, and MQTT communication. |
| **Core Platform** | [03-grabber-mobile-app](https://github.com/thathsarabandara/03-grabber-mobile-app) | Flutter, Dart | Mobile app remote teleoperation, joysticks, sliders, and biometric setups. |
| **Core Platform** | [04-grabber-web-dashboard](https://github.com/thathsarabandara/04-grabber-web-dashboard) | React, Vite, Three.js | Primary operator panel, 3D digital twin visualization, path canvas, and macro editor. |
| **Services** | [05-grabber-api-gateway](https://github.com/thathsarabandara/05-grabber-api-gateway) | Node.js, Express | Edge proxy, request routing, rate limiting, and gateway authorization header checks. |
| **Services** | [06-grabber-auth-service](https://github.com/thathsarabandara/06-grabber-auth-service) | FastAPI, Python | User sign-ups, JWT lifecycle (issue, verify, blacklist), and fingerprint signatures. |
| **Services** | [07-grabber-robot-service](https://github.com/thathsarabandara/07-grabber-robot-service) | FastAPI, Python | Device registrations, user-robot bindings, joint limit verifier, and MQTT relays. |
| **Services** | [08-grabber-telemetry-service](https://github.com/thathsarabandara/08-grabber-telemetry-service) | FastAPI, Python | WebSocket server broadcasting positions, camera proxy relays, and media handlers. |
| **AI Layer** | [09-grabber-ai-service](https://github.com/thathsarabandara/09-grabber-ai-service) | PyTorch, YOLOv8, MediaPipe | Object coordinate detection, face verification (InsightFace), and MediaPipe gesture mapping. |
| **Broker** | [10-grabber-mqtt-server](https://github.com/thathsarabandara/grabber-mqtt-service) | Mosquitto MQTT | Config scripts, username/password hashes, access policies, and ACL definitions. |
| **DevOps** | [11-grabber-devops-infras](https://github.com/thathsarabandara/10-grabber-devops-infras) | Docker Compose, Prom/Grafana | Multi-container microservice runtime environments, Prometheus scraper, Grafana dashboards. |
| **Logs & Progress**| [12-grabber-gallery](https://github.com/thathsarabandara/12-grabber-gallery) | MP4 Video recordings | Daily milestone videos showing physical arm operations and software features. |
| **Logs & Progress**| [13-grabber-notes](https://github.com/thathsarabandara/13-grabber-notes) | Markdown blogs | Hardware configurations, electronics notes, sensor interfaces, and developer logs. |

---

## 🔐 Security & Database Specifications

### Security Architecture
* **Authentication**: JWT access & refresh tokens stored in HTTP-only cookies, preventing XSS.
* **Biometrics**: Mobile application supports biometric face/fingerprint validation mapping to secure backend profiles.
* **Robot Bindings**: Explicit serial number bindings in MySQL databases prevent unauthorized callers from issuing commands to other robots.
* **Transport**: All inter-service communications are routed through secure, rate-limited reverse proxy paths.

### Database Architecture
* **Relational Layer (MySQL)**: Retains structural tables for users, paired robots, command log audits, error events, and biometric profile signatures.
* **Caching & Real-Time State (Redis)**: Retains high-frequency real-time variables (live joint angles, current temperature/voltages, active gateway session tokens) to optimize performance.

---

## 📅 Day 1–16 Daily Progress Video Logs

The Grabber project was iteratively developed over 16 days. Below are the complete milestone logs and video references for each stage:

| Day | Milestone & Feature | Key Deliverables| YouTube Vlog Link |
| :--- | :--- | :--- | :--- |
| **Day 1** | **Joystick Manual Control** | Firmware for PCA9685/ESP32, joystick analog mapping, and direct servo actuation.| [Watch Vlog](https://youtu.be/s2zgFPOAeLU?si=avPE3SV8oZcvlSe6) |
| **Day 2** | **Flutter Mobile App Foundation** | Flutter dashboard UI shell, theme configurations, and basic navigation menus. | [Watch Vlog](https://youtu.be/KqTVIFWJg_0?si=eDpvTGZIX7N_1OPA) |
| **Day 3** | **React Dashboard & Blog Platform** | React/Vite dashboard structure, layout components, and notes blogs view. | [Watch Vlog](https://youtu.be/NcwvMj28dTk?si=NOJdQf--oYl_QjBU) |
| **Day 4** | **Bluetooth Mobile Control** | Flutter integration of Bluetooth packages, pairing controls, and serial command relay to ESP32.| [Watch Vlog](https://youtu.be/KqTVIFWJg_0?si=eDpvTGZIX7N_1OPA) |
| **Day 5** | **API Gateway & Auth Infrastructure** | Express API routing, User sign-ups, FastAPI Auth setup, and MySQL migrations.| [Watch Vlog](https://youtu.be/iKOU6gbL75o?si=zd0zLHQBlsX6m3Fw) |
| **Day 6** | **Secure Robot Registration & Ownership** | Robot registration endpoints, serial verification, and ownership permission binding.| [Watch Vlog](https://youtu.be/iKOU6gbL75o?si=H0k2EhaDtzkgA7v9) |
| **Day 7** | **Biometric Authentication Integration** | Storing facial/fingerprint signatures, biometric mapping, and verification pipelines.| [Watch Vlog](https://youtu.be/iKOU6gbL75o?si=H0k2EhaDtzkgA7v9) |
| **Day 8** | **Internet Robot Control & Monitoring** | Web slider MQTT publish, FastAPI commands mapping, and real-time state listeners.| [Watch Vlog](https://youtu.be/AIpGv0F3Nn4?si=I0dn1miMGKsiwt1f) |
| **Day 9** | **Live Camera Telemetry (ESP32-CAM)** | Relay of live MJPEG camera feed, authentication token security, and UI stream frame sync.| [Watch Vlog](https://youtu.be/nhmpPPoEyAE?si=D6-JO_L1zgdWyYhI) |
| **Day 10** | **Advanced Telemetry & Analytics** | Real-time gauge metrics, Redis caching, and monitoring dashboards.| [Watch Vlog](https://youtu.be/nhmpPPoEyAE?si=D6-JO_L1zgdWyYhI) |
| **Day 11** | **Pose & Sequence Recording System** | Recording movement waypoints, queueing sequence files, and replaying macro instructions.| [Watch Vlog](https://youtu.be/nhmpPPoEyAE?si=D6-JO_L1zgdWyYhI) |
| **Day 12** | **Snapshot, Video Recording & Gallery** | Saving snapshots to local storage, starting/stopping recordings, and media viewer interface.| [Watch Vlog](https://youtu.be/Mtr7tXCaWqA?si=lXsAIlDwQiaO7-oY) |
| **Day 13** | **Real-Time Object Recognition (YOLO)** | YOLOv8 pipeline integration, drawing model bounding boxes, and rendering class identifiers.| [Watch Vlog](https://youtu.be/AIpGv0F3Nn4?si=I0dn1miMGKsiwt1f) |
| **Day 14** | **Real-Time Face Recognition (InsightFace)**| Face detection, embedding generation, Chroma DB checks, and registration signatures. | [Watch Vlog](https://youtu.be/iKOU6gbL75o?si=zd0zLHQBlsX6m3Fw) |
| **Day 15** | **Hand Gesture Control (MediaPipe)** | MediaPipe hand tracking, keypoint gesture mapping, and pinch-to-grip translation. | [Watch Vlog](https://youtu.be/KqTVIFWJg_0?si=eDpvTGZIX7N_1OPA) |
| **Day 16** | **Containerized Microservices Platform** | Production Dockerfiles, service dependency healthchecks, and Prom/Grafana metric collections. | [Watch Vlog](https://youtu.be/NcwvMj28dTk?si=NOJdQf--oYl_QjBU) |

---

<div align="center">
  <sub>Part of the <strong>Grabber</strong> AI-Powered Industrial Robotic Arm Platform</sub>
</div>
