# Objectives and Scope

## Project Objectives

- Develop an AI-powered system for detecting cloudburst-like risk.
- Use computer vision to extract important features from sky and flood-condition images.
- Apply deep learning models for image-based and temporal risk prediction.
- Combine rule-based logic, ML outputs, and citizen inputs into a final decision.
- Provide a dashboard for authorities to monitor real-time risk.
- Provide a citizen app for reporting flood conditions and requesting help.
- Send alerts using Firebase Cloud Messaging.
- Support manual override so authorities can take control in critical cases.
- Store predictions, reports, alerts, feedback, and operational data in MongoDB.
- Enable active learning through authority feedback.

---

## Scope of the Project

The scope of Polaris includes:

- backend API development using FastAPI
- ML model integration using PyTorch
- image processing using OpenCV, Pillow, and scikit-image
- database management using MongoDB
- notification delivery using Firebase Cloud Messaging
- Flutter dashboard app for authorities
- Flutter citizen app for public users
- safe zone and live risk map support
- help request and rescue team workflows

The project focuses on software-based early warning and decision support. It is not intended to replace official meteorological departments or government disaster management authorities.

---

## Applications / Use Cases

- Cloudburst risk monitoring
- Flash flood early warning
- Disaster management dashboard
- Citizen flood reporting
- Rescue/help request management
- Safe zone guidance
- Authority-controlled alert dispatch
- Emergency notification delivery
- AI-assisted situational awareness
- Research prototype for climate and disaster response systems

---

## Expected Outcomes

- A working backend capable of processing image inputs and generating risk decisions.
- Flutter apps for citizen reporting and authority monitoring.
- Real-time alert delivery through FCM.
- Stored prediction and alert history.
- Map-based visualization of risk and safe zones.
- Human-in-the-loop authority control.
- A modular system that can be extended with sensors, better models, authentication, and cloud deployment.
