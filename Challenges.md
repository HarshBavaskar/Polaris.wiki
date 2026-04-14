
# Challenges and Limitations

## Problems Faced During Development

- Combining AI outputs, rule-based logic, and citizen inputs into a single decision flow.
- Managing real-time alert delivery while avoiding duplicate alerts.
- Handling Android emulator networking for local backend testing.
- Integrating Firebase Cloud Messaging across web and mobile workflows.
- Designing separate user experiences for citizens and authorities.
- Managing image uploads, prediction history, alerts, and feedback in MongoDB.
- Creating a human-in-the-loop override system for safety-critical control.
- Maintaining consistency between backend APIs and Flutter app screens.
- Supporting model retraining and active learning without interrupting the running backend.

---

## Technical Challenges

- Image quality can vary depending on camera, lighting, weather, and angle.
- CNN predictions depend on dataset quality and diversity.
- Temporal prediction requires enough recent data points to be meaningful.
- Push notification behavior can differ across Android, web, and browser states.
- MongoDB availability is required for full system functionality.
- Real deployment requires secure handling of Firebase service account credentials.
- Local development and cloud deployment need different environment configurations.

---

## Limitations of the System

- Polaris is a prototype and should not replace official meteorological systems.
- The current system depends on available camera/citizen input data.
- The prediction accuracy depends on training data quality.
- Cloudburst prediction is scientifically difficult due to sudden formation and local behavior.
- Hardware weather sensors are not yet fully integrated.
- Authentication and role-based access are still future improvements.
- Large-scale production deployment requires additional security, monitoring, and cloud configuration.
- MongoDB connection is currently locally configured in the codebase.
- The system requires internet connectivity for FCM-based push notifications.

---

## Operational Limitations

- Alerts should be verified by authorities before critical public action.
- Safe zone guidance must be validated with real field data.
- Citizen reports may contain incorrect or duplicate information.
- AI confidence should not be treated as a final official forecast.
