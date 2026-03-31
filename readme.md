# EcoVision — Environmental Risk Prediction & Sustainability Dashboard

EcoVision is a modular Python system that predicts Urban Heat Island (UHI) intensity, flood risk probability, and plastic waste hotspot locations across geographic regions. Predictions are served through a FastAPI backend, visualized in a Streamlit dashboard, and explained at both global and instance level using SHAP and LIME.

---

## Architecture

The system is split into six decoupled layers, each independently testable:

```
Data Layer          → raw + processed CSVs, simulated fallback data
Preprocessing       → per-domain ingestion scripts (UHI, flood, plastic)
ML Layer            → three independent trained models
Explainability      → SHAP (global) + LIME (instance-level) wrappers
Backend API         → FastAPI + SQLite for prediction persistence
Dashboard           → Streamlit frontend, Folium maps, route planner
```

`run_ecovision.py` bootstraps the FastAPI server (via Uvicorn) and launches the Streamlit process together.

---

## Models

Three separate models, one per environmental domain:

**Urban Heat Island (`models/uhi_model.py`):** Trained on surface temperature, impervious cover, vegetation index, and population density features. Outputs a continuous UHI intensity value rendered as a heatmap over the selected region.

**Flood Risk (`models/flood_model.py`):** Predicts flood probability from elevation, precipitation, soil saturation, and drainage features. Output is a per-location probability score (0–1), visualized as a risk distribution map.

**Plastic Waste (`models/plastic_model.py`):** Classifies waste hotspot density from country/region-level waste generation, mismanagement rate, and coastal proximity features. Feeds directly into the route optimizer.

All three models are pre-trained and serialized. Retraining is optional via `training/train_*_model.py` scripts if you swap in new datasets.

---

## Explainability Layer

`explainability/shap_explainer.py` wraps TreeExplainer (or KernelExplainer for non-tree models) to produce global feature importance plots and per-prediction waterfall charts. `explainability/lime_explainer.py` handles instance-level tabular explanations — given a single prediction input, LIME perturbs the feature space and fits a local linear approximation to explain that specific output.

Both explainers are exposed via API endpoints and rendered inline in the dashboard.

---

## Backend API

FastAPI server defined in `backend/api.py`. SQLite persistence via `backend/database.py` stores prediction results against input coordinates/parameters, enabling the "location pinning" feature — previously computed predictions are retrieved from DB rather than re-inferred.

`backend/schemas.py` holds Pydantic request/response models for all three prediction endpoints.

---

## Plastic Collection Route Optimizer

`utils/plastic_route_optimization.py` takes a set of user-pinned waste hotspot coordinates and computes an optimized collection route. The implementation uses a nearest-neighbor heuristic (or similar TSP approximation) over the hotspot graph. Routes are rendered on a Folium map embedded in the Streamlit dashboard via `streamlit-folium`.

---

## Data

Four source datasets from Kaggle:

- [Global Plastic Waste 2023 (country-wise)](https://www.kaggle.com/datasets/prajwaldongre/global-plastic-waste-2023-a-country-wise-analysis)
- [Urban Heat Island Analysis](https://www.kaggle.com/code/devraai/urban-heat-island-analysis-prediction/input)
- [Flood Prediction Dataset](https://www.kaggle.com/datasets/naiyakhalid/flood-prediction-dataset)
- [Urban Flood Risk — Global City Analysis 2025](https://www.kaggle.com/datasets/pratyushpuri/urban-flood-risk-data-global-city-analysis-2025)

Place downloaded files in `data/raw/` (`.csv` or `.xlsx`). If real data is absent, ingestion scripts fall back to statistically realistic simulated data generated in `data/simulated/`.

---

## Getting Started

```bash
git clone https://github.com/rushilch/ecovision.git
cd ecovision
python -m venv venv
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

pip install -r req.txt
# If anything is missing:
pip install streamlit fastapi uvicorn shap lime folium streamlit-folium geopy
```

**Preprocessing** (run once per dataset):
```bash
python preprocessing/ingest_uhi.py
python preprocessing/ingest_flood.py
python preprocessing/ingest_plastic.py
# Outputs cleaned data to data/processed/
```

**Launch:**
```bash
python run_ecovision.py
# Dashboard → http://localhost:8501
# API       → http://localhost:8000
```

---

## Project Structure

```
ecovision/
├── data/
│   ├── raw/                        # Source datasets
│   ├── processed/                  # Cleaned, feature-engineered outputs
│   └── simulated/                  # Fallback generated data
├── preprocessing/
│   ├── ingest_uhi.py
│   ├── ingest_flood.py
│   └── ingest_plastic.py
├── models/
│   ├── uhi_model.py
│   ├── flood_model.py
│   └── plastic_model.py
├── training/
│   ├── train_uhi_model.py
│   ├── train_flood_model.py
│   └── train_plastic_model.py
├── explainability/
│   ├── shap_explainer.py           # Global + local SHAP
│   └── lime_explainer.py           # Instance-level tabular LIME
├── backend/
│   ├── api.py                      # FastAPI routes
│   ├── database.py                 # SQLite persistence, location pinning
│   └── schemas.py                  # Pydantic models
├── utils/
│   ├── geo_utils.py
│   ├── recommendations.py          # Actionable insight generation
│   └── plastic_route_optimization.py
├── dashboard/
│   └── app.py                      # Streamlit UI, Folium maps
├── run_ecovision.py                # Unified launcher
└── req.txt
```

---

## Known Limitations & Design Notes

- **Simulated data fallback:** When real datasets are absent, models train on generated proxies. Prediction accuracy in this mode reflects synthetic distributions, not ground truth — clearly label any demo outputs accordingly.
- **Route optimizer complexity:** The current TSP heuristic is non-optimal for large hotspot sets. For more than ~20 pins, solution quality degrades. OR-Tools' VRP solver would be a drop-in improvement.
- **Synchronous inference:** FastAPI endpoints run model inference synchronously on the main thread. For concurrent requests, move inference to a thread pool executor (`run_in_executor`) or a background task queue.
- **SQLite for persistence:** Suitable for single-user demo use. Any multi-user or concurrent write scenario needs Postgres.
- **SHAP/LIME compute cost:** KernelExplainer in particular is slow on high-dimensional inputs. Cache explanation outputs per prediction ID in the DB to avoid recomputation on repeated views.

---

## Stack

| Layer | Implementation |
|---|---|
| Backend | Python 3.10+, FastAPI, Uvicorn, SQLite |
| ML | Scikit-learn (model-dependent), NumPy, Pandas |
| Explainability | SHAP, LIME |
| Geospatial | Folium, streamlit-folium, Geopy |
| Dashboard | Streamlit |
| Data | Kaggle CSVs + simulated fallback |
