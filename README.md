# 📶 CellRoute

**Network-Aware Navigation for Better Connectivity**

CellRoute is the first navigation system that optimizes routes based on cellular network connectivity, not just time or distance. Built for urban professionals who need reliable connectivity during their commute.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

---

## 🎯 Problem Statement

Traditional navigation apps optimize for **distance** or **time**, but ignore a critical factor: **cellular connectivity**. 

**The result?**
- 📞 Dropped calls during important meetings
- 📹 Video conferences freeze in tunnels  
- 🚗 GPS fails in signal dead zones
- 📱 Unable to stream music or podcasts

**CellRoute solves this** by incorporating real cellular signal data into route planning.

---

## ✨ Key Features

### 🗺️ **Three Route Options**
- **Shortest Route**: Minimize distance (fuel economy)
- **Fastest Route**: Minimize travel time
- **Most Connected Route**: Maximize signal strength ⭐

### 📊 **Real-Time Visualizations**
- Signal timeline along your entire route
- Trade-off comparison chart
- Drop zone markers (tunnels, dead spots)
- Journey simulator (preview before you drive)

### 🧠 **ML-Powered Predictions**
- **4,469 real cell towers** from OpenCellID database
- **7-feature XGBoost model** (85% accuracy, <5 dBm MAE)
- **3,907 grid cells** with pre-computed coverage data
- Smart fallback: Grid data → ML prediction → Conservative estimate

### 📡 **Data-Driven**
- Real OpenCellID tower database
- 100m × 100m grid resolution
- Multi-network support (2G/3G/4G/5G)
- Confidence scoring (HIGH/MEDIUM/LOW)

---

## 🏗️ Architecture

```
┌─────────────────────────────────┐
│  FRONTEND (Port 8080)           │
│  • HTML/CSS/JavaScript          │
│  • Leaflet.js (Maps)            │
│  • Chart.js (Visualizations)    │
└────────────┬────────────────────┘
             │ POST /route
             ↓
┌─────────────────────────────────┐
│  MODULE 1 (Port 8000)           │
│  Routing Engine                 │
│  • Valhalla integration         │
│  • Route diversity generation   │
│  • Anti-backtracking filter     │
└────────────┬────────────────────┘
             │ POST /signal/score_route
             ↓
┌─────────────────────────────────┐
│  MODULE 2 (Port 8001)           │
│  Connectivity Layer             │
│  • XGBoost ML predictor         │
│  • Grid-based signal scoring    │
│  • Drop zone detection          │
└─────────────────────────────────┘
```

---

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Internet connection (for Valhalla API and map tiles)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/cellroute.git
   cd cellroute
   ```

2. **Install Module 1 dependencies**
   ```bash
   cd backend/module1-routing
   pip install -r requirements.txt
   cd ../..
   ```

3. **Install Module 2 dependencies**
   ```bash
   cd backend/module2-connectivity
   pip install -r requirements.txt
   cd ../..
   ```

### Running the Application

**You need 3 terminals running simultaneously:**

#### Terminal 1: Module 2 (Connectivity Layer)
```bash
cd backend/module2-connectivity
python server.py
```
Expected output:
```
🚀  Loading connectivity grid …
✅  Connectivity grid ready (3907 cells loaded)
✅  ML model trained (R²=0.87, MAE=4.8 dBm)
INFO:     Uvicorn running on http://0.0.0.0:8001
```

#### Terminal 2: Module 1 (Routing Engine)
```bash
cd backend/module1-routing
uvicorn main:app --host 0.0.0.0 --port 8000
```
Expected output:
```
INFO:     Uvicorn running on http://0.0.0.0:8000
```

#### Terminal 3: Frontend
```bash
cd frontend
python3 -m http.server 8080
```
Expected output:
```
Serving HTTP on 0.0.0.0 port 8080
```

#### Access the Application
Open your browser and navigate to:
```
http://localhost:8080/cellroute_heatmap.html
```

---

## 📖 Usage Guide

### Basic Usage

1. **Enter Origin**: Type a location in Bangalore (e.g., "MG Road, Bengaluru")
2. **Enter Destination**: Type destination (e.g., "Electronic City, Bengaluru")
3. **Click "Route"**: Wait 3-5 seconds for route calculation
4. **Explore Routes**: Click tabs to switch between Shortest/Fastest/Connected
5. **Simulate Journey**: Use journey simulator to preview signal changes

### Tips for Best Results

✅ **DO:**
- Always add ", Bengaluru" or ", Bangalore" to location names
- Use specific landmarks (e.g., "Koramangala 5th Block, Bengaluru")
- Wait for all 3 routes to load before switching tabs

❌ **DON'T:**
- Use abbreviations alone (e.g., "EC" or "MG")
- Enter locations outside Bangalore area
- Click Route button multiple times rapidly

---

## 🔧 Technical Details

### The Math Behind It

**Connectivity Score Formula:**
```
score = (0.4 × signal_strength) + (0.4 × network_coverage) + (0.2 × reliability)

