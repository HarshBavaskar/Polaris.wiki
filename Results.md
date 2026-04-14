# Results and Output

## Screenshots / GIFs

Add screenshots or GIF links below after uploading them to the GitHub Wiki.

### Dashboard App Demo
md ![Dashboard Demo](dashboard-demo-image-or-gif-link-here)
### Citizen App Demo
md ![Citizen App Demo](citizen-app-demo-image-or-gif-link-here)
### Logo

<p align="center">
  <img src="https://i.ibb.co/1Jjhw84y/Polaris-Logo-Dark.png" alt="Polaris Logo" width="500">
</p>

---

## Sample Backend Output

### Health Check

Endpoint:
```text
GET /backend/health
```
Sample response:
```json
{
  "up": true,
  "service": "polaris-backend",
  "timestamp": "2026-04-11T10:30:00"
}
```
---

## Sample Decision Output

Endpoint:
```text 
GET /decision/latest
```
Sample response:
```json 
{
  "final_risk_level": "WARNING",
  "final_confidence": 0.82,
  "final_eta": "SHORT",
  "final_eta_confidence": "MEDIUM",
  "final_alert_severity": "ALERT",
  "decision_mode": "AI_ASSISTED",
  "justification": "Risk increased due to visual and temporal indicators."
}
```
---

## Observations

- The backend successfully accepts image inputs and generates risk decisions.
- The dashboard can display decision status, alerts, map data, and authority controls.
- The citizen app supports reporting, alerts, help requests, and safe zone lookup.
- FCM integration enables push notification workflows.
- MongoDB stores prediction history, reports, alerts, and response data.
- Manual override provides a safety-critical human control layer.

---

## Performance Metrics

Current prototype-level metrics may include:

| Metric | Observation |
| --- | --- |
| Backend API response | Works locally through FastAPI |
| Image upload | Supported through multipart form upload |
| Notification delivery | Supported through FCM |
| Prediction storage | Stored in MongoDB |
| Dashboard update | API-based refresh |
| Citizen reporting | Image, water-level, and help-request flows available |

---

## Sample Outputs

### Citizen Report Submission
```json 
{
  "message": "Citizen image received",
  "zone_id": "TEST_ZONE"
}
```
### Help Request Submission
```json 
{
  "status": "submitted",
  "request_id": "generated_request_id",
  "created_at": "2026-04-11T10:30:00"
}
```
### Alert Registration
```json 
{
  "status": "registered",
  "token": "masked_token",
  "platform": "android",
  "source": "app_startup"
}
```