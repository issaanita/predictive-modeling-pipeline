# Predictive Modeling Pipeline

This repository documents the complete workflow followed throughout the project from data exploration to evaluation and comparison of machine learning models.

The workflow includes:

- Exploratory Data Analysis (EDA)
- Data preprocessing
- Feature selection using LASSO
- Model training
- Hyperparameter tuning with GridSearchCV
- Dimensionality reduction using PCA
- Model evaluation and performance comparison

---

## Overview

The objective of this project is to build and evaluate machine learning models capable of classifying breast tumors as benign or malignant based on diagnostic measurements.

The project compares multiple classification algorithms and investigates how different preprocessing and optimization techniques affect model performance.

---

## Features

- Exploratory Data Analysis (EDA)
- Data preprocessing and cleaning
- Feature scaling
- Feature selection using LASSO
- Multiple classification models
  - Logistic Regression
  - Random Forest
  - Support Vector Machine (SVM)
- Hyperparameter tuning using GridSearchCV
- Principal Component Analysis (PCA)
- Model evaluation using:
  - Accuracy
  - Confusion Matrices
  - ROC Curves
  - Classification Report
- Performance comparison and visualization

---

## Dataset

This project uses the **Wisconsin Breast Cancer Diagnostic Dataset** which contains features computed from digitized images of fine needle aspirates of breast masses.

Each sample is classified as either:

- Benign
- Malignant

---

## Project Structure

```text
predictive-modeling-pipeline/
├── README.md
├── requirements.txt
├── notebooks/
│   └── classification.ipynb
├── reports/
│   └── report.pdf
└── images/
```
- **README.md** provides an overview of the project, setup instructions and includes the documentation.
- **requirements.txt** lists the Python dependencies required to run the project.
- **notebooks/** contains the Jupyter notebook implementing the complete machine learning workflow.
- **reports/** contains the technical report describing the methodology and results.
- **images/** contains exported visualizations generated during the analysis, including plots, heatmaps, confusion matrices, ROC curves and PCA visualizations.

---

## Prerequisites

- Python 3.10 or later
- pip
- Jupyter Notebook or JupyterLab

---

## Installation

Clone the repository:

```bash
git clone https://github.com/issaanita/predictive-modeling-pipeline.git
cd predictive-modeling-pipeline
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
notebooks/classification.ipynb
```

---

## Dependencies

The required Python packages are listed in [`requirements.txt`](https://github.com/issaanita/predictive-modeling-pipeline/blob/main/requirements.txt)

- Jupyter
- Matplotlib
- NumPy
- pandas
- scikit-learn

---

## Results

The notebook evaluates multiple machine learning models and compares their performance after preprocessing, feature selection, hyperparameter tuning and dimensionality reduction.

Performance is analyzed using standard classification metrics together with visualizations such as confusion matrices and ROC curves.

---

## Report

A detailed technical report describing the methodology, implementation, experiments, results and conclusions is available in:  
[`reports/report.pdf`](https://github.com/issaanita/predictive-modeling-pipeline/blob/main/reports/report.pdf)
