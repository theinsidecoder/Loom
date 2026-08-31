```markdown
# 💬 Loom Workplace

> **Enterprise-Grade AI-First Collaboration Platform & Real-Time P2P Suite**

Loom Workplace is a high-performance, single-page collaboration platform designed for modern remote teams. Built on a zero-dependency, 2026 Meta-inspired dark aesthetic, it merges real-time Peer-to-Peer (P2P) multimedia communications, zero-server binary file streaming, client-side AI processing, and real-time project management into a lightweight, client-driven environment.

---

## ✨ Key Features

### 📡 Real-Time Communications (`Connect Every Conversation`)
* **WebRTC P2P Audio & Video Calls:** 1-on-1 HD video/audio calling powered by PeerJS. Includes local/remote video grids, synthesized DTMF ringers via native `AudioContext`, dynamic camera toggles, microphone mute controls, and screen-sharing integration.
* **Instant P2P Messaging:** Real-time messaging channels powered by `RTCDataChannel` with timestamped message bubbles and local thread persistence.
* **Zero-Server Direct File Transfer:** P2P file-sharing engine that converts local files into binary chunks, streams them directly between peers via WebRTC, and provides live upload progress bars and receiver download handlers.
* **Loom AI Assistant:** Built-in AI chat module utilizing free, public endpoints for dynamic multi-modal text generation, task auto-generation, and intelligent querying.
* **Live Meeting Transcription & Speech Engine:** Hands-free speech-to-text logging using the native `webkitSpeechRecognition` API, paired with text-to-speech synthesis using `window.speechSynthesis`.

### 🛠️ Workplace Productivity (`Keep Projects Moving`)
* **Tactile HTML5 Whiteboard:** High-performance 2D Canvas engine featuring low-latency drawing, pressure-simulated pen tools, multi-color palettes, eraser mode, undo history, and lossless PNG exporting.
* **Interactive Kanban Board:** Task tracker featuring column state transitions (Action Items, In Progress, Deliverables), priority tag selection, task creation modals, and instant state synchronization.
* **Persistent Notes Scratchpad:** Full CRUD note-taking tool built with live character counters, instant search filtering, and state persistence via `window.localStorage`.

---

## 🛠️ Architecture & Tech Stack

Loom Workplace is designed with zero external build tools, compilers, or heavy node modules. It operates natively in any modern web browser.

* **Frontend Engine:** Semantic HTML5, Modern Modern CSS3 (Variables, Glassmorphism, Micro-Glows, CSS Grid/Flexbox), Vanilla JavaScript (ES6+ Modules/Classes).
* **Networking & Protocols:** WebRTC (`PeerJS`), `RTCDataChannel` (Binary Chunk Transfer), Native `Fetch API`.
* **Hardware & Web APIs:**
  * `MediaDevices.getUserMedia()` / `getDisplayMedia()` (Webcam & Screen Capture)
  * `Web Audio API` (`AudioContext` Synthesizer)
  * `HTML5 Canvas 2D Context` (Interactive Rendering)
  * `Web Speech API` (`SpeechRecognition` & `SpeechSynthesis`)
  * `Web Storage API` (`localStorage` & `IndexedDB`)

---

## 🚀 Quick Start Guide

### Option 1: Local Setup
Because Loom Workplace is built as an all-in-one Single Page Application (SPA), no `npm install` or build step is required.

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/theinsidecoder/loom.git](https://github.com/theinsidecoder/loom.git)
   cd loom

```

2. **Launch the Application:**
* Double-click `index.html` to open it directly in any modern web browser (Chrome, Edge, Firefox, Brave, Safari).
* *Alternatively*, serve it via VS Code's **Live Server** extension or Python:
```bash
python -m http.server 8000

```


* Open `http://localhost:8000` in your browser.



---

## 🧪 How to Test P2P Video Calls & File Sharing Locally

To test real-time P2P communications without needing two physical computers:

1. Open `index.html` in **Window A**.
2. Copy your unique **Peer ID** (e.g., `loom-user-a1b2`) from the left sidebar widget.
3. Open a second browser window (**Window B** or Incognito) at the same address.
4. In **Window B**, paste the Peer ID from Window A into the **Connect Remote Peer** input field.
5. Click **Video Call**, **Audio Call**, or **Send File** to observe real-time signaling, media stream routing, and direct file streaming.

---

## 📂 Repository Structure

```
loom-workplace/
├── index.html        # Single-file SPA (Semantic Layout, Embedded Modern Styles, Core JS Engine)
├── .gitattributes    # Language override & repository rules
└── README.md         # Project documentation

```

---

## 📄 License

Distributed under the **MIT License**. Free for commercial and private use.


