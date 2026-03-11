# Property Dashboard

![Vue 3](https://img.shields.io/badge/Vue-3.3+-4FC08D?logo=vue.js&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-4.3+-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.3+-06B6D4?logo=tailwindcss&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

Interactive property analysis dashboard for browsing listings, viewing 12-factor valuation scores, and comparing market trends. Powered by the [Property API](https://github.com/wrnreed-analytics/property-api) backend.

## Features

- **Property Search** — Filter by market, price range, property type, and minimum valuation score
- **Valuation Cards** — Visual breakdown of each property's 12-factor composite score
- **Market Trends** — Price history and inventory charts by neighborhood
- **Comparison View** — Side-by-side property analysis
- **Responsive Layout** — Mobile-first design with Tailwind CSS

## Screenshots

> _Dashboard UI is under active development. Screenshots coming soon._

## Quick Start

```bash
git clone https://github.com/wrnreed-analytics/property-dashboard.git
cd property-dashboard
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

### Build for Production

```bash
npm run build
npm run preview
```

## Project Structure

```
property-dashboard/
├── src/
│   ├── App.vue              # Root component with navigation and layout
│   ├── main.js              # Vue app initialization
│   └── style.css            # Global styles
├── package.json
├── vite.config.js
├── tailwind.config.js
└── LICENSE
```

## Tech Stack

- **Vue 3** (Composition API) — reactive UI framework
- **Vite** — fast dev server and build tooling
- **Tailwind CSS** — utility-first styling
- **Pinia** — state management
- **Axios** — HTTP client for API calls
- **Chart.js** — data visualization
- **Mapbox GL** — interactive property maps

## Environment Variables

Create a `.env.local` file in the project root:

```bash
VITE_API_URL=http://localhost:8000/api/v1
VITE_MAPBOX_TOKEN=your_mapbox_token_here
```

## Testing

```bash
npm run test          # Unit tests (Vitest)
npm run test:e2e      # End-to-end tests (Cypress)
```

## Deployment

Works with any static hosting provider:

```bash
# Vercel
npm run build && vercel deploy dist/

# Netlify
npm run build  # publish directory: dist/
```

## Related Repos

| Repo | Description |
|------|-------------|
| [property-api](https://github.com/wrnreed-analytics/property-api) | FastAPI backend this dashboard consumes |
| [property-market-analyzer](https://github.com/wrnreed-analytics/property-market-analyzer) | Core scoring engine behind the API |
| [property-ml-models](https://github.com/wrnreed-analytics/property-ml-models) | ML models for price prediction |
| [property-valuation-dataset](https://github.com/wrnreed-analytics/property-valuation-dataset) | Sample property data for development |

## License

MIT

---

**Wren Reed** — Data Analyst | Real Estate Intelligence | Python & SQL
[wren.reed.analytics@proton.me](mailto:wren.reed.analytics@proton.me) | [LinkedIn](https://linkedin.com/in/wrenreedanalytics)
