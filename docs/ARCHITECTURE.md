# Tiger Security — System Architecture

## 1. Overview

Tiger Security is a local, three-tier application:

1. **Presentation:** Vue 3 dashboard served by Vite during development and by Express after a production build.
2. **Application/API:** Node.js and Express expose REST endpoints, manage enrolled face-image files, proxy the Python stream and JSON state, and call Google Gemini for a separate snapshot-analysis request.
3. **Computer vision:** Python captures webcam frames, detects faces, tracks them across frames, computes FaceNet512 embeddings, classifies known/unknown identities, and publishes MJPEG and JSON responses.

## 2. Component diagram

```mermaid
flowchart TB
    C[Webcam] --> P[Python process · multiple_tracking.py]
    subgraph PY[Python computer-vision service · port 5001]
      D[YuNet face detector]
      S[OpenCV SSD DNN fallback]
      T[FaceTracker]
      R[DeepFace / FaceNet512]
      H[Rolling vote history]
      U[Unknown confirmation + alert state]
      B[Unknown-face frame buffer]
      HTTP[Threaded HTTP API]
    end
    P --> D
    P --> S
    D --> T
    S --> T
    T --> R
    R --> H --> U --> B
    U --> HTTP
    B -->|Optional multi-frame request| G[Google Gemini API]
    G --> B
    HTTP -->|MJPEG + JSON| E[Express · port 8080]
    E --> F[(video_processing/face_db)]
    E -->|REST / stream| V[Vue 3 dashboard · port 5173 in dev]
```

## 3. Runtime responsibilities

### Vue dashboard
- Displays camera stream, recognition state, counts, alerts, and face database management UI.
- Uses the Express API as its application-facing endpoint.
- In development, Vite runs on port 5173.
- In production, Vite build output is written to `video_processing/camera_backend/dist/` and served by Express.

### Express backend
- Listens on port 8080.
- Proxies `/data`, `/health`, `/live`, `/suspicious-activities`, and `/activity-summary/:faceId` to Python.
- Serves the production frontend from `dist/`.
- Implements face-image list, upload, and delete routes using the local `face_db` directory.
- Implements `/snapshot` by extracting a JPEG from the Python MJPEG stream.
- Implements `/gemini/analyze` by sending a snapshot and subject/coordinate context to Google Gemini.
- Adds CORS headers for the Vite development server.

### Python computer-vision service
- Opens a local camera through OpenCV, trying camera indices 0, 1, and 2.
- Targets 640×480 capture at 30 FPS.
- Runs YuNet when available and falls back to OpenCV SSD DNN.
- Uses image sharpening, optional brightness adjustment, and face-lighting normalization.
- Runs detection on every third frame and reuses cached boxes between detection frames.
- Uses a custom spatial tracker to maintain per-face IDs.
- Sends face crops to worker threads for DeepFace recognition.
- Uses FaceNet512 embeddings and cosine distance against precomputed enrolled-face embeddings.
- Stabilizes labels through a rolling majority vote.
- Publishes annotated MJPEG frames and JSON detection state through a threaded HTTP server on port 5001.

## 4. Main data flow

```mermaid
sequenceDiagram
    participant Cam as Camera
    participant Py as Python CV service
    participant Tr as FaceTracker
    participant DF as DeepFace / FaceNet512
    participant Ex as Express
    participant UI as Vue dashboard

    Cam->>Py: Video frames
    Py->>Py: Detect faces (every third frame; cached boxes otherwise)
    Py->>Tr: Current face bounding boxes
    Tr-->>Py: Persistent track IDs
    Py->>DF: Face crops via worker queue
    DF-->>Py: Recognized name or UNKNOWN
    Py->>Py: Rolling vote + unknown confirmation
    Py-->>Ex: MJPEG stream and JSON state (:5001)
    UI->>Ex: GET /live and GET /data (:8080)
    Ex-->>UI: Stream and JSON response
```

## 5. Optional Gemini activity-analysis flow

```mermaid
flowchart TD
    A[Track classified as UNKNOWN] --> B{Unknown confirmed for configured frames?}
    B -- No --> A
    B -- Yes --> C[Sample face crops about once per second]
    C --> D[Collect configured time window]
    D --> E[Select up to configured sample-frame count]
    E --> F[Gemini video-chunk analyzer]
    F --> G{Analysis marks activity suspicious?}
    G -- Yes --> H[Append score, risk level, activities, reasoning, timestamp]
    G -- No --> I[Log non-suspicious result]
```

This is optional and requires a configured Gemini API key and a functioning Python analyzer. A model-generated description or risk score is not ground truth and must not be treated as proof of identity or wrongdoing.

## 6. Ports and endpoints

| Service | Port | Important routes |
|---|---:|---|
| Vite development server | 5173 | Vue application |
| Express | 8080 | `/data`, `/health`, `/live`, `/snapshot`, `/face_db`, `/gemini/analyze` |
| Python | 5001 | `/video_feed`, `/data`, `/health`, `/face_crop` |

Express additionally defines `/suspicious-activities` and `/activity-summary/:faceId` proxy routes. The Python source excerpt reviewed for this document does not establish that matching Python handlers are present; verify those routes in the complete current file before describing them as operational end-to-end.

## 7. Storage

- Enrolled face images are stored as local image files under `video_processing/face_db/`.
- Python computes reference embeddings at startup and stores them in process memory (`REFERENCE_DATA`).
- The reviewed implementation does not establish a persistent relational database. Do not describe the current system as database-backed unless another committed component provides that capability.

## 8. Deployment boundary

The documented architecture is a local prototype. It depends on a locally accessible camera, Python model/runtime dependencies, Node.js, and optional Gemini credentials. Before network or production deployment, add authentication and authorization for all sensitive endpoints, secure transport, input validation, rate limiting, secrets management, audit logging, biometric retention controls, and performance/accuracy evaluation.
