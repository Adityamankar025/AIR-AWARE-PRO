# AirAware — AI-Powered Air Quality Monitoring & Environmental Intelligence Platform

> **Tagline:** *"Breathe Better. Live Smarter."*
> **Brand Message:** *AirAware – Understand the Air. Protect Your Health. Build a Greener Tomorrow.*

AirAware is a full-stack environmental intelligence platform delivering real-time CPCB (Indian NAQI) and US EPA air quality monitoring, interactive India, Pune hyperlocal (12-zone), and global mapping, Cross-Validated L2 Ridge ML + meteorological pollution forecasting (24h to 7-day), health impact guidance, smart alerts, eco challenges, and the **AirAware AI** assistant.

---

## Core Capabilities & 13 Routes

1. **Home (`/`)**: Hero with Three.js 3D Earth (with Canvas2D fallback), floating environmental particles & leaves, live air quality preview with GPS detection, and 9 informational sections covering India & global monitoring.
2. **Dashboard (`/dashboard`)**: Animated circular AQI gauge, CPCB/EPA standard explanation, all 6 criteria pollutants (`PM2.5`, `PM10`, `NO₂`, `SO₂`, `CO`, `O₃`) with 24h mini trend sparklines, hourly/daily analytics, weekly history, pollutant comparisons, Awareness Score, Daily Clean Air Report, and 7d CSV export.
3. **Live AQI (`/live-aqi`)**: Real-time station ticker, CPCB NAQI scale breakdown, WHO vs CPCB reference table, saved favorites quick-switch, and auto-refresh option.
4. **Explore Map (`/map`)**: Interactive India, Pune 12-zone hyperlocal, and Global maps supporting **Google Maps Platform** (when keyed) and **Leaflet + OpenStreetMap** (default), with heatmap layer toggle, AQI category filtering, GPS indicator, nearby hubs, and side-by-side comparison tray.
5. **AI Prediction (`/predictions`)**: Cross-Validated L2 Ridge + Damped Persistence + CAMS ensemble covering 24h, 72h, and 7-day horizons (`AQI`, `PM2.5`, `PM10`), 24h walk-forward backtest (`MAE`, `RMSE`, `MAPE`, `Directional Accuracy`), 80% confidence bands, 24h activity planner, Gemini AI explanations, and documented model limitations.
6. **Health Insights (`/health`)**: Medical-style educational dashboard covering AQI interpretation, PM2.5 vs PM10 particle penetration, pollutant health effects, all 5 sensitive group advisories (children, older adults, respiratory, cardiovascular, pollution-sensitive), personal inhalation estimator, and HEPA CADR room sizing.
7. **Pollution Analysis (`/analysis` & `/analytics`)**: Educational guides for 7 major pollution contributors (vehicle, industrial, construction dust, waste burning, agricultural burning, power generation, natural dust storms), analytical pollutant-ratio estimates, diurnal cycles, and multi-city comparisons.
8. **AirAware AI Assistant (`/assistant` + Global Floating Widget)**: Glassmorphism chatbot grounded in live telemetry and forecast drivers (powered by Google Gemini when `GEMINI_API_KEY` is configured, with telemetry reasoning fallback).
9. **Eco Challenges (`/challenges`)**: 7+ clean-air challenge tracks, daily environmental goals, Eco Points, 6 achievement badges, and community pledges.
10. **About Us (`/about`)**: Mission, vision, core objectives, technology architecture, and environmental impact goals.
11. **Login / Signup (`/auth`)**: Optional user accounts using Firebase Authentication when configured, or local salted `scrypt` + HTTP-only cookie SQLite accounts by default. Visitors can explore all public AQI views without registering.
12. **User Profile (`/profile`)**: Saved locations, favorite cities, health sensitivity profile, and eco progress.
13. **Settings (`/settings`)**: Light/Dark theme toggle, reduced-motion accessibility, AQI standard preference, smart notification thresholds, browser notification permission controls, and API integration status.

---

## Local Development Setup

### Prerequisites
- **Node.js >= 20.0.0** (uses built-in `node:sqlite` on Node 22/24+, with automatic in-memory fallback)

