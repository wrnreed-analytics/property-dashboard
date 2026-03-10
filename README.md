# Property Dashboard 📊

**Consumer-grade interactive property analysis dashboard.**

Modern web UI for browsing properties, viewing valuations, comparing market trends, and understanding real estate investment metrics. Built with Vue 3 and powered by the Property API.

## Features

- **Property Search** — Find properties with advanced filters (price, market, valuation score)
- **Valuation Cards** — Visual breakdown of 12-factor scores with explanations
- **Investment Metrics** — Cap rate, price vs comps, market momentum at a glance
- **Market Intelligence** — Neighborhood trends, price history, inventory levels
- **Deal Alerts** — Notifications when undervalued properties match your criteria
- **Comparison Tool** — Side-by-side property analysis
- **Responsive Design** — Mobile-first, works on phones/tablets/desktop

## Screenshots

```
Dashboard Home
├── Search bar (location, price range, property type)
├── Featured opportunities (top 5 deals today)
├── Market snapshot (Portland, Seattle, Austin, Denver)
└── Your saved properties

Property Detail Page
├── Property image & basics
├── Valuation score (0-100 with explanation)
├── 12-factor breakdown (visual cards)
├── Price vs comparables
├── Market trends (30-day, 90-day, YoY)
├── Cap rate & investment metrics
├── Days on market & seller motivation
└── Similar properties in area
```

## Stack

- **Frontend:** Vue 3, Vite
- **Styling:** Tailwind CSS
- **State:** Pinia
- **HTTP:** Axios
- **Charts:** Chart.js
- **Maps:** Mapbox GL
- **Deployment:** Vercel / Netlify

## Quick Start

```bash
# Install
npm install

# Dev server (hot reload)
npm run dev

# Build
npm run build

# Production
npm run preview
```

## Project Structure

```
property-dashboard/
├── src/
│   ├── components/
│   │   ├── SearchBar.vue
│   │   ├── PropertyCard.vue
│   │   ├── ValuationBreakdown.vue
│   │   ├── MarketTrends.vue
│   │   └── ComparisonTool.vue
│   ├── pages/
│   │   ├── Home.vue
│   │   ├── Search.vue
│   │   ├── Property.vue (detail page)
│   │   ├── Market.vue (neighborhood insights)
│   │   └── Alerts.vue (deal notifications)
│   ├── stores/
│   │   ├── properties.js (Pinia store)
│   │   ├── markets.js
│   │   └── user.js
│   ├── api/
│   │   └── client.js (Property API integration)
│   ├── App.vue
│   └── main.js
├── public/
├── package.json
├── vite.config.js
└── tailwind.config.js
```

## API Integration

```javascript
// src/api/client.js
import axios from 'axios'

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:8000/api/v1'
})

export async function scoreProperty(propertyId) {
  return api.get(`/properties/${propertyId}/score`)
}

export async function searchProperties(filters) {
  return api.get('/properties/search', { params: filters })
}

export async function getMarketTrends(market) {
  return api.get(`/markets/${market}/trends`)
}
```

## Key Components

### SearchBar.vue
Advanced search with filters:
- Location (autocomplete)
- Price range slider
- Property type
- Min valuation score
- Sort options

### PropertyCard.vue
Compact property display:
- Image (3 photos)
- Address & price
- Valuation score (color-coded)
- Key metrics (beds, baths, sqft)
- "Is this a good deal?" indicator

### ValuationBreakdown.vue
12-factor score visualization:
- Radial chart (12 axes)
- Color coding (red/yellow/green)
- Explanations for each factor
- "Why is this score?" tooltips

### MarketTrends.vue
Market intelligence:
- Price history chart (30/90/365 days)
- Median price trends
- Inventory levels
- Days on market trends
- Appreciation forecast

## Responsive Design

```css
/* Mobile first (< 640px) */
.property-card {
  grid-column: span 1;
}

/* Tablet (640px - 1024px) */
@media (min-width: 640px) {
  .property-card {
    grid-column: span 2;
  }
}

/* Desktop (> 1024px) */
@media (min-width: 1024px) {
  .property-card {
    grid-column: span 3;
  }
}
```

## Performance

- **Lighthouse Score:** 95+
- **First Contentful Paint:** <1.5s
- **Time to Interactive:** <3s
- **Bundle Size:** 150KB gzipped (core)
- **API latency:** <100ms (via Property API)

## Deployment

### Vercel (Recommended)

```bash
npm run build
vercel deploy dist/
```

### Netlify

```bash
# netlify.toml
[build]
  command = "npm run build"
  publish = "dist/"

[dev]
  command = "npm run dev"
  port = 5173

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### Docker

```bash
docker build -t property-dashboard:latest .
docker run -p 80:5173 property-dashboard:latest
```

## Environment Variables

```bash
# .env.local
VITE_API_URL=https://api.property.wrenreed.com/api/v1
VITE_MAPBOX_TOKEN=pk_xxx
VITE_GA_ID=G_xxx
```

## Testing

```bash
# Unit tests
npm run test

# E2E (Cypress)
npm run test:e2e

# Coverage
npm run coverage
```

## License

MIT — Use for commercial platforms, SaaS, or custom implementations.

---

**Built by Wren Reed** | Real Estate Frontend Engineer  
For partnerships: wrnreed@gmail.com
