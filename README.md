# NaVI — Navigation for Visually Impaired 🧭

**NaVI** is a lightweight, 100% free, browser-based indoor navigation web application designed to help visually impaired users navigate indoor spaces (such as homes or college buildings) using **voice commands**, **QR code checkpoints**, **directional camera assistance**, and **text-to-speech guidance**.

No paid APIs, cloud servers, or mobile app installations are required—everything runs directly in the browser.

---

## ✨ Key Functionality

### 1. Hands-Free Voice Control
Uses the browser's built-in Speech Recognition and Speech Synthesis APIs for continuous, eyes-free interaction:
* **Tap once to start:** A single high-contrast screen tap unlocks audio/microphone permissions on mobile browsers and greets the user.
* **Global Voice Commands (work at any time):**
  * `"Start my camera"` — Opens the rear camera and announces *"Camera started."*
  * `"Don't start camera"` — Keeps the camera off and announces *"Camera not started."*
  * `"Stop my camera"` — Closes the video feed and announces *"Camera stopped."*
  * `"Stop listening"` — Pauses speech recognition until the user taps the screen again.
  * `"Guide me"` — Starts searching for the current location QR code (or asks for a destination if already located).
  * `"I have done walking"` — Triggers camera-movement guidance when the user finishes walking steps without scanning the next QR code yet.

### 2. QR-Seeking & Directional Camera Assistance
When searching for a QR code (`"Guide me"` or `"I have done walking"`):
* Uses the browser's `BarcodeDetector` bounding box coordinates to guide the user in real time:
  * **Off-center:** *"QR code on your left / right. Turn slightly and move closer."*
  * **Centered but too far:** *"QR code is ahead. Approach closer."*
  * **No QR visible:** *"Try moving your camera around slowly."*

### 3. Active Navigation Task Memory & Mid-Route Checkpoints
* Tracks the user's `finalDestination`, current step index, and the next `expectedQR` in the background.
* **Mid-route verification:** Supports multi-leg routes (e.g., `Entrance → Corridor → Kitchen`). Scanning an intermediate checkpoint silently confirms the user is on the right path and automatically reads the next turn instruction.
* **Wrong-checkpoint warning:** Alerts the user immediately if they accidentally scan an unexpected room mid-task.
* **Haptic & cooldown protection:** Vibrates on every valid scan and enforces a 4-second cooldown so the same QR code is not repeated endlessly.

### 4. Built-In QR Code Generator
Includes a companion standalone tool (`generate-qrs.html`) that reads your location objects and generates large, high-contrast, printable QR codes with **High (`H`) error correction** and one-click PNG download.

### 5. Accessible High-Contrast UI
* Full-screen black background with high-visibility yellow typography (`#ffd60a`).
* Clear live status text, last-heard voice transcript, and an active task badge for sighted helpers during testing and demos.

---

## 🛠️ Tech Stack

| Technology | Purpose |
| :--- | :--- |
| **HTML5 / CSS3 / Vanilla JS** | Core application logic, UI, and state management |
| **Web Speech API** | Continuous voice recognition (`SpeechRecognition`) and spoken feedback (`SpeechSynthesis`) |
| **html5-qrcode** | Free open-source camera feed and QR code decoding |
| **BarcodeDetector API** | Native browser bounding-box detection for left/right/closer QR guidance (Chrome on Android) |
| **Vibration API** | Haptic feedback on successful QR code scans |
| **qrcode.js** | Client-side generation of printable QR codes (`generate-qrs.html`) |

---

## 📁 Project Structure

```text
NaVI/
├── index.html          # Main voice-guided indoor navigation web app
├── generate-qrs.html   # Offline-friendly QR code generator for mapped locations
└── README.md           # Project documentation
```

---

## 🚀 How to Run Locally

> **Important:** Mobile browsers require **HTTPS** or `localhost` to grant camera and microphone permissions.

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/NaVI.git
   cd NaVI
   ```
2. Open the folder in **VS Code** and launch `index.html` with the **Live Server** extension (or any local server).
3. For mobile testing, deploy the folder for free on **GitHub Pages**, **Netlify**, or **Vercel** to get an automatic `https://` URL.

---

## 📖 Quick Usage Guide

1. Open the app in **Chrome (Android)** or **Safari (iOS)**.
2. **Tap anywhere on the screen** to enable listening.
3. Say **"Start my camera."**
4. Say **"Guide me"** and point the camera straight ahead at chest height. Follow the voice hints until your starting QR code scans.
5. When asked *"Where do you wanna go?"*, speak a destination (e.g., **"Kitchen"** or **"Toilet"**).
6. Walk the given steps. Mid-route checkpoints will verify automatically.
7. If you finish walking and no QR code has scanned yet, say **"I have done walking"** and pan the camera slowly.
8. When you reach your destination, NaVI announces arrival and clears the task.

---

## 🗺️ Future Enhancements

* **Dynamic Step Counts:** Store corridor distances in meters and calculate personalized step counts based on the user's height.
* **Graph-Based Pathfinding:** Load mapped college floor segments from a shared JSON file and automatically compute shortest routes between any two rooms.
* **Lightweight AI QR Detection:** Integrate TensorFlow.js / ONNX Runtime Web (e.g., YOLOv8n) to spot distant, blurry, or angled QR codes across large hallways before handing off to the decoder.

---

## 📄 License

This project is open-source and free to use for educational and assistive-technology purposes.