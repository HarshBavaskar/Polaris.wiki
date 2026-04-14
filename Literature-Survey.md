# Literature Survey

## Overview

The Polaris project is related to research areas such as flood early warning systems, rainfall prediction, cloud image classification, computer vision, deep learning, and disaster management technology. The following literature helped guide the project direction.

---

## Summary of Related Work

| No. | Paper / Article | Method / Technology | Key Idea | Relevance to Polaris |
| --- | --- | --- | --- | --- |
| 1 | Application of Machine Learning to an Early Warning System for Very Short-Term Heavy Rainfall | ML classifiers for rainfall nowcasting | Proposes ML-based short-term heavy rainfall warning | Supports the idea of AI-assisted early warning |
| 2 | A Deep Learning-Based Probabilistic Approach to Flash Flood Warnings in Mountainous Catchments | Deep learning and probabilistic warning | Uses probability-based flash flood risk instead of only deterministic alerts | Similar to Polaris risk scoring and confidence-based alerting |
| 3 | Neural Network-Based Identification of Cloud Types from Ground-Based Images of Cloud Layers | CNN on ground-based cloud images | Classifies cloud types using neural networks and image texture | Supports the use of camera images for weather risk analysis |
| 4 | Cloud Detection Using Convolutional Neural Networks on Remote Sensing Images | CNN-based cloud detection | Shows CNNs can detect cloud patterns from visual data | Supports Polaris CNN-based visual inference |
| 5 | Flood Early Warning Systems Using Machine Learning Techniques | MLP, LR, KNN, Naive Bayes, Random Forest | Compares ML models for flood warning lead times | Supports ML model comparison for disaster warning systems |

---

## Existing Tools and Technologies

| Tool / Technology | Purpose |
| --- | --- |
| Weather forecasting apps | Provide general weather forecasts |
| Satellite and radar monitoring | Observe large-scale atmospheric and rainfall patterns |
| Flood early warning systems | Alert authorities and citizens about possible flood events |
| Machine learning models | Predict rainfall, flood depth, or risk levels |
| Computer vision | Analyze image-based weather or flood signals |
| Push notification systems | Deliver alerts quickly to mobile/web users |

---

## Comparison with Polaris

| Feature | Traditional Weather App | Flood Warning System | Polaris |
| --- | --- | --- | --- |
| Hyperlocal camera input | Limited | Usually limited | Yes |
| Citizen reports | Usually no | Sometimes | Yes |
| AI image analysis | Limited | Sometimes | Yes |
| Temporal risk detection | Yes, in advanced systems | Yes | Yes |
| Authority dashboard | No | Usually yes | Yes |
| Manual override | No | Sometimes | Yes |
| FCM push notifications | App dependent | System dependent | Yes |
| Active learning loop | No | Rare | Yes |
| Safe zone and rescue team workflow | No | Sometimes | Yes |

---

## Conclusion from Literature Survey

The literature shows that machine learning and deep learning can improve early warning systems by analyzing rainfall, cloud, flood, and temporal patterns. Polaris builds on these ideas by combining visual AI, temporal inference, rule-based checks, citizen reporting, notifications, and authority control into a single integrated prototype.
