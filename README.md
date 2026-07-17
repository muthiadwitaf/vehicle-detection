# 🚗 Vehicle Detection Dashboard 2.0

A real-time vehicle detection and tracking dashboard using **YOLOv10**, **FastAPI**, and **Vue.js 3**.

<img width="1900" height="1099" alt="image" src="https://github.com/user-attachments/assets/b1175afc-ddbd-4787-8504-20858cece3a5" />

<img width="1901" height="893" alt="image" src="https://github.com/user-attachments/assets/6fd63d0c-b6f7-48d7-acc4-955dd68ed4fa" />



## 🚀 Features

- **🌐 Modern Web UI**: Reactive dashboard built with Vue.js 3 and Vite, styled with a flat, blue-toned design system (no glassmorphism/gradients).
- **⚡ High-Performance Backend**: FastAPI + WebSocket engine streaming annotated frames in real time.
- **🏎️ YOLOv10 Detection**: Vehicle detection with adjustable precision (Low, Med, High) and confidence/frame-skip controls.
- **📍 Multi-Object Tracking**: Per-vehicle tracking with direction and speed estimation (`tracker.py`).
- **🛰️ RTSP Camera Presets**: Quick-select saved CCTV cameras (`camera_presets.json`) or enter a manual RTSP URL.
- **📊 Live Analytics**: Vehicle composition (pie chart) and traffic intensity (timeline) charts, updated over WebSocket.
- **🗄️ Database Integration**: PostgreSQL persistence for vehicle counts per camera.
- **🖥️ Expandable Video View**: Fullscreen live-feed mode with FPS/latency/inference overlay.
- **🌓 Light/Dark Theme**: Toggle with persisted preference; sidebar stays a fixed dark-navy rail in both modes.

## 🏗️ Project Structure

```
backend/
  main.py                # FastAPI app, lifespan, REST + WebSocket routes
  core/config.py          # Centralized settings (inference, FPS, encoding, DB)
  services/engine.py       # Detection engine (frame loop, broadcast state)
  services/websocket.py    # WebSocket connection manager
  detection.py             # YOLOv10 inference wrapper
  tracker.py               # Multi-object tracking, speed/direction
  classifier.py            # Vehicle class refinement
  stream_manager.py        # RTSP/video/webcam source handling
  database.py              # PostgreSQL persistence (psycopg2)
  camera_presets.json       # Saved CCTV camera list

frontend/
  src/App.vue               # Layout + stat cards wiring
  src/components/           # DashboardHeader, Sidebar, StatCard, VideoFeed, PieChart, TimelineChart
  src/composables/
    useDetection.js         # WebSocket client, frame buffering, API calls
    useTheme.js              # Light/dark theme with localStorage persistence
  src/style.css              # Design system (CSS variables, blues + categorical accents)
```

## 🛠️ Requirements

- **Python**: 3.9+
- **Node.js**: 18+ (for frontend development)
- **PostgreSQL**: Local or remote instance
- **GPU (Optional)**: CUDA recommended for High Precision mode, otherwise runs on CPU.

## 📦 Installation

### 1. Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
cp .env.example .env      # Update with your PostgreSQL credentials
```

### 2. Frontend Setup
```bash
cd frontend
npm install
```

## 🚦 Usage

### Running Locally

1. **Start the Backend**:
   ```bash
   cd backend
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

2. **Start the Frontend**:
   ```bash
   cd frontend
   npm run dev
   ```

3. Open **http://localhost:5173** in your browser.

## 🛠️ Tech Stack

- **Detection**: YOLOv10 (via Ultralytics)
- **Backend**: FastAPI / WebSocket / OpenCV
- **Frontend**: Vue.js 3 (Composition API + composables) / Chart.js (via vue-chartjs)
- **Database**: PostgreSQL / Psycopg2
- **Styling**: Vanilla CSS — flat design system, blue-toned chrome with a validated categorical accent palette for vehicle data (see `frontend/src/style.css`)

## 🎨 Design System

The UI intentionally avoids common "AI-generated dashboard" patterns — no glassmorphism/blur, no gradient text, no rainbow accent colors, minimal emoji-as-icons. Instead:

- **Chrome** (header, sidebar, buttons, badges) stays in a fixed 5-step blue palette (`--blue-950` → `--blue-50`), with white reserved as the sole "signal/live" accent.
- **Vehicle-category data** (stat card chips, pie chart) uses 4 additional hues — blue, amber, teal, violet — chosen and validated for CVD-safety and contrast so the dashboard reads as intentional variety rather than a monochrome slab or a clashing rainbow.
- The sidebar is a fixed dark-navy rail regardless of light/dark mode, similar to product tools like Linear or Vercel's dashboard.

## 📜 License

MIT License
