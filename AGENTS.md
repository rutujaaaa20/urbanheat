# Urban Heat Intelligence Engine - AI Agent Guide

## Project Overview

**Urban Heat Intelligence Engine** is a full-stack application for real-time heat mapping, analytics, and simulation across urban areas. It integrates ML-powered heat clustering with interactive visualizations and AI-assisted analysis.

- **Purpose**: Monitor urban heat patterns, provide risk assessment, and enable heat mitigation simulations
- **Tech Stack**: Django REST API + React TypeScript frontend + SQLite + Leaflet maps + Recharts + Anthropic Claude API
- **Demo Data**: Pune city (areas_config.py)

---

## Architecture

### Backend (Django)
- **Location**: `backend/`
- **Main App**: `heatmap/` - Core heat data, APIs, and ML logic
- **Key Models**:
  - `HeatData`: Current temperature, coordinates, risk levels per area
  - `HeatDataHistory`: Time-series historical data
  - `SystemMode`: Toggle between REAL and SIMULATION modes
  - `SelectedArea`: Track which areas are active for monitoring
- **Core Services**:
  - `views.py`: REST API endpoints (heat data, clusters, simulations)
  - `services.py`: External data fetching (Open Meteo weather API with retry logic + caching)
  - `ml_model.py`: Heat clustering algorithm
  - `areas_config.py`: Master list of monitored areas (with density, coordinates, names)
- **Database**: SQLite (`db.sqlite3`)
- **API Server**: Runs on `http://localhost:8000`

### Frontend (React + TypeScript)
- **Location**: `frontend/`
- **Build Tool**: Vite (fast HMR)
- **Pages**:
  - `/` (Index): Dashboard with stats and real-time trends
  - `/map` (MapView): Interactive Leaflet heatmap + clustering
  - `/analytics` (Analytics): Advanced data analysis and trends
  - `/settings` (Settings): System mode toggle (REAL ↔ SIMULATION)
- **Key Components**:
  - `dashboard/`: StatCard, TemperatureChart, RealTimeTrendChart, ClusterChart, HeatGrid, ZoneTable
  - `layout/`: MainLayout, Sidebar, SimulationModeButton
  - `HeatGraph.tsx`: Reusable chart component
- **Styling**: Tailwind CSS
- **Dev Server**: Runs on `http://localhost:5173`

---

## Getting Started

### Prerequisites
- Python 3.10+ (backend)
- Node.js 18+ (frontend)
- Virtual environment (venv/conda)

### Backend Setup
```bash
cd backend
python -m venv venv
# Windows: venv\Scripts\activate
# Unix: source venv/bin/activate
pip install django djangorestframework django-cors-headers anthropic requests
python manage.py migrate
python manage.py runserver  # Runs on http://localhost:8000
```

### Frontend Setup
```bash
cd frontend
npm install
npm run dev  # Runs on http://localhost:5173
npm run build  # Production build
npm run lint
```

---

## Development Workflows

### Running Locally
1. **Terminal 1 (Backend)**: `cd backend && python manage.py runserver`
2. **Terminal 2 (Frontend)**: `cd frontend && npm run dev`
3. Open `http://localhost:5173` in browser

### Database Operations
- **Create migrations**: `python manage.py makemigrations`
- **Apply migrations**: `python manage.py migrate`
- **Django shell**: `python manage.py shell`
- **Reset DB**: Delete `db.sqlite3`, re-run `migrate`

### Adding New API Endpoints
1. Update `heatmap/models.py` if new data needed
2. Create/update serializers in `heatmap/serializers.py`
3. Add views in `heatmap/views.py` (use @api_view decorator)
4. Register routes in `heatmap/urls.py`
5. Frontend calls `http://localhost:8000/api/...`

### Updating Frontend Pages
- Components in `src/pages/` import hooks (`useSettings.ts`, `useSystemMode.ts`) to access backend
- Use Recharts for charting, Leaflet for maps
- Tailwind classes for styling (see `tailwind.config.js`)

### Simulation Mode
- Toggle in Settings page → affects `SystemMode.mode` database value
- Backend returns different data based on mode (see `get_active_areas()` in views.py)

---

## Key Patterns & Conventions

### Backend
- **CORS**: Enabled for all origins (settings.py) - frontend can call backend freely
- **Caching**: Open Meteo responses cached for 60s to avoid rate limits
- **Threading**: `sync_selected_areas()` runs async to keep UI responsive
- **Error Handling**: Try-catch with graceful fallbacks (e.g., empty weather data)
- **AI Integration**: Anthropic Claude API calls in views.py for analysis (requires API key in env)

