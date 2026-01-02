# Cancer Prediction Classification

## Overview

This project focuses on building and evaluating machine learning classification models to predict cancer outcomes using a real-world medical dataset. Multiple traditional classifiers and a neural network were implemented and compared.

## Dataset

* Name: Cancer Dataset
* Source: Kaggle
* Link: https://www.kaggle.com/datasets/erdemtaha/cancer-data/data

The dataset contains medical features used to classify cancer outcomes.

## Approach

### Data Preparation

* Handled missing values
* Encoded categorical variables
* Standardized numerical features
* Converted target labels into numerical form

### Model Training \& Evaluation

All models were trained using the same training–testing split to ensure fair comparison.

Models implemented:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* XGBoost Classifier
* Neural Network Classifier

### Evaluation Metric

* Primary metric: Accuracy

## Results

* Best Performing Model: Neural Network Classifier
* Accuracy: 0.98

## How to Run

1. Clone the repository
2. Open the notebook for the cancer classification project
3. Run all cells sequentially to:

   * Prepare the data
   * Train classification models
   * Evaluate accuracy

## Summary

The Neural Network Classifier achieved the highest accuracy on the cancer dataset, demonstrating strong performance for medical data classification tasks.

