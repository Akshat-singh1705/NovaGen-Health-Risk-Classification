# NovaGen — Health Risk Classification

> A supervised machine learning project exploring health-related data classification using multiple machine learning algorithms.

## Overview

NovaGen is a supervised machine learning project developed as part of a machine learning assignment.

The project focuses on using health-related information, including physiological measurements, lifestyle factors, and medical indicators, to classify individuals based on their health outcome.

Multiple supervised machine learning algorithms are implemented and evaluated to explore their performance on the classification task.

---

## Problem Statement

NovaGen Research Labs is conducting large-scale population health studies to better understand how underlying health conditions influence disease risk and long-term health outcomes.

The objective of this project is to develop a supervised machine learning model that can classify individuals as **healthy** or **unhealthy** based on the available health-related data.

This type of classification can support research activities such as:

* Selecting eligible participants for clinical trials and longitudinal studies
* Stratifying populations for risk-based analysis
* Comparing health outcomes across different population groups

> **Note:** This project is developed for educational purposes and is not intended for clinical diagnosis or medical decision-making.

---

## Dataset

The dataset contains health records of approximately **9,800 individuals** and includes a combination of numerical and categorical health indicators.

### Features

The dataset contains information related to:

* Age
* BMI
* Blood Pressure
* Cholesterol
* Glucose Level
* Heart Rate
* Sleep Hours
* Exercise Hours
* Water Intake
* Stress Level
* Smoking
* Alcohol Consumption
* Diet
* Mental Health
* Physical Activity
* Medical History
* Allergies
* Diet Type
* Blood Group

The **Target** variable represents the health outcome used for the classification task.

---

## Project Workflow

The project follows the following supervised machine learning workflow:

1. Load the dataset
2. Inspect the dataset structure
3. Check dataset shape and information
4. Check for null values
5. Generate descriptive statistics
6. Select features and target variable
7. Split the data into training and testing sets
8. Train multiple classification models
9. Apply regularization techniques
10. Perform hyperparameter tuning
11. Evaluate model predictions using classification metrics

---

## Data Inspection

Initial data inspection was performed to understand the dataset before model training.

The following checks were performed:

* Dataset shape
* Dataset information and data types
* Null-value checking
* Descriptive statistical analysis
* Column inspection

These steps were used to gain an initial understanding of the dataset and its structure.

---

## Machine Learning Models

Several supervised machine learning algorithms were implemented as part of the project.

### 1. Logistic Regression

A basic Logistic Regression model was implemented as a classification approach for the health outcome prediction task.

The model was evaluated using:

* Accuracy
* Precision
* Classification Report
* Confusion Matrix

---

### 2. Logistic Regression with L1 Regularization

L1 regularization, also known as Lasso regularization, was applied to Logistic Regression.

This was explored to understand the effect of regularization on the classification model.

---

### 3. Logistic Regression with L2 Regularization

L2 regularization, also known as Ridge regularization, was also implemented with Logistic Regression.

This allowed the project to explore and compare different regularization approaches for Logistic Regression.

---

### 4. Gaussian Naive Bayes

Gaussian Naive Bayes was implemented as a probabilistic classification algorithm.

The model was trained on the training dataset and evaluated on the test dataset using classification metrics and a confusion matrix.

---

### 5. K-Nearest Neighbors

A K-Nearest Neighbors (KNN) classifier was implemented using a fixed number of neighbors.

The model was evaluated on the test dataset using:

* Accuracy
* Precision
* Classification Report
* Confusion Matrix

---

### 6. Tuned K-Nearest Neighbors

The KNN model was further optimized using a Scikit-learn Pipeline.

The tuning process included:

* `StandardScaler` for feature scaling
* `Pipeline` for combining preprocessing and modeling
* `GridSearchCV` for hyperparameter tuning
* 5-fold cross-validation
* Recall as the scoring metric

The number of neighbors was tuned across multiple values to identify the best-performing configuration according to the selected recall-based evaluation criterion.

---

### 7. Tuned Decision Tree

A Decision Tree classifier was optimized using `GridSearchCV`.

The hyperparameter search explored:

* `max_depth`
* `min_samples_split`

The model was evaluated using 5-fold cross-validation during the grid search process.

The tuned Decision Tree was then evaluated on the test dataset using classification metrics and a confusion matrix.

---

## Model Evaluation

The implemented models were evaluated using several classification metrics:

* **Accuracy** — Measures the overall proportion of correct predictions.
* **Precision** — Measures how many predicted positive cases were actually positive.
* **Recall** — Measures how many actual positive cases were correctly identified.
* **F1-Score** — Provides a balance between precision and recall.
* **Classification Report** — Provides a summary of key classification metrics.
* **Confusion Matrix** — Provides a breakdown of correct and incorrect predictions.

The evaluation results are generated directly within the Jupyter Notebook for the different models.

---

## Hyperparameter Tuning

Hyperparameter tuning was performed for KNN and Decision Tree models using `GridSearchCV`.

For KNN, a Pipeline was used to combine feature scaling and model training. The number of neighbors was tuned using 5-fold cross-validation, with **recall** selected as the scoring metric.

For the Decision Tree model, `max_depth` and `min_samples_split` were explored through a grid search with 5-fold cross-validation.

---

## Technologies Used

* Python
* Pandas
* Scikit-learn
* Jupyter Notebook

### Machine Learning Libraries

* Logistic Regression
* Gaussian Naive Bayes
* K-Nearest Neighbors
* Decision Tree
* GridSearchCV
* StandardScaler
* Pipeline

---

## Project Structure

```text
NovaGen-Health-Risk-Classification/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── NovaGen.ipynb
│
└── Datasets/
    └── novagen_dataset.csv
```

---

## How to Run

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd NovaGen-Health-Risk-Classification
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Notebook

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```text
NovaGen.ipynb
```

Run the cells sequentially to reproduce the data inspection, model training, hyperparameter tuning, and evaluation process.

---

## Future Improvements

The current project provides a foundation for exploring supervised machine learning techniques for health-related classification. Several improvements can be explored in future versions:

* Perform more detailed exploratory data analysis (EDA)
* Add data visualizations for important features
* Analyze the target class distribution
* Investigate relationships between health indicators and the target variable
* Improve feature preprocessing and feature selection
* Revisit the handling of categorical and one-hot encoded features
* Use stratified train-test splitting where appropriate
* Apply feature scaling to models that may benefit from it
* Tune Logistic Regression hyperparameters
* Experiment with Random Forest
* Experiment with Support Vector Machine (SVM)
* Compare all models using a single consolidated results table
* Apply cross-validation consistently across different models
* Add ROC curves and ROC-AUC evaluation
* Visualize confusion matrices for different models
* Analyze feature importance for tree-based models
* Explore model interpretability and explainability techniques
* Investigate class imbalance handling if required
* Evaluate the models using an independent dataset
* Improve the overall model selection and comparison process

---

## Conclusion

NovaGen demonstrates the application of supervised machine learning techniques to a health-related classification problem.

The project explores multiple classification algorithms, including Logistic Regression, Logistic Regression with L1 and L2 regularization, Gaussian Naive Bayes, K-Nearest Neighbors, and a tuned Decision Tree model.

The project also demonstrates the use of feature scaling, Scikit-learn Pipelines, GridSearchCV, 5-fold cross-validation, and hyperparameter tuning.

The implemented models are evaluated using accuracy, precision, recall, F1-score, classification reports, and confusion matrices.

Overall, this project provides practical experience in applying supervised machine learning techniques and evaluating different classification approaches using Python and Scikit-learn.
