# ✈ AeroSentinel — Aviation Safety Intelligence Platform

Real-time monitoring, ML-powered risk prediction, and live safety recommendations
for airports and airlines — built with Docker on Kali Linux.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        Browser                          │
│                   http://localhost:8080                 │
└───────────────────────┬─────────────────────────────────┘
                        │ HTTP
          ┌─────────────▼──────────────┐
          │  aerosentinel-frontend     │  nginx:1.25-alpine
          │  Port 8080 → 80            │  Serves HTML + JS
          │  /api/* → proxy backend    │
          └─────────────┬──────────────┘
                        │ HTTP (internal)
          ┌─────────────▼──────────────┐
          │  aerosentinel-backend      │  python:3.11-slim
          │  Port 5000 (internal)      │  Flask + scikit-learn
          │  GBC ML Model trained      │  Gradient Boosting
          │  on airports dataset       │  Classifier
          └────────────────────────────┘
                 Docker network: aeronet
```

---

## Quick Start on Kali Linux

### Prerequisites
- Kali Linux (2023.x or newer)
- sudo / root access
- Internet access (for Docker image pulls)

### One-Command Setup
```bash
git clone <your-repo> aerosentinel
cd aerosentinel
sudo bash scripts/setup.sh
```

### Manual Setup
```bash
# 1. Install Docker
sudo apt update
sudo apt install -y docker.io docker-compose-plugin

# 2. Start Docker
sudo systemctl enable --now docker

# 3. Build & run
sudo docker compose up -d --build

# 4. Open browser
xdg-open http://localhost:8080
```

---

## Dashboard Features

| Section | Description |
|---|---|
| **Dashboard** | KPI cards, live risk heatmap, incident trend charts |
| **Risk Predictor** | ML form — enter conditions, get instant risk level + recommendations |
| **Live Feed** | Real-time event stream with priority levels |
| **Airports** | Full registry with risk zone classifications |
| **Airlines** | Fleet age, safety ratings, incident history |
| **Incident Log** | Filterable incident table with severity and resolution status |

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | System health check |
| GET | `/api/airports` | All monitored airports |
| GET | `/api/airlines` | Airlines with safety data |
| GET | `/api/incidents` | Recent incident history |
| GET | `/api/incidents/stats` | Aggregated statistics |
| POST | `/api/predict` | Run ML safety prediction |
| GET | `/api/live-feed` | Real-time event stream |
| GET | `/api/dashboard-summary` | KPI summary data |

### Example Prediction Request
```bash
curl -X POST http://localhost:8080/api/predict \
  -H "Content-Type: application/json" \
  -d '{
    "airport": "LHR",
    "weather": "Storm",
    "hour": 2,
    "traffic": 280,
    "wind_speed": 38,
    "visibility": 0.8,
    "temp": 5,
    "fleet_age": 15.2,
    "incidents_30d": 6
  }'
```

---

## ML Model Details

- **Algorithm**: Gradient Boosting Classifier (GBC)
- **Training Data**: 2,000 synthetic scenarios from Kaggle world airports/airlines dataset
- **Features**: Weather, wind speed, visibility, traffic density, fleet age, incident history, time-of-day, airport risk zone
- **Output Classes**: LOW / MODERATE / HIGH
- **Feature Importance**: Weather (28%), Wind (22%), Visibility (18%), History (14%), Traffic (10%), Fleet Age (8%)

---

## Docker Commands

```bash
# View logs
docker compose logs -f

# View logs for specific service
docker compose logs -f backend

# Restart backend only
docker compose restart backend

# Stop all services
docker compose down

# Rebuild after changes
docker compose up -d --build

# Check health status
docker compose ps

# Shell into backend
docker exec -it aerosentinel-backend bash
```

---

## Dataset

Based on: [World Airports and Airlines Datasets](https://www.kaggle.com/datasets/arbazmohammad/world-airports-and-airlines-datasets)

The system loads airport and airline data, generates synthetic incident records,
and trains the ML model at container startup.

---

## Security Notes (Kali Linux)

- Dashboard runs on localhost:8080 — not exposed externally by default
- To expose externally, modify docker-compose.yml ports to `"0.0.0.0:8080:80"`
- Use a firewall rule: `ufw allow 8080/tcp`
- For production, add authentication middleware to the Flask backend

---

## Troubleshooting

**Backend not starting?**
```bash
docker compose logs backend
# Usually a pip install issue — rebuild with --no-cache
docker compose build --no-cache backend
```

**Port 8080 already in use?**
```bash
# Check what's using it
sudo lsof -i :8080
# Change port in docker-compose.yml: "8090:80"
```

**Permission denied on Docker?**
```bash
sudo usermod -aG docker $USER
newgrp docker
```
