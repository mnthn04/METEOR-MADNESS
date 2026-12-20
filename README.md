# Meteor Madness — Asteroid Tracking, Keplerian Orbit & Impact Simulator

An asteroid collision trajectory, orbital mechanics, and environmental impact prediction platform integrating **NASA Open APIs (NeoWs & APOD)**, **USGS Earthquake hazard data**, **Keplerian orbital dynamics**, and **Scikit-learn ML predictions** in a **Django + Django REST Framework** web application.

---

## Key Features

- **NASA NEO & APOD Integration (`simulation/views.py`):** Fetches real-time Near-Earth Object orbital data and NASA's Astronomy Picture of the Day.
- **Keplerian Orbital Mechanics (`simulation/keplerian_orbit.py`):** Computes orbital trajectories, close-approach parameters, and real-time collision risk analysis.
- **Impact Physics & Damage Modeling (`simulation/simulation_engine.py`, `collision_calculator.py`):** Estimates kinetic energy (megatons TNT), crater diameter/depth, blast damage radii, thermal effects, seismic magnitude, and ocean tsunami risk.
- **USGS Seismic Hazard Correlation (`simulation/usgs_data.py`):** Cross-references impact coordinates against real-time earthquake data, Ring of Fire / Alpide belts, and tsunami zones.
- **Machine Learning Predictions (`simulation/ml_predictor.py`):** Predicts impact location risk and timeline attributes with Scikit-learn & NumPy.
- **Interactive Web Portal & REST API:** Multi-page UI (`Home`, `Asteroids`, `Earthquakes`, `Simulator`, `APOD`) plus JSON endpoints under `/api/`.

---

## Documentation & Guides

Detailed engineering guides live inside `meteor_madness/` and the presentation deck at the root:

- **Quick Start:** [`meteor_madness/QUICKSTART.md`](meteor_madness/QUICKSTART.md)
- **Complete Feature Reference:** [`meteor_madness/FEATURES.md`](meteor_madness/FEATURES.md)
- **Keplerian Orbital Mechanics:** [`meteor_madness/KEPLERIAN_ORBITAL_MECHANICS.md`](meteor_madness/KEPLERIAN_ORBITAL_MECHANICS.md) & [`meteor_madness/KEPLERIAN_QUICKSTART.md`](meteor_madness/KEPLERIAN_QUICKSTART.md)
- **ML Prediction & Simulation Guides:** [`meteor_madness/ML_PREDICTION_GUIDE.md`](meteor_madness/ML_PREDICTION_GUIDE.md), [`meteor_madness/SIMULATION_GUIDE.md`](meteor_madness/SIMULATION_GUIDE.md)
- **API Documentation:** [`meteor_madness/API_DOCUMENTATION.md`](meteor_madness/API_DOCUMENTATION.md)
- **Presentation Deck:** [`CODESPHERES_Meteor_Madness.pptx`](CODESPHERES_Meteor_Madness.pptx)

---

## Getting Started

1. **Install dependencies:**
   ```bash
   cd meteor_madness
   python -m venv .venv
   # Activate venv (Windows: .venv\Scripts\activate | macOS/Linux: source .venv/bin/activate)
   pip install -r requirements.txt
   ```

2. **Set environment variables (optional — defaults to NASA `DEMO_KEY`):**
   ```bash
   export NASA_API_KEY=your_nasa_api_key_here
   export DJANGO_SECRET_KEY=your_django_secret_key_here
   ```

3. **Initialize database & run the server:**
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```
   Open `http://127.0.0.1:8000/` in your browser.

---

## Key API Endpoints

- `GET /api/asteroids/` — Fetch Near-Earth Object data from NASA NeoWs
- `POST /api/simulate/` & `GET /api/impact-calc/` — Run full or quick impact calculations
- `GET /api/earthquakes/` & `GET /api/assess-location/` — USGS seismic & location risk checks
- `GET /api/ml/asteroids/<neo_id>/predictions/` — ML-based impact risk predictions
- `GET /api/keplerian/trajectory/` & `GET /api/keplerian/realtime-impact/` — Keplerian orbital analysis

---

## Tech Stack

- **Backend & ML:** Python, Django 5.2, Django REST Framework, Scikit-learn, NumPy, Requests
- **Data Sources:** NASA NeoWs API, NASA APOD API, USGS Earthquake API
- **Frontend:** Django Templates, Tailwind CSS (CDN), Font Awesome
