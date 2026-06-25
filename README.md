# PySurvey: Flatten COVID Data
### **Team 7 | Python Avengers**
* **Project Scale:** 266,202 Survey Responses

---

## 📌 Project Overview
This repository contains an end-to-end data engineering and predictive analytics pipeline built to process massive, self-reported public health survey data. By transforming raw, unorganized survey responses into clean, actionable data structures, this project provides a scalable framework for real-time syndromic surveillance—identifying regional health risks and community transmission trends long before clinical testing results are officially reported.

## 🏗️ Interactive Notebook Pipeline
The analytical lifecycle is structured across five modular Jupyter Notebooks:

* **`Team7_PythonAvengers_Category1_DataCleaning.ipynb` (Data Engineering)**
  * Engineered a robust parsing and normalization pipeline for multi-wave datasets.
  * Applied optimization practices including schema deduplication, conservative null-value mapping, and strategic downcasting to memory-efficient data types (`int8` and categorical formats).

* **`Team7_PythonAvengers_Category2_Descriptive_Analysis.ipynb` (Descriptive Surveillance)**
  * Modeled epidemiological curves to map out disease stabilization and identify mathematical tipping points.
  * Conducted regional analysis to isolate localized community exposure vectors and extract high-density geographic hotspots.

* **`Team7_PythonAvengers_Category3_Prescriptive_Analysis.ipynb` (Prescriptive Triage)**
  * Evaluated non-linear risk compounding effects for patients presenting with multiple underlying comorbidities.
  * Utilized machine learning feature importance to drive risk-based medical asset distribution and establish clinically justified quarantine policies.

* **`Team7_PythonAvengers_Category4_PredictiveAnalysis.ipynb` (Predictive Modeling & Validation)**
  * Developed probabilistic modeling frameworks to identify high-confidence "symptom fingerprints" and evaluate total symptom burdens.
  * Validated predictive survey insights against actual laboratory test outcomes to measure real-world framework accuracy.

* **`Team7_PythonAvengers_Dashboard.ipynb` (Production Deployment)**
  * Synthesized all data layers, predictive rules, and statistical visualizations into an interactive dashboard portal built for production rendering.

## 🛠️ Tech Stack & Core Competencies
* **Data Engineering & Optimization:** Core Python, Pandas, NumPy, Regular Expressions (Regex), Columnar Data Structuring
* **Statistical Modeling & Machine Learning:** Scikit-Learn, Statsmodels, Feature Importance, Logistic Regression, Probability Matrices
* **Data Visualization & Delivery:** Plotly, IPywidgets, Interactive UI Components, Production Rendering (Voila-ready)
