# 🛠️ CellRoute Setup Guide

Complete installation and setup instructions for CellRoute.

---

## 📋 Prerequisites

### Required Software

1. **Python 3.8 or higher**
   ```bash
   python3 --version  # Should be 3.8+
   ```
   If not installed: [Download Python](https://www.python.org/downloads/)

2. **pip (Python package manager)**
   ```bash
   pip3 --version
   ```
   Usually comes with Python. If missing:
   ```bash
   python3 -m ensurepip --upgrade
   ```

3. **Internet connection**
   - Required for Valhalla routing API
   - Required for map tiles
   - Required for geocoding

### Optional (Recommended)

- **Virtual environment** (to isolate dependencies)
- **Git** (for version control)

---

## 🚀 Installation Steps

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/cellroute.git
cd cellroute
```

---

### Step 2: Set Up Module 2 (Connectivity Layer)

**Why Module 2 first?** Module 1 depends on Module 2 being available.

```bash
cd backend/module2-connectivity
```

#### Option A: Using Virtual Environment (Recommended)

```bash
# Create virtual environment
python3 -m venv venv

# Activate it
# On Linux/Mac:
source venv/bin/activate
# On Windows:
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

#### Option B: System-wide Installation

```bash
pip install -r requirements.txt
```

#### Verify Installation

```bash
python -c "import fastapi, numpy, pandas, xgboost; print('✅ All dependencies installed')"
```

---

### Step 3: Set Up Module 1 (Routing Engine)

```bash
cd ../module1-routing
```

#### Using Virtual Environment

```bash
# Create virtual environment
python3 -m venv venv

# Activate it
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows

# Install dependencies
pip install -r requirements.txt
```

#### Verify Installation

```bash
python -c "import fastapi, httpx, polyline; print('✅ All dependencies installed')"
```

---

### Step 4: Verify Data Files

Check that cell tower data exists:

```bash
cd ../module2-connectivity
ls -lh data/cell_towers.csv
```

Expected output: File size ~1-2 MB

If missing, download from OpenCellID or use provided sample data.

---

## ▶️ Running the Application

### Terminal 1: Start Module 2 (Connectivity Layer)

```bash
cd backend/module2-connectivity

# Activate virtual environment if using one
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows

# Start server
python server.py
```

**Expected output:**
```
🚀  Loading connectivity grid …
📂  Loading cell_towers.csv …
✅  4469 towers loaded
✅  Connectivity grid ready (3907 cells loaded)
🤖  Training ML model …
✅  ML model trained (R²=0.87, MAE=4.8 dBm)
INFO:     Started server process [12345]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8001
```

**Health check:**
```bash
curl http://localhost:8001/health
```
Expected: `{"status":"ok","grid_cells":3907,...}`

---

### Terminal 2: Start Module 1 (Routing Engine)

**IMPORTANT:** Only start after Module 2 is running!

```bash
cd backend/module1-routing

# Activate virtual environment if using one
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows

# Start server
uvicorn main:app --host 0.0.0.0 --port 8000
```

**Expected output:**
```
INFO:     Started server process [12346]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000
```

**Health check:**
```bash
curl http://localhost:8000/health
```
Expected: `{"status":"ok","module":"routing"}`

---

### Terminal 3: Start Frontend

```bash
cd frontend

# Start simple HTTP server
python3 -m http.server 8080
```

**Expected output:**
```
Serving HTTP on 0.0.0.0 port 8080 (http://0.0.0.0:8080/) ...
```

---

### Access the Application

Open your browser and navigate to:

```
http://localhost:8080/cellroute_heatmap.html
```

You should see the CellRoute interface!

---

## ✅ Testing the Setup

### 1. Test Geocoding

In the browser:
- Enter "MG Road, Bengaluru" in Origin
- Enter "Electronic City, Bengaluru" in Destination
- Click **Route**

### 2. Expected Behavior

After 3-5 seconds:
- ✅ 3 route tabs appear (Shortest, Fastest, Connected)
- ✅ Map shows colored routes
- ✅ Signal timeline chart displays
- ✅ Journey simulator is available

### 3. Check Console Logs

**Module 2 Terminal:**
```
INFO: POST /signal/score_route HTTP/1.1 200 OK
```

**Module 1 Terminal:**
```
INFO: POST /route HTTP/1.1 200 OK
```

**Browser Console (F12):**
No errors, successful route calculation messages

---

## 🐛 Troubleshooting

### Issue: "Module 2 connection failed"

**Symptoms:** Frontend shows error, Module 1 logs connection errors

**Solution:**
1. Check Module 2 is running on port 8001
2. Verify health check: `curl http://localhost:8001/health`
3. Check firewall isn't blocking ports
4. Restart Module 2, then Module 1

---

### Issue: "Port already in use"

**Symptoms:**
```
ERROR: [Errno 48] Address already in use
```

**Solution:**

Find and kill process using the port:

```bash
# On Linux/Mac:
lsof -i :8001  # or :8000 or :8080
kill -9 <PID>

# On Windows:
netstat -ano | findstr :8001
taskkill /PID <PID> /F
```

Or use different ports:
```bash
# Module 2
python server.py --port 8002

# Module 1
uvicorn main:app --port 8003

# Frontend
python3 -m http.server 8081
```

---

### Issue: "ModuleNotFoundError"

**Symptoms:**
```
ModuleNotFoundError: No module named 'fastapi'
```

**Solution:**
```bash
# Make sure virtual environment is activated
source venv/bin/activate

# Reinstall dependencies
pip install -r requirements.txt

# Verify
pip list | grep fastapi
```

---

### Issue: "No routes found"

**Symptoms:** Routes fail for certain locations

**Solution:**
- Add ", Bengaluru" to both locations
- Use more specific landmarks
- Check browser console for detailed errors
- Verify internet connection (Valhalla API requires external access)

---

### Issue: Slow performance

**Symptoms:** Routes take >10 seconds

**Solutions:**
1. **Check internet speed** - Valhalla API requires good connection
2. **Restart services** - May have memory leaks after many requests
3. **Check CPU usage** - ML inference can be CPU-intensive
4. **Reduce route points** - Edit `max_points=120` to `max_points=60` in main.py

---

### Issue: Map tiles not loading

**Symptoms:** Gray map background

**Solutions:**
1. Check internet connection
2. Clear browser cache (Ctrl+Shift+Del)
3. Try different map provider in code:
```javascript
// Edit cellroute_heatmap.html
L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png')
```

---

## 🔧 Advanced Configuration

### Change Port Numbers

Edit the code:

**Module 2 (`server.py`):**
```python
if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8002)  # Change here
```

**Module 1 (`main.py`):**
```python
MODULE2_URL = "http://localhost:8002/signal/score_route"  # Update this
```

Then start with new port:
```bash
uvicorn main:app --port 8003
```

---

### Use Different City Data

1. Download OpenCellID data for your city
2. Export as CSV with columns: `lat, lng, radio, mcc, mnc, signal`
3. Replace `backend/module2-connectivity/data/cell_towers.csv`
4. Update bounding box in `config.py`:
```python
BANGALORE_BBOX = {
    "lat_min": YOUR_CITY_MIN_LAT,
    "lat_max": YOUR_CITY_MAX_LAT,
    "lng_min": YOUR_CITY_MIN_LNG,
    "lng_max": YOUR_CITY_MAX_LNG,
}
```
5. Restart Module 2

---

### Optimize for Production

For production deployment:

1. **Use Gunicorn** (multiple workers):
```bash
pip install gunicorn
gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

2. **Add NGINX** reverse proxy
3. **Use Redis** for route caching
4. **Containerize** with Docker
5. **Add monitoring** (Prometheus, Grafana)

---

## 📚 Additional Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [XGBoost Documentation](https://xgboost.readthedocs.io/)
- [Leaflet.js Documentation](https://leafletjs.com/)
- [OpenCellID](https://opencellid.org/)
- [Valhalla Routing](https://valhalla.readthedocs.io/)

---

## 💬 Getting Help

If you encounter issues not covered here:

1. Check [GitHub Issues](https://github.com/yourusername/cellroute/issues)
2. Search [GitHub Discussions](https://github.com/yourusername/cellroute/discussions)
3. Create a new issue with:
   - Your OS and Python version
   - Full error message
   - Steps to reproduce

---

## ✅ Setup Checklist

Before starting development:

- [ ] Python 3.8+ installed
- [ ] pip working
- [ ] Virtual environments created
- [ ] All dependencies installed (`pip install -r requirements.txt`)
- [ ] Cell tower data present in `data/` folder
- [ ] Module 2 starts without errors
- [ ] Module 1 starts without errors
- [ ] Frontend accessible at http://localhost:8080
- [ ] Test route successful (MG Road → Electronic City)
- [ ] No errors in browser console

**All checked? You're ready to develop! 🚀**
