# Grabber — AI-Powered Industrial Robotic Arm Platform

> A Smart 4DOF Robotic Manipulation System with IoT, AI Vision, Remote Teleoperation, and Digital Monitoring
> Strategy: Start with stable hardware, layer intelligence incrementally.

---

## 🔍 Design Philosophy

| Principle | Application |
|---|---|
| 🔩 **Hardware First** | Robot must be mechanically reliable before any software layer |
| 📶 **Progressive Connectivity** | Local → WiFi → Internet → Cloud — never skip a step |
| 🧠 **AI as Enhancement** | Intelligence augments manual control, never replaces it |
| 🔐 **Security by Design** | Auth, ownership binding, and command validation from day one |
| 📦 **Microservices at Scale** | Each domain owns its lifecycle, deployment, and failure boundary |
| 🎯 **Demo-Driven Ordering** | High visual impact features are prioritized within each stage |

---

## 🤖 Core Hardware Platform

The foundation is a **4DOF robotic arm** driven by an **ESP32** microcontroller.

| Axis | Joint | Servo | Range |
|---|---|---|---|
| J1 | Base Rotation | MG996R | 0°–180° |
| J2 | Shoulder | MG996R | 0°–135° |
| J3 | Elbow | SG90/MG90S | 0°–135° |
| J4 | Gripper | SG90 | Open/Close |

Additional hardware:
- Dual-axis analog joystick (X/Y + button)
- ESP32-CAM module (OV2640 sensor)
- PCA9685 16-channel PWM driver
- Emergency stop button (hardware interrupt)
- Status LEDs (power, connection, error)
- External 5V/6V regulated power supply

---

## 📦 Repository Structure

```mermaid
graph TD
    subgraph CORE["Core Platform"]
        R01["01-grabber-architecture\nSystem blueprint and cross-service design"]
        R02["02-grabber-firmware\nESP32 + PCA9685 + Servos\nJoystick + Safety + MQTT"]
        R03["03-grabber-mobile-app\nFlutter Remote Control"]
        R04["04-grabber-web-dashboard\nReact/Vite Control Panel"]
    end

    subgraph PLATFORM["Platform Services"]
        R05["05-grabber-api-gateway\nRouting + Rate Limiting + Observability"]
        R06["06-grabber-auth-service 🔐\nJWT + Robot Binding"]
        R07["07-grabber-robot-service\nCommand Orchestration + MQTT"]
        R08["08-grabber-telemetry-service\nReal-Time Data + Media"]
    end

    subgraph INTELLIGENCE["AI Layer"]
        R09["09-grabber-ai-service 🧠\nObject Detection + Pick Logic"]
    end

    subgraph INFRA["Infrastructure"]
        R10["10-grabber-devops-infras\nSeparate deployment and operations repo"]
    end
```

---

## 🏗️ Full System Architecture

```mermaid
graph TB
    subgraph CLIENTS["Client Layer"]
        WEB["🖥️ Web Dashboard (04)\nReact/Vite"]
        MOB["📱 Mobile App (03)\nFlutter"]
        PAD["🎮 Gamepad\nUSB/BT Controller"]
        JOY["🕹️ Joystick\nHardware Direct"]
    end

    subgraph GATEWAY["API Gateway + Observability (05)"]
        GW["Nginx/Traefik\nRouting + Rate Limiting"]
        PROM["Prometheus\nMetrics Scraper"]
        GRAF["Grafana\nDashboards + Alerting"]
    end

    subgraph BACKEND["Core Backend"]
        AUTH["Auth Service (06) 🔐\nJWT + Sessions + RBAC"]
        ROBOT["Robot Service (07)\nCommand Validation\n+ MQTT Bridge"]
        TELEM["Telemetry Service (08)\nWebSocket + Media\n+ Cache"]
    end

    subgraph AIBOX["AI Layer"]
        VISION["AI Service (09) 🧠\nYOLOv8 + Pick Logic"]
    end

    subgraph BROKER["Message Broker"]
        MQTT["MQTT Broker\nMosquitto/EMQX"]
    end

    subgraph EDGE["Edge Device"]
        ESP["ESP32 Robot (02)\n4DOF + Servos + PCA9685"]
        CAM["ESP32-CAM\nMJPEG Stream"]
    end

    subgraph DATA["Data Layer"]
        PG[("PostgreSQL\nUsers + Robots")]
        REDIS[("Redis\nTelemetry Cache\n+ Sessions")]
        MINIO[("MinIO/S3\nSnapshots + Recordings")]
    end

    JOY -->|"Direct GPIO"| ESP
    PAD -->|"USB/BT"| WEB
    WEB <-->|"REST/WS"| GW
    MOB <-->|"REST/WS"| GW

    GW --> AUTH
    GW --> ROBOT
    GW --> TELEM
    GW --> VISION

    GW --> PROM

    ROBOT -->|"Publish Commands"| MQTT
    MQTT -->|"Subscribe"| ESP
    ESP -->|"Publish Telemetry"| MQTT
    MQTT -->|"Subscribe"| TELEM
    CAM -->|"MJPEG"| TELEM
    CAM -->|"Frames"| VISION

    VISION -->|"Object Coords"| ROBOT

    AUTH --> PG
    AUTH --> REDIS
    ROBOT --> PG
    TELEM --> REDIS
    TELEM --> MINIO
    AUTH --> PROM
    ROBOT --> PROM
    TELEM --> PROM
    PROM --> GRAF
```

