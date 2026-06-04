# Grabber Platform Learning Roadmap & Technology Stack

The **Grabber** project is an AI-Powered Industrial Robotic Arm Platform. It is a comprehensive system that bridges the gap between low-level hardware control and high-level AI vision, distributed across 10 repositories.

Here is the complete technology stack you need to master, along with a step-by-step learning roadmap.

## 🛠️ The Technology Stack (What You Must Learn)

### 1. Embedded Systems & Hardware Control (`02-grabber-firmware`)
*   **Languages:** C, C++
*   **Frameworks:** Arduino IDE or ESP-IDF for ESP32.
*   **Hardware Components:** PCA9685 (PWM servo driver), Servos, Analog Joysticks.
*   **Concepts:** Pulse Width Modulation (PWM) for servo angles, I2C communication (for PCA9685), hardware interrupts (E-Stop), and Over-The-Air (OTA) firmware updates.

### 2. Event Messaging (IoT Layer)
*   **Protocols:** **MQTT** is the backbone of this project.
*   **Concepts:** Publish/Subscribe models, Quality of Service (QoS), Retained messages, and TLS encryption for secure transport.

### 3. Backend Microservices (`06`, `07`, `08`)
*   **Languages:** **Python**
*   **Frameworks:** **FastAPI** (for high-performance REST and WebSockets).
*   **Concepts:** JWT Authentication & Role-Based Access Control (RBAC), WebSocket connections for real-time telemetry, and bridging HTTP/REST calls to MQTT commands for the robot.

### 4. API Gateway & Observability (`05-grabber-api-gateway`)
*   **Gateways:** Nginx or Traefik.
*   **Observability:** Prometheus (for metrics scraping) and Grafana (for visual dashboards).
*   **Concepts:** Reverse proxying, rate limiting, and monitoring system health.

### 5. Frontend & Mobile UIs (`03-grabber-mobile-app`, `04-grabber-web-dashboard`)
*   **Mobile App:** **Flutter** (Dart programming language).
*   **Web Dashboard:** **React** with **Vite** (JavaScript/TypeScript).
*   **Concepts:** State management, WebSocket integration for live robot status, building digital twin interfaces or sliders for joint control.

### 6. AI & Computer Vision (`09-grabber-ai-service`)
*   **Frameworks:** **Python**, OpenCV, PyTorch/TensorFlow.
*   **Models:** **YOLOv8** (You Only Look Once) for real-time object detection.
*   **Concepts:** Camera stream processing, bounding boxes, coordinate mapping (translating a 2D pixel coordinate to a 3D robot arm workspace coordinate), and automated pick-and-place logic.

### 7. DevOps & Infrastructure (`10-grabber-devops-infras`)
*   **Tools:** **Docker**, Docker Compose.
*   **Concepts:** Containerizing Python/React apps, setting up CI/CD pipelines (GitHub Actions), and deploying the microservices stack on a server or edge device (like a Raspberry Pi or Jetson Nano).

---

## 🗺️ Recommended Learning Roadmap (Step-by-Step)

Follow this phased approach to build the robotic arm layer by layer without feeling overwhelmed.

### Phase 1: Physical Kinematics (Hardware & Firmware)
*   **Goal:** Make the arm move.
*   **Learn:** C++ and ESP32 programming.
*   **Action:** Wire the ESP32 to the PCA9685 and servos. Write code to map a physical analog joystick to servo angles. Implement joint limits so the arm doesn't break itself.

### Phase 2: The IoT Backbone (MQTT & Telemetry)
*   **Goal:** Control the arm wirelessly over a local network.
*   **Learn:** MQTT brokers (like Mosquitto) and Wi-Fi on ESP32.
*   **Action:** Connect the ESP32 to Wi-Fi. Make it subscribe to `robot/{id}/commands/joint`. Publish simulated messages to this topic from your computer and watch the arm move.

### Phase 3: The Command Center (Python Microservices)
*   **Goal:** Secure the system and create a software API.
*   **Learn:** Python and FastAPI.
*   **Action:** Build the Auth Service (`06`) to generate JWTs. Build the Robot Service (`07`) which takes an HTTP POST request like `/api/move`, checks the JWT, and publishes the MQTT message to the robot.

### Phase 4: Remote Control Interfaces (Web & Mobile)
*   **Goal:** Build the digital remotes.
*   **Learn:** React/Vite and Flutter.
*   **Action:** Build a web dashboard with sliders for each joint. Connect the dashboard to your FastAPI backend. Implement real-time WebSockets to show current joint angles (`08-telemetry-service`).

### Phase 5: Vision and AI (The "Smart" Layer)
*   **Goal:** Give the robot eyes and the ability to detect objects.
*   **Learn:** OpenCV and YOLOv8.
*   **Action:** Attach a camera to the robot workspace. Stream the video to your Python backend. Run YOLOv8 to detect objects (e.g., "red block", "blue block") and output their bounding boxes.

### Phase 6: Autonomous Grabbing (Pick Logic)
*   **Goal:** Click an object on screen, and the arm grabs it.
*   **Learn:** Coordinate translation (Inverse Kinematics).
*   **Action:** Combine Phase 4 and Phase 5. Map the camera pixel coordinates of an object to the physical 3D space of the robotic arm. Send a sequence of joint commands to move the arm, open the gripper, lower, close, and lift.

### Phase 7: Deployment (DevOps)
*   **Goal:** Make the software stack portable and resilient.
*   **Learn:** Docker.
*   **Action:** Dockerize your FastAPI microservices, the AI service, and the React frontend. Write a `docker-compose.yml` file to spin up the entire software platform with one command.
