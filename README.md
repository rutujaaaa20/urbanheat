# Urban Heat Intelligence Engine

A data-driven urban climate analysis platform for exploring Urban Heat Island (UHI) patterns, classifying heat-risk zones, and supporting climate-aware urban planning.

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-REST-092E20?logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-TypeScript-149ECA?logo=react&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Machine Learning](https://img.shields.io/badge/ML-K--Means-F7931E?logo=scikitlearn&logoColor=white)

---

## Overview

Urban Heat Islands occur when built-up areas become warmer than nearby surroundings. Dense construction, heat-absorbing surfaces, limited vegetation, and human activity can all contribute to this effect.

The **Urban Heat Intelligence Engine** brings environmental data, geospatial visualisation, machine learning, and AI-assisted analysis into one application. It helps users explore heat conditions across urban areas, compare locations, and review possible mitigation measures.

The project uses **K-Means clustering** to group locations with similar environmental characteristics. It also integrates **Google Gemini** for AI-assisted analysis and provides a rule-based fallback when the external AI service is unavailable.

## Application Screenshots

Screenshots below are stored in the repository's `Screenshots/` directory. Keep that directory at the same level as this `README.md` file.

### Dashboard

![Dashboard](Screenshots/Home_page.png)

![Dashboard - additional view](Screenshots/Home_page_2.png)

![Dashboard - additional view](Screenshots/Home_page_3.png)

### Heat Map

![Map view](Screenshots/Maps_page.png)

### Analytics

![Analytics dashboard](Screenshots/Analytics_page.png)

![Analytics - additional view](Screenshots/Analytics_page_2.png)

### Reports

![Reports page](Screenshots/Reports_page.png)

![Reports - additional view](Screenshots/Reports_page_2.png)

### Settings

![Settings page](Screenshots/Settings_page.png)

---

## Key Features

### Urban heat visualisation
- Explore heat-related information through dashboard and map views.
- Compare environmental conditions across urban areas.
- View heat distribution and location-level indicators.

### Machine learning classification
- Uses the K-Means clustering algorithm from scikit-learn.
- Groups areas based on similarities in selected environmental features.
- Presents clusters through the application's heat-risk categories: Low, Moderate, High, and Critical.

K-Means is an unsupervised learning algorithm. It forms clusters from the input data; the risk labels are assigned by the application and should be interpreted as decision-support indicators, not official public-health warnings.

### AI-assisted environmental analysis
The application uses Google Gemini to help generate area-level analysis, including potential causes of heat conditions and possible mitigation measures.

### Rule-based fallback
If the Gemini service is unavailable or a request fails, the application can use its rule-based analysis path so that the analysis workflow can continue.

### Analytics and reports
- Environmental and climate trend visualisations.
- Area comparisons and heat-risk summaries.
- PDF report generation using ReportLab.

---

## How the Analysis Works

```text
Area selected
     |
     v
Environmental data prepared
     |
     v
K-Means clustering and risk grouping
     |
     v
AI analysis request
     |
     +---- AI available ------> Gemini-generated analysis
     |
     +---- AI unavailable ----> Rule-based fallback
                                  |
                                  v
                         Results displayed in UI
```

## System Architecture

```text
Environmental data sources
          |
          v
     Django REST API
          |
     +----+-------------------+
     |                        |
     v                        v
Machine Learning         AI Analysis Service
(K-Means clustering)     (Google Gemini)
     |                        |
     |                  Rule-based fallback
     |                        |
     +-----------+------------+
                 |
                 v
          Application data
                 |
                 v
       React + TypeScript UI
       Dashboard / Maps /
       Analytics / Reports
```

## Technology Stack

| Component | Technologies |
|---|---|
| Backend | Python, Django, Django REST Framework |
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS |
| Visualisation | Plotly, Leaflet |
| Machine Learning | scikit-learn, K-Means, NumPy |
| AI integration | Google Gemini; Anthropic SDK where configured |
| Database | PostgreSQL; SQLite for local development |
| Environmental data | Open-Meteo |
| Map data | OpenStreetMap |
| PDF reports | ReportLab |
| Deployment | Render, Vercel |

The exact dependencies and versions should be taken from the repository's dependency and deployment configuration files.

---

## Repository Contents

The repository contains the application source code, dependency/configuration files, and the screenshots used in this README.

```text
urbanheat/
├── Screenshots/
│   ├── Analytics_page.png
│   ├── Analytics_page_2.png
│   ├── Home_page.png
│   ├── Home_page_2.png
│   ├── Home_page_3.png
│   ├── Maps_page.png
│   ├── Reports_page.png
│   ├── Reports_page_2.png
│   └── Settings_page.png
├── analysis/
├── llm/
├── public/
├── README.md
└── ...
```

The remaining folders and files are abbreviated here because the precise source layout can vary between repository revisions. Run the backend and frontend from the directories containing their respective `manage.py` and `package.json` files.

## Getting Started

### Prerequisites

- Python 3.11 or later
- Node.js and npm
- PostgreSQL, if using the PostgreSQL configuration
- A Google Gemini API key for Gemini-powered analysis

### 1. Clone the repository

```bash
git clone https://github.com/rutujaaaa20/urbanheat.git
cd urbanheat
```

### 2. Set up the backend

Open a terminal in the directory containing `manage.py`.

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\\Scripts\\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the location read by your Django settings. Add the variables required by your configuration. For example:

```env
DJANGO_SECRET_KEY=replace_with_a_secure_secret
DEBUG=True
GEMINI_API_KEY=replace_with_your_gemini_key
```

If your Django settings use PostgreSQL, configure the database connection using the variable expected by the project. For example:

```env
DATABASE_URL=postgresql://USER:PASSWORD@HOST:PORT/DATABASE
```

Run migrations and start the development server:

```bash
python manage.py migrate
python manage.py runserver
```

The Django development server normally starts at `http://127.0.0.1:8000/`.

### 3. Set up the frontend

Open another terminal in the directory containing the frontend `package.json` file:

```bash
npm install
npm run dev
```

Vite normally starts the frontend at `http://localhost:5173/`.

> **Note:** Confirm the actual backend and frontend directories in the repository before running these commands. Environment variable names, database configuration, and start commands must match the project's current settings and package scripts.

---

## Environment Variables

The following names are commonly used by this project configuration. Check the backend settings and frontend code for the exact variables read at runtime.

| Variable | Purpose |
|---|---|
| `DJANGO_SECRET_KEY` | Django application secret |
| `DEBUG` | Enables or disables Django debug mode |
| `GEMINI_API_KEY` | API key for Gemini analysis |
| `DATABASE_URL` | PostgreSQL connection string, if supported by the settings |
| `ALLOWED_HOSTS` | Hosts permitted by Django |
| `CORS_ALLOWED_ORIGINS` | Frontend origins permitted by the API |
| `VITE_API_BASE_URL` | Backend API base URL used by the frontend, if configured |

Do not commit `.env` files, API keys, database credentials, or secret keys. Use the hosting provider's environment-variable settings for deployed environments.

## Reports

The reporting feature generates PDF output using ReportLab. Reports are intended to present environmental context, heat-risk information, area comparisons, and analysis or mitigation suggestions supported by the application.

## Contributors

### Rajas Ghongade
- Backend development and API integration
- Machine learning integration
- AI analysis and recommendation workflow
- System design and database work

### Rutuja Ghongade
- Frontend development
- Dashboard and user-interface implementation
- Data visualisation
- User experience

## Data Sources and Acknowledgements

- [Open-Meteo](https://open-meteo.com/) — weather and climate data
- [OpenStreetMap](https://www.openstreetmap.org/) — map data
- [Google AI / Gemini](https://ai.google.dev/) — AI-assisted analysis
- [Django](https://www.djangoproject.com/)
- [React](https://react.dev/)
- [scikit-learn](https://scikit-learn.org/)
- [Plotly](https://plotly.com/)

## Project Scope

This project is an academic and technical exploration of urban heat analysis and decision-support tooling. Its outputs can support investigation and planning, but should not replace validated meteorological measurements, public-health guidance, or official urban-planning assessments.
