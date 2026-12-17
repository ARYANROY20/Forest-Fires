# Algerian Forest Fires – FWI Prediction

A Flask-based machine learning web application that predicts the **Fire Weather Index (FWI)** from meteorological and fuel-moisture indicators using a trained Ridge Regression model and `StandardScaler` feature normalization.

---

## Overview

This project combines exploratory data analysis and regression modeling on the **Algerian Forest Fires** dataset (covering the **Bejaia** and **Sidi-Bel Abbes** regions) with a web interface designed for fire-weather analysis and prediction.

The application takes nine ordered meteorological and fire-weather parameters, scales them with the serialized `StandardScaler`, and predicts the numerical FWI value via the serialized `Ridge` regression model.

---

## Project Structure

```text
Algerain Forest Fires/
├── application.py                                  # Flask application, routes, and prediction logic
├── models/
│   ├── ridge.pkl                                   # Trained scikit-learn Ridge Regression model
│   └── scaler.pkl                                  # Fitted StandardScaler preprocessing transformer
├── notebooks/
│   ├── Algerian_forest_fires_dataset_UPDATE.csv    # Raw dataset
│   ├── Algerian_forest_fires_cleaned_dataset.csv   # Cleaned dataset used for modeling
│   ├── EDA.ipynb                                   # Exploratory data analysis notebook
│   └── ModelTraining.ipynb                         # Feature preprocessing and model training notebook
├── static/
│   ├── css/
│   │   └── style.css                               # Wildfire Intelligence UI stylesheet
│   └── images/
│       └── hero-wildfire.jpg                       # Hero banner background image
└── templates/
    ├── base.html                                   # Shared Jinja2 layout (hero, form, result panel, footer)
    ├── index.html                                  # Landing page rendered at GET /
    └── home.html                                   # Prediction view rendered at GET/POST /predict
```

---

## Input Features

The prediction form collects nine numerical inputs in the exact order expected by `StandardScaler` and `Ridge`:

| Group | Feature Name | Description | Units / Encoding |
| :--- | :--- | :--- | :--- |
| **Atmospheric Conditions** | `Temperature` | Noon air temperature | &deg;C |
| | `RH` | Relative humidity | % |
| | `Ws` | Surface wind speed | km/h |
| | `Rain` | 24-hour accumulated rainfall | mm |
| **Fire Weather Indicators** | `FFMC` | Fine Fuel Moisture Code | Numeric index |
| | `DMC` | Duff Moisture Code | Numeric index |
| | `ISI` | Initial Spread Index | Numeric index |
| **Additional Parameters** | `Classes` | Encoded fire occurrence class | `0` = Not Fire, `1` = Fire |
| | `Region` | Monitored Algerian region | `0` = Bejaia, `1` = Sidi-Bel Abbes |

---

## Flask Routes

- `GET /` — Renders `index.html` with the prediction form and initial standby FWI output panel.
- `GET /predict` — Renders `home.html` with the prediction form.
- `POST /predict` — Reads the nine form parameters, transforms them with `models/scaler.pkl`, computes the FWI prediction using `models/ridge.pkl`, and renders `home.html` with `result`.

---

## Running Locally

### Prerequisites

- Python 3.x
- Python packages used by `application.py`:
  - `flask`
  - `numpy`
  - `pandas`
  - `scikit-learn`

### Start the Server

1. Install the required packages in your Python environment if not already present:

   ```bash
   pip install flask numpy pandas scikit-learn
   ```

2. Run the Flask application from the project root directory:

   ```bash
   python application.py
   ```

3. Open your browser and navigate to:

   ```text
   http://127.0.0.1:5000/
   ```

---

## Tech Stack

- **Backend:** Flask, Python
- **Machine Learning:** scikit-learn (`Ridge`, `StandardScaler`), NumPy, pandas
- **Frontend:** Jinja2 templates, HTML5, CSS3