---

## 🗂️ Service Details

### `01-grabber-architecture` *(System Blueprint)*
The top-level architecture document that defines repository boundaries, service contracts, and separation of concerns across runtime and infrastructure.

| Module | Features |
|---|---|
| `scope/` | Overall system boundaries and repository map |
| `contracts/` | Service roles, dependencies, and naming conventions |
| `governance/` | Runtime, platform, and infrastructure ownership rules |

Tech: Markdown + Mermaid

---

### `02-grabber-firmware` *(ESP32 — C/C++)*
The robot's brain. Handles all real-time servo control, safety enforcement, and IoT communication.

| Module | Features |
|---|---|
| `servo_control/` | PCA9685 PWM generation, smooth interpolation, multi-axis coordination |
| `joystick/` | Analog input reading, dead-zone filtering, axis mapping |
| `safety/` | Joint angle limits, emergency stop ISR, auto-home routine, watchdog timer |
| `mqtt_client/` | WiFi connection, MQTT pub/sub, command parsing, telemetry publishing |
| `camera/` | ESP32-CAM MJPEG server, snapshot capture trigger |
| `ota/` | Over-the-air firmware update via HTTPS |
| `motion/` | Record/replay sequences, path interpolation, speed profiling |

Tech: ESP-IDF / Arduino + PCA9685 + WiFi + MQTT + OV2640

---

### `03-grabber-mobile-app` *(Remote Operation)*

| Module | Features |
|---|---|
| `auth/` | Login, register, robot pairing via serial key |
| `control/` | Touch-based joint sliders, virtual joystick |
| `monitoring/` | Live telemetry cards, connection status |
| `camera/` | Live stream viewer, snapshot gallery |
| `notifications/` | Push alerts for errors, disconnections, task completion |

Tech: Flutter + Dart + MQTT + WebSocket

---

### `04-grabber-web-dashboard` *(Primary Control Interface)*

| Module | Features |
|---|---|
| `control_panel/` | Joint sliders, speed control, mode switching |
| `telemetry_view/` | Live gauges — angles, voltage, temp, connection |
| `camera_view/` | Live MJPEG feed, snapshot button, recording controls |
| `command_history/` | Timestamped command log with replay capability |
| `gamepad/` | Browser Gamepad API integration |
| `path_draw/` | Canvas-based path drawing → waypoint generation |
| `ai_panel/` | Object detection overlay, click-to-pick interface |
| `digital_twin/` | Three.js 3D robot model, movement preview |
| `task_scheduler/` | Drag-and-drop task sequence builder |

Tech: React + Vite + Three.js + WebSocket

---

### `05-grabber-api-gateway` *(Edge Entry + Observability)*
**Why separate**: Routing, auth enforcement, rate limiting, and observability belong at the edge and must evolve independently from business logic.

| Module | Features |
|---|---|
| `routing/` | Reverse proxy for web, mobile, auth, robot, telemetry, and AI APIs |
| `security/` | TLS termination, rate limiting, request shaping, header normalization |
| `auth_proxy/` | JWT verification handoff and upstream auth enforcement |
| `metrics/` | Prometheus scrape endpoints and service health aggregation |
| `dashboards/` | Grafana dashboards and alert routing |

Tech: Nginx/Traefik + Prometheus + Grafana

---

