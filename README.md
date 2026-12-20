# 🤖 Embedded AI Mobile Robot

An interactive 3D web-based presentation showcasing an **ESP32-powered Embedded AI Mobile Robot**. This project demonstrates the robot's hardware architecture, electronic components, GPIO connections, communication interfaces, and AI integration through an immersive presentation experience.

## 🚀 Overview

The project presents a mobile robot built around the ESP32-WROOM microcontroller, supported by an ESP32-CAM camera module and a laptop-based AI system.

Instead of using traditional slides, the project uses an interactive website featuring 3D models, animations, component explanations, and audio narration.

The entire presentation works **offline**, without requiring an internet connection.

## ✨ Features

- **Interactive 3D Robot:** A 3D robot model that reacts to mouse movement and user interaction.
- **3D Component Visualization:** Explore electronic components using rotatable 3D models.
- **GPIO Explanations:** Understand ESP32 pin assignments and why specific GPIOs were selected.
- **System Architecture:** Visual explanation of communication between the laptop, ESP32-WROOM, and ESP32-CAM.
- **Voice Interaction:** Presentation of the audio input and response pipeline.
- **Offline Audio Narration:** Built-in audio tracks for guided explanations.
- **Animated Navigation:** Smooth slide transitions and interactive navigation.
- **Responsive Interface:** Designed for a modern presentation experience.

## 🧠 System Architecture

The project is organized around three main processing units:

### 1. Laptop – High-Level AI
Handles the high-level AI processing and decision-making.

### 2. ESP32-WROOM – Main Controller
Responsible for controlling the robot's hardware, including sensors, servos, display, and communication.

### 3. ESP32-CAM – Camera Module
Provides the robot with camera-based visual input.

## 🔧 Hardware Components

| Component | Purpose |
|---|---|
| ESP32-WROOM | Main microcontroller |
| ESP32-CAM | Camera and visual input |
| MG90S Servos | Head and arm movement |
| SSD1309 OLED | Robot face and display |
| INMP441 | Digital I²S microphone |
| HC-SR04 | Distance measurement |
| FTDI Module | USB-to-Serial programming |
| 3S Li-ion Battery | Main power source |
| LM2596 | Voltage regulation |
| PAM8403 | Audio amplification |
| Speaker | Audio output |

## 💻 Technologies Used

- HTML5
- CSS3
- JavaScript
- Three.js
- WebGL
- GLTF / GLB 3D Models
- Local Audio Assets

## 📂 Project Structure

```text
embedded-ai-mobile-robot/
│
├── index.html
├── README.md
├── README.txt
├── robot-model.txt
│
├── audio/
│   ├── tour-01.mp3
│   ├── tour-02.mp3
│   └── ...
│
├── fonts/
│   └── Inter font files
│
├── img/
│   └── Component images
│
└── vendor/
    └── three/
        ├── build/
        └── examples/
```

## ▶️ How to Run

This project does not require Node.js, npm, or an internet connection.

1. Download or clone this repository.
2. Open the project folder in Visual Studio Code.
3. Install the **Live Server** extension if you do not already have it.
4. Open `index.html`.
5. Right-click and select **Open with Live Server**.
6. Enjoy the interactive presentation!

**Important:** Use Live Server instead of opening `index.html` directly, because the browser may block loading the local 3D robot model through the `file://` protocol.

## 🎮 Navigation Controls

| Control | Action |
|---|---|
| Left Arrow | Previous slide |
| Right Arrow | Next slide |
| F | Toggle fullscreen |
| Mouse Movement | Interact with the 3D robot |
| Mouse Click | Interact with the robot |

## 🌐 Offline Support

All required presentation assets are stored locally, including:

- 3D models
- Component images
- Audio narration
- Fonts
- Three.js libraries

This allows the presentation to run without depending on external internet resources.

## 🎓 Project Information

**Project:** Embedded AI Mobile Robot  
**University:** The Egyptian Chinese University (ECU)  
**Course:** Computer Architecture  
**Supervisor:** Dr. Noha Mohamed  
**Year:** 2026

## 📌 Purpose

The goal of this project is to demonstrate how embedded systems, microcontrollers, sensors, actuators, communication interfaces, and AI processing can work together in a mobile robotics application.

The interactive presentation provides a visual and educational way to explore the robot's architecture and hardware implementation.

---

**Built to bring embedded systems to life.** 🤖
Works with NO internet.

How to run:
1. Open this folder in VS Code.
2. Open index.html, then click "Go Live" (Live Server extension).

Do not double-click index.html - the browser blocks loading the robot model from a plain file.

Keys: Left / Right arrows = change slide, F = full screen.
