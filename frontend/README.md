# Frontend: CellRoute Web Interface

Single-page web application for route visualization and interaction.

## Overview

Interactive map-based interface that displays:
- 3 route options (Shortest, Fastest, Connected)
- Color-coded routes by signal strength
- Signal timeline charts
- Drop zone markers
- Journey simulator
- Real-time connectivity stats

## File Structure

```
frontend/
└── cellroute_heatmap.html    # Complete single-page app
```

**Why single file?**
- Simplicity: No build process required
- Portability: Easy to deploy
- Self-contained: All HTML/CSS/JS in one place

## Technologies

### Libraries (CDN-loaded)

- **Leaflet.js 1.9.4**: Interactive maps
- **Chart.js 4.4.0**: Data visualizations
- **Vanilla JavaScript**: No frameworks (lightweight)

### Map Providers

**Primary**: CartoDB (Light theme)
```javascript
https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png
```

**Alternative**: OpenStreetMap
```javascript
https://tile.openstreetmap.org/{z}/{x}/{y}.png
```

## Key Features

### 1. Route Display

Three colored polylines:
- **Blue**: Shortest route
- **Green**: Fastest route
- **Orange**: Connected route

Signal strength overlay:
- **Green segments**: Strong signal (≥-80 dBm)
- **Orange segments**: Moderate signal (-80 to -95 dBm)
- **Red segments**: Weak signal (<-95 dBm)

### 2. Interactive Charts

**Signal Timeline** (Chart.js Line Chart):
- X-axis: Distance along route (km)
- Y-axis: Signal percentage (0-100%)
- Point colors: Green/Orange/Red by signal strength

**Trade-off Chart** (Chart.js Bubble Chart):
- X-axis: Time (minutes)
- Y-axis: Distance (km)
- Bubble size: Connectivity score

### 3. Journey Simulator

- Animated car marker moving along route
- Real-time signal gauge updates
- Speed controls (1x, 5x, 10x, 20x)
- Distance and time tracking

### 4. Drop Zone Markers

Red markers on map showing:
- Drop zone location
- Length (meters)
- Tunnel vs. weak signal area

## Running

### Simple HTTP Server (Recommended)

```bash
cd frontend
python3 -m http.server 8080
```

Then open: http://localhost:8080/cellroute_heatmap.html

### Alternative: Node.js

```bash
npx http-server -p 8080
```

### Alternative: PHP

```bash
php -S localhost:8080
```

## Configuration

### API Endpoints

Edit these constants in the HTML file:

```javascript
const API_BASE_URL = 'http://localhost:8000';
const GEOCODE_URL = 'https://nominatim.openstreetmap.org/search';
```

### Map Center & Zoom

```javascript
const map = L.map('map').setView([12.9716, 77.5946], 12);
//                                 ↑ Bangalore coords  ↑ Zoom level
```

### Default Locations

```javascript
document.getElementById('origin').value = 'MG Road, Bengaluru';
document.getElementById('destination').value = 'Electronic City, Bengaluru';
```

## Customization

### Change Color Scheme

```javascript
function getSignalColor(dbm) {
    if (dbm >= -80) return '#52C41A';  // Green - Strong
    if (dbm >= -95) return '#FF9500';  // Orange - Moderate
    return '#FF4D4F';                   // Red - Weak
}
```

### Adjust Simulator Speed

```html
<select id="speedSelect">
    <option value="1">1x</option>
    <option value="5">5x</option>
    <option value="10">10x</option>
    <option value="20">20x</option>
    <option value="50">50x</option>  <!-- Add faster speeds -->
</select>
```

### Add Loading Spinner

```html
<div id="loading" style="display:none;">
    <div class="spinner"></div>
    Calculating routes...
</div>
```

## Browser Compatibility

Tested on:
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

**Requirements:**
- JavaScript enabled
- Local storage enabled (for preferences)
- Canvas support (for charts)

## Performance

### Optimization Tips

1. **Reduce route points** for smoother rendering:
```javascript
// Backend: main.py
def _subsample(geometry, max_points=60)  // Lower from 120
```

2. **Simplify polylines** for complex routes:
```javascript
route.geometry = simplifyRoute(route.geometry, tolerance=0.0001);
```

3. **Lazy-load charts** (only when tab active):
```javascript
document.getElementById('tab-fastest').addEventListener('click', () => {
    if (!chart) createChart();  // Create chart on first view
});
```

## Troubleshooting

### Issue: Map not displaying

**Symptoms**: Gray background, no tiles

**Solutions**:
1. Check browser console for tile loading errors
2. Verify internet connection
3. Try alternative tile provider
4. Clear browser cache

### Issue: Charts not rendering

**Symptoms**: Blank chart area

**Solutions**:
1. Check Chart.js CDN link is accessible
2. Verify canvas element exists
3. Check browser console for JavaScript errors
4. Ensure route data contains valid segments

### Issue: Geocoding fails

**Symptoms**: "Location not found" error

**Solutions**:
1. Add ", Bengaluru" to location names
2. Use more specific addresses
3. Check Nominatim API is accessible
4. Implement retry logic with exponential backoff

### Issue: Slow route rendering

**Symptoms**: Page freezes when displaying routes

**Solutions**:
1. Reduce number of route points (subsample more)
2. Simplify polylines before rendering
3. Use requestAnimationFrame for smoother updates
4. Consider web workers for heavy computations

## Testing

### Manual Testing Checklist

- [ ] Enter origin and destination
- [ ] Click "Route" button
- [ ] Verify 3 route tabs appear
- [ ] Click each tab (Shortest, Fastest, Connected)
- [ ] Check route polylines render on map
- [ ] Verify signal timeline chart displays
- [ ] Check trade-off chart shows all routes
- [ ] Test journey simulator (Start, Pause, Reset)
- [ ] Verify drop zone markers appear
- [ ] Check console for errors (F12)

### Automated Testing (Future)

```javascript
// Example: Mocha + Chai
describe('Route Display', () => {
    it('should display 3 route tabs', () => {
        expect(document.querySelectorAll('.route-tab')).to.have.length(3);
    });
});
```

## Deployment

### Production Checklist

- [ ] Minify HTML/CSS/JS
- [ ] Use CDN for libraries (already done)
- [ ] Add error tracking (Sentry, LogRocket)
- [ ] Implement analytics (Google Analytics, Plausible)
- [ ] Add service worker for offline support
- [ ] Optimize images and assets
- [ ] Add meta tags for SEO
- [ ] Configure CSP headers
- [ ] Enable HTTPS
- [ ] Add robots.txt

### CDN Hosting

Deploy to:
- **Netlify**: Drop folder, done
- **Vercel**: `vercel --prod`
- **GitHub Pages**: Push to gh-pages branch
- **Cloudflare Pages**: Connect repo

## Future Enhancements

- [ ] Progressive Web App (PWA) support
- [ ] Offline mode with service workers
- [ ] User accounts and route history
- [ ] Share routes via URL
- [ ] Export routes as GPX/KML
- [ ] Print-friendly route cards
- [ ] Voice-guided navigation
- [ ] Mobile app (React Native / Flutter)

## Contributing

For UI/UX improvements:
1. Test on multiple browsers and devices
2. Follow accessibility guidelines (WCAG 2.1)
3. Maintain responsive design
4. Keep single-file structure
5. Document any new dependencies

---

**Questions?** Open an issue or check the main [README](../README.md)
