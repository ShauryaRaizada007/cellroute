# Module 1: Routing Engine

Fast API server that orchestrates route generation and scoring.

## Purpose

- Generate multiple route variants using Valhalla API
- Filter and deduplicate routes
- Coordinate scoring with Module 2
- Select final 3 routes (Shortest, Fastest, Connected)

## API Endpoints

### POST /route
Generate and score routes between two points.

**Request:**
```json
{
  "origin": {"lat": 12.9716, "lng": 77.5946},
  "destination": {"lat": 12.8451, "lng": 77.6692},
  "mode": "normal"
}
```

**Response:**
```json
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

### GET /health
Health check endpoint.

**Response:**
```json
{
  "status": "ok",
  "module": "routing",
  "port": 8000
}
```

## Key Functions

### Route Generation
```python
async def generate_route_variants(origin, dest)
```
Creates 8 route variants with different parameters:
- Shortest (minimize distance)
- Fastest (minimize time)
- Highway-heavy, balanced, local roads
- Toll preferences

### Anti-Backtracking Filter
```python
def _has_backtracking(geometry, origin, dest, threshold=0.25)
```
Rejects routes with >25% backward movement.

### Deduplication
```python
def _route_fingerprint(geometry, n=10)
```
Creates fingerprint of 10 sampled points to detect duplicates.

### Route Selection
Selects 3 final routes:
1. Shortest (minimum distance)
2. Fastest (minimum ETA)
3. Connected (maximum connectivity_score, excluding shortest/fastest)

## Dependencies

- `fastapi` - Web framework
- `uvicorn` - ASGI server
- `httpx` - Async HTTP client for Valhalla and Module 2
- `polyline` - Decode Valhalla polylines

## Configuration

Default settings:
- Port: 8000
- Valhalla API: https://valhalla1.openstreetmap.de/route
- Module 2 URL: http://localhost:8001/signal/score_route
- Max route points: 120 (subsampling)
- Backtracking threshold: 25%

## Running

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

Or with auto-reload for development:
```bash
uvicorn main:app --reload
```

## Performance

- Route generation: ~2 seconds (8 parallel Valhalla requests)
- Scoring: ~1 second (6 parallel Module 2 requests)
- Total: 3-5 seconds for complete route calculation

## Error Handling

- Valhalla API failures: Returns 500 with error details
- Module 2 unavailable: Returns 500 with connection error
- Invalid coordinates: Returns 400 with validation error
- Geocoding failures: Returns 404 with location not found

## Testing

```bash
# Health check
curl http://localhost:8000/health

# Test route
curl -X POST http://localhost:8000/route \
  -H "Content-Type: application/json" \
  -d '{
    "origin": {"lat": 12.9716, "lng": 77.5946},
    "destination": {"lat": 12.8451, "lng": 77.6692}
  }'
```
