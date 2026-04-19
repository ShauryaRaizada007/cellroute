# Module 2: Connectivity Layer

Machine learning-powered cellular signal prediction and scoring engine.

## Purpose

- Predict signal strength using 7-feature XGBoost model
- Score routes based on connectivity metrics
- Detect drop zones (tunnels, dead spots)
- Provide confidence-weighted predictions

## API Endpoints

### POST /signal/score_route
Score a route based on cellular connectivity.

**Request:**
```json
{
  "points": [
    {"lat": 12.9716, "lng": 77.5946},
    {"lat": 12.9800, "lng": 77.6100}
  ],
  "alpha": 0.4,
  "beta": 0.4,
  "gamma": 0.2
}
```

**Response:**
```json
{
  "connectivity_score": 72.5,
  "avg_signal_dbm": -85.3,
  "fraction_4g5g": 0.65,
  "drop_zones": [...],
  "segments": [
    {
      "lat": 12.9716,
      "lng": 77.5946,
      "signal": -85,
      "color": "green",
      "network_type": "LTE",
      "confidence": 0.9
    }
  ]
}
```

### GET /health
Health check endpoint.

**Response:**
```json
{
  "status": "ok",
  "grid_cells": 3907,
  "towers": 4469,
  "ml_ready": true,
  "model_accuracy": 0.87
}
```

### GET /signal/towers
Get all cell tower locations (for visualization).

**Response:**
```json
{
  "towers": [
    {
      "lat": 12.9716,
      "lng": 77.5946,
      "signal": -78,
      "network": "LTE",
      "operator": "Jio"
    }
  ],
  "count": 4469
}
```

## Key Components

### 1. Grid System (`connectivity_grid.py`)

100m × 100m grid cells covering Bangalore:
```python
lat_cell = int((lat - LAT_MIN) / DEG_PER_100M)
lng_cell = int((lng - LNG_MIN) / DEG_PER_100M)
```

Each cell stores:
- Average signal strength (dBm)
- Dominant network type (2G/3G/4G/5G)
- Sample count (for confidence)
- Fraction of 4G/5G towers

### 2. ML Model (`signal_ai.py`)

**XGBoost Regressor** with 7 features:
1. `dist_1` - Distance to nearest tower (km)
2. `dist_2` - Distance to 2nd nearest tower (km)
3. `dist_3` - Distance to 3rd nearest tower (km)
4. `tower_density` - Towers within 1km radius
5. `network_encoded` - Network type (2G=1, 3G=2, 4G=3, 5G=4)
6. `avg_nearby_signal` - Mean signal of 3 nearest towers
7. `pct_4g` - Percentage of 4G/5G towers nearby

**Performance:**
- Accuracy: R² = 0.87
- Error: MAE < 5 dBm
- Training: 5,000 synthetic samples
- Inference: <10ms per prediction

### 3. Scoring Logic

**Composite Score Formula:**
```
score = (α × signal) + (β × coverage) + (γ × reliability)

Where:
α = 0.40  (signal strength weight)
β = 0.40  (4G/5G coverage weight)
γ = 0.20  (drop zone penalty weight)
```

**Components:**
- **Signal Score**: Average signal quality (dBm → %)
- **Coverage Score**: Fraction of route with 4G/5G
- **Reliability Score**: Penalty for drop zones (0.1 per zone)

### 4. Drop Zone Detection

**Criteria:**
- Continuous signal < -95 dBm for ≥150 meters
- Known tunnel locations (pre-defined coordinates)

**Known Tunnels:**
- MG Road underpass: (12.9716, 77.5946)
- Trinity Circle underpass: (12.9784, 77.5713)
- Silk Board tunnel: (12.8995, 77.6700)

## Dependencies

- `fastapi` - Web framework
- `uvicorn` - ASGI server
- `xgboost` - ML model
- `scikit-learn` - ML utilities
- `numpy` - Numerical computing
- `pandas` - Data processing
- `scipy` - KD-Tree spatial indexing

## Data Files

### `data/cell_towers.csv`
Cell tower locations from OpenCellID (4,469 towers).

Columns:
- `lat`, `lng` - Tower coordinates
- `radio` - Network type (GSM, UMTS, LTE, NR)
- `mcc`, `mnc` - Mobile country/network codes
- `averageSignal` - Signal strength (dBm)
- `samples` - Number of measurements

### `data/connectivity_grid.geojson`
Pre-computed grid (optional, auto-generated if missing).

### `data/signal_predictor_model.pkl`
Trained XGBoost model (auto-generated on first run).

## Configuration (`config.py`)

```python
BANGALORE_BBOX = {
    "lat_min": 12.70,
    "lat_max": 13.20,
    "lng_min": 77.40,
    "lng_max": 77.80,
}

GRID_SIZE_M = 100  # Grid cell size in meters
```

## Running

```bash
python server.py
```

On startup:
1. Loads cell tower data (4,469 towers)
2. Builds grid (3,907 cells)
3. Trains ML model (if not cached)
4. Starts server on port 8001

## Performance

- Grid cell lookup: O(1) constant time
- Tower search (KD-Tree): O(log n) ≈ 12 comparisons
- ML prediction: <10ms per point
- Route scoring (120 points): ~600ms

## Memory Usage

- Cell towers: ~1 MB
- Grid data: ~2 MB
- KD-Tree: ~0.5 MB
- ML model: ~0.3 MB
- **Total: ~4 MB**

## Confidence Levels

Predictions tagged with confidence:
- **HIGH** (0.98): ≥3 tower samples in cell
- **MEDIUM** (0.85): 1-2 tower samples
- **LOW** (0.70): No tower data, using neighbors
- **AI_INFERRED** (0.80): ML model prediction

## Testing

```bash
# Health check
curl http://localhost:8001/health

# Score a simple route
curl -X POST http://localhost:8001/signal/score_route \
  -H "Content-Type: application/json" \
  -d '{
    "points": [
      {"lat": 12.9716, "lng": 77.5946},
      {"lat": 12.9800, "lng": 77.6100}
    ]
  }'

# Get all towers
curl http://localhost:8001/signal/towers
```

## Extending to Other Cities

1. Download OpenCellID data for target city
2. Export as CSV with required columns
3. Replace `data/cell_towers.csv`
4. Update `BANGALORE_BBOX` in `config.py`
5. Delete cached model: `rm data/signal_predictor_model.pkl`
6. Restart server (will rebuild grid and retrain model)

## Troubleshooting

**Issue: "Model accuracy low"**
- Ensure cell tower data has signal values
- Check that towers are within bounding box
- Increase training samples in `signal_ai.py`

**Issue: "Grid cells = 0"**
- Verify bounding box coordinates
- Check cell tower CSV has lat/lng columns
- Ensure at least some towers in coverage area
