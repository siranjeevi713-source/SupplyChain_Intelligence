# AI-Powered Smart Supply Chain System

A comprehensive, end-to-end Smart Supply Chain platform featuring Digital Twin simulation, Multi-Agent decision making, and real-time ML-powered telemetry.

## 🚀 Key Features

- **Live Fleet Tracking**: Real-time GPS simulation with 2-second telemetry ticks.
- **Predictive AI**: ML models (sklearn) for predicting delivery delays, traffic levels, and equipment anomalies.
- **Multi-Agent System (MAS)**: Autonomous agents (Truck, Weather, Route, Fuel) coordinated to make optimal decisions.
- **Digital Twin**: Simulate multiple route scenarios using current fleet state.
- **Self-Healing**: Automated rerouting and alerting when high-risk scenarios are detected.
- **Executive Dashboard**: Real-time visualization using Leaflet maps and glassmorphic UI.

## 🛠️ Technology Stack

- **Backend**: FastAPI (Python), SQLAlchemy, Pydantic, Scikit-Learn.
- **Frontend**: Vanilla JS, Leaflet.js, CSS3 (Modern dark theme).
- **Infrastructure**: Docker, Docker Compose, SQLite.

## 🏃 How to Run

### Method 1: Docker (Recommended)

1. Ensure you have Docker and Docker Compose installed.
2. Run the following command in the root directory:
   ```bash
   docker-compose up --build
   ```
3. Access the dashboard at `http://localhost:3000`.
4. **Login Credentials**:
   - Username: `admin`
   - Password: `password`
5. API docs available at `http://localhost:8000/docs`.

### Method 2: Local Development

1. Install dependencies:
   ```bash
   pip install -r backend/requirements.txt
   ```
2. Train ML models:
   ```bash
   python ml_models/train_model.py
   ```
3. Run the pipeline script:
   ```bash
   python scripts/run_pipeline.py
   ```
4. Access the dashboard at `http://localhost:8000/static/index.html`.

## 📁 Project Structure

- `backend/`: FastAPI application and business logic.
- `frontend/`: Dashboard UI files.
- `ml_models/`: Training scripts and model loading logic.
- `scripts/`: Data simulation and pipeline management.
- `data/`: CSV storage for historical/simulated data.