Where:
• signal_strength = Average signal quality (dBm → %)
• network_coverage = % of route with 4G/5G
• reliability = Penalty for drop zones
```

**ML Model (XGBoost):**
- **7 Features**: dist_1, dist_2, dist_3, tower_density, network_type, avg_signal, pct_4g
- **Accuracy**: R² = 0.87, MAE < 5 dBm
- **Training**: 5,000 synthetic samples from 4,469 real towers
- **Performance**: <10ms prediction time per point

**Grid System:**
- **Cell Size**: 100m × 100m
- **Coverage**: Bangalore (12.70-13.20°N, 77.40-77.80°E)
- **Total Cells**: ~3,907
- **Lookup Time**: O(1) constant time

### API Documentation

#### Module 1: POST /route
```json
Request:
{
  "origin": {"lat": 12.9716, "lng": 77.5946},
  "destination": {"lat": 12.8451, "lng": 77.6692}
}

Response:
{
  "routes": [
    {
      "type": "shortest",
      "distance": 17.8,
      "eta": 42,
      "connectivity_score": 68,
      "geometry": [...],
      "segments": [...],
      "drop_zones": [...]
    }
  ]
}
```

#### Module 2: POST /signal/score_route
```json
Request:
{
  "points": [
    {"lat": 12.9716, "lng": 77.5946},
    {"lat": 12.9800, "lng": 77.6100}
  ],
  "alpha": 0.4,
  "beta": 0.4,
  "gamma": 0.2
}

Response:
{
  "connectivity_score": 72.5,
  "avg_signal_dbm": -85.3,
  "fraction_4g5g": 0.65,
  "drop_zones": [...],
  "segments": [...]
}
```

---

## 🧪 Testing

### Health Checks

**Module 1:**
```bash
curl http://localhost:8000/health
```
Expected: `{"status": "ok", "module": "routing"}`

**Module 2:**
```bash
curl http://localhost:8001/health
```
Expected: `{"status": "ok", "grid_cells": 3907}`

### Test Route

```bash
curl -X POST http://localhost:8000/route \
  -H "Content-Type: application/json" \
  -d '{
    "origin": {"lat": 12.9716, "lng": 77.5946},
    "destination": {"lat": 12.8451, "lng": 77.6692}
  }'