### Frontend
- **React Router**: 4 main pages (Index, MapView, Analytics, Settings)
- **Hooks**: Custom hooks for settings and system mode state management
- **Component Composition**: Reusable dashboard components (StatCard, Chart, Table)
- **Type Safety**: All .tsx files have TypeScript interfaces (check types in each component)
- **Styling**: Tailwind + Lucide icons (lucide-react)

### Data Flow
```
Backend (Django REST API)
    ↓
Frontend (React hooks: useSettings, useSystemMode)
    ↓
Components (Pages + Dashboards)
    ↓
Visualizations (Leaflet, Recharts)
```

---

## Important Files to Know

| File | Purpose |
|------|---------|
| `backend/heatmap/models.py` | Database schema (HeatData, SystemMode, etc.) |
| `backend/heatmap/views.py` | REST API endpoints |
| `backend/heatmap/services.py` | External APIs (Open Meteo, building density) |
| `backend/heatmap/ml_model.py` | Heat clustering logic |
| `backend/heatmap/areas_config.py` | Master area definitions (coordinates, names, density) |
| `frontend/src/App.tsx` | Main routing and layout |
| `frontend/src/pages/` | Page components (Index, Analytics, MapView, Settings) |
| `frontend/src/components/dashboard/` | Reusable dashboard widgets |
| `frontend/tailwind.config.js` | Tailwind CSS configuration |

---

## Common Pitfalls

### Backend
- **CORS errors**: Frontend can't reach backend - ensure `DEBUG=True` and `ALLOWED_HOSTS=['*']` in settings.py
- **Open Meteo timeouts**: API calls have retry logic (3 attempts, 0.5s backoff) - network issues are common
- **Database locked**: SQLite locks on concurrent writes - avoid long transactions
- **Missing migrations**: Always run `makemigrations` + `migrate` after model changes

### Frontend
- **Hot reload not working**: Vite caches aggressively - do hard refresh (Ctrl+Shift+R) or clear cache
- **TypeScript errors in .tsx**: Ensure `@types/` packages are installed for dependencies
- **API fetch errors**: Check Network tab in DevTools - backend must be running on 8000

### Full Stack
- **Ports in use**: If 8000/5173 occupied, Django/Vite will fail - kill old processes or change ports
- **MIME type errors**: Frontend trying to load `.jsx` - ensure TypeScript strict mode is working
- **State sync**: Real/Simulation modes stored in DB - refresh page to see changes from other clients

---

## Environment & Dependencies

### Backend (requirements.txt)
- Django 4.x
- djangorestframework
- django-cors-headers
- anthropic (for AI features)
- requests (for Open Meteo API)

### Frontend (package.json)
- React 19
- TypeScript 5.9
- Vite 8
- Tailwind CSS 3.4
- Recharts 3.8 (charting)
- Leaflet 1.9 + react-leaflet 5.0 (maps)
- Lucide React (icons)
- Framer Motion (animations)

---

## AI Integration (Anthropic)

- **Used in**: `views.py` for heat analysis and insights
- **API Key**: Set `ANTHROPIC_API_KEY` environment variable
- **Model**: claude-3-5-sonnet (latest stable)
- **Common Tasks**: Cluster analysis, anomaly detection, recommendations
- **Example**: POST `/api/analyze-heat/` with area data → Claude returns insights

---

## Guidelines for Agents

✅ **DO:**
- Verify `npm install` and `pip install` before running frontend/backend
- Check port availability (8000, 5173) before starting servers
- Always run migrations after model changes: `python manage.py migrate`
- Use `areas_config.py` when referencing area data (it's the source of truth)
- Test API endpoints with curl/Postman before integrating with frontend
- Handle loading/error states in React components

❌ **DON'T:**
- Modify hardcoded coordinates in components - use `areas_config.py`
- Skip CORS configuration for full-stack changes
- Assume any API endpoint exists - always check `urls.py` first
- Leave print() statements or console.logs in production code
- Create new databases - always migrate existing schema

---

## Support & Debugging

- **Backend Logs**: Run with `python manage.py runserver --verbosity 3` for detailed output
- **Frontend Logs**: DevTools Console (F12) shows React errors and API calls
- **Database Inspection**: `python manage.py shell` → `HeatData.objects.all()`
- **API Testing**: `curl -X GET http://localhost:8000/api/heat-data/`
