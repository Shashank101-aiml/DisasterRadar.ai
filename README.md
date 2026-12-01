# 🌊 DisasterRadar.ai — AI-Powered Multi-Hazard Disaster Intelligence Platform

> **AI-Powered Flood Prediction, Cyclone Tracking, Geospatial Risk Assessment, Tactical Evacuation Navigation, NLP SOS Triage, Hardened RAG & Production MLOps Platform**  
> An end-to-end multi-hazard emergency operations command center combining satellite hydrology (**MODIS, Copernicus DEM, Sentinel-2 & NASA GPM IMERG**), ensemble machine learning (**25-Feature Super-Stack RF + XGBoost**), deep learning (**PyTorch `FloodNet`**), **North Indian Ocean Cyclone Tracking (IMD / GDACS / IBTrACS)**, **NLP SOS Distress Intelligence**, **Hardened Multi-Source RAG over NDMA/IMD SOPs**, **Cross-Platform Web PWA + Expo Mobile App**, and **Production MLOps (25-Feature PSI/KS Drift + Prometheus/Grafana)** for real-time disaster forecasting and evacuation decision support.

[![GitHub Repo](https://img.shields.io/badge/GitHub-Shashank101--aiml%2FDisasterRadar.ai-blue?logo=github)](https://github.com/Shashank101-aiml/DisasterRadar.ai)
[![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.111+-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18.3+%20%7C%20Vite%205-61DAFB?logo=react)](https://react.dev/)
[![Expo](https://img.shields.io/badge/Expo-SDK%2057%20%7C%20React%20Native-000020?logo=expo)](https://expo.dev/)
[![XGBoost](https://img.shields.io/badge/XGBoost-2.0+-eb3434?logo=xgboost)](https://xgboost.readthedocs.io/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-EE4C2C?logo=pytorch)](https://pytorch.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose%20%7C%20Fly.io-2496ED?logo=docker)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 📌 Table of Contents
1. [Overview & Core Capabilities](#-overview--core-capabilities)
2. [Phased Project Roadmap](#-phased-project-roadmap)
3. [Platform Views & Mobile Application](#-platform-views--mobile-application)
4. [System Architecture](#-system-architecture)
5. [Machine Learning Models & Spatial Validation](#-machine-learning-models--spatial-validation)
6. [Generative AI, NLP SOS Triage & Hardened Disaster RAG](#-generative-ai-nlp-sos-triage--hardened-disaster-rag)
7. [Datasets, 25-Feature Hydrological Schema & Unified DataOps Gate](#-datasets-25-feature-hydrological-schema--unified-dataops-gate)
8. [Interactive Jupyter Notebooks](#-interactive-jupyter-notebooks)
9. [Quick Start: Local, Docker & Mobile Setup](#-quick-start-local-docker--mobile-setup)
10. [Automated Testing](#-automated-testing)
11. [API Reference (FastAPI)](#-api-reference-fastapi)
12. [Project Directory Structure](#-project-directory-structure)
13. [Git Workflow & Remote Pushing](#-git-workflow--remote-pushing)

---

## 🎯 Overview & Core Capabilities

**DisasterRadar.ai** provides municipal authorities, disaster response teams (**NDRF / SDRF / DDMA**), meteorologists, urban planners, and citizens with real-time, explainable multi-hazard forecasting and tactical evacuation support:

- 🔬 **25-Feature Super-Stack Flood & Inundation Engine**: Multi-model ML pipeline combining a **Super-Stack Soft-Voting Ensemble (`60% Random Forest + 40% Native XGBoost`, `91.88%` accuracy, `0.9758` ROC-AUC, `92.61%` recall)**, standalone **Native XGBoost** (`92.32%` accuracy, `0.9784` ROC-AUC, 140 trees), **Native JSON Random Forest** (`91.01%` accuracy, `92.23%` recall, 80 trees), **95% conformal uncertainty intervals**, and physical water depth tiers (`Tier 0` to `Tier 3`, `0–3.5 m`).
- 📅 **7-Day Climatology & 48-Hour Hydrodynamic Forecasting**: Couples a 2-year (`730`-day) regional climatology baseline (`P50`–`P99` deluge thresholds) with a 7-day probabilistic trajectory, location-trained micro-catchment calibration, and Kirpich/kinematic runoff lag horizons (`+3h`, `+6h`, `+12h`, `+24h`, `+48h`).
- 🌀 **North Indian Ocean Cyclone & Coastal Risk Intelligence**: Live tracking across the **Bay of Bengal (`BOB`)** and **Arabian Sea (`ARB`)** using **IMD 3-minute sustained wind classifications** (`LPA` / `D` to `SuCS`), RSMC uncertainty cones, **XGBoost-SHIPS Rapid Intensification (RI)** trend analysis, 28-district Indian coastal exposure scoring, 8 curated historical best-track replays (*Fengal 2024*, *Remal 2024*, *Dana 2024*, *Michaung 2023*, *Biparjoy 2023*, *Tauktae 2021*, *Amphan 2020*, *Fani 2019*), and a validated **Compound Cyclone-to-Flood Super-Stack Bridge**.
- 🛰️ **Multi-Source Satellite & Telemetry Gateway**: Ingests live **Open-Meteo** meteorology & **GloFAS** river discharge, **NASA POWER / GPM IMERG 0.1°** precipitation & root-zone soil wetness, **Google Earth Engine** (Sentinel-2 `S2_SR_HARMONIZED`, USGS `SRTMGL1_003` 30m DEM, Dynamic World land cover) with keyless Copernicus/SRTM fallback, and **RainViewer** Doppler weather radar.
- 🛡️ **Tactical Offline Evacuation Navigator & Mobile App**: Turn-by-turn voice-guided evacuation routing (`evacuationAudio.js`), Web Audio dual-frequency rescue siren, IndexedDB offline caching (`evacuationIndexedDB.js`), OpenStreetMap high-ground shelter discovery, **CAP 1.2** authority alert transmission, installable **Web PWA**, and a dedicated **Expo SDK 57 / React Native mobile app** (`mobile/`).
- 🆘 **NLP SOS Triage, FloodGuard Copilot & Hardened RAG**: Multi-class SOS distress triage (`LIFE_THREATENING_SOS` / `CRITICAL_P1` to `LOW_P4`) with Indian Gazetteer NER, **FloodGuard Copilot** (Google Gemini fallback chain + **HydroNet 2.0** deterministic fallback), and a hardened multi-source RAG pipeline (**Qdrant / ChromaDB / FAISS + Okapi BM25 + RRF + CRAG + Prompt-Injection/PII Guardrails**) indexing official **NDMA, IMD, INCOIS, NDRF & CWC** SOP manuals.
- ⚙️ **Unified DataOps & Production MLOps**: Automated 25-feature validation & precipitation monotonicity gate, circuit breakers, SHA-256 deduplication, background lease scheduler, 25-feature **PSI & Kolmogorov-Smirnov (KS)** drift monitoring, continuous retraining ledger, **Prometheus OpenMetrics** (`/api/metrics/prometheus`), **Grafana**, **PostgreSQL**, **Qdrant**, **Docker Compose**, and **Fly.io** deployment.

---

## 🗺️ Phased Project Roadmap

| Phase | Title | Key Deliverables & Milestones | Status |
| :---: | :--- | :--- | :---: |
| **Phase 1** | **Core ML, Hydrology & Inundation Physics** | 85,000-sample MODIS + Catchment pipeline, 25 standardized features, Super-Stack Ensemble (`0.9758` ROC-AUC), Native XGBoost (`92.32%` acc, `0.9784` ROC-AUC, 140 trees), Native JSON Random Forest (80 trees), PyTorch `FloodNet` residual network, physical depth tiers (`Tier 0–3`), and honest telemetry tagging. | **Completed** ✅ |
| **Phase 2** | **Spatial Validation, Explainability & Timeline Forecasting** | Stratified holdout across 32 geographic 0.5° basins, TreeSHAP 25-feature audit vs. expert reference weights, counterfactual what-if interventions, multi-horizon (`+3h..+48h`) kinematic lag, and 2-year climatology + 7-day forecast trajectory. | **Completed** ✅ |
| **Phase 3** | **Geospatial GIS, GEE/NASA Telemetry & Tactical Evacuation** | 3D World Globe + Leaflet GIS, Mira Bhayandar vulnerability choropleth, Google Earth Engine (Sentinel-2, SRTM 30m, Dynamic World), NASA POWER / GPM IMERG integration, RainViewer Doppler radar, OSM shelter discovery, IndexedDB offline cache, and voice/siren evacuation HUD. | **Completed** ✅ |
| **Phase 4** | **Operational Command Center, Alerts & Mobile App** | Responsive React 18 + Vite PWA with resizable/collapsible sidebar, multi-factor alert deduplication & escalation, citizen ground-truth reporting, CSV exports, and **Expo SDK 57 / React Native** Android/iOS companion app (`mobile/`). | **Completed** ✅ |
| **Phase 5** | **Cyclone Tracking & Compound Flood Risk Engine** | Live North Indian Ocean (`BOB` & `ARB`) cyclone watch via GDACS/open marine buoys, IMD 3-min wind scale, RSMC uncertainty cone GIS, 28-district coastal exposure matrix, 8 historical cyclone replays, and Compound Cyclone-to-Flood Super-Stack Bridge. | **Completed** ✅ |
| **Phase 6** | **NLP SOS Intelligence & Hardened Multi-Source RAG** | SOS distress classification & Gazetteer NER, 8 official NDMA/IMD/INCOIS/NDRF/CWC SOP manuals, multi-source ingestion (PDF/DOCX/CSV/TXT/HTML) with DLQ & versioning, Qdrant/Chroma/FAISS + BM25 + RRF + CRAG, prompt-injection & PII guards, and RAG evaluation suite. | **Completed** ✅ |
| **Phase 7** | **Unified DataOps, MLOps & Cloud Orchestration** | Unified DataOps validation/monotonicity/circuit-breaker gateway, 25-feature PSI & KS drift detection, continuous retraining pipeline, Prometheus/Grafana telemetry, Docker Compose (`Backend + Postgres + Qdrant + Prometheus + Grafana`), and Fly.io deployment (`fly.toml`). | **Completed** ✅ |

---

## 🖥️ Platform Views & Mobile Application

### Web Command Operating Center (`frontend/`)
The React 18 + Vite PWA features a **user-resizable (`76px–420px`) and collapsible sidebar**, a floating **Ask FloodGuard AI** launcher, a 3D interactive **Spline AI Guardian**, and a live **Location Transparency Banner** (toggleable between **My Location** and **Explore** mode):

1. **🏠 Executive Dashboard (`App.jsx` / `ExecutiveLiveBriefing.jsx` / `TopMetrics.jsx`)**: Flood probability gauge, inundation depth tier (`Tier 0–3`), 3D Spline AI Guardian, station map (`RiskMap.jsx`), model summary (`ModelPerformance.jsx`), and recent prediction ledger (`RecentPredictions.jsx`).
2. **⚡ Predict Risk Studio (`PredictRiskView.jsx` + `Forecast7DayStudio.jsx`)**: Interactive parameter controls across all 25 hydrological/geospatial features, stress-test scenario presets (*Cloudburst*, *Monsoon*, *Coastal Surge*, *Dry*), multi-model comparison (`RF` vs. `XGBoost` vs. `Super-Stack`), location-specific accuracy verification, and 7-day forecast trajectory.
3. **🌀 Cyclone & Coastal Risk (`CycloneMonitorView.jsx`)**: Live Bay of Bengal & Arabian Sea watch, offshore marine buoy telemetry, 8 verified IMD/IBTrACS historical cyclone replays, RSMC forecast cones, wind radii (`34/50/64 kt`), RainViewer radar overlay, 28-district coastal exposure matrix, and compound cyclone-to-flood evaluation.
4. **🌐 3D World Globe & GIS (`GlobeRiskMap.jsx` / `MiraBhayandarRiskMap.jsx`)**: Interactive Three.js 3D planetary globe paired with Leaflet GIS layers, global coordinate search, live Doppler radar, and Mira Bhayandar ward-level vulnerability mapping.
5. **🛡️ Offline Evacuation & Roads (`EvacuationRouteView.jsx`)**: Locked to the user's home coordinates; computes 12-sector evacuation rings (`5 km / 10 km / 15 km`) scored by the 25-feature ML batch endpoint (`/api/predict/sectors-25`), discovers high-ground OSM shelters with DEM clearance, runs turn-by-turn voice navigation (`evacuationAudio.js`), triggers an acoustic rescue siren, caches routes in IndexedDB (`evacuationIndexedDB.js`), and dispatches CAP 1.2 authority alerts.
6. **🗓️ Historical Disaster Atlas (`HistoricalDataView.jsx`)**: Historical flood event registry, regional summary statistics, prediction audit logs, and filterable historical cyclone records.
7. **📊 Model Performance Studio (`ModelPerformanceView.jsx`)**: Interactive decision threshold & confusion matrix simulator, ROC/PR curves, 25-feature SHAP deep-dive, multi-model comparison, spatial basin holdout benchmark, live inference latency sandbox, and **Phase 7 MLOps** (25-feature PSI/KS drift monitor, regime-shift simulator, retraining trigger, and Prometheus preview).
8. **🔔 Early Warning & Alerts (`AlertsReportsView.jsx`)**: Multi-factor alert scoring, active `ALL / FLOOD / CYCLONE` hazard feed, citizen safety acknowledgement workflow, alert audit ledger, rainfall sensitivity analysis, and weekly dispatch reports.
9. **🧠 Explainable AI & SOPs (`AiExplainerView.jsx`)**: Local feature attribution & 3-question emergency synthesis, multilingual audio briefing scripts, circuit breaker status monitor, live **NLP SOS Distress Analyzer & Triage Queue**, and **Hybrid NDMA/IMD SOP RAG Search**.
10. **💬 Flood Prevention Chatbot (`FloodPreventionChatbotView.jsx`)**: Full-page conversational **FloodGuard Copilot** powered by Google Gemini + Multi-Source SOP/Shelter RAG with local **HydroNet 2.0** fallback.
11. **🏛️ System Architecture (`AboutProjectView.jsx`)**: Interactive documentation, ML methodology guide, 50% threshold alerting overview, and municipal safety protocols.
12. **⏱️ Multi-Horizon Timeline View (`TimelineForecastView.jsx`)**: Dedicated `+3h` to `+48h` kinematic runoff lag and 7-day climatological trajectory studio accessible from Predict Risk Studio.

### Native Mobile Companion (`mobile/`)
Built with **Expo SDK 57**, **React Native 0.86**, **TypeScript**, **Zustand**, **MapLibre / React Native Maps**, **Expo SQLite**, **Expo Location**, and **Expo Speech**, mirroring all **10 core drawer screens** (`DashboardScreen.tsx`, `PredictRiskScreen.tsx`, `CycloneMonitorScreen.tsx`, `GlobeGisScreen.tsx`, `EvacuationScreen.tsx`, `HistoricalAtlasScreen.tsx`, `ModelPerformanceScreen.tsx`, `AlertsReportsScreen.tsx`, `AiExplainerScreen.tsx`, `AboutScreen.tsx`) with offline map/shelter caching (`useOfflineStore.ts`, `offlineMaps.ts`), voice guidance (`speech.ts`), and CSV export (`csvExport.ts`).

---

## 🏛️ System Architecture

```text
┌───────────────────────────────────────────────────────────────────────────────────────────┐
│                   LIVE SATELLITE, METEOROLOGICAL, CITIZEN & DOCUMENT DATA                 │
│  • MODIS Satellite Hydrology (1.02M rows) & Catchment Archive (50K rows) -> 85K Train/Test│
│  • Open-Meteo Global Weather & GloFAS River Discharge  • NASA POWER & GPM IMERG 0.1°      │
│  • Google Earth Engine (Sentinel-2, SRTM 30m, Dynamic World) & Copernicus DEM Fallback    │
│  • GDACS Tropical Cyclone API • RainViewer 500m Doppler Radar • OpenStreetMap Overpass    │
│  • Multi-Source RAG Ingestion: PDF, DOCX, CSV, TXT/MD, JSON, HTML (with OCR hook)         │
└─────────────────────────────────────────────┬─────────────────────────────────────────────┘
                                              │
                                              ▼
┌───────────────────────────────────────────────────────────────────────────────────────────┐
│              UNIFIED DATAOPS GATE + MULTI-HAZARD ML, CYCLONE, NLP & RAG TIER              │
│  ┌──────────────────────────────┐  ┌──────────────────────────────┐  ┌──────────────────┐ │
│  │  HYDROLOGICAL FLOOD MODELS   │  │   CYCLONE & COASTAL MODELS   │  │ HARDENED RAG/AI  │ │
│  │ • Super-Stack (60% RF+40%XGB)│  │ • IMD 3-Min Wind Scale Engine│  │ • Qdrant / Chroma│ │
│  │   ROC-AUC: 0.9758 | Acc:91.9%│  │ • XGB-SHIPS Intensity Trend  │  │   / FAISS + BM25 │ │
│  │ • Native XGBoost (140 trees) │  │ • RSMC Uncertainty Cones &   │  │ • RRF + Reranker │ │
│  │   ROC-AUC: 0.9784 | Acc:92.3%│  │   34/50/64kt Wind Radii      │  │ • Query Rewrite  │ │
│  │ • Native JSON RF (80 trees)  │  │ • 28-District Coastal Matrix │  │   + CRAG + Eval  │ │
│  │ • PyTorch FloodNet Residual  │  │ • Compound Cyclone-to-Flood  │  │ • Gemini Chain + │ │
│  │ • TreeSHAP + Conformal Bounds│  │   Super-Stack Bridge         │  │   HydroNet 2.0   │ │
│  └──────────────────────────────┘  └──────────────────────────────┘  │ • PII/Inj. Guard │ │
│                                                                      └──────────────────┘ │
└─────────────────────────────────────────────┬─────────────────────────────────────────────┘
                                              │
                                              ▼
┌───────────────────────────────────────────────────────────────────────────────────────────┐
│          FASTAPI ASYNC BACKEND + POSTGRESQL / QDRANT / SQLITE + DATAOPS & MLOPS           │
│  • /api/predict/*  • /api/forecast/*  • /api/location/*  • /api/nasa/*  • /api/geospatial/*│
│  • /api/cyclone/*  • /api/nlp/*       • /api/rag/*       • /api/alerts/* • /api/reports/* │
│  • /api/dataops/* (Schema, Bounds, Monotonicity, SHA-256 Dedup, Circuit Breakers, Lease)  │
│  • /api/mlops/* (25-Feature PSI & KS Drift, Continuous Retrain) • /api/metrics/prometheus │
└─────────────────────────────────────────────┬─────────────────────────────────────────────┘
                                              │
                                              ▼
┌───────────────────────────────────────────────────────────────────────────────────────────┐
│        REACT 18 PWA + EXPO SDK 57 MOBILE APP + DOCKER COMPOSE / FLY.IO OBSERVABILITY      │
│  • Web Command Center (Vite :5173)  • Expo Mobile App (Android/iOS/Web)                   │
│  • Docker Stack: Backend (:8000) + Postgres (:5432) + Qdrant (:6333) + Prom (:9090) + Graf│
└───────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 🧠 Machine Learning Models & Spatial Validation

Production tree models in `models/` are serialized in portable **Native JSON** (`flood_model.json`, `random_forest_model.json`) so runtime inference uses zero Python `pickle` files (`scaler.pkl` is retained only for offline PyTorch `FloodNet` preprocessing).

### Summary of ML, DL, Physics-Hybrid & Statistical Models

| # | Model / Engine | Implementation & Artifact | Primary Purpose in DisasterRadar.ai |
| :-: | :--- | :--- | :--- |
| **1** | **Super-Stack Soft-Voting Ensemble (`60% RF + 40% XGBoost`)** | [`backend/services/ensemble_predictor.py`](backend/services/ensemble_predictor.py)<br>[`models/ensemble_metrics.json`](models/ensemble_metrics.json) | **Primary Production Flood Engine:** Combines 80-tree Random Forest bagging (`0.60`) with 140-tree XGBoost boosting (`0.40`), hydrological relief bounds, 95% conformal intervals, and physical depth tiers (`91.88%` Accuracy, `0.9758` ROC-AUC, `92.61%` Recall across 17,000 held-out test samples). |
| **2** | **Native XGBoost Classifier (`140` Trees, 25 Features)** | [`src/models/train_25_features_shap.py`](src/models/train_25_features_shap.py)<br>[`models/flood_model.json`](models/flood_model.json) | **High-Discrimination Tabular Classifier:** Captures sharp hydrological and topographical thresholds (`92.32%` Accuracy, `0.9784` ROC-AUC, `92.69%` Recall, `0.0566` Brier Score, `0.0138` ECE). |
| **3** | **Native JSON Random Forest (`80` Trees, `max_depth=13`)** | [`backend/services/rf_predictor.py`](backend/services/rf_predictor.py)<br>[`models/random_forest_model.json`](models/random_forest_model.json) | **High-Stability Bagging Classifier:** Pure NumPy/JSON tree traversal (`91.01%` Accuracy, `92.23%` Recall, `0.9717` ROC-AUC) preventing overreaction to noisy rain gauge spikes. |
| **4** | **PyTorch `FloodNet` Residual Deep Neural Network** | [`src/models/neural_net.py`](src/models/neural_net.py)<br>[`models/flood_net_best.pt`](models/flood_net_best.pt) | **Deep Representation Learning Benchmark:** Multi-layer residual network (`BatchNorm1d`, `LeakyReLU(0.1)`, `Dropout(0.25)`, residual skip block) trained with `AdamW` and weighted `BCEWithLogitsLoss`. |
| **5** | **TreeSHAP & Dynamic Local Attribution Engine** | [`backend/services/explainability.py`](backend/services/explainability.py)<br>[`models/shap_importance_report.json`](models/shap_importance_report.json) | **Explainable AI (XAI):** Benchmarks global `|SHAP|` importances against expert domain weights and synthesizes per-prediction local driver narratives and 3-question emergency protocols. |
| **6** | **7-Day Climatology & Kinematic Lag Engines** | [`backend/services/timeseries_forecast.py`](backend/services/timeseries_forecast.py)<br>[`backend/services/hydrology.py`](backend/services/hydrology.py) | **Multi-Horizon Forecasting:** 730-day regional baseline + 7-day rolling-origin calibrated trajectory (`Day +1..+7`) and `+3h..+48h` Kirpich/kinematic runoff transit modeling. |
| **7** | **NIO Cyclone Tracker, Coastal Exposure & Compound Bridge** | [`backend/services/cyclone_ingestion.py`](backend/services/cyclone_ingestion.py)<br>[`backend/services/cyclone_intelligence.py`](backend/services/cyclone_intelligence.py) | **Multi-Hazard Cyclone Intelligence:** IMD 3-min wind scale, Haversine kinematics, RI intensity trends, 28-district coastal exposure, and Cyclone-to-Flood Super-Stack Bridge. |
| **8** | **NLP SOS Classifier, Gazetteer NER & Hybrid RAG Ranker** | [`backend/services/nlp_rag_engine.py`](backend/services/nlp_rag_engine.py)<br>[`backend/services/rag_pipeline.py`](backend/services/rag_pipeline.py) | **Distress Triage & SOP Retrieval:** 4-tier SOS urgency scoring (`0–100`), NER extraction, and hybrid dense/TF-IDF + Okapi BM25 + RRF + CRAG retrieval over NDMA/IMD SOPs. |
| **9** | **25-Feature PSI & Kolmogorov-Smirnov (KS) Drift Detector** | [`backend/services/mlops_engine.py`](backend/services/mlops_engine.py) | **Production MLOps Monitoring:** Compares live SQLite inference telemetry against the 25-feature training baseline to detect covariate shift ($\text{PSI} \ge 0.25$) and manage continuous retraining. |

---

### Spatial Basin Holdout Validation (`85,000` Samples | `17,000` Held-Out Across `32` Basins)

Evaluated across `17,000` held-out test observations (`43.36%` flood prevalence) spanning `32` geographic `0.5°` basins ([`models/spatial_validation_benchmark.json`](models/spatial_validation_benchmark.json)):

| Metric | Super-Stack Ensemble (`60% RF + 40% XGB`) | Native XGBoost (`140` Trees) | Native Random Forest (`80` Trees) |
| :--- | :---: | :---: | :---: |
| **Accuracy** | **91.88%** | **92.32%** | 91.01% |
| **Recall (Sensitivity)** | **92.61%** | **92.69%** | 92.23% |
| **Precision** | 89.10% | **89.91%** | 87.67% |
| **F1-Score** | 90.82% | **91.28%** | 89.89% |
| **ROC-AUC** | 0.9758 | **0.9784** | 0.9717 |
| **PR-AUC** (`metrics JSON` / `spatial`) | 0.9675 / 0.9085 | **0.9715** | 0.9612 / 0.8995 |
| **Brier Score** | 0.0605 | **0.0566** | 0.0658 |
| **Expected Calibration Error (ECE)** | 0.0293 | **0.0138** | 0.0347 |

#### Held-Out Confusion Matrices (`17,000` Test Samples)
```text
Super-Stack Ensemble (60% RF + 40% XGB):     Native XGBoost (140 Trees):
                 Pred Safe(0)  Pred Flood(1)                  Pred Safe(0)  Pred Flood(1)
Actual Safe (0)    8,793 (TN)     835 (FP)   Actual Safe (0)    8,861 (TN)     767 (FP)
Actual Flood(1)      545 (FN)   6,827 (TP)   Actual Flood(1)      539 (FN)   6,833 (TP)
```

#### Top 10 Global TreeSHAP Feature Attributions ([`models/shap_importance_report.json`](models/shap_importance_report.json))
```text
 1. distance_to_river        ████████████████████ 13.38%  (|SHAP|: 0.9110)
 2. ponding_hazard           ██████████████████   12.11%  (|SHAP|: 0.8246)
 3. water_level              ██████████████████   11.78%  (|SHAP|: 0.8021)
 4. soil_moisture            ███████████           7.05%  (|SHAP|: 0.4799)
 5. ndvi                     ██████████            6.83%  (|SHAP|: 0.4653)
 6. ndwi                     ██████████            6.50%  (|SHAP|: 0.4427)
 7. drainage_density         █████████             5.97%  (|SHAP|: 0.4067)
 8. elevation                ███████               4.78%  (|SHAP|: 0.3254)
 9. rainfall_72h             ███████               4.72%  (|SHAP|: 0.3217)
10. disaster_unpreparedness  ██████                3.77%  (|SHAP|: 0.2566)
```

---

## 🤖 Generative AI, NLP SOS Triage & Hardened Disaster RAG

### 1. Conversational Copilot: **FloodGuard AI (`Google Gemini` + `HydroNet 2.0` Fallback)**
- **Implementation**: [`backend/services/gemini_assistant.py`](backend/services/gemini_assistant.py) & [`frontend/src/components/FloodPreventionChatbotView.jsx`](frontend/src/components/FloodPreventionChatbotView.jsx) (`POST /api/assistant/chat`)
- **How It Works**:
  - Dynamically resolves any city/location mentioned in the user's prompt, pulls live weather/DEM/ML risk context plus relevant NDMA/IMD SOPs and nearby high-ground OpenStreetMap shelters, and enforces strict disaster-domain guardrails (refusing code-generation or off-topic prompts).
  - Queries a configurable **Google Gemini model fallback chain** (`GEMINI_MODEL` env -> `gemini-3.5-flash-lite` -> `gemini-3.5-flash` -> `gemini-2.5-flash`) and gracefully degrades to the embedded **HydroNet 2.0 + Multi-Source RAG** local engine when offline or unconfigured.

### 2. Hardened Multi-Source Disaster RAG Pipeline (`rag_ingestion.py` + `rag_pipeline.py` + `rag_guard.py`)
- **Authoritative Seed Corpus ([`backend/data/ndma_imd_sop_corpus.json`](backend/data/ndma_imd_sop_corpus.json))**: 8 official Indian disaster management SOP manuals covering **NDMA Floods**, **IMD 4-Stage Cyclone Warnings**, **INCOIS Storm Surge & Estuarine Backwater**, **NDRF Swift-Water Rescue**, **NDMA Urban Flash Floods**, **MPCS Cyclone Shelters**, **Electrical Isolation**, and **CWC Reservoir Spillway Release**.
- **Multi-Source Ingestion & Versioning (`POST /api/rag/ingest/{text,file,url}`)**: Supports PDF (`pypdf` + PIL/pytesseract OCR hook), DOCX, CSV, JSON, TXT/MD, and HTML web pages with Unicode NFKC normalization, recursive & parent-child chunking, SHA-256 deduplication, versioned documents, SQLite/PostgreSQL metadata storage, and Dead-Letter Queue (`DLQ`) tracking.
- **Hybrid Retrieval, CRAG & Guardrails (`POST /api/rag/ask` & `/api/rag/ask/stream`)**:
  - Vector storage via **Qdrant** (Cloud/Docker), **ChromaDB**, or **FAISS** with neural (`all-MiniLM-L6-v2`) or sublinear TF-IDF embeddings fused with **Okapi BM25** via **Reciprocal Rank Fusion (RRF)** and cross-feature reranking.
  - Includes query rewriting & acronym expansion, **Corrective RAG (CRAG)**, SSE streaming, multi-turn session memory, **prompt-injection blocking**, **PII redaction** (email, Aadhaar, PAN, Indian phone), TTL cache, rate limiting, circuit breakers, cost/latency telemetry (`/api/rag/metrics`), and automated Golden Dataset evaluation (`/api/rag/evaluate`).

### 3. NLP SOS Distress Classifier & Gazetteer NER (`POST /api/nlp/sos-analyze`)
- Classifies incoming citizen distress posts (`LIFE_THREATENING_SOS`, `URGENT_EVACUATION_REQUEST`, `INFRASTRUCTURE_HAZARD_REPORT`, `INFORMATIONAL_STATUS_UPDATE`), extracts stranded locations & GPS coordinates, normalizes natural-language water depths into `cm`, detects vulnerable groups (`Infants`, `Elderly`, `Pregnant`, `Medical/Oxygen/Dialysis`), computes a `0–100` urgency score (`CRITICAL_P1` to `LOW_P4`), and attaches governing NDMA/IMD SOP citations.

---

## 📊 Datasets, 25-Feature Hydrological Schema & Unified DataOps Gate

The production XGBoost (`models/flood_model.json`) and Random Forest (`models/random_forest_model.json`) models ingest **25 standardized features** (`FEATURE_25_SCHEMA`) partitioned across four thematic pillars ([`models/shap_importance_report.json`](models/shap_importance_report.json)) and protected by the **Unified Production DataOps Service** ([`backend/services/dataops_service.py`](backend/services/dataops_service.py)):

- **Hydrology & Storm (9 features — 55% weight)**: `rainfall_72h`, `drainage_stress`, `precip_ratio`, `rainfall_24h`, `ponding_hazard`, `rainfall_1h`, `rainfall_3h`, `soil_moisture`, `water_level`
- **Urban Infrastructure (8 features — 20% weight)**: `drainage_capacity`, `urbanization_index`, `infrastructure_decay`, `disaster_unpreparedness`, `impervious_surface_ratio`, `distance_to_drain`, `drainage_density`, `land_use_land_cover`
- **Topography & Terrain (5 features — 15% weight)**: `slope`, `elevation`, `twi`, `flow_accumulation`, `distance_to_river`
- **Spectral & Canopy (3 features — 10% weight)**: `ndwi`, `water_contrast`, `ndvi`

### 🛡️ Unified DataOps Capabilities (`backend/services/dataops_service.py`)
1. **Upstream API Schema, Freshness & Circuit Breaker Gateway**: Validates Open-Meteo, NASA POWER (GPM IMERG), Copernicus/GEE, and GDACS payloads via `validate_external_api_payload()` and `evaluate_data_freshness()`, wrapped in exponential backoff retries and `CIRCUIT_BREAKERS` (`backend/services/circuit_breaker.py`).
2. **Canonical 25-Feature Validation, Bounds & Monotonicity Gate**: `validate_and_sanitize_25_features()` guarantees 25/25 feature completeness, finite floats, physical bounds (`FEATURE_25_BOUNDS`), imputation logging, and temporal precipitation monotonicity (`rainfall_72h >= rainfall_24h >= rainfall_3h >= rainfall_1h`).
3. **SHA-256 Deduplication & Background Scheduler**: Fingerprints observations to prevent duplicate ingestion, runs `DataOpsBackgroundScheduler` inside the FastAPI lifespan, separates unlabelled NWP telemetry from curated ground-truth training labels, and persists lineage in `data_quality_log` and `pipeline_execution_log`.

---

## 📓 Interactive Jupyter Notebooks

Complete notebooks covering dataset exploration through model evaluation:

- [`notebooks/01_data_exploration.ipynb`](notebooks/01_data_exploration.ipynb): Ingestion of 1M+ MODIS records, distributions, class balance, and feature correlations.
- [`notebooks/02_preprocessing.ipynb`](notebooks/02_preprocessing.ipynb): Zero-null audit, physical bounds clamping, and stratified splitting.
- [`notebooks/03_feature_engineering.ipynb`](notebooks/03_feature_engineering.ipynb): TWI derivation, precipitation burst ratio, and drainage stress computation.
- [`notebooks/04_model_training.ipynb`](notebooks/04_model_training.ipynb): PyTorch `FloodNet` epoch training loop, loss convergence, and Native XGBoost/RF training.
- [`notebooks/05_model_evaluation.ipynb`](notebooks/05_model_evaluation.ipynb): Confusion matrices, ROC/PR curves, calibration plots, and TreeSHAP feature importance.
- [`disaster.ipynb`](disaster.ipynb): Root exploratory disaster data analysis notebook.

---

## 🚀 Quick Start: Local, Docker & Mobile Setup

### 1. Prerequisites
- **Python 3.11+**
- **Node.js 18+** and `npm`
- **Git** *(Optional: Docker Desktop for full-stack orchestration, Expo Go / EAS CLI for mobile)*

### 2. Clone & Configure Environment
```bash
git clone https://github.com/Shashank101-aiml/DisasterRadar.ai.git
cd DisasterRadar.ai
```
Copy `.env.example` (or `backend/.env.example`) to `backend/.env` and configure API endpoints/keys as needed (Open-Meteo, RainViewer, GDACS, and OpenStreetMap work with free/keyless access; add `GEMINI_API_KEY`, `NASA_API_KEY`, `GEE_*`, or `QDRANT_*` for enhanced capabilities).

### 3. Install Backend Dependencies
```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
source .venv/bin/activate

pip install -r backend/requirements.txt
```

### 4. Start the Backend & Web Frontend (2 Terminals)

#### Terminal 1 — FastAPI Backend Server (Port `8000`)
```bash
cd backend
python -m uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```
- **API Root / Health**: `http://localhost:8000/api/health`
- **Interactive Swagger UI**: `http://localhost:8000/docs`
- **Prometheus Metrics**: `http://localhost:8000/api/metrics/prometheus`

#### Terminal 2 — React 18 + Vite Web Command Center (Port `5173`)
```bash
cd frontend
npm install
npm run dev -- --host 0.0.0.0 --port 5173
```
- **Web Command Center**: Open `http://localhost:5173`

### 5. Optional: Run the Expo Mobile App (`mobile/`)
```bash
cd mobile
npm install
npx expo start
```
Configure `API_BASE_URL` in `mobile/eas.json` or via environment variable (`mobile/app.config.ts`) to point to your backend LAN IP or deployed Fly.io URL.

### 6. Optional: Run Full Production Stack with Docker Compose or Fly.io
```bash
# Docker Compose: Backend (:8000) + Postgres (:5432) + Qdrant (:6333) + Prometheus (:9090) + Grafana (:3000)
docker compose up --build -d
```
For cloud backend deployment on Fly.io, see [`fly.toml`](fly.toml) and [`backend/Dockerfile`](backend/Dockerfile).

---

## 🧪 Automated Testing

The repository includes **16 pytest modules (92 collected tests)** across ML integrity, DataOps, geospatial GEE/NASA services, forecasting, cyclone tracking, alerting, explainability, and hardened RAG:

```bash
python -m pytest tests/ -v
```

| Test Module | Coverage Scope |
| :--- | :--- |
| `tests/test_preprocessing.py` | Dataset integrity & feature bounds validation |
| `tests/test_prediction.py` | Native XGBoost JSON loading, inference & `metrics.json` checks |
| `tests/test_random_forest.py` | Native Random Forest JSON traversal & validation metrics |
| `tests/test_ensemble.py` | Super-Stack Ensemble execution & severe-risk scenarios |
| `tests/test_phase1_integrity.py` | Physical inundation tiers (`0–3`), missing telemetry & audit tags |
| `tests/test_phase2_validation.py` | Catchment lag, timeline forecast & spatial basin holdout benchmark |
| `tests/test_phase3_alerting.py` | Multi-factor alert triggers, debounce/escalation & citizen acks |
| `tests/test_phase4_explainability_security.py` | Local attribution, 3-question synthesis, audio scripts & circuit breakers |
| `tests/test_cyclone_ingestion.py` | IMD scale, Haversine kinematics, coastal exposure, compound bridge, NLP & MLOps |
| `tests/test_dataops_integration.py` | 12 end-to-end DataOps gates (schemas, NaN/Inf, monotonicity, dedup, breakers) |
| `tests/test_geospatial_gee.py` | Earth Engine status, AOI feature extraction & 25-feature synthesis routes |
| `tests/test_nasa_endpoint.py` | NASA POWER & GPM IMERG endpoints & env configuration |
| `tests/test_forecast_7day_endpoint.py` | `/api/forecast/7-day` schema & SQLite forecast persistence |
| `tests/test_timeseries_forecast.py` | 2-year climatology baseline & 7-day inundation trajectory routes |
| `tests/test_location_training.py` | Location-specific micro-catchment accuracy & 7-day forecast routes |
| `tests/test_rag_ingestion.py` | Chunking, dedup, DLQ, Qdrant/BM25/RRF, RBAC, CRAG, PII/injection guards & eval |

> *Note: Tests exercising live external APIs (Open-Meteo, NASA POWER) or vector DBs (Qdrant) expect corresponding environment settings in `.env` / `backend/.env` and optional RAG packages installed.*

---

## 📡 API Reference (FastAPI)

| Method | Endpoint | Category | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Core | Service health status & timestamp |
| `POST` | `/api/predict`, `/api/predict/ensemble` | Flood ML | Run Super-Stack (`RF + XGBoost`), RF, or XGBoost prediction with depth tiers & conformal intervals |
| `POST` | `/api/predict/sectors-25` | Evacuation ML | Batch 25-feature RF/XGB/Ensemble scoring across 12 directional evacuation sectors |
| `POST` | `/api/predict/stress`, `/compare`, `/timeline`, `/explain` | Simulation & XAI | Hydrological stress-test formula, 3-model consensus compare, `+3h..+48h` lag, and XAI package |
| `POST`/`GET` | `/api/forecast/7-day`, `/7-day-climatology`, `/history` | Forecasting | 7-day probabilistic trajectory, 2-year climatology baseline, and persisted forecast ledger |
| `GET`/`POST` | `/api/location/accuracy`, `/api/location/7-day-forecast` | Location ML | Location-trained micro-catchment accuracy & 7-day trajectory |
| `GET` | `/api/model/performance`, `/detailed-analytics`, `/api/models/spatial-validation` | Diagnostics | Model metrics, confusion matrices, 25-feature SHAP report, and 32-basin spatial holdout |
| `GET`/`POST` | `/api/nasa/telemetry`, `/gpm-precipitation`, `/api/earth-engine/status`, `/api/geospatial/*`, `/api/flood-forecast/location` | Satellite & GIS | NASA POWER/GPM, GEE status, Sentinel-2/SRTM/Dynamic World extraction, weather, radar, shelters, authorities & CAP 1.2 dispatch |
| `GET`/`POST` | `/api/cyclone/active`, `/historical`, `/{id}/track`, `/{id}/coastal-exposure`, `/compound-flood-risk` | Cyclone (P5) | Live NIO watch, 8 historical tracks, RSMC cone GeoJSON, 28-district exposure & compound bridge |
| `POST`/`GET` | `/api/nlp/sos-analyze`, `/api/nlp/sos-feed` | NLP (P6) | SOS distress classification, Gazetteer NER, urgency scoring (`0–100`) & prioritized dispatch queue |
| `POST`/`GET`/`DEL` | `/api/rag/sop-query`, `/ingest/*`, `/documents*`, `/dlq`, `/storage-status`, `/backup`, `/ask`, `/ask/stream`, `/metrics`, `/cache/clear`, `/evaluate`, `/sessions/*` | Hardened RAG (P6) | Hybrid Qdrant/Chroma/FAISS + BM25 + RRF search, multi-source ingestion, CRAG SSE Q&A, guardrails & eval |
| `POST` | `/api/assistant/chat` | GenAI Copilot | FloodGuard AI powered by Google Gemini fallback chain + Multi-Source RAG + HydroNet 2.0 |
| `GET`/`POST` | `/api/alerts`, `/scoring`, `/multi-factor`, `/{id}/acknowledge`, `/audit-log`, `/api/reports/*` | Alerts & Reports | Multi-hazard alerts, debounce/escalation, citizen acks, rainfall impact & weekly reports |
| `GET`/`POST` | `/api/dataops/status`, `/validate`, `/run-pipeline`, `/quality-logs`, `/pipeline-runs`, `/curated-ground-truth`, `/api/system/circuit-breakers` | DataOps | 25-feature validation gate, pipeline runs, quality/lineage logs & circuit breaker telemetry |
| `GET`/`POST` | `/api/mlops/status`, `/drift-check`, `/retrain`, `/api/metrics/prometheus` | MLOps (P7) | Active model registry, 25-feature PSI/KS drift check, retraining trigger & OpenMetrics exposition |
| `POST`/`GET` | `/api/auth/*`, `/api/telemetry/*`, `/api/history/*`, `/api/stations`, `/api/gis/mira-bhayandar`, `/api/download/*` | Platform & Auth | User auth, station telemetry, citizen ground-truth, Mira Bhayandar GIS & APK/package links |

---

## 📂 Project Directory Structure

```text
DisasterRadar.ai/
├── Dockerfile                         # Root multi-stage container image (Phase 7)
├── docker-compose.yml                 # Backend (:8000), Postgres (:5432), Qdrant (:6333), Prometheus (:9090), Grafana (:3000)
├── fly.toml                           # Fly.io backend deployment configuration
├── .env.example                       # Root environment template
├── monitoring/
│   └── prometheus.yml                 # Prometheus scrape config targeting /api/metrics/prometheus
├── docs/
│   └── ARCHITECTURE_KNOWLEDGE_BASE.md # Detailed subsystem & knowledge graph documentation
├── backend/                           # FastAPI REST API Service
│   ├── Dockerfile                     # Fly.io-compatible backend Dockerfile
│   ├── main.py                        # FastAPI routes across all 7 phases
│   ├── config.py                      # Centralized environment & model path settings
│   ├── requirements.txt               # Backend Python dependencies
│   ├── data/
│   │   ├── ndma_imd_sop_corpus.json   # 8 official NDMA, IMD, INCOIS, NDRF & CWC SOP manuals
│   │   ├── historical_nio_cyclones.json # 8 verified IMD/IBTrACS NIO historical cyclones
│   │   └── indian_coastal_districts.json # 28-district Indian coastal exposure catalog
│   ├── models/
│   │   └── schemas.py                 # Pydantic request/response contracts
│   └── services/
│       ├── ensemble_predictor.py      # Calibrated Super-Stack (60% RF + 40% XGBoost) + conformal bounds
│       ├── predictor.py               # Native XGBoost inference engine
│       ├── rf_predictor.py            # Native JSON Random Forest traverser
│       ├── feature_engineering.py     # 25-feature physical transfer & inundation depth engine
│       ├── explainability.py          # Dynamic local attribution, 3-question & audio narrative engine
│       ├── hydrology.py               # Multi-horizon (+3h..+48h) kinematic runoff lag modeling
│       ├── timeseries_forecast.py     # 2-year climatology baseline & 7-day forecast trajectory
│       ├── location_training.py       # Location-specific micro-catchment accuracy & forecasts
│       ├── cyclone_ingestion.py       # Live GDACS/EONET/marine buoy tracking & IMD scale
│       ├── cyclone_intelligence.py    # 28-district coastal exposure & Compound Cyclone-to-Flood bridge
│       ├── geospatial_api.py          # Open-Meteo, RainViewer radar, OSM shelters & CAP 1.2 dispatch
│       ├── geospatial_feature_service.py # Coordinate/polygon 25-feature geospatial synthesizer
│       ├── earth_engine_service.py    # Google Earth Engine (Sentinel-2, SRTM 30m, Dynamic World)
│       ├── nasa_service.py            # NASA POWER & GPM IMERG 0.1° satellite telemetry
│       ├── dataops_service.py         # Unified DataOps validation, monotonicity, dedup & scheduler
│       ├── circuit_breaker.py         # External API resilience circuit breakers
│       ├── api_key_handlers.py        # External provider key & readiness management
│       ├── nlp_rag_engine.py          # SOS classifier, Gazetteer NER & Qdrant/Chroma/FAISS + BM25 + RRF
│       ├── rag_ingestion.py           # Multi-source connectors (PDF/DOCX/CSV/Web), versioning & DLQ
│       ├── rag_pipeline.py            # Query rewriting, CRAG, grounded Gemini generation & evaluation
│       ├── rag_guard.py               # Prompt-injection guard, PII redaction, TTL cache & metrics
│       ├── gemini_assistant.py        # FloodGuard Copilot (Gemini fallback chain + HydroNet 2.0)
│       ├── mlops_engine.py            # 25-feature PSI/KS drift detector, retraining & Prometheus
│       ├── alerts_service.py          # Multi-factor alert scoring, debounce & weekly reports
│       ├── stations.py                # Regional hydrological station telemetry
│       ├── gis_data.py                # Mira Bhayandar & regional GeoJSON risk layers
│       └── database.py                # SQLite WAL persistence (predictions, cyclones, forecasts, DataOps)
├── frontend/                          # React 18 + Vite 5 PWA Command Operating Center
│   ├── public/                        # PWA manifest.json, service worker (sw.js) & icons
│   ├── src/
│   │   ├── App.jsx                    # Application shell, location sync & multi-view router
│   │   ├── components/                # 12 operational views + Header, Sidebar, SplineAiGuardian, InstallAppModal
│   │   └── services/                  # api.js, evacuationAudio.js, evacuationIndexedDB.js, hydrologyProfiles.js
│   └── package.json
├── mobile/                            # Expo SDK 57 + React Native 0.86 Mobile App
│   ├── App.tsx, app.config.ts, eas.json
│   └── src/
│       ├── navigation/                # RootDrawer.tsx & drawer types (10 screens)
│       ├── screens/                   # Dashboard, PredictRisk, CycloneMonitor, GlobeGis, Evacuation, etc.
│       ├── components/                # Mobile dashboard, evacuation map, GIS & shared UI components
│       ├── services/                  # api.ts, geocoding.ts, offlineMaps.ts, speech.ts, csvExport.ts
│       └── store/                     # Zustand stores (useAppStore, useDataStore, useOfflineStore)
├── models/                            # ML Checkpoints & Evaluation Artifacts
│   ├── flood_model.json               # Native XGBoost model (140 trees, 25 features)
│   ├── random_forest_model.json       # Native Random Forest model (80 trees, 25 features)
│   ├── flood_net_best.pt              # PyTorch FloodNet weights
│   ├── scaler.pkl                     # Feature scaler for offline FloodNet pipeline
│   ├── feature_names.json             # Standardized 25-feature schema
│   ├── ensemble_metrics.json          # Super-Stack Ensemble metrics (91.88% acc, 0.9758 AUC)
│   ├── metrics.json                   # XGBoost metrics (92.32% acc, 0.9784 AUC)
│   ├── random_forest_metrics.json     # Random Forest metrics (91.01% acc, 0.9717 AUC)
│   ├── spatial_validation_benchmark.json # 32-basin spatial holdout benchmark (17,000 test samples)
│   └── shap_importance_report.json    # 25-feature TreeSHAP vs. expert reference benchmark
├── notebooks/                         # Jupyter Notebooks (01 to 05) + root disaster.ipynb
├── outputs/                           # Saved evaluation charts (ROC, confusion matrices, SHAP, epochs)
├── src/                               # Offline ML Training, Spatial Validation & Pipeline Scripts
│   ├── data/                          # MODIS & catchment dataset loaders & preprocessing
│   ├── features/                      # Offline feature engineering
│   └── models/                        # XGBoost, Random Forest, FloodNet & spatial validation trainers
├── tests/                             # Automated Pytest Suite (16 test modules, 92 tests)
└── README.md                          # Project documentation
```

---

## 🔄 Git Workflow & Remote Pushing

To push new commits from your local environment to GitHub:

```powershell
cd d:\DisasterRadar
git status
git push origin main
```

> **Remote Repository:** [https://github.com/Shashank101-aiml/DisasterRadar.ai.git](https://github.com/Shashank101-aiml/DisasterRadar.ai.git)

---

## 📜 License
This project is open-source under the [MIT License](LICENSE).
