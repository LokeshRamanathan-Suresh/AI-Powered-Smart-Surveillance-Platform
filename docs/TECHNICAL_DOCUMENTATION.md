# Tiger Security — Technical Documentation

## 1. Project purpose

Tiger Security explores a computer-vision pipeline for monitoring a camera feed, detecting faces, matching detected faces against an enrolled image collection, tracking faces between frames, and presenting the resulting state in a web dashboard. Optional Gemini integration analyzes sampled frames associated with confirmed unknown tracks.

## 2. Technology stack

- **Frontend:** Vue 3, Vite, Vue Router, `lucide-vue-next`, Auth0 Vue integration.
- **Backend:** Node.js, Express, Multer, dotenv.
- **Computer vision:** Python, OpenCV, NumPy.
- **Recognition:** DeepFace with FaceNet512 embeddings.
- **Optional AI analysis:** Google Gemini API through the project's Python analyzer and Express snapshot-analysis endpoint.

## 3. Detection pipeline

### 3.1 YuNet
The Python service attempts to load OpenCV's YuNet face detector. It updates detector input size to the current frame dimensions, sharpens the frame, filters detections by minimum face dimensions, clips boxes to frame boundaries, and applies non-maximum suppression.

### 3.2 SSD DNN fallback
If YuNet initialization fails, the service uses OpenCV's SSD face detector. The DNN path evaluates the sharpened frame at normal scale and at a configured upscaled scale, filters by confidence and minimum face size, then merges results using NMS.

### 3.3 Image preprocessing
The source includes:
- Gaussian/unsharp-mask-style sharpening.
- Face lighting normalization using HSV saturation adjustment and LAB CLAHE.
- Optional frame brightness adjustment.
- Face crop padding and upscaling for small crops.

## 4. Recognition

At startup, `precompute_db()` reads JPG/JPEG/PNG files from the local face-image directory and computes reference embeddings using DeepFace. The filename is used to derive the displayed identity label.

For a live face crop:
1. Reject empty or invalid crops.
2. Upscale small crops.
3. Normalize lighting.
4. Compute a FaceNet512 embedding through DeepFace.
5. Compare the live embedding with enrolled embeddings using cosine distance.
6. Return the closest enrolled identity if it is below the configured threshold; otherwise return `UNKNOWN`.

The configured threshold and recognition quality should be evaluated with a representative dataset. No accuracy percentage is claimed in this documentation.

## 5. Tracking and label stabilization

`FaceTracker.update()` associates current bounding boxes with prior tracks:
- Compute center points for current and previous boxes.
- Calculate Euclidean center-point distance.
- Use a matching threshold based on the maximum face dimension, with a minimum floor.
- Sort candidate matches by distance.
- Greedily assign each detection and track at most once.
- Create a new track ID for unmatched detections.

`apply_vote()` appends each raw recognition result to a bounded history and returns the most common label. This is a lightweight spatial association strategy, not a learned tracking model.

## 6. Frame processing and concurrency

- The camera capture is configured for 640×480 and 30 FPS.
- Heavy detection runs every third frame after initial detection; cached boxes are reused on intervening frames.
- Face-recognition jobs are submitted to a bounded task queue and processed by worker threads.
- Results are returned through a result queue and applied to active tracks.
- The camera reconnect logic attempts to reopen the camera after repeated read failures.

Actual FPS and latency depend on camera hardware, CPU/GPU availability, model initialization, and scene conditions. The configured target FPS is not a measured performance benchmark.

## 7. Unknown-face handling and Gemini

A track classified as `UNKNOWN` increments an unknown-frame counter. After the configured confirmation threshold, it is surfaced as unknown and an alert is emitted once for that appearance.

When activity analysis is enabled:
- Face crops are sampled approximately once per second.
- A configured time window is collected.
- Up to a configured number of frames are selected.
- The Python Gemini analyzer receives the sampled crops and track context.
- The result may include a suspicion flag, score, risk level, activities, reasoning, and timestamp.

This feature requires valid credentials and external API availability. Model output is probabilistic and must be reviewed by a person.

## 8. API reference

### Express API (port 8080)

| Method | Path | Description |
|---|---|---|
| GET | `/data` | Proxy Python face-recognition JSON |
| GET | `/health` | Proxy Python health JSON |
| GET | `/live` | Proxy MJPEG stream |
| GET | `/snapshot` | Extract a single JPEG frame |
| GET | `/face_db` | List enrolled image files with data URLs |
| POST | `/face_db/upload` | Upload up to 20 images using multipart field `images`; per-file limit 20 MB |
| DELETE | `/face_db/:filename` | Delete a face image |
| POST | `/gemini/analyze` | Analyze a camera snapshot with Gemini |
| GET | `/suspicious-activities` | Proxy suspicious activity data |
| GET | `/activity-summary/:faceId` | Proxy activity summary |

### Python API (port 5001)

The inspected Python HTTP handler implements:
- `GET /video_feed` — MJPEG stream.
- `GET /data` — current known/unknown detections, counts, alerts, timestamp.
- `GET /health` — service status, loaded identity count, Gemini-enabled flag, suspicious activity count.
- `GET /face_crop` — JPEG crop for supplied bounding-box query parameters.

The Python handler excerpt reviewed does not show `/suspicious-activities` or `/activity-summary/:faceId`; confirm the full current source before relying on these Express proxy routes.

## 9. Local execution

### Frontend and Express
From `hackathon-frontend/`:

```bash
npm install
npm run dev
```

The `dev` script uses `concurrently` to start:
- `npm run start-backend`, which changes into `video_processing/camera_backend/`, runs `npm install`, and executes `node server.js`.
- Vite, normally on port 5173.

### Python engine
From `video_processing/`, activate a Python environment with the dependencies required by the Python source, then run:

```bash
python multiple_tracking.py
```

The Python service starts on port 5001 and attempts camera indices 0, 1, and 2.

### Production frontend
From `hackathon-frontend/`:

```bash
npm run build
```

The configured Vite output directory is `video_processing/camera_backend/dist/`. Start Express from `video_processing/camera_backend/` using:

```bash
node server.js
```

## 10. Configuration and secrets

The Express source uses `dotenv` and reads:
- `GEMINI_API_KEY`
- `GEMINI_MODEL` (default: `gemini-2.0-flash`)

The checked-in example file is `video_processing/camera_backend/.env.example`. Review both Python and Node configuration before enabling Gemini to ensure that the expected environment variables are available to each process. Never commit `.env` or credentials.

## 11. Known limitations and engineering backlog

- No pinned Python dependency manifest was identified in the inspected repository listing; add one after validating versions on the target platform.
- Verify the Python handlers corresponding to the Express suspicious-activity proxy endpoints.
- Add automated tests for detection, recognition thresholds, track association, upload validation, and API error cases.
- Add endpoint authentication and authorization; face-image CRUD and camera endpoints are sensitive.
- Harden upload handling with content inspection, safe storage policy, duplicate handling, and access controls.
- Add explicit biometric data retention, consent, deletion, and audit policies.
- Evaluate false matches and missed detections on representative, consented data.
- Add measured performance benchmarks before making FPS or accuracy claims.

## 12. Responsible use

This project processes biometric data and may produce inaccurate matches or activity interpretations. Use only with appropriate consent and legal authority. A face match is not proof of identity, and an AI-generated activity assessment is not proof of intent or wrongdoing. Human review and rigorous evaluation are required before any consequential use.
