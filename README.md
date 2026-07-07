# 📐 Grabber — System Architecture

> **Repository `01`** · System blueprint, service contracts, and cross-repository governance for the Grabber AI-Powered Industrial Robotic Arm Platform.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-IoT%20%7C%20Cloud%20%7C%20AI-blueviolet)]()
[![Format](https://img.shields.io/badge/Docs-Markdown%20%2B%20Mermaid-informational)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()


## 🎥 Video Demonstration

<div align="center">
  <a href="https://www.youtube.com/watch?v=dQw4w9WgXcQ">
    <img src="https://img.youtube.com/vi/dQw4w9WgXcQ/maxresdefault.jpg" alt="Grabber Demo Video" width="100%">
  </a>
  <br/>
  <sub>Click the image above to watch the demonstration video on YouTube.</sub>
</div>

---


## 🧭 What Is This Repository?

This repository is the **single source of truth** for the Grabber platform's architecture. It does not contain any runtime code. Instead, it defines:

- **Repository boundaries** and ownership rules for all 10 repos
- **Service contracts** — who owns what, who calls whom
- **MQTT topic schema** shared by firmware and backend
- **Security model** — auth flow, device binding, RBAC definitions
- **Telemetry data model** — field types, frequencies, and storage locations
- **Build order and development roadmap** — 25 features across 8 stages

> [!IMPORTANT]
> All architectural decisions that affect more than one repository must be documented here **before** implementation begins in the affected repos.

---

## 🗂️ Repository Structure

```
01-grabber-architecture/
├── grabber_architecture.md    ← Master architecture document (this is the source)
├── README.md                  ← This file
├── scope/                     ← System boundary definitions
├── contracts/                 ← Inter-service API and MQTT contracts
└── governance/                ← Ownership, naming conventions, ADRs
```

---

## 🏗️ Full System Overview

The Grabber platform is split into **10 repositories**, organized into four logical groups:

| Group | Repos | Purpose |
|---|---|---|
| **Core Platform** | `01–04` | Architecture, Firmware, Mobile App, Web Dashboard |
| **Platform Services** | `05–08` | API Gateway, Python Auth, Python Robot Command, Python Telemetry |
| **AI Layer** | `09` | Object Detection, Pick Logic, Gesture, Voice |
| **Infrastructure** | `10` | Docker, CI/CD, Deployment Manifests |

```mermaid
graph TD
    subgraph CORE["Core Platform"]
        R01["01 grabber-architecture\nSystem blueprint and cross-service design"]
        R02["02 grabber-firmware\nESP32 + PCA9685 + Servos\nJoystick + Safety + MQTT"]
        R03["03 grabber-mobile-app\nFlutter Remote Control"]
        R04["04 grabber-web-dashboard\nReact/Vite Control Panel"]
    end

    subgraph PLATFORM["Platform Services"]
        R05["05 grabber-api-gateway\nRouting + Rate Limiting + Observability"]
        R06["06 grabber-auth-service 🔐\nJWT + Robot Binding"]
        R07["07 grabber-robot-service\nCommand Orchestration + MQTT"]
        R08["08 grabber-telemetry-service\nReal-Time Data + Media"]
    end

    subgraph INTELLIGENCE["AI Layer"]
        R09["09 grabber-ai-service 🧠\nObject Detection + Pick Logic"]
    end

    subgraph INFRA["Infrastructure"]
        R10["10 grabber-devops-infras\nSeparate deployment and operations repo"]
    end
```

---

## 🔐 Security Model Summary

| Layer | Mechanism |
|---|---|
| **Authentication** | JWT tokens, HTTP-only secure cookies |
| **Authorization** | Role-based — owner / operator / viewer |
| **Device Binding** | Robot serial key → user account pairing |
| **Command Validation** | Joint limit checks before MQTT publish |
| **Transport** | TLS on all HTTP, WSS for WebSocket, MQTT over TLS |
| **Session Security** | Token refresh rotation, revocation blacklist |
| **Rate Limiting** | Per-user command throttling at gateway |

---

## 📡 MQTT Topic Schema

```
robot/{robotId}/commands/joint      → Set joint angles
robot/{robotId}/commands/gripper    → Open/close gripper
robot/{robotId}/commands/home       → Return to home position
robot/{robotId}/commands/estop      → Emergency stop
robot/{robotId}/commands/mode       → Switch control mode
robot/{robotId}/commands/sequence   → Execute recorded sequence
robot/{robotId}/telemetry/state     → Joint angles + gripper state
robot/{robotId}/telemetry/health    → Voltage + temperature
robot/{robotId}/telemetry/status    → Online/offline + mode
robot/{robotId}/camera/stream       → Stream control signals
robot/{robotId}/camera/snapshot     → Snapshot trigger
robot/{robotId}/errors              → Error reports
robot/{robotId}/ota/update          → Firmware update trigger
```

---

## 📈 25-Feature Roadmap at a Glance

| Stage | Features | Status |
|---|---|---|
| 🟢 **Stage 1** — Hardware Control | Joystick, Speed, Home Reset, E-Stop, Safety Limits | In Progress |
| 🟡 **Stage 2** — Local Software | Web Sliders, Status Display, Command History, Record & Replay | Planned |
| 🔵 **Stage 3** — Camera | Live Feed, Camera+Control Sync, Snapshot | Planned |
| 🟣 **Stage 4** — IoT Network | MQTT, Internet Remote, Mobile App, Multi-User | Planned |
| 🔶 **Stage 5** — Advanced UX | Gamepad, Path Drawing, Task Scheduling | Planned |
| 🔴 **Stage 6** — AI Vision | Object Detection, Click-to-Pick, Auto Pick, Sorting | Planned |
| ⚫ **Stage 7** — Polish | 3D Digital Twin | Planned |
| ⚙️ **Stage 8** — Operations | OTA Firmware Update | Planned |

> See [`grabber_architecture.md`](grabber_architecture.md) for the full feature table, Gantt chart, and service dependency graph.

---

## 🔗 Related Repositories

| Repo | Description |
|---|---|
| [`02-grabber-firmware`](https://github.com/thathsarabandara/02-grabber-firmware) | ESP32 firmware — servo control, MQTT, OTA |
| [`03-grabber-mobile-app`](https://github.com/thathsarabandara/03-grabber-mobile-app) | Flutter mobile remote control app |
| [`04-grabber-web-dashboard`](https://github.com/thathsarabandara/04-grabber-web-dashboard) | React/Vite web control panel |
| [`05-grabber-api-gateway`](https://github.com/thathsarabandara/05-grabber-api-gateway) | Nginx/Traefik + Prometheus + Grafana |
| [`06-grabber-auth-service`](https://github.com/thathsarabandara/06-grabber-auth-service) | Python/FastAPI JWT auth, RBAC, robot binding |
| [`07-grabber-robot-service`](https://github.com/thathsarabandara/07-grabber-robot-service) | Python/FastAPI command orchestration + MQTT bridge |
| [`08-grabber-telemetry-service`](https://github.com/thathsarabandara/08-grabber-telemetry-service) | Python/FastAPI real-time WebSocket + media pipeline |
| [`09-grabber-ai-service`](https://github.com/thathsarabandara/09-grabber-ai-service) | YOLOv8 object detection + pick logic |
| [`10-grabber-devops-infras`](https://github.com/thathsarabandara/10-grabber-devops-infras) | Docker, CI/CD, deployment manifests |

---

## 🧠 Engineering Domains

`Embedded Systems` · `Robotics` · `IoT` · `Backend Engineering` · `Security` · `AI / Computer Vision` · `Frontend` · `Mobile` · `DevOps`

---

<div align="center">
  <sub>Part of the <strong>Grabber</strong> AI-Powered Industrial Robotic Arm Platform</sub>
</div>
