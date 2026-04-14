# System Architecture

## Architecture Diagram
```mermaid
flowchart LR
  subgraph Clients[Client Applications]
    Dashboard[Dashboard App\nFlutter]
    Citizen[Citizen App\nFlutter]
    CameraClient[Camera Client / Ingest Tool]
    WebHost[Firebase Hosting / Static Web]
  end

  subgraph Backend[Polaris Backend]
    API[FastAPI API Server\napp.main]
    Auth[JWT Auth & Role Guards]
    Routes[Route Layer\ncamera, citizen, alerts, dashboard, map, safezones, override, admin_ml]
    Engine[Decision Pipeline\nfeatures + risk + fusion + confidence + ETA]
    ML[ML Inference\nCNN, LSTM, ensemble, active learning]
    Uploads[Upload Security\nfilename sanitization + size / type checks]
    Notifier[Alert Dispatch\nFCM + Valkey + retry worker]
  end

  subgraph Data[Data & Storage]
    Mongo[(MongoDB)]
    Models[(Trained Models\npolaris_cnn.pth / polaris_lstm.pth)]
    UploadStore[(Upload Storage)]
    Tokens[(FCM Tokens / Notification State)]
  end

  subgraph Ops[Deployment & Integrations]
    Render[Render Deployment]
    FCM[Firebase Cloud Messaging]
    Valkey[(Valkey)]
  end

  Dashboard --> API
  Citizen --> API
  CameraClient --> API

  API --> Auth
  API --> Routes
  Routes --> Uploads
  Routes --> Engine
  Engine --> ML
  ML --> Models
  Routes --> Mongo
  Routes --> UploadStore
  Routes --> Tokens
  Engine --> Notifier
  Notifier --> FCM
  Notifier --> Valkey
  FCM --> Dashboard
  FCM --> Citizen

  Render -. deploys .-> API
```

## Architecture Explanation

Polaris follows a modular architecture. The backend receives camera and citizen inputs, processes them using image processing and AI models, generates a risk decision, stores data in MongoDB, and sends alerts using Firebase Cloud Messaging.

The frontend consists of two Flutter applications:

- **Polaris Dashboard:** used by authorities for monitoring and response.
- **Polaris Citizen:** used by citizens for reporting and receiving alerts.

---

## Modules / Components

### 1. Input Layer

Accepts:

- camera images
- citizen flood photos
- water-level reports
- help requests
- authority feedback

### 2. Feature Extraction Module

Extracts visual features such as:

- brightness
- entropy
- edge density
- image texture-related indicators

### 3. Rule-Based Risk Module

Uses deterministic logic to identify obvious risk indicators and sudden spikes.

### 4. AI / ML Module

Includes:

- CNN model for image-based visual risk prediction
- LSTM / temporal model for sequence-based escalation prediction
- ensemble scoring module to combine multiple risk signals

### 5. Decision Engine

Generates the final decision using:

- rule score
- CNN probability
- temporal probability
- ensemble score
- confidence
- ETA
- alert severity
- authority override status

### 6. Notification Module

Uses Firebase Cloud Messaging to send alerts to registered devices. It also supports deduplication and retry controls.

### 7. Database Layer

MongoDB stores:

- uploaded images
- predictions
- alerts
- citizen reports
- feedback
- active learning samples
- safe zones
- help requests
- rescue teams
- override history

### 8. Dashboard App

Authority-facing app used for:

- live status monitoring
- map view
- alert history
- citizen report review
- manual override
- safe zone management
- rescue team operations

### 9. Citizen App

Citizen-facing app used for:

- viewing alerts
- reporting flood images
- submitting water levels
- requesting help
- viewing safe zones
- tracking submitted reports
---