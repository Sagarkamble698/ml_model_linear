# Student Pass Prediction

## Project Overview

This Machine Learning project predicts whether a student will **Pass** or **Fail** based on academic performance and study-related factors.

The goal of this project is to understand:

* Data preprocessing
* Exploratory Data Analysis (EDA)
* Feature engineering
* Model training
* Model evaluation

---

## Problem Statement

Educational institutions can use this system to identify students who may need additional support before final examinations.

The model predicts:

* **Pass = 1**
* **Fail = 0**

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Seaborn
* Jupyter Notebook

---

## Dataset Features

Example input features:

| Feature         | Description                 |
| --------------- | --------------------------- |
| hours_study     | Daily study hours           |
| attendance      | Attendance percentage       |
| previous_marks  | Previous exam marks         |
| assignments     | Assignment completion       |
| sleep_hours     | Average sleep hours         |
| internet_usage  | Daily internet usage        |
| extracurricular | Participation in activities |

Target column:

```text id="mqaq7q"
pass
```

---

## Machine Learning Workflow

### 1. Data Collection

Load dataset using Pandas.

### 2. Data Cleaning

* Handle missing values
* Remove duplicates
* Fix data types

### 3. Exploratory Data Analysis (EDA)

* Distribution plots
* Correlation heatmap
* Pass/Fail analysis

### 4. Feature Engineering

* Feature selection
* Encoding categorical data
* Feature scaling

### 5. Model Training

Algorithms used:

* Logistic Regression
* Decision Tree
* Random Forest
* XGBoost

### 6. Model Evaluation

Evaluation metrics:

* Accuracy Score
* Confusion Matrix
* Precision
* Recall
* F1 Score

---

## Project Structure

```text id="jlwm1x"
Student-Pass-Prediction/
│
├── dataset.csv
├── student_pass_prediction.ipynb
├── requirements.txt
├── README.md
└── images/
```

---

## Installation

Clone the repository:

```bash id="mop8ek"
git clone https://github.com/yourusername/student-pass-prediction.git
```

Move into project folder:

```bash id="bgx5c4"
cd student-pass-prediction
```

Install dependencies:

```bash id="vfr15x"
pip install -r requirements.txt
```

---

## Run Jupyter Notebook

```bash id="h7o1rp"
jupyter notebook
```

Open:

```text id="h9z5bq"
student_pass_prediction.ipynb
```

---

## Example Libraries

```python id="xg1h0d"
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score
```

---

## Example Results

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | 82%      |
| Decision Tree       | 85%      |
| Random Forest       | 91%      |
| XGBoost             | 93%      |

---

## Future Improvements

* Deploy with Gradio
* Deploy with Streamlit
* Add deep learning model
* Real-time prediction system
* Student performance dashboard

---

## Screenshots

Add:

* EDA graphs
* Confusion matrix
* Model accuracy plots
* Prediction UI screenshots

---

## Applications

* Educational analytics
* Student monitoring systems
* Early performance prediction
* Academic support systems

---

## Author

Sagar kamble

---

## License

This project is open-source and available under the MIT License.
