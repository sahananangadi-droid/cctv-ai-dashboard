# 📹 VIGIA: CCTV AI Dashboard

A full-stack visitor tracking portal with AI-style analytics, persistent history and role-based access. It brings camera monitoring, visitor logs, charts and alerts together in one dashboard.

## 📸 Screenshots
![VIGIA CCTV AI Dashboard](cctv.png)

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
| Analytics service | Python, FastAPI, Uvicorn, OpenCV |
| Authentication | JWT (8-hour sessions) |

## 🗂️ Project structure
```
cctv-ai-dashboard/
├── analytics_service/   # Python FastAPI + OpenCV   (port 8001)
├── backend/             # Node.js + Express + SQLite (port 3001)
├── frontend/            # React + Vite               (port 5173)
├── cctv.png             # Dashboard screenshot
└── README.md
```

## 📋 Prerequisites
Install these first:
- [Python 3.10+](https://www.python.org/downloads/) (on Windows, tick **"Add Python to PATH"** during install)
- [Node.js 18+](https://nodejs.org/) (includes npm)
- [Git](https://git-scm.com/)

Check they work:
```bash
python --version
node --version
npm --version
```

## ▶️ How to run
The app has three parts. Run **each in its own terminal window** and keep all three open. Start them in this order: analytics, backend, frontend.

### 1. Clone the repository (first time only)
```bash
git clone https://github.com/sahananangadi-droid/cctv-ai-dashboard.git
cd cctv-ai-dashboard
```
If you see `destination path already exists`, the project is already downloaded. Just `cd` into it.

### 2. Terminal 1: Analytics service (Python)
```bash
cd analytics_service
python -m pip install -r requirements.txt
python -m uvicorn main:app --host 0.0.0.0 --port 8001 --reload
```
Wait for `Application startup complete`. Check it at http://localhost:8001/docs

> The root address `http://localhost:8001` shows "Not Found". That is normal for an API. Use `/docs`.

### 3. Terminal 2: Backend (Node.js)
Open a **new** terminal, go to the project folder, then:
```bash
cd backend
npm install
npm run dev
```
Runs on http://localhost:3001 and creates the SQLite database automatically.

### 4. Terminal 3: Frontend (React)
Open another **new** terminal, go to the project folder, then:
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:5173 in your browser.

> `backend`, `frontend` and `analytics_service` are **separate folders** inside `cctv-ai-dashboard`. Always `cd` into the project root first, then into the folder you need.

To stop a service, press `Ctrl + C` in its terminal.

## 🔑 Demo login (local use only)
| Username | Password | Role |
|---|---|---|
| admin | admin123 | Admin |

These are demo credentials for running the project on your own computer. Change them before using the app anywhere else.

## 🧰 Troubleshooting
| Problem | Fix |
|---|---|
| `pip is not recognized` (Windows) | Use `python -m pip install -r requirements.txt`, or `py -m pip ...` |
| `You must pass the application as an import string` | Don't run `python main.py`. Use `python -m uvicorn main:app --host 0.0.0.0 --port 8001 --reload` |
| `localhost refused to connect` | That service isn't running. Start it and keep its terminal open |
| `Could not read package.json` / `Cannot find path ...\backend` | You are in the wrong folder. `cd` to the project root first, then into `backend` or `frontend` |
| `better-sqlite3` fails to install (Windows) | Install the [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) ("Desktop development with C++"), then run `npm install` again |
| Port already in use | Close the other program using that port, or restart your terminal |
| Login or charts don't load | Make sure all three terminals are running |

## ⚠️ Current status
Person detection in the analytics service is **simulated** (`simulate_person_detection()` in `analytics_service/main.py`). The rest of the app, including login, database, charts, alerts and logs, is working.

## 🔮 Future ideas
- Replace the simulated detection with a real model such as **YOLOv8** (`pip install ultralytics`) or OpenCV's HOG detector
- Connect real **RTSP camera streams** with `cv2.VideoCapture("rtsp://...")`
- Add more screenshots and a short demo video
- Deploy a demo version

## 👩‍💻 Author
**Sahana N Angadi**, B.Tech CSE student at REVA University
GitHub: [@sahananangadi-droid](https://github.com/sahananangadi-droid)
