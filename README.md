# Bank Marketing Subscription Prediction

## Project Overview

This project focuses on predicting whether a bank customer will subscribe to a term deposit based on customer information and previous marketing campaign details.

The project uses Machine Learning classification techniques to analyze customer data and predict the target variable `y` (yes/no).

## Problem Statement

Banks conduct marketing campaigns to encourage customers to subscribe to term deposits. However, not every customer responds positively.

The objective of this project is to build a Machine Learning model that predicts whether a customer is likely to subscribe to a term deposit.

## Dataset

- **Dataset:** Bank Marketing Dataset
- **Total Records:** 41,188
- **Target Variable:** `y`
- **Target Classes:** `yes` and `no`

The dataset contains customer information, contact details, campaign information, and other relevant attributes.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Data Loading
2. Data Understanding
3. Exploratory Data Analysis (EDA)
4. Data Cleaning
5. Handling Unknown Values
6. Duplicate Value Checking
7. Separating Numerical and Categorical Features
8. Train-Test Split
9. Data Preprocessing
10. Feature Scaling and Encoding
11. Machine Learning Model Training
12. Model Evaluation
13. Error Analysis

## Machine Learning Model

**Logistic Regression**

A classification algorithm used to predict whether a customer will subscribe to a term deposit.

The preprocessing and model training steps are organized using a Scikit-learn Pipeline.

## Model Evaluation

The model is evaluated using the following classification metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

Error analysis is also performed to understand incorrect predictions, including False Positives and False Negatives.

## Assumptions and Limitations

- The model learns patterns from historical bank marketing data.
- Predictions depend on the quality and features of the available dataset.
- Historical customer behavior may not represent future customer behavior.
- The model's predictions are not guaranteed outcomes.
- The `duration` feature should be excluded if the goal is to predict subscription before the marketing call, because call duration is not known in advance.

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Open the project folder:

   ```bash
   cd Bank-Marketing-Capstone
   ```

3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `main.ipynb` and run the cells.

## Project Structure

```text
Bank-Marketing-Capstone/
│
├── main.ipynb
├── bank-additional-full.csv
├── requirements.txt
└── README.md
```

## Conclusion

This project demonstrates an end-to-end Machine Learning classification workflow, starting from data understanding and preprocessing to model evaluation and error analysis.

The project provides practical experience in applying Machine Learning techniques to a real-world banking marketing problem.

---

**Author:** Avanish

**Project Type:** Data Science & Machine Learning Capstone Project