### `06-grabber-auth-service` 🔐 *(SEPARATE — Security Critical)*
**Why separate**: Authentication vulnerabilities must be patchable independently. Robot binding security cannot share a deployment unit with business logic.

| Module | Features |
|---|---|
| `auth/` | Register, login, logout, JWT issue/refresh/revoke |
| `verification/` | Email OTP verification, password reset flow |
| `sessions/` | HTTP-only cookies, session revocation, security alerts |
| `robot_binding/` | Serial-key pairing, ownership transfer, device deregistration |
| `rbac/` | Roles: owner, operator, viewer — permission matrix |

Tech: Python/FastAPI + SQLAlchemy + PostgreSQL + Redis (token blacklist)

---

### `07-grabber-robot-service` *(Central Orchestration)*
**Why separate from auth**: Different change rate, different failure mode. This is the command brain — auth is the security gate.

| Module | Features |
|---|---|
| `commands/` | Validate, queue, and publish joint commands via MQTT |
| `ownership/` | Verify caller owns target robot before any action |
| `tasks/` | Task scheduling, timed sequences, automated routines |
| `state/` | Robot connection status, current mode, last-known position |
| `mqtt_bridge/` | Bi-directional MQTT command/response coordination |
| `access_control/` | Multi-user mode: control vs view-only permissions |

Tech: Python/FastAPI + Paho-MQTT + SQLAlchemy + PostgreSQL + Redis

---

### `08-grabber-telemetry-service` *(Real-Time Data Pipeline)*
**Why separate**: Telemetry has fundamentally different I/O patterns — high-frequency writes, WebSocket push, media storage — none of which belong in the command path.

| Module | Features |
|---|---|
| `realtime/` | WebSocket server pushing live joint angles, voltage, temperature |
| `cache/` | Redis-backed current state (not permanent storage) |
| `camera_relay/` | Proxy ESP32-CAM MJPEG to authenticated web clients |
| `snapshots/` | Capture and store camera snapshots to object storage |
| `recordings/` | Start/stop video recording, playback API |
| `events/` | Critical event logging — errors, e-stops, connection drops |

Tech: Python/FastAPI + WebSockets + Redis + MinIO

---

### `09-grabber-ai-service` 🧠 *(AI Layer — GPU Optional)*
**Why separate**: AI models have different runtime requirements (Python, GPU, model versioning) from the Node.js backend services.

| Module | Features |
|---|---|
| `detector/` | YOLOv8/MobileNet object detection on camera frames |
| `click_to_pick/` | User clicks object in UI → pixel-to-joint coordinate mapping |
| `auto_pick/` | Semi-autonomous pick-and-place sequencing |
| `sorting/` | Rule-based object sorting by color/shape/size |
| `gesture/` | MediaPipe hand tracking → gesture-to-command mapping |
| `voice/` | Speech recognition → command intent parsing |

Tech: Python/FastAPI + PyTorch/ONNX + OpenCV + MediaPipe

---

### `10-grabber-devops-infras` *(Deployment & Operations)*

**Why separate**: Deployment automation, release workflows, and environment definitions should live outside application runtime services.

| Module | Features |
|---|---|
| `docker/` | Dockerfiles for backend services and support containers |
| `compose/` | Local development and integration stack definitions |
| `deploy/` | Environment manifests and rollout definitions |
| `ci-cd/` | GitHub Actions build, test, and release workflows |
| `docs/` | Infrastructure runbooks and operational notes |

Tech: Docker + GitHub Actions + deployment manifests

---

## 🔗 Service Dependency Graph

```mermaid
graph LR
    R02["02 firmware"]
    R03["03 mobile-app"]
    R04["04 web-dashboard"]
    R05["05 api-gateway"]
    R06["06 auth-service 🔐"]
    R07["07 robot-service"]
    R08["08 telemetry"]
    R09["09 ai-service 🧠"]
    R10["10 devops-infras"]
    MQTT["MQTT Broker"]

    R03 -->|REST/WS| R05
    R04 -->|REST/WS| R05
    R05 --> R06
    R05 --> R07
    R05 --> R08
    R05 --> R09

    R06 --> R07
    R07 -->|commands| MQTT
    MQTT -->|telemetry| R08
    MQTT <-->|control| R02
    R08 -->|frames| R09
    R09 -->|coords| R07
    R10 -.-> R05
    R10 -.-> R06
    R10 -.-> R07
    R10 -.-> R08
    R10 -.-> R09
```

