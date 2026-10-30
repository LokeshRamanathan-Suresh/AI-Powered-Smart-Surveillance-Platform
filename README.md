# Tiger Security — AI-Powered Smart Surveillance Platform

Tiger Security is a computer-vision surveillance prototype that combines face detection, face recognition, multi-person tracking, a live monitoring dashboard, and optional AI-assisted activity analysis.

The project is organized as three cooperating services:

- **Vue 3 + Vite** provides the monitoring dashboard.
- **Node.js + Express** exposes application APIs, manages enrolled face images, proxies video and detection data, and integrates with Google Gemini.
- **Python + OpenCV + DeepFace** captures camera frames, detects and recognizes faces, tracks detections across frames, and publishes the live stream and structured results.

> **Project status:** This repository contains an implemented software prototype. Live camera monitoring requires a compatible webcam, the Python service, and a configured face-image directory. Gemini analysis additionally requires a valid API key. Do not interpret screenshots or repository documentation as evidence of a deployed production surveillance service.

## Dashboard screenshots

The screenshots below show the project's existing Tiger Security interface, including the main monitoring dashboard and Gemini Activity Analysis view.

| Main dashboard | Gemini Activity Analysis |
|---|---|
| ![Tiger Security dashboard overview](screenshots/dashboard-overview.png) | ![Tiger Security Gemini Activity Analysis](screenshots/gemini-activity-analysis.png) |

**Screenshot note:** These captures show the dashboard in an offline state with no camera stream or detections active. They demonstrate the implemented interface and its layout, not a live surveillance session or successful real-time analysis.

## At a glance

| Area | Implementation |
|---|---|
| Frontend | Vue 3, Vite, Vue Router, Lucide Vue |
| Backend/API | Node.js, Express |
| Computer vision | Python, OpenCV |
| Face recognition | DeepFace, FaceNet512 embeddings |
| Face detection | OpenCV YuNet with SSD DNN fallback |
| Tracking | Custom spatial `FaceTracker` with greedy distance matching |
| Recognition stabilization | Rolling majority vote |
| AI-assisted analysis | Google Gemini API (optional) |
| Video transport | MJPEG over HTTP |

## Key capabilities

- **Face detection:** YuNet detector with an OpenCV SSD DNN fallback; the DNN path supports normal-scale and upscaled detection.
- **Face recognition:** FaceNet512 embeddings are generated for enrolled reference images and compared with live face embeddings using cosine distance.
- **Multi-face tracking:** A custom tracker associates detections between processed frames using center-point distance and a face-size-relative threshold.
- **Stable identity labels:** A rolling history and majority vote reduce label fluctuation across recognition results.
- **Unknown-person alerts:** A face must remain classified as unknown for a configured number of frames before it is surfaced as an unknown alert.
- **Live dashboard feed:** The Python service publishes an MJPEG stream and JSON detection state; Express forwards these to the Vue application.
- **Face-image management:** Express supports listing, uploading, and deleting enrolled face images.
- **Optional Gemini analysis:** For confirmed unknown tracks, the Python pipeline buffers face crops over a time window and sends sampled frames to the Gemini analyzer when configured.

## System architecture

```mermaid
flowchart TD
    CAM[Webcam / camera input] --> PY[Python computer-vision service]
    subgraph CV[Python · OpenCV + DeepFace]
      DET[YuNet detection]
      FALLBACK[SSD DNN fallback]
      TRACK[Spatial face tracker]
      EMB[FaceNet512 embedding comparison]
      VOTE[Rolling majority vote]
      UNKNOWN[Unknown-face confirmation]
      BUFFER[Time-window frame buffer]
    end
    PY --> DET
    DET --> TRACK --> EMB --> VOTE
    VOTE --> UNKNOWN
    UNKNOWN --> BUFFER
    BUFFER -->|Optional API request| GEM[Google Gemini API]
    PY -->|MJPEG + JSON on :5001| API[Node.js / Express on :8080]
    GEM --> PY
    API -->|REST + stream proxy| UI[Vue 3 dashboard]
    API --> FACE[(Local face-image directory)]
    UI -->|Face image CRUD| API
```

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for component responsibilities, data flow, and Mermaid diagrams.

## Repository layout

```text
.
├── docs/
│   ├── ARCHITECTURE.md
│   ├── TECHNICAL_DOCUMENTATION.md
│   └── MOVING_SIDEBAR_FEATURE.md
├── hackathon-frontend/
│   ├── public/
│   ├── src/
│   │   └── components/
│   ├── package.json
│   └── vite.config.js
└── video_processing/
    ├── camera_backend/
    │   ├── .env.example
    │   ├── package.json
    │   └── server.js
    ├── multiple_tracking.py
    ├── gemini_analyzer.py
    └── copilot_analyzer.py
```

Some runtime directories and model files are created or downloaded when the application runs and may be excluded from Git.

## Local setup

### Prerequisites

