# Edge Hardware Telemetry & Anomaly Detection Pipeline

> **Note on Portfolio:** *This repository is part of a curated public portfolio showcasing standalone technical concepts. The majority of my consulting work involves proprietary client architecture, edge hardware integrations, and is bound by strict NDAs, and therefore remains private.*

## Project Overview
This repository contains a Google Colab notebook demonstrating a data processing and machine learning pipeline designed for edge computing environments. It simulates the ingestion of hardware telemetry (CPU/GPU load, memory usage) and processes it to predict system failures.

## Technical Approach
1. **Data Ingestion & Filtering:** Generates simulated hardware metrics and utilizes **SQLite** for rapid, high level SQL querying and filtering of high load instances.
2. **Statistical Cleaning:** Applies a z score filter via **SciPy** to remove extreme sensor noise and ensure clean training data.
3. **Predictive Modeling:** Trains a **CatBoostClassifier** to detect system failure anomalies based on the telemetry data, providing robust performance on tabular data without extensive hyperparameter tuning.

## Tech Stack
* **Language:** Python
* **Data Processing:** Pandas, NumPy, SQLite, SciPy
* **Machine Learning:** CatBoost, Scikit Learn

## Usage
The entire pipeline is contained within the provided Jupyter/Colab Notebook. It can be run top to bottom to simulate data generation, SQL filtering, and model training.
