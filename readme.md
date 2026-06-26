# Customer Segmentation and Churn Prediction System

## Overview

This project predicts customer churn for a telecom company using the **Random Forest** algorithm and segments customers into meaningful groups using **K-Means Clustering**. It helps identify customers who are likely to leave and provides insights that can support customer retention and targeted marketing strategies.

## Features

* Exploratory Data Analysis (EDA)
* Data Cleaning and Preprocessing
* Customer Churn Prediction using Random Forest
* Hyperparameter Tuning and Cross Validation
* Feature Importance Analysis
* Customer Segmentation using K-Means Clustering

## Dataset

The project uses the **Telco Customer Churn Dataset**, which contains customer demographics, subscribed services, billing information, and churn status.

**Target Variable**

* `1` – Customer Churned
* `0` – Customer Retained

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

## Workflow

1. Load and explore the dataset.
2. Clean and preprocess the data.
3. Encode categorical features and handle missing values.
4. Train a Random Forest classifier.
5. Optimize the model using class balancing and hyperparameter tuning.
6. Evaluate the model using Accuracy, Precision, Recall, F1-Score, ROC-AUC, and Cross Validation.
7. Segment customers using K-Means clustering.

## Machine Learning Models

### Random Forest

Random Forest was chosen because it:

* Handles both numerical and categorical features effectively.
* Reduces overfitting through ensemble learning.
* Provides feature importance scores.
* Delivers strong classification performance.

### K-Means Clustering

K-Means was used to group customers based on:

* Tenure
* Monthly Charges
* Total Charges
* Predicted Churn Probability

The optimal number of clusters was selected using the Elbow Method.

## Project Structure

```text
customer-churn-prediction/
│
├── Telco_customer_churn.xlsx
├── cbsotproject1.py
├── README.md
└── requirements.txt
```

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/customer-churn-prediction.git
```

Install the required packages:

```bash
pip install -r requirements.txt
```

or

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
```

## Run the Project

Place the dataset (`Telco_customer_churn.xlsx`) in the project directory and run:

```bash
python cbsotproject1.py
```

## Results

* Predicts customer churn using Random Forest.
* Identifies key factors influencing churn through feature importance.
* Segments customers into distinct groups using K-Means.
* Provides insights to support customer retention and business decisions.

## Future Improvements

* XGBoost and LightGBM implementation
* Streamlit dashboard
* Flask API for real-time predictions
* Automated customer retention recommendations


