# 🌍 Urban Heat Intelligence Engine

> **An AI & Machine Learning powered Smart City platform that detects Urban Heat Islands (UHIs), classifies heat-risk zones using K-Means Clustering, analyzes environmental data, and generates intelligent mitigation strategies for sustainable urban planning and climate resilience.**

![Python](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python)
![Django](https://img.shields.io/badge/Django-REST-092E20?style=for-the-badge&logo=django)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-orange?style=for-the-badge)
![Google Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?style=for-the-badge&logo=google)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql)
![License](https://img.shields.io/badge/License-Academic-green?style=for-the-badge)

---

# 📖 Overview

Urban Heat Islands (UHIs) are urban regions that experience significantly higher temperatures than surrounding rural areas due to dense infrastructure, reduced vegetation, human activities, and climate change.

The **Urban Heat Intelligence Engine** is an AI-powered Smart City platform that combines **Machine Learning**, **Artificial Intelligence**, and **Environmental Analytics** to identify urban heat hotspots, classify heat-risk zones, and generate intelligent mitigation strategies.

The platform uses **K-Means Clustering** to classify urban regions into different heat-risk categories and integrates **Google Gemini AI** to produce comprehensive environmental analyses and recommendations.

To ensure uninterrupted analysis, the platform also includes a **Rule-Based Expert Engine** that automatically takes over whenever the AI service becomes unavailable.

---

# 🎯 Objectives

- 🌡 Detect Urban Heat Island hotspots
- 🧠 Classify urban regions using Machine Learning
- 📈 Analyze historical and real-time climate data
- 🤖 Generate AI-powered mitigation strategies
- 🏙 Assist sustainable urban planning
- 📄 Generate professional analytical reports
- 📊 Provide interactive data visualization

---

# ✨ Features

- 🤖 AI-powered Environmental Analysis
- 🧠 Machine Learning Heat Zone Classification
- 🌡 Urban Heat Analytics
- 📊 Interactive Dashboard
- 📄 Professional PDF Report Generation
- ⚡ Intelligent AI Fallback Engine
- 📈 Historical Climate Analysis
- 🗺 Heat Grid Visualization
- 🏆 Area Ranking & Cluster Comparison

---

# 🧠 Machine Learning

The platform utilizes **Scikit-Learn's K-Means Clustering** algorithm to classify urban regions into different heat-risk categories.

## Heat Risk Categories

- 🟢 Low Risk
- 🟡 Moderate Risk
- 🟠 High Risk
- 🔴 Critical Risk

## Machine Learning Workflow

```text
Climate Data Collection
          │
          ▼
Data Cleaning & Normalization
          │
          ▼
Feature Selection
          │
          ▼
K-Means Clustering
          │
          ▼
Heat Zone Classification
          │
          ▼
Risk Assessment
          │
          ▼
AI Recommendation Generation
```

---

# 🤖 AI Recommendation Engine

For every selected area, the platform generates:

- Root Cause Analysis
- Heat Risk Assessment
- Environmental Analysis
- Urban Planning Recommendations
- Construction Recommendations
- Lifestyle Recommendations
- Heat Mitigation Strategies
- Priority Classification

Powered by **Google Gemini AI**.

---

# ⚡ Intelligent AI Fallback Engine

```
Area Selected
      │
      ▼
 Google Gemini AI
      │
 ┌────┴────┐
 │         │
Success  API Failure
 │         │
 ▼         ▼
AI Report Rule Engine
      │
      ▼
Analysis Continues
```

---

# 🏗 System Architecture

```text
             Open-Meteo API
                    │
                    ▼
          Environmental Data
                    │
                    ▼
         Django REST Backend
                    │
      ┌─────────────┴─────────────┐
      │                           │
      ▼                           ▼
Machine Learning          Google Gemini AI
(K-Means Clustering)       Analysis Engine
      │                           │
      └─────────────┬─────────────┘
                    ▼
        Rule-Based Expert Engine
                    │
                    ▼
          PostgreSQL Database
                    │
                    ▼
      React + TypeScript Dashboard
```

---

# 📊 Dashboard Features

- Live Heat Grid
- Heat Risk Indicators
- Cluster Visualization
- Historical Temperature Trends
- Environmental Statistics
- AI Analysis Panel
- Interactive Charts
- Area Comparison

---

# 📄 Professional Reports

Generate comprehensive PDF reports including:

### Area Reports

- Heat Risk Score
- Environmental Summary
- AI Analysis
- Root Cause Analysis
- Recommendations

### City Reports

- Overall Heat Analysis
- Area Rankings
- Cluster Statistics
- Comparative Analysis

Generated using **ReportLab**.

---

# 🛠 Technology Stack

## Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- Plotly

## Backend

- Django
- Django REST Framework
- Django CORS Headers

## Machine Learning

- Scikit-Learn
- K-Means Clustering
- NumPy

## Artificial Intelligence

- Google Gemini AI
- Anthropic SDK
- Rule-Based Expert Engine

## Database

- PostgreSQL
- SQLite (Development)

## APIs

- Open-Meteo API
- OpenStreetMap

## Reporting

- ReportLab

## Deployment

- Render
- GitHub

---

# 📂 Project Structure

```text
urbanheat-intelligence-engine
│
├── backend
│   ├── backend
│   ├── heatmap
│   │   ├── analysis
│   │   ├── llm
│   │   ├── pdf
│   │   ├── migrations
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── services.py
│   │   ├── views.py
│   │   └── urls.py
│   ├── manage.py
│   └── requirements.txt
│
├── frontend
│   ├── src
│   ├── components
│   ├── hooks
│   ├── services
│   ├── pages
│   └── types
│
├── README.md
└── requirements.txt
```

---

# 🚀 Installation

## Clone Repository

```bash
git clone https://github.com/<your-username>/urbanheat-intelligence-engine.git

cd urbanheat-intelligence-engine
```

## Backend

```bash
cd backend

python -m venv venv

# Windows
venv\Scripts\activate

# Linux/macOS
source venv/bin/activate

pip install -r requirements.txt

python manage.py migrate

python manage.py runserver
```

Backend runs at:

```
http://127.0.0.1:8000
```

---

## Frontend

```bash
cd frontend

npm install

npm run dev
```

Frontend runs at:

```
http://localhost:5173
```

---

# 🔑 Environment Variables

Create a `.env` file inside the backend folder.

```env
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
DJANGO_SECRET_KEY=YOUR_SECRET_KEY
DEBUG=True
```

---

# 📡 API Endpoints

| Endpoint | Description |
|-----------|-------------|
| `/api/data/` | Heat and Climate Data |
| `/api/analysis/<area_id>/` | AI Analysis |
| `/api/settings/` | System Settings |
| `/api/report/` | Generate PDF Report |

---

# 🔮 Future Enhancements

- 🛰 Satellite Imagery Integration
- 🌐 IoT Weather Sensors
- 📈 Predictive Heat Forecasting
- 🏙 Multi-City Support
- 📱 Mobile Application
- 🗺 GIS Overlay Maps
- 🔐 Authentication & Role-Based Access
- 🔔 Real-Time Notifications

---

# 👨‍💻 Contributors

## Rajas Ghongade

- Backend Development
- Machine Learning Integration
- AI Recommendation Engine
- System Architecture
- API Development
- Database Design

---

## Rutuja Ghongade

- Frontend Development
- UI/UX Design
- Dashboard Development
- Data Visualization
- User Experience

---

# 📄 License

This project was developed for **academic, research, and educational purposes.**

---

# 🙏 Acknowledgements

- Google Gemini AI
- Open-Meteo API
- OpenStreetMap
- Django Community
- React Community
- Scikit-Learn
- Plotly

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!

It helps others discover the project and motivates future development.