### Commands
```bash
# 1. Install dependencies
npm install

# 2. Copy environment template and configure optional API keys
cp .env.example .env

# 3. Start Express API (port 3001) + Vite client (port 5173)
npm run dev

# 4. Run TypeScript check, unit tests, and API end-to-end verification
npm run typecheck
npm test
npm run test:e2e

# 5. Production build & local production server
npm run build
npm start
```

On Windows PowerShell where execution policy restricts `npm.ps1`, run commands with `npm.cmd` (e.g., `npm.cmd run build`, `npm.cmd test`).

---

## Environment Variables & API Keys

All server secrets (`GEMINI_API_KEY`, `WAQI_API_KEY`, `OPENAQ_API_KEY`, `OPENWEATHER_API_KEY`, `SESSION_SECRET`) stay strictly server-side in `.env` and are never embedded in client bundles.

| Variable | Required? | Purpose |
| :--- | :--- | :--- |
| `PORT` | Optional (default `3001`) | Express server port |
| `DB_PATH` | Optional (default `./data/airaware.db`) | SQLite database file path |
| `SESSION_SECRET` | Optional | HMAC signing key for local account session cookies |
| `GEMINI_API_KEY` | Optional | Google Gemini API key for AI Assistant & Forecast explanations |
| `GEMINI_MODEL` | Optional (default `gemini-2.5-flash`) | Gemini model name |
| `GOOGLE_MAPS_API_KEY` / `VITE_GOOGLE_MAPS_API_KEY` | Optional | Enables Google Maps Platform layer on Explore Map |
| `WAQI_API_KEY` | Optional | Enriches official CPCB / SAFAR ground stations |
| `OPENAQ_API_KEY` | Optional | Enriches nearby OpenAQ v3 reference/community monitors |
| `OPENWEATHER_API_KEY` | Optional | Cross-checks ambient air pollution feeds |
| `VITE_FIREBASE_*` | Optional | Enables Firebase Authentication & Cloud Firestore sync |

---

## Firebase Hosting, Firestore & Cloud Functions Deployment

AirAware includes `firebase.json`, `firestore.rules`, and `functions/` for Firebase deployment (alongside `vercel.json` and `api/index.js` for Vercel).

1. **Install Firebase CLI & authenticate**:
   ```bash
   npm install -g firebase-tools
   firebase login
   firebase use --add   # select your Firebase project ID
   ```
2. **Install Cloud Functions dependencies**:
   ```bash
   cd functions && npm install && cd ..
   ```
3. **Configure environment secrets for Cloud Functions & Frontend**:
   - Add your `VITE_FIREBASE_*` and optional `VITE_GOOGLE_MAPS_API_KEY` values to `.env` before building the frontend.
   - Set server-side secrets in Firebase Functions (`GEMINI_API_KEY`, `WAQI_API_KEY`, `OPENAQ_API_KEY`, `OPENWEATHER_API_KEY`, `SESSION_SECRET`).
4. **Build and deploy**:
   ```bash
   npm run build
   firebase deploy --only hosting,firestore:rules,functions
   ```

---

## Data Transparency & ML Methodology

- **Live Telemetry**: Prioritizes live Open-Meteo CAMS Atmospheric Grid & Weather APIs (plus WAQI/OpenAQ/OpenWeather when keyed).
- **Offline Demonstration Mode**: When external APIs are unreachable, AirAware switches to a clearly labeled **Demonstration Data Mode** banner so simulated values are never presented as live station readings.
- **Forecast Model**: Online-trained L2-regularized Ridge Regression on diurnal hourly baselines, 24h harmonics, wind dispersion `1/(v+1.5)`, relative humidity, temperature, and precipitation washout, tuned via 24h walk-forward holdout. Days 1–5 blend Ridge ML with CAMS advection; Days 6–7 rely on Ridge Meteorological Rollout over 7-day weather forecasts. Forecasts are probabilistic estimates and are never guaranteed.
- **Health Disclaimer**: All health insights follow WHO and CPCB guidelines for informational awareness and do not constitute medical advice or diagnosis.
