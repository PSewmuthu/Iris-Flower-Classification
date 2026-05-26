# Iris Flower Classification

This repository contains an end-to-end machine learning project focused on classifying iris flowers into three distinct species: **Setosa**, **Versicolor**, and **Virginica**. The project utilizes the classic Iris dataset, involving data exploration, visualization, and the training of multiple classification models.

## Project Overview

The Iris dataset consists of 150 samples with four features each:

- Sepal length (cm)
- Sepal width (cm)
- Petal length (cm)
- Petal width (cm)

This project demonstrates the process of preparing this data, analyzing feature distributions, and implementing machine learning algorithms to achieve accurate species classification.

## Dependencies

This project is built with Python and requires the following libraries:

- `pandas`
- `numpy`
- `scikit-learn`
- `matplotlib`
- `seaborn`
- `joblib`

## Exploratory Data Analysis (EDA)

The analysis includes data inspection and visualization to understand feature relationships. Key findings show that the dataset is perfectly balanced with 50 samples per species.

## Machine Learning Models

Several models were implemented, trained, and evaluated in the provided Jupyter notebook:

1. **K-Nearest Neighbors (KNN)**
2. **Logistic Regression**
3. **Support Vector Machines (SVM)**

## Model Persistence

To facilitate future use and deployment, the trained models have been serialized and saved using `joblib`:

- `models/knn_model.pkl`
- `models/logreg_model.pkl`
- `models/svm_model.pkl`

## How to Use

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/PSewmuthu/Iris-Flower-Classification.git](https://github.com/PSewmuthu/Iris-Flower-Classification.git)
   ```
2. **Setup environment:** Ensure you have the required dependencies installed.
3. **Explore:** Open `iris classification.ipynb` in a Jupyter Notebook or IDE to walk through the analysis, training, and evaluation steps.
