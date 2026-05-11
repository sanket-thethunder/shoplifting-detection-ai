Shoplifting Detection
Shoplifting Detection is a full-stack AI retail security platform for identifying suspicious shoplifting activity from uploaded videos and live camera streams. The project combines a Flask + Socket.IO backend, MongoDB persistence, AI-powered video analysis, alerts, analytics, and a Vite React dashboard.

This repository is intended to hold both applications in one project:

shoplifting-detection/
  falantir-backend/
  Falantir-frontend/
  README.md
Features
User authentication with JWT-based protected API routes
Role-aware React dashboard with private and public routing
Video upload analysis for shoplifting and suspicious behavior detection
Live store camera agent management and MJPEG stream viewing
Real-time Socket.IO events for agent updates and incident alerts
Incident history with acknowledgement and feedback
Analytics for daily and per-camera security activity
Email and SMS notification support through SMTP and Twilio
AI provider fallback chain using Gemini, MobileNetV3, and safe fallback logic
Deployment-ready backend configuration for Render
Deployment-ready frontend configuration for Vercel
Tech Stack
Backend

Python
Flask
Flask-CORS
Flask-SocketIO
Gunicorn + Eventlet
MongoDB with PyMongo
OpenCV
Gemini API
MobileNetV3 fallback model
Twilio and SMTP notifications
Frontend

React 18
Vite
Redux Toolkit
React Router
Tailwind CSS
Socket.IO Client
Recharts
Framer Motion
Lucide React
Project Structure
falantir-backend/
  app.py                         Main Flask and Socket.IO application
  api/
    auth_v2.py                   JWT helpers and auth middleware
    database_v2.py               MongoDB connection and collection helpers
    notifications.py             Email and SMS notification helpers
    routes/
      auth_routes_v2.py          Register, login, logout
      user_routes_v2.py          User APIs
      agent_routes.py            Camera agent and stream APIs
      detection_routes_v2.py     Video analysis, incidents, feedback, stats
    services/
      inference_pipeline.py      AI analysis entry point
      vision_provider.py         Provider fallback chain
      stream_service.py          Live stream processing
      gemini_service.py          Gemini vision integration
      motion_detector.py         Motion gating for stream analysis
    models/
      threat_classifier.py       MobileNetV3 threat classifier fallback
  training/                      Dataset and model training utilities
  requirements.txt
  requirements_render.txt
  render.yaml
  Procfile

Falantir-frontend/
  src/
    api/apiClient.js             Shared API request wrapper
    app/                         Redux store and slices
    components/                  UI, layout, and monitor components
    hooks/                       Auth, role, debounce, and Socket.IO hooks
    pages/
      landing/                   Public landing page
      auth/                      Login and register pages
      dashboard/                 Main dashboard
      monitor/                   Live camera monitor
      alerts/                    Incident alerts
      analytics/                 Charts and reporting
      workflow/                  Workflow builder
      users/                     User management
      profile/                   User profile
      settings/                  App settings
    routes/                      Public, private, and app route guards
  public/
  package.json
  vite.config.js
  tailwind.config.js
  vercel.json
Prerequisites
Python 3.10 or newer
Node.js 18 or newer
MongoDB local instance or MongoDB Atlas cluster
Gemini API key for AI vision analysis
Optional Twilio account for SMS alerts
Optional SMTP credentials for email alerts
Backend Setup
From the backend folder:

cd falantir-backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
On Windows PowerShell:

cd falantir-backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Create a .env file:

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
Run the backend:

python app.py
The API will run at:

http://localhost:8000
Health check:

GET http://localhost:8000/api/health
Frontend Setup
From the frontend folder:

cd Falantir-frontend
npm install
Create a .env file:

VITE_API_URL=http://localhost:8000/api
VITE_SOCKET_URL=http://localhost:8000
VITE_APP_NAME=Shoplifting Detection
VITE_APP_VERSION=2.1.0
Run the frontend:

npm run dev
The app will run at:

http://localhost:5173
Running The Full App Locally
Start MongoDB locally or connect to MongoDB Atlas.
Start the backend from falantir-backend.
Start the frontend from Falantir-frontend.
Open http://localhost:5173.
Register a user, log in, upload a retail surveillance video, or configure a live store camera agent.
Main API Routes
GET    /api/health

POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout

GET    /api/agents/
POST   /api/agents/
DELETE /api/agents/:agent_id
POST   /api/agents/:agent_id/start
POST   /api/agents/:agent_id/stop
GET    /api/agents/:agent_id/stream
GET    /api/agents/:agent_id/status

GET    /api/detection/models
POST   /api/detection/upload
GET    /api/detection/incidents
POST   /api/detection/incidents/:incident_id/acknowledge
POST   /api/detection/feedback
GET    /api/detection/stats
GET    /api/detection/analytics/daily
POST   /api/detection/alert/manual
Most application routes require an Authorization: Bearer <token> header after login.

Frontend Routes
/               Landing page
/login          Login
/register       Register
/dashboard      Dashboard
/monitor        Live monitor
/live-feed      Live monitor alias
/alerts         Alerts and incidents
/analytics      Analytics
/workflows      Workflow builder
/users          User management
/profile        Profile
/settings       Settings
Deployment
Backend on Render
The backend includes render.yaml and a Procfile.

Render start command:

gunicorn --worker-class eventlet -w 1 --bind 0.0.0.0:$PORT app:app
Set these environment variables in Render:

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
Set CORS_ORIGINS to the deployed frontend URL.

Frontend on Vercel
The frontend includes vercel.json.

Build command:

npm run build
Output directory:

dist
Set these environment variables in Vercel:

VITE_API_URL=https://your-backend-domain.com/api
VITE_SOCKET_URL=https://your-backend-domain.com
VITE_APP_NAME=Shoplifting Detection
VITE_APP_VERSION=2.1.0
Notes
Do not commit real .env files, API keys, tokens, database passwords, or email app passwords.
Vite environment variables are public in the browser bundle. Only use VITE_* values for non-secret frontend configuration.
Video analysis depends on valid AI provider configuration. Without Gemini or the fallback model, the backend can still start, but AI detection features may be limited.
Live camera streams require camera URIs accessible from the backend server.
