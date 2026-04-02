# Polaris

> AI-powered, real-time, hyperlocal cloudburst early warning and decision system.

<a href="https://ibb.co/6JLVfgq9"><img src="https://i.ibb.co/1Jjhw84y/Polaris-Logo-Dark.png" alt="Polaris-Logo-Dark" border="0"></a>

[![Repository](https://img.shields.io/badge/Repository-Polaris-181717?style=flat-square&logo=github)](https://github.com/HarshBavaskar/Polaris)
[![Latest Tag](https://img.shields.io/badge/Latest-v0.9.A-blue?style=flat-square)](https://github.com/HarshBavaskar/Polaris/releases/tag/v0.9.A)
[![License](https://img.shields.io/badge/License-Apache%202.0-green?style=flat-square)](https://github.com/HarshBavaskar/Polaris/blob/main/LICENSE)
[![Backend](https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square)](https://fastapi.tiangolo.com/)
[![Frontend](https://img.shields.io/badge/Frontend-Flutter-02569B?style=flat-square)](https://flutter.dev/)
[![ML](https://img.shields.io/badge/ML-PyTorch-EE4C2C?style=flat-square)](https://pytorch.org/)

Polaris is a research-oriented early warning platform built to detect cloudburst-like risk using **computer vision**, **temporal inference**, **rule-based safety logic**, and **human authority control**. It combines a FastAPI backend, PyTorch models, MongoDB storage, Firebase Cloud Messaging, and two Flutter apps for authorities and citizens.

---

## Table of Contents

- [Overview](#overview)
- [Why Polaris Exists](#why-polaris-exists)
- [Core Capabilities](#core-capabilities)
- [System Architecture](#system-architecture)
- [Repository Structure](#repository-structure)
- [Technology Stack](#technology-stack)
- [Configuration](#configuration)
- [Getting Started](#getting-started)
- [API Reference](#api-reference)
- [Operational Flows](#operational-flows)
- [ML Lifecycle](#ml-lifecycle)
- [Frontend Applications](#frontend-applications)
- [Release History](#release-history)
- [Roadmap](#roadmap)
- [Team](#team)
- [License and Disclaimer](#license-and-disclaimer)

---

## Overview

Polaris is designed for **rapid, local decision support** during severe rainfall and flood-risk scenarios. Instead of relying on a single signal, it combines:

- camera image analysis
- classical image features
- temporal escalation detection
- citizen-submitted reports
- authority feedback and manual override
- automated alert delivery

The system is built with a **safety-first** mindset: automated intelligence helps surface risk early, but final operational control can still be taken by human authorities when needed.

---

## Why Polaris Exists

Cloudburst-style events can escalate quickly and cause flash flooding with very little time for response. Traditional weather systems are useful, but they are often not optimized for **hyperlocal** and **minute-by-minute** operational decisions.

Polaris aims to help bridge that gap by providing:

- faster signal fusion from local observations
- explainable risk escalation through combined scoring
- direct citizen-to-authority feedback loops
- push notification workflows for alerting and response
- manual override paths for safety-critical control

---

## Core Capabilities

### Detection and Decision Intelligence

- Image feature extraction from uploaded camera frames
- Rule-based risk scoring and spike detection
- CNN-based visual inference
- Temporal sequence inference with LSTM-based processing
- Ensemble scoring with feedback-aware biasing
- Confidence, ETA, and alert severity estimation

### Human-in-the-Loop Safety Controls

- Authority override with active state and history
- Citizen flood image submission
- Citizen water-level reporting
- Authority review of pending citizen reports
- Authority feedback pipeline for model improvement

### Emergency Operations Support

- Help request intake from the citizen app
- Rescue team snapshot, assignment, and nearby-team notification flows
- Safe zone management, including manual safe zones
- Dashboard map overlays for live risk and incidents
- FCM-based alert dispatch with deduplication and retry controls

---

## System Architecture

```text
Camera / Citizen Inputs
        |
        v
Image Upload + Feature Extraction
(brightness, entropy, edge density, etc.)
        |
        v
Rule-Based Risk Logic + Spike Detection
        |
        +-------------------+
        |                   |
        v                   v
   CNN Inference      Temporal Inference
   (visual risk)      (sequence risk)
        |                   |
        +---------+---------+
                  |
                  v
     Ensemble Scoring + Feedback Bias
                  |
                  v
  Confidence + ETA + Alert Severity + Justification
                  |
                  v
      Final Decision Construction and Publication
                  |
        +---------+-----------------------------+
        |                                       |
        v                                       v
 MongoDB Persistence                    FCM Alert Dispatch
        |                                       |
        v                                       v
 Dashboard / Map APIs                 Citizen + Authority Devices

Manual authority override sits above automated decision retrieval and can force the active decision state.
```

---

## Repository Structure

```text
Polaris/
├── app/
│   ├── ai/                  # model training, inference, dataset building
│   ├── auth/                # temporary JWT token utilities
│   ├── notifications/       # FCM delivery, alert engine, router helpers
│   ├── routes/              # modular API routes
│   ├── services/            # ML admin background job service
│   ├── utils/               # feature extraction, scoring, ETA, fusion logic
│   ├── database.py          # MongoDB client and collections
│   └── main.py              # FastAPI app and core inference pipeline
├── polaris_dashboard/       # authority-facing Flutter dashboard
├── polaris_citizen/         # citizen-facing Flutter app
├── polaris_dataset/         # training data assets
├── public/                  # hosting/public assets
├── misc/                    # logos, screenshots, demo GIFs
├── camera_client.py         # sample camera upload client
├── requirements.txt         # backend dependencies
├── test_features.py         # backend feature extraction tests
├── test_risk.py             # backend risk logic tests
├── polaris_cnn.pth          # trained CNN weights
└── polaris_lstm.pth         # trained temporal model weights
```

---

## Technology Stack

| Layer | Technology | Purpose |
| --- | --- | --- |
| Backend | FastAPI, Uvicorn | REST API and inference service |
| ML / AI | PyTorch, TorchVision | CNN and temporal model workflows |
| Computer Vision | OpenCV, Pillow, scikit-image | Feature extraction and image processing |
| Math / Signals | NumPy, SciPy | scoring and temporal calculations |
| Database | MongoDB | persistence for predictions, alerts, feedback, teams, reports |
| Messaging | Firebase Cloud Messaging | push notifications and alert delivery |
| Frontend | Flutter | dashboard and citizen applications |

### Backend Python Dependencies

- `fastapi`
- `uvicorn`
- `python-multipart`
- `pillow`
- `opencv-python`
- `numpy`
- `scikit-image`
- `scipy`
- `pymongo`
- `torch`
- `torchvision`
- `python-dotenv`
- `requests`
- `google-auth`

---

## Configuration

Polaris loads notification-related configuration from a root `.env` file.

### Supported Environment Variables

| Variable | Purpose |
| --- | --- |
| `FCM_PROJECT_ID` | Firebase project ID |
| `FCM_SERVICE_ACCOUNT_FILE` | Path to Firebase Admin SDK JSON |
| `FCM_DEVICE_TOKENS` | Optional comma-separated token list |
| `FCM_TOPIC` | Optional FCM topic target |
| `FCM_INCLUDE_ENV_TOKENS` | Include env tokens even when DB tokens exist |
| `ALERT_DEDUP_SECONDS` | Duplicate suppression window |
| `ALERT_RETRY_ENABLED` | Enable retry worker |
| `ALERT_RETRY_INTERVAL_SECONDS` | Retry loop interval |
| `ALERT_RETRY_MAX_ATTEMPTS` | Max retry attempts |
| `ALERT_RETRY_BATCH_SIZE` | Retry batch size |

### Important Note

MongoDB is currently configured directly in code as:

- URL: `mongodb://localhost:27017`
- Database: `polaris`

So for the current codebase, MongoDB is **not** read from `.env`.

### Security Notes

- Do not commit `.env`
- Do not commit Firebase service account credentials
- Treat FCM tokens and service account files as secrets

---

## Getting Started

### Prerequisites

- Python 3.9+
- MongoDB running locally
- Flutter SDK
- Firebase project with FCM enabled
- Service account JSON for FCM delivery

### 1. Clone the Repository

```bash
git clone https://github.com/HarshBavaskar/Polaris.git
cd Polaris
```

### 2. Start the Backend

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Backend endpoints:

- API root: `http://127.0.0.1:8000/`
- Swagger docs: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

### 3. Optional Camera Client

```bash
python camera_client.py
```

### 4. Run the Dashboard App

```bash
cd polaris_dashboard
flutter pub get
flutter run -d chrome --dart-define=POLARIS_API_BASE_URL=http://127.0.0.1:8000
```

### 5. Run the Citizen App

```bash
cd polaris_citizen
flutter pub get
flutter run --dart-define=POLARIS_API_BASE_URL=http://127.0.0.1:8000
```

### Android Networking Note

The citizen app automatically remaps `127.0.0.1` and `localhost` to Android emulator loopback candidates such as `10.0.2.2`, which helps local testing on emulators.

### Run Available Tests

```bash
python test_features.py
python test_risk.py
```

---

## API Reference

> `GET /docs` is the best live source of truth for request and response formats.

### Core Backend

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/` | backend status message |
| `GET` | `/backend/health` | service health |
| `POST` | `/backend/start` | dashboard start acknowledgement |
| `POST` | `/input/camera` | upload camera frame and run inference |
| `GET` | `/decision/latest` | latest final decision |
| `POST` | `/auth/token` | temporary authority token issuer |

### Alerts and Notifications

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/alert/dispatch` | manual alert dispatch |
| `POST` | `/alert/test-token` | send direct test push |
| `POST` | `/alert/register-token` | register FCM token |
| `POST` | `/alert/unregister-token` | deactivate FCM token |
| `GET` | `/alert/debug-status` | FCM and delivery debug status |
| `GET` | `/alerts/history` | alert history |
| `GET` | `/alerts/latest` | latest alert data |

### Citizen Input

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/input/citizen/image` | upload citizen flood image |
| `POST` | `/input/citizen/water-level` | submit water level |
| `POST` | `/input/citizen/help-request` | submit rescue/help request |
| `GET` | `/input/citizen/pending` | pending unverified citizen reports |
| `POST` | `/input/citizen/review` | authority review of citizen report |
| `GET` | `/input/citizen/image/{filename}` | retrieve stored citizen image |

### Dashboard and Operations

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/dashboard/current-status` | current risk, confidence, timestamp |
| `GET` | `/dashboard/risk-timeseries` | recent risk trend |
| `GET` | `/dashboard/confidence-timeseries` | confidence trend |
| `GET` | `/dashboard/eta-timeseries` | ETA trend |
| `GET` | `/dashboard/help-requests` | help request list |
| `GET` | `/dashboard/teams/snapshot` | team and help-request operational snapshot |
| `POST` | `/dashboard/teams/upsert` | create or update rescue team |
| `POST` | `/dashboard/help-requests/{request_id}/assign-team` | assign team to request |
| `POST` | `/dashboard/help-requests/{request_id}/notify-nearby` | notify nearby teams |

### Override and Safety Control

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/override/set` | activate manual override |
| `POST` | `/override/clear` | clear active override |
| `GET` | `/override/history` | override history |
| `GET` | `/override/active` | current active override |

### Maps and Safe Zones

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/camera/latest-frame` | latest uploaded camera frame |
| `GET` | `/map/live-risk` | live risk points |
| `GET` | `/map/safe-zones` | active safe zones |
| `GET` | `/map/safe-zones/auto` | auto-detect and persist safe zones |
| `GET` | `/map/historical-events` | historical events from DB-backed route |
| `GET` | `/map/historical-incidents` | historical incidents route used by dashboard client |
| `POST` | `/safe-zones/manual/add` | add manual safe zone |
| `POST` | `/safe-zones/manual/disable` | disable manual safe zone |

### ML Admin and Feedback

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/authority/feedback/` | submit authority feedback |
| `GET` | `/authority/feedback/active-learning/queue` | active learning queue |
| `GET` | `/authority/feedback/active-learning/stats` | active learning stats |
| `POST` | `/admin/ml/retrain-and-reload` | trigger retraining and hot reload |
| `GET` | `/admin/ml/status` | ML job status |
| `GET` | `/admin/ml/auto-config` | current auto-training config |
| `POST` | `/admin/ml/auto-config` | update auto-training config |

### Request Format Notes

- Camera and citizen image uploads use `multipart/form-data`
- Water level and help request submission also use form-style fields in the current implementation
- Some endpoints accept JSON bodies, especially override, safe zone, team, and notification actions

---

## Operational Flows

### Citizen Flow

1. Citizen opens the app and checks current safety information.
2. Citizen can report flooding by uploading an image.
3. Citizen can submit water-level observations.
4. Citizen can request help with optional location information.
5. Data is stored, surfaced to authorities, and can feed downstream response workflows.

### Authority Flow

1. Authority monitors current risk, confidence, and ETA from the dashboard.
2. Pending citizen submissions can be reviewed and verified.
3. Rescue teams can be created, tracked, and assigned to requests.
4. Nearby teams can be notified around a request location.
5. Manual override can take control when human direction is needed.
6. Authority feedback can label uncertain decisions for model improvement.

---

## ML Lifecycle

Polaris includes a lightweight active-learning loop:

```text
Prediction generated
      |
      v
Uncertain sample identified
      |
      v
Queued in active_learning_samples
      |
      v
Authority feedback submitted
      |
      v
ML admin retrain-and-reload job started
      |
      v
CNN and temporal models retrained
      |
      v
Hot reload into running backend
```

### ML Admin Features

- background retrain-and-reload job
- job status and history tracking
- auto-training threshold configuration
- feedback-count-based auto retrain trigger
- hot reload of CNN and temporal model components

---

## Frontend Applications

### Polaris Dashboard

Authority-facing Flutter dashboard for:

- live decision monitoring
- alert history review
- map overlays
- manual override
- citizen verification
- rescue team operations
- safe-zone administration

### Polaris Citizen

Citizen-facing Flutter app for:

- local status visibility
- alerts feed
- flood image reporting
- water-level reporting
- safe-zone lookup
- help requests
- report history and offline-friendly flows

---

## Release History

### Latest Tagged Release

- **`v0.9.A`** — 2026-03-02  
  Citizen app UX revamp, shared branding, and mobile usability improvements.

### Major Tags

| Tag | Date | Summary |
| --- | --- | --- |
| `v0.9.B.Sec` | 2026-03-30 | Production Hardening, Secure Auth and Release Readiness |
| `v0.9.A` | 2026-03-02 | Citizen app UX revamp |
| `v0.9` | 2026-02-17 | Stable notification system |
| `v0.8` | 2026-02-12 | Operational intelligence and ML improvements |
| `v0.7A` | 2026-02-12 | Authority UI/UX patch |
| `v0.7` | 2026-02-05 | Authority dashboard overhaul |
| `v0.6` | 2026-02-05 | Dashboard and safe-zone progression |
| `v0.5` | 2026-02-04 | Notification and event routing integration |
| `v0.4` | 2026-02-03 | Authority-controlled decision system |
| `v0.3` | 2026-02-02 | Dashboard v1 |
| `v0.2A` | 2026-02-02 | Notification patch |
| `v0.2` | 2026-01-31 | Notification system addition |
| `v0.1` | 2026-02-01 | Early AI-integrated backend release |

---

## Roadmap

### Phase 1

- [x] Detection pipeline
- [x] CNN and temporal model integration
- [x] Citizen and authority feedback loop
- [x] Manual override
- [x] Live dashboard and map intelligence
- [x] FCM notifications
- [x] Alert deduplication and retry controls
- [x] Help request and rescue team workflows

### Phase 2

- [ ] iOS integration
- [ ] Hardware sensor integration
- [ ] Cloud deployment
- [ ] Login and identity system

### Future Direction

- automated safe-zone verification
- hyperlocal sensor fusion
- multi-camera risk aggregation
- pilot deployments with authorities
- broader operational hardening

---

## Team

| Contributor | Focus Area |
| --- | --- |
| Harsh Bavaskar | detection pipeline, AI/ML, dashboard system, core architecture |
| Anisa D'souza | warning and notification system, citizen app, FCM integration |

---

## License and Disclaimer

### License

Polaris is released under the **Apache License 2.0**.

- License file: [LICENSE](https://github.com/HarshBavaskar/Polaris/blob/main/LICENSE)

### Disclaimer

Polaris is an **early warning support system**. It does **not** replace:

- official meteorological agencies
- government emergency alerts
- professional disaster management decision-making

The platform is intended to assist with faster, more local situational awareness. Final life-safety decisions should remain with qualified human authorities.

---

**Repository:** [github.com/HarshBavaskar/Polaris](https://github.com/HarshBavaskar/Polaris)  
**Releases:** [github.com/HarshBavaskar/Polaris/releases](https://github.com/HarshBavaskar/Polaris/releases)  
**Issues:** [github.com/HarshBavaskar/Polaris/issues](https://github.com/HarshBavaskar/Polaris/issues)
