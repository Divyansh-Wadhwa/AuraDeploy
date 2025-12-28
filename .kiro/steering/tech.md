# A.U.R.A Tech Stack & Build System

## Architecture Overview

A.U.R.A follows a microservices architecture with 4 main components:

```
Frontend (React) ←→ Backend (Node.js) ←→ Perception (Python) ←→ Decision (Python)
     ↓                    ↓
  Vite Build         MongoDB Atlas
```

## Tech Stack

### Frontend (Client)
- **Framework**: React 18 + Vite
- **Styling**: Tailwind CSS with custom design system
- **State Management**: React Context (AuthContext, SessionContext)
- **Routing**: React Router DOM v6
- **Real-time**: Socket.IO Client
- **Charts**: Chart.js + react-chartjs-2
- **Icons**: Lucide React
- **HTTP Client**: Axios

### Backend (Server)
- **Runtime**: Node.js 18+ with ES modules
- **Framework**: Express.js
- **Database**: MongoDB Atlas with Mongoose ODM
- **Authentication**: JWT with bcryptjs
- **Real-time**: Socket.IO for WebRTC signaling
- **File Upload**: Multer
- **AI Services**: OpenAI API, Groq SDK, Google Generative AI, ElevenLabs TTS

### ML Services (Python)
- **Framework**: FastAPI + Uvicorn
- **ML Libraries**: scikit-learn, XGBoost, transformers, sentence-transformers
- **Audio Processing**: librosa, soundfile
- **Video Processing**: OpenCV, MediaPipe, FER
- **Text Processing**: NLTK, TextBlob
- **Data**: pandas, numpy, scipy

### Real-time Communication
- **WebRTC**: Peer-to-peer media streaming
- **Socket.IO**: Signaling server
- **MediaRecorder API**: Audio capture and chunking

## Common Commands

### Development Setup
```bash
# Install all dependencies
cd client && npm install
cd ../server && npm install
cd ../perception && python -m venv venv && source venv/bin/activate && pip install -r requirements.txt
cd ../ml-service && python -m venv venv && source venv/bin/activate && pip install -r requirements.txt
```

### Starting Services
```bash
# Start all services (macOS)
./start-all.sh

# Manual startup (4 terminals)
# Terminal 1: Perception Layer
cd perception && source venv/bin/activate && python -m uvicorn app.main:app --host 0.0.0.0 --port 5001

# Terminal 2: Decision Layer  
cd ml-service && source venv/bin/activate && python -m uvicorn app.main:app --host 0.0.0.0 --port 8000

# Terminal 3: Express Server
cd server && npm run dev

# Terminal 4: React Client
cd client && npm run dev
```

### Service Ports
- **React Client**: http://localhost:5173
- **Express Server**: http://localhost:5002 (or 5000)
- **Perception Layer**: http://localhost:5001
- **Decision Layer**: http://localhost:8000

### Build Commands
```bash
# Frontend production build
cd client && npm run build

# Frontend preview
cd client && npm run preview

# Linting
cd client && npm run lint
```

### Health Checks
```bash
curl http://localhost:5001/health  # Perception
curl http://localhost:8000/health  # Decision
curl http://localhost:5002/health  # Server
```

### Stopping Services
```bash
./stop-all.sh
# Or manually: Ctrl+C in each terminal
```

## Environment Configuration

### Required Environment Variables
- **MongoDB Atlas**: `MONGODB_URI`
- **JWT Secret**: `JWT_SECRET` (32+ characters)
- **OpenAI API**: `OPENAI_API_KEY`
- **Service URLs**: `ML_SERVICE_URL`, `PERCEPTION_SERVICE_URL`, `CLIENT_URL`

### Development Defaults
All services are pre-configured for local development with working defaults in `.env.example` files.