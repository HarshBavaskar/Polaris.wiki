# Implementation

## Repository Link

[https://github.com/HarshBavaskar/Polaris](https://github.com/HarshBavaskar/Polaris)

---

## Project Setup Steps

### Backend Setup

```bash
git clone https://github.com/HarshBavaskar/Polaris.git
cd Polaris

python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Backend URLs:
```bash
http://127.0.0.1:8000/
http://127.0.0.1:8000/docs
http://127.0.0.1:8000/redoc
```
---

## Dashboard App Setup
```bash
cd polaris_dashboard
flutter pub get
flutter run -d chrome --dart-define=POLARIS_API_BASE_URL=http://127.0.0.1:8000
```
---

## Citizen App Setup
```bash 
cd polaris_citizen
flutter pub get
flutter run --dart-define=POLARIS_API_BASE_URL=http://127.0.0.1:8000
```
---

## Code Structure
```text
Polaris/
├── app/
│   ├── ai/
│   ├── auth/
│   ├── notifications/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   ├── database.py
│   └── main.py
├── polaris_dashboard/
├── polaris_citizen/
├── polaris_dataset/
├── misc/
├── public/
├── camera_client.py
├── requirements.txt
├── test_features.py
├── test_risk.py
├── polaris_cnn.pth
└── polaris_lstm.pth
```
---

## Folder Explanation

| Folder / File | Description |
| --- | --- |
| `app/main.py` | Main FastAPI app and decision pipeline |
| `app/database.py` | MongoDB collections and indexes |
| `app/routes/` | API route modules |
| `app/ai/` | ML model training and inference |
| `app/utils/` | Risk, ETA, confidence, image, and fusion logic |
| `app/notifications/` | FCM and alert delivery logic |
| `app/services/` | ML admin retraining service |
| `polaris_dashboard/` | Authority dashboard Flutter app |
| `polaris_citizen/` | Citizen Flutter app |
| `polaris_dataset/` | Dataset used for model training |
| `misc/` | Logos, screenshots, and demo files |

---

## Key Code Snippet: Backend Health Check
```python
@app.get("/backend/health")
def backend_health():
    return {
        "up": True,
        "service": "polaris-backend",
        "timestamp": datetime.now()
    }
```
This endpoint is used to check whether the backend service is running.

---

## Key Code Snippet: Camera Input Endpoint
```python 
@app.post("/input/camera")
async def receive_camera_image(image: UploadFile = File(...)):
    timestamp = datetime.now()
    filename = f"{timestamp.strftime('%Y%m%d_%H%M%S')}_{image.filename}"
```
This endpoint accepts a camera image, stores it, extracts features, runs AI inference, and generates a final decision.

---

## Key Code Snippet: Authority Override
```python 
@router.post("/set")
def set_override(payload: dict):
    requested_signature = {
        "risk_level": (payload.get("risk_level") or "").strip().upper(),
        "alert_severity": (payload.get("alert_severity") or "").strip().upper(),
        "reason": (payload.get("reason") or "").strip(),
        "author": (payload.get("author") or "Authority").strip(),
    }
```
This allows an authority to manually set a decision state during critical situations.

---

## Integration Details

### Backend and MongoDB

The FastAPI backend stores all major data in MongoDB collections, including predictions, alerts, citizen reports, feedback, safe zones, help requests, and rescue teams.

### Backend and Flutter Apps

Both Flutter apps communicate with the backend through REST APIs. The backend URL is passed using:
```bash 
--dart-define=POLARIS_API_BASE_URL=http://127.0.0.1:8000
```
### Backend and Firebase Cloud Messaging

The backend uses FCM credentials to send push notifications to registered devices.

### AI Model Integration

The backend loads trained PyTorch model files:
```text 
polaris_cnn.pth 
polaris_lstm.pth
```
These models are used for image-based and temporal risk prediction.
