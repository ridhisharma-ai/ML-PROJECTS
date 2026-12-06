# Iris Species Classification & Ensemble Learning

An end-to-end Machine Learning repository demonstrating supervised classification workflows on the Iris dataset—comparing linear decision boundaries (**Logistic Regression**) against ensemble tree-based modeling (**Random Forest Classifier**).

## Project Overview

The goal of this project is to build, train, and evaluate classification models capable of accurately predicting iris flower species (*Setosa*, *Versicolor*, *Virginica*) from sepal and petal measurements, while following clean preprocessing and train-test evaluation practices.

## Repository Structure

* **`level_2_task_1.ipynb`** — Data exploration, feature preprocessing, and multi-class/binary classification using **Logistic Regression** with accuracy and confusion matrix evaluation.
* **`level_3_task_1.ipynb`** — Ensemble modeling using **Random Forest Classifier**, hyperparameter tuning, and feature importance analysis.
* **`1) iris - TRAINING SET.csv`** — Training split used for model fitting and validation.
* **`iris - TESTING SET (1).csv`** — Hold-out test split used for unbiased performance evaluation.

## ML Workflow

1. **Data Preprocessing:** Handling missing values, encoding categorical target labels, and scaling numerical features.
2. **Model Training:** Fitting baseline linear models (Logistic Regression) and ensemble models (Random Forest).
3. **Evaluation & Visualization:** Assessing model generalization using accuracy scores, classification reports, confusion matrices, and feature importance plots.

## Tech Stack

* **Language:** Python 3
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning:** Scikit-learn
* **Visualization:** Matplotlib, Seaborn

## How to Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/ridhisharma-ai/ML-PROJECTS.git](https://github.com/ridhisharma-ai/ML-PROJECTS.git)
   cd ML-PROJECTS
