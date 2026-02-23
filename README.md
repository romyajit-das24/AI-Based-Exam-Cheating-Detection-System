## AI-Based Exam Cheating Detection System

## Project Overview

This project aims to identify potential cheating behavior using structured behavioral features extracted from monitoring systems.

## Machine Learning Pipeline
## Dataset

Structured behavioral dataset (CSV format)

Synthetic data used for prototype training

Easily extendable to real-world datasets

## Data Preprocessing

Handling missing values

Label Encoding

Train-Test Split

Feature Scaling (StandardScaler)

## Model Training

Random Forest Classifier (Primary Model)

SVM (Optional comparison)

Logistic Regression (Baseline)

## Evaluation Metrics

Accuracy Score

Confusion Matrix

Precision

Recall

F1 Score

## Model Saving

Model exported as cheating_model.pkl

Ready for backend integration (FastAPI)

## Tech Stack

Python

Scikit-Learn

Pandas

NumPy

Matplotlib

Seaborn

OpenCV (Future integration)

FastAPI (Backend ready)

## Project Structure

AI-Cheating-Detection/
│
├── dataset.csv
├── cheating_detection_model.ipynb
├── cheating_model.pkl
├── requirements.txt
└── README.md

## Model Performance

Sample Evaluation Results:

Accuracy: ~85–92% (depending on dataset)

Confusion Matrix generated

Classification Report displayed
