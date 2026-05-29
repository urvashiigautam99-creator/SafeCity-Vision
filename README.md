# SafeCity Vision

AI-powered crime intelligence and forensic analytics platform for hotspot detection, crime risk prediction, geospatial analysis, and AI-generated investigation insights.

---

## Overview

SafeCity Vision is an advanced crime analytics platform designed to help analyze historical crime data, identify high-risk areas, detect crime hotspots, and generate AI-powered analytical insights for proactive public safety decision-making.

The platform combines machine learning, geospatial intelligence, interactive dashboards, and AI assistance to provide actionable crime analytics for researchers, analysts, and law enforcement simulations.

---

## Features

* Crime dataset upload and preprocessing
* Crime hotspot detection using clustering algorithms
* Interactive heatmaps and geospatial visualizations
* Crime risk prediction using ML models
* Forecasting and anomaly detection
* AI-generated analyst briefings
* Real-time analytics dashboard
* FastAPI-based backend APIs
* Streamlit-powered frontend interface

---

## Tech Stack

### Frontend

* Streamlit
* Plotly
* Folium

### Backend

* FastAPI
* Python

### Machine Learning

* Scikit-learn
* XGBoost
* Random Forest
* Logistic Regression
* KMeans Clustering

### AI Integration

* Gemini API
* LangChain

### Data Processing

* Pandas
* NumPy

---

## System Architecture

```text
Data Sources / CSV Upload
        |
        v
Backend Services -> ML Preprocessing -> Streamlit Dashboard
        |                 |                 |
        |                 v                 v
        |           ML Features        Folium + Plotly
        |                 |
        v                 v
   ModelTrainer -----> Trained Models -----> FastAPI APIs
        |
        v
 Gemini / LangChain Analyst Assistant
```

---

## Project Structure

```text
frontend/
  app.py
  pages/
  components/
  services/

backend/
  api/
  services/
  routes/

ml/
  preprocessing/
  training/
  inference/
  forecasting/
  clustering/

ai_assistant/
maps/
data/
tests/
reports/
```

---

## Installation & Setup

### Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/SafeCity-Vision.git
cd SafeCity-Vision
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux/Mac

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run the Application

### Start Streamlit Frontend

```bash
streamlit run frontend/app.py
```

### Start FastAPI Backend

```bash
uvicorn backend.api.app:app --reload --port 8000
```

---

## API Endpoints

| Method | Endpoint                 | Description               |
| ------ | ------------------------ | ------------------------- |
| GET    | `/health`                | API health check          |
| GET    | `/models/status`         | Model availability status |
| POST   | `/predict/risk`          | Predict crime risk        |
| POST   | `/hotspots/detect`       | Detect crime hotspots     |
| POST   | `/forecast/crime-volume` | Forecast crime trends     |
| POST   | `/assistant/query`       | AI analyst assistant      |

---

## Machine Learning Models

* Random Forest Classifier
* Logistic Regression
* XGBoost
* KMeans Clustering

These models are used for:

* Crime risk prediction
* Hotspot detection
* Pattern analysis
* Forecasting
* Anomaly detection

---

## Future Enhancements

* Real-time CCTV anomaly detection
* PostgreSQL database integration
* Docker containerization
* Cloud deployment (AWS/Render)
* CI/CD pipelines
* Patrol route optimization
* Multi-agent AI workflows

---

## Contributors

* Urvashi Gautam
* Team Members

---

## License

This project is developed for educational, research, and innovation purposes.
