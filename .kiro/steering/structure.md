# A.U.R.A Project Structure & Organization

## Root Directory Layout

```
AURA/
├── client/                 # React frontend application
├── server/                 # Node.js Express backend
├── perception/             # Python FastAPI perception service
├── ml-service/             # Python FastAPI decision/scoring service
├── .kiro/                  # Kiro IDE configuration and steering
├── start-all.sh           # macOS startup script
├── stop-all.sh            # Service shutdown script
├── MANUAL_STARTUP.md      # Manual startup instructions
└── package.json           # Root dependencies (AI libraries)
```

## Frontend Structure (client/)

```
client/
├── src/
│   ├── components/        # Reusable UI components
│   │   ├── Chat/         # Chat interface components
│   │   ├── common/       # Shared components (Button, Modal, Loader)
│   │   ├── Feedback/     # Score display and improvement tips
│   │   ├── Session/      # Interview session UI
│   │   └── Video/        # WebRTC video call components
│   ├── context/          # React Context providers
│   │   ├── AuthContext.jsx
│   │   └── SessionContext.jsx
│   ├── hooks/            # Custom React hooks
│   │   ├── useAudioPlayer.js
│   │   ├── useMediaRecorder.js
│   │   ├── useSession.js
│   │   └── useSocket.js
│   ├── pages/            # Route components
│   │   ├── Dashboard.jsx
│   │   ├── InterviewSession.jsx
│   │   ├── Landing.jsx
│   │   ├── Login.jsx
│   │   └── SessionSetup.jsx
│   ├── services/         # External service integrations
│   │   ├── api.js        # HTTP API client
│   │   ├── socket.js     # Socket.IO client
│   │   └── webrtc.js     # WebRTC utilities
│   ├── utils/            # Utility functions
│   │   ├── constants.js  # App constants
│   │   └── formatters.js # Data formatting
│   ├── App.jsx           # Main app component with routing
│   ├── main.jsx          # React entry point
│   └── index.css         # Global styles + Tailwind
├── public/               # Static assets
├── index.html            # HTML template
├── vite.config.js        # Vite configuration
└── tailwind.config.js    # Tailwind CSS configuration
```

## Backend Structure (server/)

```
server/
├── src/
│   ├── config/           # Configuration files
│   │   ├── db.js         # MongoDB connection
│   │   └── env.js        # Environment variables
│   ├── controllers/      # Route handlers
│   │   ├── auth.controller.js
│   │   ├── feedback.controller.js
│   │   └── session.controller.js
│   ├── middleware/       # Express middleware
│   │   ├── auth.middleware.js
│   │   └── error.middleware.js
│   ├── models/           # Mongoose schemas
│   │   ├── Session.model.js
│   │   └── User.model.js
│   ├── routes/           # API route definitions
│   ├── services/         # External service integrations
│   │   ├── elevenlabs.service.js  # TTS service
│   │   ├── llm.service.js         # AI interviewer
│   │   ├── ml.service.js          # ML scoring service
│   │   └── whisper.service.js     # Speech-to-text
│   ├── sockets/          # Socket.IO handlers
│   │   ├── index.js
│   │   └── interview.socket.js
│   ├── utils/            # Utility functions
│   │   └── logger.js
│   ├── app.js            # Express app configuration
│   └── server.js         # Server entry point
└── uploads/              # File upload storage (runtime)
    ├── audio/            # Audio chunks by session
    ├── temp/             # Temporary files
    └── tts/              # Generated TTS audio
```

## Perception Service Structure (perception/)

```
perception/
├── app/
│   ├── perception/       # Core analysis modules
│   │   ├── text_perception.py    # Text feature extraction
│   │   ├── audio_perception.py   # Audio analysis
│   │   ├── video_perception.py   # Video/facial analysis
│   │   ├── semantic_depth.py     # LLM semantic analysis
│   │   └── lexicons/             # Word lists for analysis
│   ├── models/           # ML model loading
│   │   └── loader.py
│   ├── routes/           # FastAPI route handlers
│   ├── utils/            # Utility functions
│   │   └── normalization.py
│   ├── config.py         # Configuration settings
│   ├── main.py           # FastAPI application
│   └── schemas.py        # Pydantic models
├── requirements.txt      # Python dependencies
└── run.py               # Development server
```

## ML Service Structure (ml-service/)

```
ml-service/
├── app/
│   ├── api/              # API endpoints
│   │   └── routes.py
│   ├── decision/         # Scoring logic
│   │   ├── feature_contract.py   # Feature schema
│   │   ├── feature_schema.py     # Data contracts
│   │   └── scoring.py            # ML inference
│   ├── models/           # Trained ML models
│   │   ├── *.pkl         # XGBoost models
│   │   └── *.json        # Model metadata
│   ├── utils/            # Utility functions
│   └── main.py           # FastAPI application
├── training/             # Model training scripts
│   ├── prepare_dataset.py
│   ├── train_model.py
│   └── validate_models.py
├── data/                 # Training datasets
└── docs/                 # Documentation
```

## Key Conventions

### File Naming
- **React Components**: PascalCase (e.g., `SessionHeader.jsx`)
- **Hooks**: camelCase with `use` prefix (e.g., `useSession.js`)
- **Services**: camelCase with `.service.js` suffix
- **Models**: PascalCase with `.model.js` suffix
- **Python modules**: snake_case (e.g., `text_perception.py`)

### Import Patterns
- **Frontend**: Use absolute imports with `@/` alias for src
- **Backend**: ES modules with `.js` extensions
- **Python**: Relative imports within packages

### Component Organization
- **Pages**: Top-level route components in `pages/`
- **Components**: Organized by feature domain in `components/`
- **Common**: Shared/reusable components in `components/common/`

### Service Communication
- **Frontend ↔ Backend**: HTTP REST + Socket.IO
- **Backend ↔ ML Services**: HTTP REST APIs
- **Real-time**: Socket.IO for WebRTC signaling only

### Data Flow
```
User Input → Frontend → Backend → Perception → Decision → Backend → Frontend
```

### Environment Files
- All services have `.env.example` templates
- Development defaults work out-of-the-box
- Production requires MongoDB Atlas and API keys