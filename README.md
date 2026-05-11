# Shoplifting Detection

An AI-powered retail security system for detecting suspicious shoplifting behavior from uploaded surveillance videos and live camera feeds.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Backend-000000?style=for-the-badge&logo=flask&logoColor=white)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-Build-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

## Overview

Shoplifting Detection is a full-stack computer vision application designed for retail security monitoring. It lets users upload store surveillance videos, connect live camera agents, analyze suspicious activity, track incidents, and receive alerts from a modern web dashboard.

The system combines a Flask + Socket.IO backend, MongoDB persistence, AI-assisted video analysis, real-time alerts, analytics, and a Vite React frontend.

```text
shoplifting-detection/
  falantir-backend/      Python Flask API, AI pipeline, MongoDB, Socket.IO
  Falantir-frontend/     React dashboard, live monitor, alerts, analytics
  README.md              Combined project documentation
```

## What It Does

- Detects suspicious shoplifting behavior from uploaded videos
- Supports live retail camera monitoring through camera agents
- Streams live frames to the dashboard with MJPEG
- Sends real-time updates with Socket.IO
- Stores incidents, users, agents, analytics, and feedback in MongoDB
- Provides login/register authentication with protected API routes
- Shows incident history, acknowledgement status, and detection confidence
- Includes analytics for daily and per-camera security activity
- Supports email and SMS alerting with SMTP and Twilio
- Uses an AI provider fallback chain with Gemini, MobileNetV3, and safe fallback logic

## Tech Stack

| Layer | Tools |
| --- | --- |
| Frontend | React 18, Vite, Redux Toolkit, React Router, Tailwind CSS |
| UI & Charts | Lucide React, Framer Motion, Recharts, React Hot Toast |
| Backend | Python, Flask, Flask-CORS, Flask-SocketIO |
| AI / Vision | OpenCV, Gemini API, MobileNetV3 fallback model |
| Database | MongoDB, PyMongo |
| Realtime | Socket.IO |
| Notifications | SMTP email, Twilio SMS |
| Deployment | Render backend, Vercel frontend |

## Key Screens

- Landing page
- Authentication pages
- Security dashboard
- Live camera monitor
- Incident alerts
- Analytics dashboard
- Workflow builder
- User management
- Profile and settings

## Project Structure

```text
falantir-backend/
  app.py
  api/
    auth_v2.py
    database_v2.py
    notifications.py
    routes/
      auth_routes_v2.py
      user_routes_v2.py
      agent_routes.py
      detection_routes_v2.py
    services/
      inference_pipeline.py
      vision_provider.py
      stream_service.py
      gemini_service.py
      motion_detector.py
    models/
      threat_classifier.py
  training/
  requirements.txt
  requirements_render.txt
  render.yaml
  Procfile

Falantir-frontend/
  src/
    api/
    app/
    components/
    hooks/
    pages/
    routes/
    utils/
  public/
  package.json
  vite.config.js
  tailwind.config.js
  vercel.json
```

## Prerequisites

Before running the project, install:

- Python 3.10 or newer
- Node.js 18 or newer
- MongoDB locally or MongoDB Atlas
- Gemini API key for AI vision analysis

Optional services:

- Twilio account for SMS alerts
- SMTP email credentials for email alerts

## Backend Setup

Open a terminal in the backend folder:

```bash
cd falantir-backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

For Windows PowerShell:

```powershell
cd falantir-backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Create a `.env` file inside `falantir-backend`:

```env
FLASK_SECRET_KEY=change-this-secret
FLASK_DEBUG=true
CORS_ORIGINS=http://localhost:5173

MONGO_URI=mongodb://localhost:27017/

GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-2.5-flash

MODEL_PATH=models/threat_classifier.pt
VISION_PROVIDER_CHAIN=gemini,mobilenet,safe
SMART_CASCADE=false

MAX_CAMERAS=5
FRAME_SKIP=3
THREAT_THRESHOLD=0.6
MOTION_THRESHOLD=0.015
MOTION_COOLDOWN_FRAMES=15
ALERT_COOLDOWN_S=300

SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@example.com
SMTP_PASS=your_email_app_password
FROM_EMAIL=your_email@example.com

TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE_NUMBER=your_twilio_number
```

Start the backend:

```bash
python app.py
```

