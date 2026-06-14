# Traffic Accident Severity Prediction

## Project Overview

The Traffic Accident Severity Prediction project aims to predict the severity of road accidents using machine learning techniques. By analyzing factors such as weather conditions, road infrastructure, environmental conditions, and time-related attributes, the model classifies accidents into different severity levels.

This project helps traffic management authorities, insurance companies, and public safety organizations identify high-risk situations and take preventive measures to reduce accident-related risks.

---

## Objectives

* Predict accident severity using historical accident data.
* Analyze the impact of weather, road conditions, and time on accident severity.
* Compare multiple machine learning algorithms.
* Identify the most influential features affecting accident severity.
* Provide visual insights through data analysis and dashboards.
* Enable real-time severity prediction using a trained model.

---

## Dataset

**Dataset Source:** US Accidents Dataset (Kaggle)

The dataset contains millions of accident records collected from various traffic and transportation sources across the United States.

Target Variable:

* Severity (1–4)

  * 1: Minor
  * 2: Moderate
  * 3: Serious
  * 4: Critical/Fatal

---

## Technologies Used

### Programming Language

* Python

### Data Processing

* Pandas
* NumPy

### Data Visualization

* Matplotlib
* Seaborn
* Plotly

### Machine Learning

* Scikit-learn
* XGBoost
* LightGBM

### Model Deployment (Optional)

* Flask

### Dashboarding

* Power BI

---

## Project Workflow

### 1. Data Collection

* Download the dataset from Kaggle.
* Load the dataset into Python using Pandas.

### 2. Data Preprocessing

* Handle missing values.
* Remove unnecessary columns.
* Convert data types.
* Encode categorical features.

### 3. Feature Engineering

* Extract Hour from Start_Time.
* Extract Day of Week.
* Extract Month.
* Create meaningful predictors.

### 4. Exploratory Data Analysis (EDA)

* Accident severity distribution.
* Weather condition analysis.
* Time-based accident trends.
* Correlation analysis.

### 5. Model Building

Implemented multiple machine learning models:

* Random Forest Classifier
* XGBoost Classifier
* LightGBM Classifier

### 6. Model Evaluation

Evaluation metrics used:

* Accuracy Score
* Precision
* Recall
* F1 Score
* Confusion Matrix

### 7. Feature Importance Analysis

Identify factors that contribute most to accident severity prediction.

### 8. Model Saving

Store the trained model using Joblib for future predictions.

### 9. Deployment (Optional)

Deploy the trained model using Flask for real-time predictions.

---

## Project Structure

```text
Traffic_Accident_Severity_Prediction/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│
├── models/
│   ├── accident_severity_model.pkl
│   └── scaler.pkl
│
├── reports/
│
├── app/
│
├── src/
│
├── README.md
│
└── requirements.txt
```

---

## Features Used

* Temperature(F)
* Humidity(%)
* Pressure(in)
* Visibility(mi)
* Wind_Speed(mph)
* Weather_Condition
* Sunrise_Sunset
* Amenity
* Bump
* Crossing
* Junction
* Hour
* Day
* Month

---

## Sample Prediction

Input:

```python
sample = [[
70,
80,
29.5,
10,
5,
1,
0,
1,
0,
1,
1,
14,
2,
5
]]
```

Output:

```text
Predicted Severity: 2
```

---

## Key Insights

* Poor visibility increases accident severity.
* Weather conditions significantly influence accident outcomes.
* Certain time periods experience higher accident severity rates.
* Road infrastructure features such as junctions and crossings contribute to accident risks.

---

## Future Improvements

* Hyperparameter tuning for better accuracy.
* Real-time traffic and weather data integration.
* Deep learning-based severity prediction.
* Interactive web application.
* Geospatial accident hotspot analysis.
* Cloud deployment for scalable predictions.

---

## Conclusion

This project demonstrates how machine learning can be applied to traffic safety analysis. By predicting accident severity using environmental and road-related factors, authorities can proactively identify high-risk situations and improve public safety measures.

---

## Author

Data Science Internship Project

Traffic Accident Severity Prediction using Machine Learning
