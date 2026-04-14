# Methodology

## Step-by-Step Working of the System

### Step 1: Data Input

The system receives data from:

- camera image uploads
- citizen flood image reports
- citizen water-level submissions
- citizen help requests
- authority feedback

### Step 2: Image Storage

Uploaded camera and citizen images are saved in the backend upload directory and their metadata is stored in MongoDB.

### Step 3: Feature Extraction

The backend extracts image-based features such as:

- brightness
- entropy
- edge density
- visual indicators useful for risk analysis

### Step 4: Rule-Based Risk Calculation

A rule-based module calculates the initial risk score using extracted features. Sudden changes in risk values are also checked using recent prediction history.

### Step 5: CNN-Based Prediction

The CNN model processes the uploaded image and generates a visual risk probability.

### Step 6: Temporal Prediction

Recent risk values and feature vectors are passed to a temporal model to detect rapid escalation patterns over time.

### Step 7: Ensemble Scoring

The system combines:

- rule-based score
- CNN probability
- temporal probability
- recent risk trend
- authority feedback bias

This produces a final ensemble score.

### Step 8: Final Decision Generation

The decision engine generates:

- final risk level
- confidence
- ETA
- ETA confidence
- alert severity
- authority justification

### Step 9: Manual Override Check

If an authority override is active, the system returns the manually forced decision instead of the automated decision.

### Step 10: Alert Dispatch

If the decision requires alerting, Firebase Cloud Messaging is used to send push notifications.

### Step 11: Dashboard and Citizen App Updates

The dashboard and citizen app fetch data from backend APIs and display:

- latest decision
- alert history
- map data
- safe zones
- help request status
- report status

---

## Algorithms Used

### 1. Computer Vision Feature Extraction

Used to calculate image-level indicators such as brightness, entropy, and edge density.

### 2. Rule-Based Risk Logic

Uses threshold-based conditions to identify obvious risk states.

### 3. CNN Classification

Used for visual risk prediction from image data.

### 4. LSTM / Temporal Sequence Detection

Used to identify time-based escalation patterns.

### 5. Ensemble Scoring

Combines multiple risk sources into a single final score.

### 6. Active Learning

Uncertain predictions are queued for authority review and future model improvement.

---

## Data Flow

```text
Image / Report Input
        |
        v
Backend API
        |
        v
Feature Extraction
        |
        v
Rule + CNN + Temporal Analysis
        |
        v
Ensemble Score
        |
        v
Final Decision
        |
        +-------> MongoDB Storage
        |
        +-------> Dashboard / Citizen APIs
        |
        +-------> FCM Notification

```

## Flowchart
```text
Start
 |
 v
Receive Image or Citizen Input
 |
 v
Extract Features
 |
 v
Calculate Rule-Based Risk
 |
 v
Run CNN Prediction
 |
 v
Run Temporal Prediction
 |
 v
Compute Ensemble Score
 |
 v
Generate Confidence, ETA, Severity
 |
 v
Check Manual Override
 |
 v
Store Result in MongoDB
 |
 v
Send Alert if Needed
 |
 v
Display on Apps
 |
 v
End
```
---