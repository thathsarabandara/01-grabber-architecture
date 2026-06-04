# Grabber Platform — 30-Day Feature Implementation Plan

> **Goal:** Build the Grabber Robotic Arm feature-by-feature over 30 days.
> **Constraint:** Each day delivers a tangible, end-to-end capability (a publishable mini-project), perfectly mapped to the 9-stage feature progression.

---

## 🟢 STAGE 1 — HARDWARE + BASIC CONTROL (Days 1-4)
*Goal: Stable, controllable robot. The robot must be physically reliable before adding UI.*

| Day | Feature / Mini-Project | Deliverable |
|---|---|---|
| **Day 1** | **Servo Wiring & Calibration** | Firmware to test physical assembly, move servos to 90 degrees, and verify PCA9685/ESP32 communication. |
| **Day 2** | **Manual Joystick Control** | Reading analog joystick inputs and mapping them to servo angles for live manual hardware control. |
| **Day 3** | **Speed Tuning & Auto Home** | Adding acceleration/deceleration smoothing to movements, and a physical button that resets the arm to a safe "Home" position. |
| **Day 4** | **Emergency Stop & Safety Limits** | Implementing hardware interrupt E-Stop and strict software joint limits to prevent the arm from hitting itself. |

---

## 🟡 STAGE 2 — LOCAL SOFTWARE CONTROL (Days 5-8)
*Goal: Replace hardware control with UI. Now you have a fully usable local robot system.*

| Day | Feature / Mini-Project | Deliverable |
|---|---|---|
| **Day 5** | **Web Slider Control** | An ESP32-hosted webpage with sliders that directly control the 4DOF joint angles over the local network. |
| **Day 6** | **Real-Time Status Display** | Adding live readouts to the web dashboard showing current joint angles, connection state, and mode. |
| **Day 7** | **Command History** | A UI panel that logs every movement command sent to the robot with timestamps. |
| **Day 8** | **Record & Replay Motion** | A system to save a sequence of positions from the command history and play them back sequentially (Macro execution). |

---

## 🔵 STAGE 3 — CAMERA + TELEOPERATION (Days 9-11)
*Goal: Make it seeable and demo-ready. This is your first “wow” milestone.*

| Day | Feature / Mini-Project | Deliverable |
|---|---|---|
| **Day 9** | **Live Camera Feed** | Integration of an ESP32-CAM (or USB webcam on base) streaming MJPEG video to the local dashboard. |
| **Day 10** | **Camera + Control Sync** | A split-screen teleoperation view combining the live video feed with the control sliders side-by-side. |
| **Day 11** | **Snapshot Capture** | A button in the UI to capture a high-res image from the camera feed and save it to a gallery. |

---

## 🟣 STAGE 4 — NETWORK + IOT CONTROL (Days 12-16)
*Goal: Move from local → distributed system. Now it becomes a real IoT system.*

| Day | Feature / Mini-Project | Deliverable |
|---|---|---|
| **Day 12** | **MQTT Communication Layer** | Setting up a cloud MQTT broker. The robot and backend now communicate via published topics instead of direct HTTP. |
| **Day 13** | **Internet Remote Control** | Updating the web dashboard to send commands over the internet (cloud relay) rather than the local network. |
| **Day 14** | **Secure API Gateway & Auth** | Implementing JWT logins and reverse proxy routing to ensure only authorized users can connect to the robot. |
| **Day 15** | **Mobile App Control** | A Flutter mobile app connecting to the cloud backend for remote joint control from a phone. |
| **Day 16** | **Multi-User View Mode** | Role-based access where one user has "Control" permission and others have "View-Only" telemetry and video access. |

---

## 🔶 STAGE 5 — ADVANCED CONTROL UX (Days 17-20)
*Goal: Improve interaction without heavy AI. These features are highly visible but easier than AI.*

| Day | Feature / Mini-Project | Deliverable |
|---|---|---|
| **Day 17** | **Gamepad Control** | Integrating the HTML5 Gamepad API so users can drive the arm using an Xbox/PlayStation controller. |
| **Day 18** | **Path Drawing Control** | A UI canvas where the user draws a 2D line, which is translated into a sequence of servo movements. |
| **Day 19** | **Drag-and-Drop Positioning** | An interface layer where users can drag an end-effector icon, utilizing basic inverse kinematics for positioning. |
| **Day 20** | **Task Scheduling** | The ability to schedule saved "Record & Replay" macros to execute automatically at specific times. |

---

## 🔴 STAGE 6 — AI VISION (Days 21-24)
*Goal: Add intelligence on top of a stable system. Start simple — don’t jump to full autonomy first.*

| Day | Feature / Mini-Project | Deliverable |
|---|---|---|
| **Day 21** | **Object Detection** | Running the camera feed through a lightweight AI model (e.g., YOLO) to draw bounding boxes around items on the desk. |
| **Day 22** | **Click-to-Pick (User Assisted)** | The user clicks a bounding box on the video feed, and the arm automatically calculates the coordinates to grab it. |
| **Day 23** | **Auto Pick-and-Place** | A fully autonomous script that identifies a specific object, picks it up, and drops it in a designated "bin" location. |
| **Day 24** | **Smart Object Sorting** | Rule-based sorting where the AI detects object colors or types and places them into different corresponding bins. |

---

## 🟤 STAGE 7 — NATURAL INTERACTION (Days 25-26)
*Goal: Alternative control paradigms. These are nice-to-have, not core system.*

| Day | Feature / Mini-Project | Deliverable |
|---|---|---|
| **Day 25** | **Gesture Control** | Using webcam/MediaPipe hand tracking to mirror the user's hand movements and pinch gestures to the robotic arm. |
| **Day 26** | **Voice Command Control** | Integrating speech-to-text to allow commands like "Grab the red block" or "Return to home position." |

---

## ⚫ STAGE 8 — VISUALIZATION (Days 27-29)
*Goal: Make it look like an industry-grade system. Do this only after core system is stable.*

| Day | Feature / Mini-Project | Deliverable |
|---|---|---|
| **Day 27** | **3D Digital Twin** | A Three.js 3D model of the robotic arm that perfectly mirrors the real robot's movements in the web dashboard. |
| **Day 28** | **Movement Simulation** | The ability to preview a sequence of movements on the 3D Digital Twin *before* sending it to the physical hardware. |
| **Day 29** | **AR Overlay Visualization** | Overlaying telemetry, task status, or bounding boxes onto the live camera feed in a heads-up display (HUD) style. |

---

## ⚙️ STAGE 9 — SYSTEM ENGINEERING (Day 30)
*Goal: Show real-world engineering maturity.*

| Day | Feature / Mini-Project | Deliverable |
|---|---|---|
| **Day 30** | **OTA Firmware Update** | The ability to push new ESP32 firmware updates over the air directly from the web dashboard without plugging in a USB cable. |