---

## 📡 MQTT Topic Architecture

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

## 🔐 Security Architecture

```mermaid
graph TD
    USER["User"] -->|"1. Login"| AUTH["Auth Service (06)"]
    AUTH -->|"2. JWT + Cookie"| USER
    USER -->|"3. Request + JWT"| GW["API Gateway (05)"]
    GW -->|"4. Verify JWT"| AUTH
    GW -->|"5. Check ownership"| ROBOT["Robot Service (07)"]
    ROBOT -->|"6. Validate command"| ROBOT
    ROBOT -->|"7. Signed MQTT"| MQTT["MQTT Broker"]
    MQTT -->|"8. Execute"| ESP["ESP32 Robot (02)"]
```

| Layer | Mechanism |
|---|---|
| **Authentication** | JWT tokens, HTTP-only secure cookies |
| **Authorization** | Role-based — owner/operator/viewer |
| **Device Binding** | Robot serial key → user account pairing |
| **Command Validation** | Joint limit checks before MQTT publish |
| **Transport** | TLS on all HTTP, WSS for WebSocket, MQTT over TLS |
| **Session Security** | Token refresh rotation, revocation blacklist |
| **Rate Limiting** | Per-user command throttling at gateway |
| **Stream Security** | Temporary signed tokens for camera access |

---

## 📊 Telemetry Data Model

| Field | Type | Frequency | Storage |
|---|---|---|---|
| Joint angles (J1–J4) | Float × 4 | 10 Hz | Redis (live cache) |
| Gripper state | Boolean | On change | Redis |
| Robot mode | Enum | On change | Redis + PostgreSQL |
| Voltage | Float | 1 Hz | Redis |
| Temperature | Float | 1 Hz | Redis |
| Connection status | Boolean | On change | Redis + PostgreSQL |
| Command executed | JSON | Per command | PostgreSQL (audit) |
| Error events | JSON | On occurrence | PostgreSQL |
| Snapshots | JPEG | On demand | MinIO/S3 |
| Recordings | WebM/MP4 | On demand | MinIO/S3 |

> [!TIP]
> High-frequency telemetry (joint angles) stays in Redis cache only — no permanent storage. Only critical events, snapshots, and recordings persist to disk.

---

## 📈 Build Order & Complexity

| # | Component | ⭐ Difficulty | Depends On | Demo Value | Stage |
|---|---|---|---|---|---|
| 1 | Joystick Control | ⭐ | Hardware only | Medium | 🟢 1 |
| 2 | Speed Control | ⭐ | #1 | Low | 🟢 1 |
| 3 | Auto Home Reset | ⭐ | #1 | Medium | 🟢 1 |
| 4 | Emergency Stop | ⭐ | #1 | High | 🟢 1 |
| 5 | Safety Limits | ⭐ | #1 | Low | 🟢 1 |
| 6 | Web Slider Control | ⭐⭐ | #1–5 | **High** | 🟡 2 |
| 7 | Real-Time Status Display | ⭐⭐ | #6 | **High** | 🟡 2 |
| 8 | Command History | ⭐⭐ | #6 | Medium | 🟡 2 |
| 9 | Record & Replay Motion | ⭐⭐⭐ | #6 | **Very High** | 🟡 2 |
| 10 | Live Camera Feed | ⭐⭐ | #6 | **Very High** | 🔵 3 |
| 11 | Camera + Control Sync | ⭐⭐ | #6, #10 | **Very High** | 🔵 3 |
| 12 | Snapshot Capture | ⭐⭐ | #10 | Medium | 🔵 3 |
| 13 | MQTT Communication | ⭐⭐⭐ | #6 | Medium | 🟣 4 |
| 14 | Internet Remote Control | ⭐⭐⭐ | #13 | **Very High** | 🟣 4 |
| 15 | Mobile App Control | ⭐⭐⭐ | #13, #14 | **Very High** | 🟣 4 |
| 16 | Multi-User View Mode | ⭐⭐⭐ | #14 | High | 🟣 4 |
| 17 | Gamepad Control | ⭐⭐ | #6 | **High** | 🔶 5 |
| 18 | Path Drawing Control | ⭐⭐⭐ | #6 | **Very High** | 🔶 5 |
| 19 | Task Scheduling | ⭐⭐⭐ | #9, #13 | High | 🔶 5 |
| 20 | Object Detection | ⭐⭐⭐⭐ | #10 | **Very High** | 🔴 6 |
| 21 | Click-to-Pick | ⭐⭐⭐⭐ | #20 | **Very High** | 🔴 6 |
| 22 | Auto Pick-and-Place | ⭐⭐⭐⭐⭐ | #21 | **Very High** | 🔴 6 |
| 23 | Smart Object Sorting | ⭐⭐⭐⭐ | #20 | **Very High** | 🔴 6 |
| 24 | 3D Digital Twin | ⭐⭐⭐⭐ | #7, #6 | **Very High** | ⚫ 7 |
| 25 | OTA Firmware Update | ⭐⭐⭐ | #13 | Medium | ⚙️ 8 |

