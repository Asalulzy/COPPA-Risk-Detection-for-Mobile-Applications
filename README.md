# COPPA Risk Detection for Mobile Applications

## Overview

This project focuses on identifying mobile applications that may be at risk of violating the Children's Online Privacy Protection Act (COPPA) using machine learning techniques. The objective is to support safer digital environments for children by automatically detecting applications with characteristics that indicate potential privacy compliance issues.

The model analyzes app metadata, developer information, audience indicators, privacy-related attributes, and other application characteristics to estimate the likelihood of COPPA non-compliance. The solution was developed as part of the **Find IT Data Analytics Competition 2025**.

## Key Features

* Predict potential COPPA compliance risks for mobile applications.
* Analyze app metadata and privacy-related characteristics.
* Detect patterns associated with children's privacy violations.
* Ensemble-based classification combining multiple machine learning algorithms.
* Support risk assessment for app marketplaces, regulators, and developers.

## Technical Approach

### Data Processing

* Data cleaning and preprocessing.
* Handling missing values and categorical variables.
* Feature engineering from app metadata and developer information.
* Class imbalance handling and model optimization.

### Machine Learning Models

* **XGBoost Classifier**
* **Logistic Regression**
* **Ensemble Learning** combining both models for improved predictive performance.

## Technical Stack

* **Language:** Python
* **Machine Learning:** XGBoost, Logistic Regression
* **Data Processing:** Pandas, NumPy
* **Model Evaluation:** Scikit-learn

## Results

* Achieved **0.88 AUC Score** on the public leaderboard.
* Successfully ranked among top-performing solutions in the **Find IT Data Analytics Competition 2025**.
* Demonstrated strong capability in identifying high-risk applications based on behavioral and metadata patterns.

## Motivation

As children's engagement with mobile applications continues to grow, ensuring compliance with privacy regulations becomes increasingly important. Manual review of thousands of applications is resource-intensive and difficult to scale. This project demonstrates how machine learning can be used to proactively identify apps that may pose privacy risks to children, supporting safer digital ecosystems and more efficient regulatory oversight.
