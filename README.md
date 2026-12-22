<div align="center">
Urban Heat Intelligence Engine
A data-driven platform for exploring urban heat patterns, identifying heat-risk areas, and supporting practical climate-aware planning.
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-REST-092E20?logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-TypeScript-149ECA?logo=react&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![ scikit-learn ](https://img.shields.io/badge/ML-scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
</div>
---
Overview
Urban areas can become significantly warmer than their surroundings because of dense construction, heat-absorbing surfaces, limited vegetation, and human activity. These local temperature differences are commonly described as Urban Heat Islands (UHIs).
The Urban Heat Intelligence Engine brings environmental data, geospatial visualisation, machine learning, and AI-assisted analysis into one decision-support application. It is designed to help users explore heat conditions across urban areas, compare locations, and review possible mitigation measures.
The project uses K-Means clustering to group areas with similar environmental characteristics. It also integrates Google Gemini for generated analysis, with a rule-based fallback so that the analysis workflow can continue when the external AI service is unavailable.
Application Preview
The following screenshots are stored in the repository under `Screenshots/`.
Dashboard
<p align="center">
  <img src="Screenshots/Home_page.png" alt="Urban Heat Intelligence Engine dashboard" width="90%">
</p>
<p align="center">
  <img src="Screenshots/Home_page_2.png" alt="Dashboard overview - additional view" width="90%">
</p>
<p align="center">
  <img src="Screenshots/Home_page_3.png" alt="Dashboard overview - additional panel" width="90%">
</p>
Maps and Heat Distribution
<p align="center">
  <img src="Screenshots/Maps_page.png" alt="Map view of urban heat distribution" width="90%">
</p>
Analytics
<p align="center">
  <img src="Screenshots/Analytics_page.png" alt="Environmental analytics dashboard" width="90%">
</p>
<p align="center">
  <img src="Screenshots/Analytics_page_2.png" alt="Additional analytics view" width="90%">
</p>
Reports
<p align="center">
  <img src="Screenshots/Reports_page.png" alt="Reports page" width="90%">
</p>
<p align="center">
  <img src="Screenshots/Reports_page_2.png" alt="Additional reports view" width="90%">
</p>
Settings
<p align="center">
  <img src="Screenshots/Settings_page.png" alt="Application settings page" width="90%">
</p>
---
What the application does
Explore urban heat conditions through a dashboard and map-based views.
Group areas by environmental similarity using K-Means clustering.
Review heat-risk categories to make comparisons between locations easier.
Inspect environmental trends through analytics and historical climate visualisations.
Generate area-level analysis with root-cause observations and mitigation suggestions.
Continue analysis during AI service interruptions using a rule-based fallback.
Create PDF reports for area-level and city-level review.
Heat-zone classification
K-Means is an unsupervised learning algorithm. It groups observations according to similarity across the selected input features; it does not learn from pre-labelled risk categories.
The application maps the resulting clusters to the heat-risk labels used in the interface:
Category	Indicator
Low	🟢
Moderate	🟡
High	🟠
Critical	🔴
The cluster labels are application-level interpretations of the clustering output. They should be considered decision-support indicators rather than formal public-health warnings.
AI-assisted analysis and fallback
When an area is selected, the application prepares the relevant environmental context and requests an analysis from Google Gemini. If the AI request cannot be completed, the rule-based analysis path can provide a fallback.
```text
Area selected
     |
     v
Environmental context prepared
     |
     v
Gemini analysis request
     |
     +---- Successful response ----> AI-generated analysis
     |
     +---- Request unavailable ----> Rule-based fallback
                                      |
                                      v
                              Analysis shown to user
```
AI-generated content is intended to support exploration and planning. It should be reviewed alongside local observations and authoritative environmental data before being used for operational decisions.
Technical architecture
```text
Environmental data sources
          |
          v
   Django REST API
          |
    +-----+------------------+
    |                        |
    v                        v
K-Means analysis        AI analysis service
    |                   (Google Gemini)
    |                        |
    |                 Rule-based fallback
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
Technology
Area	Technologies
Backend	Python, Django, Django REST Framework
Frontend	React, TypeScript, Vite
Styling and visualisation	Tailwind CSS, Plotly, Leaflet
Machine learning	scikit-learn, K-Means, NumPy
AI integration	Google Gemini, Anthropic SDK
Database	PostgreSQL; SQLite for local development
External data and maps	Open-Meteo, OpenStreetMap
PDF generation	ReportLab
Deployment	Render, Vercel
> The table reflects the technologies documented for the project. Refer to the dependency files and deployment configuration in the repository for the exact versions and active configuration.
Repository layout
The repository includes the application code, configuration, dependency files, and the `Screenshots/` directory used by this README.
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
├── dist/
├── requirements.txt
├── package.json
├── ml_model.py
├── models.py
├── services.py
├── serializers.py
├── views.py
├── urls.py
└── README.md
```
Some generated or framework-managed directories may be present in the working repository. The layout above is a high-level guide, not an exhaustive listing of every file.
Getting started
Prerequisites
Python 3.11 or later
Node.js and npm
A PostgreSQL database for PostgreSQL-backed environments
A Google Gemini API key for Gemini-powered analysis
1. Clone the repository
```bash
git clone https://github.com/rutujaaaa20/urbanheat.git
cd urbanheat
```
2. Set up the backend
Create and activate a virtual environment:
```bash
python -m venv .venv
```
Windows:
```powershell
.venv\Scripts\Activate.ps1
```
macOS / Linux:
```bash
source .venv/bin/activate
```
Install the Python dependencies:
```bash
pip install -r requirements.txt
```
Create a `.env` file and configure the values required by the Django settings:
```env
DJANGO_SECRET_KEY=replace_with_a_secure_secret
DEBUG=True
GEMINI_API_KEY=replace_with_your_gemini_key
```
If the application is configured to use PostgreSQL, provide the database connection string as well:
```env
DATABASE_URL=postgresql://USER:PASSWORD@HOST:PORT/DATABASE
```
Run database migrations and start Django:
```bash
python manage.py migrate
python manage.py runserver
```
The development API is normally available at `http://127.0.0.1:8000/`.
3. Set up the frontend
Run these commands from the frontend application directory:
```bash
npm install
npm run dev
```
Vite normally serves the development frontend at `http://localhost:5173/`.
> **Repository setup note:** The deployment walkthrough describes separate `backend` and `frontend` application directories, while the current repository root listing may differ depending on which project directory was committed. Run the backend and frontend commands from the directories that contain their respective `manage.py` and `package.json` files. Do not create duplicate folders just to match this example.
Configuration and deployment
The deployment walkthrough documents the following arrangement:
Backend: Django application hosted on Render.
Frontend: Vite application built and hosted on Vercel.
Database: PostgreSQL in the deployed environment, with SQLite available as a local-development fallback.
Backend environment: `DJANGO_SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, `DATABASE_URL`, `GEMINI_API_KEY`, and `CORS_ALLOWED_ORIGINS`.
Frontend environment: `VITE_API_BASE_URL`, pointing to the deployed backend API.
Use production values in the hosting provider's environment settings. Do not commit `.env` files, API keys, database credentials, or Django secret keys.
Reports
The reporting workflow is intended to provide both area-level and city-level summaries. Depending on the report type, generated output can include environmental context, heat-risk information, area comparisons, analysis, and mitigation suggestions.
PDF generation is implemented with ReportLab.
Contributors
Rajas Ghongade
Backend development and API integration
Machine learning integration
AI analysis and recommendation workflow
System design and database work
Rutuja Ghongade
Frontend development
Dashboard and user-interface implementation
Data visualisation
User experience
Acknowledgements
Open-Meteo for weather and climate data
OpenStreetMap for map data
Google AI / Gemini for AI-assisted analysis
Django
React
scikit-learn
Plotly
Project status
This project is developed as an academic and technical exploration of urban heat analysis and decision-support tooling. Its outputs are intended to assist investigation and planning; they are not a substitute for validated meteorological measurements, public-health guidance, or official city-planning assessments.
---
<div align="center">
  <sub>Urban Heat Intelligence Engine · Data-informed insights for more climate-resilient cities</sub>
</div>