---

## 🗺️ Development Phases

```mermaid
gantt
    title Grabber — 25-Feature Build Roadmap
    dateFormat YYYY-MM
    section Stage 1 — Hardware Control
    F01 Joystick Control              :done, s1a, 2026-05, 2w
    F02 Speed Control                 :done, s1b, after s1a, 1w
    F03 Auto Home Reset               :s1c, after s1b, 1w
    F04 Emergency Stop                :s1d, after s1b, 1w
    F05 Safety Limits                 :s1e, after s1c, 1w

    section Stage 2 — Local Software
    F06 Web Slider Control            :s2a, after s1e, 2w
    F07 Real-Time Status Display      :s2b, after s2a, 1w
    F08 Command History               :s2c, after s2b, 1w
    F09 Record and Replay             :s2d, after s2c, 2w

    section Stage 3 — Camera
    F10 Live Camera Feed              :s3a, after s2d, 2w
    F11 Camera Control Sync           :s3b, after s3a, 1w
    F12 Snapshot Capture              :s3c, after s3a, 1w

    section Stage 4 — IoT Network
    F13 MQTT Communication            :s4a, after s3b, 2w
    F14 Internet Remote Control       :s4b, after s4a, 2w
    F15 Mobile App Control            :s4c, after s4b, 3w
    F16 Multi-User View Mode          :s4d, after s4b, 2w

    section Stage 5 — Advanced UX
    F17 Gamepad Control               :s5a, after s4d, 1w
    F18 Path Drawing Control          :s5b, after s4d, 2w
    F19 Task Scheduling               :s5c, after s5b, 2w

    section Stage 6 — AI Vision
    F20 Object Detection              :s6a, after s5c, 3w
    F21 Click-to-Pick                 :s6b, after s6a, 2w
    F22 Auto Pick-and-Place           :s6c, after s6b, 2w
    F23 Smart Object Sorting          :s6d, after s6a, 2w

    section Stage 7–8 — Polish
    F24 3D Digital Twin               :s7a, after s6d, 3w
    F25 OTA Firmware Update           :s8a, after s7a, 2w
```

---

## 🧠 Engineering Domains Demonstrated

| Domain | Concepts |
|---|---|
| **Embedded Systems** | ESP32, PWM servo control, ISR, watchdog, OTA |
| **Robotics** | 4DOF kinematics, motion planning, gripper control |
| **IoT** | MQTT pub/sub, device binding, telemetry pipelines |
| **Backend Engineering** | Microservices, REST APIs, WebSocket, event-driven architecture |
| **Security** | JWT, RBAC, device pairing, command validation, TLS |
| **AI / Computer Vision** | Object detection, coordinate mapping, gesture recognition |
| **Frontend** | React, Three.js, real-time dashboards, responsive design |
| **Mobile** | Flutter cross-platform, push notifications, real-time control |
| **DevOps** | Docker, reverse proxy, CI/CD, containerized microservices |

---

> [!IMPORTANT]
> **Stage 1 (Hardware) must be rock-solid before any software layer.** A mechanically unreliable robot makes every subsequent feature undemonstrable.

> [!TIP]
> **Stage 3 (Camera) is your first "wow" moment.** Live video + real-time control creates immediate demo impact — prioritize visual polish here.

> [!WARNING]
> **Never expose MQTT broker directly to the internet.** All remote commands must flow through the authenticated Robot Service → MQTT bridge. Direct MQTT access bypasses authorization.

> [!NOTE]
> **Stages 7–8 (Digital Twin, OTA) are portfolio differentiators.** They separate this from a typical student robot project and demonstrate production engineering maturity. Plan Three.js model and OTA signing early even if built last.
