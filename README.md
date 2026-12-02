# 📹 VIGIA: CCTV AI Dashboard

A full-stack visitor tracking portal with AI-style analytics, persistent history and role-based access. It brings camera monitoring, visitor logs, charts and alerts together in one dashboard.

## 📸 Screenshots
(Screenshots coming soon)

## ✨ Features
- 🔐 Login and logout with JWT (the session stays after a page refresh)
- 📊 Dashboard with live stats and charts
- 📹 Live camera monitor (4 cameras)
- 🤖 Frame analysis with visitor detection
- 💾 Persistent SQLite database, so history survives restarts
- 🔔 Alerts for high occupancy
- 📋 Full visitor log history with filters
- 📈 Analytics with hourly and camera-level charts
- 👥 User management (admin only)

## 🛠️ Tech stack
| Part | Technology |
|---|---|
| Frontend | React 18, Vite, Recharts |
| Backend | Node.js, Express, SQLite (better-sqlite3) |
| Analytics service | Python, FastAPI, OpenCV |
| Authentication | JWT (8-hour sessions) |

## 🗂️ Project structure
```
cctv-ai-dashboard/
├── analytics_service/   # Python FastAPI + OpenCV
├── backend/             # Node.js + Express + SQLite
├── frontend/            # React + Vite
└── README.md
```

## ▶️ How to run
You need to run three parts, each in its own terminal.

**1. Clone the repository**
```bash
git clone https://github.com/sahananangadi-droid/cctv-ai-dashboard.git
cd cctv-ai-dashboard
```

**2. Analytics service (Python)**
```bash
cd analytics_service
pip install -r requirements.txt
python main.py
```
Runs on http://localhost:8001

**3. Backend (Node.js)**
```bash
cd backend
npm install
npm run dev
```
Runs on http://localhost:3001 and creates the SQLite database automatically.

**4. Frontend (React)**
```bash
cd frontend
npm install
npm run dev
```
Opens on http://localhost:5173

## 🔑 Demo login (local use only)
| Username | Password | Role |
|---|---|---|
| admin | admin123 | Admin |

These are demo credentials for running the project on your own computer. Change them before using the app anywhere else.

## ⚠️ Current status
Person detection in the analytics service is **simulated** (`simulate_person_detection()` in `analytics_service/main.py`). The rest of the app, including login, database, charts, alerts and logs, is working.

## 🔮 Future ideas
- Replace the simulated detection with a real model such as **YOLOv8** (`pip install ultralytics`) or OpenCV's HOG detector
- Connect real **RTSP camera streams** with `cv2.VideoCapture("rtsp://...")`
- Add screenshots and a short demo video
- Deploy a demo version

## 👩‍💻 Author
**Sahana N Angadi**, B.Tech CSE student at REVA University
GitHub: [@sahananangadi-droid](https://github.com/sahananangadi-droid)