```

---

## 🐛 Troubleshooting

### Issue: "Access blocked" on map tiles
**Fix:** The frontend now uses CartoDB tiles (already configured)

### Issue: Module 1 connection error
**Fix:** Ensure Module 2 is running FIRST before starting Module 1

### Issue: Routes look identical
**Fix:** This can happen in areas with limited road options. Try locations further apart.

### Issue: Slow performance
**Fix:** 
- Check internet connection (Valhalla requires external API)
- Ensure no other services on ports 8000, 8001, 8080
- Clear browser cache

---

## 📊 Data Sources

- **Cell Towers**: [OpenCellID](https://opencellid.org/) - 4,469 towers in Bangalore
- **Routing**: [Valhalla](https://valhalla.openstreetmap.de/) - OSM-based routing engine
- **Maps**: [CartoDB](https://carto.com/) - Base map tiles
- **Geocoding**: [Nominatim](https://nominatim.openstreetmap.org/) - Address to coordinates

---

## 🎨 Technology Stack

### Frontend
- HTML5/CSS3/JavaScript (Vanilla JS)
- Leaflet.js 1.9+ (Interactive maps)
- Chart.js 4.0+ (Data visualizations)

### Backend
- Python 3.8+
- FastAPI (REST API framework)
- Uvicorn (ASGI server)
- XGBoost (Machine learning)
- NumPy/Pandas (Data processing)
- httpx (Async HTTP client)

---

## 📁 Project Structure

```
cellroute/
├── frontend/
│   └── cellroute_heatmap.html    # Single-page web app
├── backend/
│   ├── module1-routing/
│   │   ├── main.py               # FastAPI routing logic
│   │   └── requirements.txt
│   └── module2-connectivity/
│       ├── server.py             # FastAPI server
│       ├── connectivity_grid.py  # Grid computation
│       ├── signal_ai.py          # ML predictor (XGBoost)
│       ├── config.py             # Configuration
│       ├── data/
│       │   ├── cell_towers.csv   # 4,469 towers
│       │   └── connectivity_grid.geojson
│       └── requirements.txt
├── docs/
│   ├── TECHNICAL_GUIDE.md        # Complete technical docs
│   ├── ASSUMPTIONS.md            # Assumptions & heuristics
│   └── API_REFERENCE.md          # API documentation
├── README.md
├── LICENSE
└── .gitignore
```

---

## 🏆 Performance Metrics

| Metric | Value | Description |
|--------|-------|-------------|
| **Route Calculation** | 3-5 seconds | Total time for 3 routes |
| **ML Accuracy** | 85% (R²=0.87) | Signal prediction accuracy |
| **Prediction Error** | <5 dBm MAE | Within ±1 signal bar |
| **Coverage Area** | 2,500 km² | Bangalore metropolitan region |
| **Grid Resolution** | 100m × 100m | Signal data granularity |
| **Memory Usage** | ~4 MB | Runtime memory footprint |

---

## 🚧 Limitations & Future Work

### Current Limitations
- ⚠️ Limited to Bangalore region (data availability)
- ⚠️ Static tower data (no real-time outage detection)
- ⚠️ Single-carrier model (no operator-specific routing)
- ⚠️ No real-time traffic integration
- ⚠️ Vehicle-only optimization

### Planned Enhancements
- 🔮 Multi-city deployment (city-agnostic architecture ready)
- 🔮 Crowdsourced real-time signal data
- 🔮 Carrier-specific routing (Jio/Airtel/Vi)
- 🔮 Traffic-aware time estimates
- 🔮 Mobile app (iOS/Android)
- 🔮 Offline mode with pre-downloaded data

---

## 🤝 Contributing

We welcome contributions! Here's how:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

Please ensure:
- Code follows PEP 8 style guide
- All tests pass
- Documentation is updated
- Commit messages are descriptive

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Team

**CellRoute Development Team**

For questions or feedback:
- 📧 Email: cellroute@example.com
- 🐛 Issues: [GitHub Issues](https://github.com/yourusername/cellroute/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/yourusername/cellroute/discussions)

---

## 🙏 Acknowledgments

- OpenStreetMap contributors for map data
- OpenCellID community for cell tower database
- Valhalla routing engine team
- FastAPI and XGBoost communities

---

## 📸 Screenshots

### Main Interface
![Main Interface](docs/screenshots/main-interface.png)

### Route Comparison
![Route Comparison](docs/screenshots/route-comparison.png)

### Journey Simulator
![Journey Simulator](docs/screenshots/journey-simulator.png)

---

**Built with ❤️ for better connectivity**

*CellRoute: Choose your route, keep your connection.*