Backend URL:

```text
http://localhost:8000
```

Health check:

```text
GET http://localhost:8000/api/health
```

## Frontend Setup

Open a second terminal in the frontend folder:

```bash
cd Falantir-frontend
npm install
```

Create a `.env` file inside `Falantir-frontend`:

```env
VITE_API_URL=http://localhost:8000/api
VITE_SOCKET_URL=http://localhost:8000
VITE_APP_NAME=Shoplifting Detection
VITE_APP_VERSION=2.1.0
```

Start the frontend:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

## Local Workflow

1. Start MongoDB locally or connect to MongoDB Atlas.
2. Start the backend from `falantir-backend`.
3. Start the frontend from `Falantir-frontend`.
4. Open `http://localhost:5173`.
5. Register a user and log in.
6. Upload a retail surveillance video or configure a live store camera.
7. Review detections, alerts, incidents, and analytics from the dashboard.

## API Reference

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Backend health check |
| POST | `/api/auth/register` | Create a new user account |
| POST | `/api/auth/login` | Log in and receive an auth token |
| POST | `/api/auth/logout` | Log out |
| GET | `/api/agents/` | List camera agents |
| POST | `/api/agents/` | Create a camera agent |
| DELETE | `/api/agents/:agent_id` | Delete a camera agent |
| POST | `/api/agents/:agent_id/start` | Start live stream processing |
| POST | `/api/agents/:agent_id/stop` | Stop live stream processing |
| GET | `/api/agents/:agent_id/stream` | View MJPEG stream |
| GET | `/api/agents/:agent_id/status` | Get camera agent status |
| GET | `/api/detection/models` | Get AI model/provider status |
| POST | `/api/detection/upload` | Upload and analyze a video |
| GET | `/api/detection/incidents` | List detected incidents |
| POST | `/api/detection/incidents/:incident_id/acknowledge` | Mark an incident as acknowledged |
| POST | `/api/detection/feedback` | Submit detection feedback |
| GET | `/api/detection/stats` | Get detection statistics |
| GET | `/api/detection/analytics/daily` | Get daily analytics |
| POST | `/api/detection/alert/manual` | Send a manual alert |

Most application routes require:

```text
Authorization: Bearer <token>
```

## Frontend Routes

| Route | Page |
| --- | --- |
| `/` | Landing page |
| `/login` | Login |
| `/register` | Register |
| `/dashboard` | Dashboard |
| `/monitor` | Live monitor |
| `/live-feed` | Live monitor alias |
| `/alerts` | Alerts and incidents |
| `/analytics` | Analytics |
| `/workflows` | Workflow builder |
| `/users` | User management |
| `/profile` | Profile |
| `/settings` | Settings |

## Deployment

### Backend on Render

The backend includes `render.yaml` and a `Procfile`.

Start command:

```bash
gunicorn --worker-class eventlet -w 1 --bind 0.0.0.0:$PORT app:app
```

Required Render environment variables:

```text
MONGO_URI
FLASK_SECRET_KEY
CORS_ORIGINS
GEMINI_API_KEY
TWILIO_ACCOUNT_SID
TWILIO_AUTH_TOKEN
TWILIO_PHONE_NUMBER
SMTP_USER
SMTP_PASS
FROM_EMAIL
```

Set `CORS_ORIGINS` to your deployed frontend URL.

### Frontend on Vercel

Build command:

```bash
npm run build
```

Output directory:

```text
dist
```

Required Vercel environment variables:

```text
VITE_API_URL=https://your-backend-domain.com/api
VITE_SOCKET_URL=https://your-backend-domain.com
VITE_APP_NAME=Shoplifting Detection
VITE_APP_VERSION=2.1.0
```

## Security Notes

- Never commit real `.env` files.
- Never expose API keys, database passwords, SMTP passwords, or Twilio tokens.
- Vite variables are public in the browser bundle, so only use `VITE_*` for non-secret frontend configuration.
- Live camera URLs must be reachable by the backend server.
- AI detection quality depends on the Gemini API key and fallback model availability.

## Repository Links

- Backend: [falantir-backend](https://github.com/vivekkk004/falantir-backend)
- Frontend: [Falantir-frontend](https://github.com/vivekkk004/Falantir-frontend)

## License

Add a license before publishing this project publicly.
