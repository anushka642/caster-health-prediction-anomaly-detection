# Caster Health Prediction System

## Overview

Developed an industrial analytics system to monitor continuous casting operations using statistical and machine learning techniques. The system detects anomalies, calculates health scores, and generates operational recommendations from process sensor data.

## Features

- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Mahalanobis Distance Anomaly Detection
- Isolation Forest Anomaly Detection
- Health Score Generation (0–100)
- Recommendation Engine
- Process Health Visualization

## Tech Stack

- Python
- Pandas
- NumPy
- SciPy
- Scikit-Learn
- Matplotlib
- Jupyter Notebook

## Project Structure

```text
data/
├── raw/
└── processed/

notebooks/
├── 01_data_preparation.ipynb
├── 02_eda.ipynb
├── 03_gaussian_model.ipynb
├── 04_mahalanobis.ipynb
├── 05_isolation_forest.ipynb
└── 06_final_results.ipynb

outputs/
├── gaussian_results.csv
├── isolation_forest_results.csv
├── recommendation_ranges.csv
└── final_results.csv
```

## Methodology

1. Data Preprocessing
2. Exploratory Data Analysis
3. Gaussian Statistical Modeling
4. Mahalanobis Distance Anomaly Detection
5. Isolation Forest Anomaly Detection
6. Health Score & Recommendation Generation

## Results

- Detected abnormal operating conditions using statistical and ML models.
- Generated health scores and health status labels.
- Produced recommended operating ranges for flow and valve parameters.
- Visualized health trends and anomaly patterns.

## Author

**Anushka**  
Vocational Training Project – Tata Steel, Jamshedpur