- Node.js **20.19+** or **22.12+** (as specified by the frontend package)
- npm
- Python 3.10+
- A webcam accessible to OpenCV for live capture
- A Google Gemini API key only if Gemini analysis is to be enabled

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd AI-Powered-Smart-Surveillance-Platform
```

Replace the placeholder with the repository URL shown on your GitHub page.

### 2. Configure the backend environment

The environment example is located in `video_processing/camera_backend/`.

```bash
cd video_processing/camera_backend
cp .env.example .env
```

Add your Gemini API key to `.env` if you want Gemini analysis. Keep `.env` private and never commit API keys.

The Express source reads `GEMINI_API_KEY` and optionally `GEMINI_MODEL`; its default model string is `gemini-2.0-flash`. The Python activity-analysis configuration is defined in the Python/Gemini modules, so verify that the same key and model settings are aligned there before enabling that feature.

### 3. Install Python dependencies

Create and activate a virtual environment, then install the Python packages required by the imports in `video_processing/multiple_tracking.py` and `video_processing/gemini_analyzer.py`.

```bash
cd ../../video_processing
python -m venv .venv
source .venv/bin/activate
```

Install the project's Python dependencies according to the imports and model requirements in the repository. A pinned `requirements.txt` is not currently documented here; do not assume that a generic package list guarantees compatibility across operating systems and TensorFlow/DeepFace versions.

### 4. Install frontend dependencies

Open a terminal at the repository root:

```bash
cd hackathon-frontend
npm install
```

The frontend's `dev` script starts Vite and concurrently runs `start-backend`. That backend script changes into `video_processing/camera_backend`, runs `npm install`, and starts `node server.js`.

### 5. Start the Python camera service

From `video_processing/`, with the Python environment active:

```bash
python multiple_tracking.py
```

The script attempts to open a webcam (indices 0, 1, and 2) and starts its threaded HTTP service on port **5001**. It also loads enrolled face images from the local `face_db` directory and may download detector model files if they are missing.

### 6. Start the dashboard and Express API

In another terminal:

```bash
cd hackathon-frontend
npm run dev
```

Open the Vite URL printed in the terminal (normally `http://localhost:5173`). The Express API listens on port **8080**.

For production, build the Vue application with `npm run build`; the Vite configuration outputs the build into `video_processing/camera_backend/dist/`. Start the Express server with `node server.js` from `video_processing/camera_backend/` to serve the built frontend.

## API overview

The Express service listens on port `8080`.

| Method | Route | Purpose |
|---|---|---|
| GET | `/data` | Proxies face-recognition state from Python |
| GET | `/health` | Proxies Python service health |
| GET | `/live` | Proxies the Python MJPEG stream |
| GET | `/snapshot` | Extracts one JPEG frame from the MJPEG stream |
| GET | `/face_db` | Lists enrolled images and returns data URLs |
| POST | `/face_db/upload` | Uploads image files under multipart field `images` |
| DELETE | `/face_db/:filename` | Deletes an enrolled image by filename |
| POST | `/gemini/analyze` | Requests Gemini analysis using a camera snapshot and subject context |
| GET | `/suspicious-activities` | Proxies suspicious-activity data from Python |
| GET | `/activity-summary/:faceId` | Proxies an activity summary for a face ID |

The Python service code inspected in this project exposes `/video_feed`, `/data`, `/health`, and `/face_crop`. The Express suspicious-activity routes are present, but their corresponding Python route handlers should be verified against the full current source before relying on them.

## Face-image directory

The Express backend stores uploaded face images in `video_processing/face_db/`. The Python engine reads JPG, JPEG, and PNG reference images from that directory when it initializes and computes reference embeddings.

Use images only when you have appropriate consent and legal authority. Face recognition is sensitive biometric processing; follow applicable privacy, security, retention, and consent requirements.

## Important implementation notes

- Detection runs on every third frame after the initial detection, while cached boxes are reused on intervening frames. The video loop is configured for a 30 FPS capture target; actual throughput depends on hardware and model inference.
- Face recognition is dispatched to worker threads through queues so the main frame loop can continue.
- The tracker uses greedy nearest-center matching with a size-relative distance threshold; it is not a learned multi-object tracking model.
- Identity matching uses a configured cosine-distance threshold. Recognition quality depends on enrollment image quality, lighting, pose, camera placement, and threshold tuning.
- Gemini analysis is optional and depends on API credentials, network access, and provider availability.

## Limitations and future work

This is a prototype, not a validated production security product. Potential next steps include:

- Add automated tests for API routes, tracking behavior, and recognition edge cases.
- Add a reproducible, pinned Python dependency file and documented model setup.
- Verify and complete the Python suspicious-activity API handlers.
- Add structured configuration for host, ports, camera index, and thresholds.
- Improve authentication, authorization, rate limiting, upload validation, and secure transport before deployment.
- Evaluate false-positive and false-negative rates using a representative, consented test set.
- Add explicit biometric data retention and deletion policies.
- Consider a persistent database if the project moves beyond local file-based enrollment.

## Responsible use

Face recognition and behavioral analysis can affect privacy and civil liberties. Use this project only in lawful, consent-aware settings. Do not treat an automated match or a model-generated activity description as proof of identity, intent, or wrongdoing. Human review is necessary, and performance must be evaluated before any consequential use.

## Author

**Lokesh Ramanathan Suresh**
Computer Science · Clemson University

---

*Tiger Security is presented as a software engineering and computer-vision prototype. Hardware availability, API credentials, dependency versions, and runtime configuration determine which live features can be exercised in a given environment.*
