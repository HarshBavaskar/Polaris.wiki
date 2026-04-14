# Demo

## App UI Demos

<b>Dashboard App</b>

![Polaris Dashboard App](https://github.com/HarshBavaskar/Polaris/blob/main/misc/Polaris%20Dashboard%20Demo.gif)

<b>Citizen App</b>

![Polaris Citizen App](https://github.com/HarshBavaskar/Polaris/blob/main/misc/Polaris%20Citizen%20App%20Demo.gif)


</div>

## Screenshots / GIFs

<p align="center">
  <img src="https://i.ibb.co/1Jjhw84y/Polaris-Logo-Dark.png" alt="Polaris Logo" width="500">
</p>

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
