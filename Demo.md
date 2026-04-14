# Demo

## Video Demo

Add the project demo video link here:
text <DEMO_VIDEO_LINK>
Recommended options:

- YouTube unlisted video
- Google Drive video link
- GitHub release asset
- college submission portal link

---

## Screenshots / GIFs

### Polaris Logo

<p align="center">
  <img src="https://i.ibb.co/1Jjhw84y/Polaris-Logo-Dark.png" alt="Polaris Logo" width="500">
</p>

---

## Dashboard App Demo

Upload the dashboard GIF or screenshot to the Wiki and replace the link:
md ![Dashboard Demo](dashboard-demo-link-here)
---

## Citizen App Demo

Upload the citizen app GIF or screenshot to the Wiki and replace the link:
md ![Citizen App Demo](citizen-app-demo-link-here)
---

## Suggested Demo Flow

1. Start the FastAPI backend.
2. Open the Polaris Dashboard.
3. Upload or simulate a camera image.
4. Show the latest risk decision.
5. Submit a citizen flood report.
6. Review the report from the authority dashboard.
7. Submit a help request from the citizen app.
8. Assign a rescue team from the dashboard.
9. Trigger or show an alert notification.
10. Show manual authority override.
11. Show alert history and map view.

---

## Demo Commands

### Start Backend
```bash 
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```
### Run Dashboard
```bash
cd polaris_dashboard flutter run -d chrome --dart-define=POLARIS_API_BASE_URL=http://127.0.0.1:8000
```
### Run Citizen App
```bash 
cd polaris_citizen flutter run --dart-define=POLARIS_API_BASE_URL=http://127.0.0.1:8000
```
---

## Demo Outcome

The demo shows how Polaris receives data, generates risk decisions, displays information on the dashboard, accepts citizen reports, manages rescue workflows, and supports alert delivery.
