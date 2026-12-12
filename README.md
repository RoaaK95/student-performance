# Student Performance Prediction

A machine learning project that uses logistic regression to predict whether a student will pass or fail based on demographic, family, and lifestyle-related features.

This project is being developed as a practical implementation of concepts covered in the **DeepLearning.AI Machine Learning Specialization**, with a focus on understanding the mathematics and implementation of logistic regression.

## Project Overview

The goal is to build a binary classification model that predicts student performance.

The target variable is derived from the student's final grade (`G3`):

- **1 – Pass:** Final grade is greater than or equal to 10.
- **0 – Fail:** Final grade is below 10.

The initial experiment focuses on predicting student outcomes without using previous period grades (`G1` and `G2`).

## Dataset

The project uses the [Student Performance Dataset](https://archive.ics.uci.edu/dataset/320/student) from the UCI Machine Learning Repository.

The dataset contains student information, including:

- Demographic information
- Family background
- Study habits
- Social activities and lifestyle
- Academic performance

The initial implementation uses the mathematics course dataset (`student-mat.csv`).

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

## Project Progress

### 1. Data Preparation

- Loaded and inspected the dataset.
- Examined column data types and dataset structure.
- Checked for missing values.
- Examined the distribution of final grades.
- Created a binary target variable (`passed`).
- Checked the target class distribution.
- Identified numerical and categorical features.
- Selected the initial numerical features for the model.

### 2. Logistic Regression

Planned implementation:

- Split the dataset into training and test sets.
- Apply feature scaling.
- Implement the sigmoid function.
- Implement the logistic regression cost function.
- Calculate gradients.
- Implement gradient descent.
- Explore regularisation.
- Train and evaluate the model.

## Project Structure

```text
student-performance-prediction/
│
├── data/
│   └── student-mat.csv
│
├── notebooks/
│   └── student_performance.ipynb
│
├── README.md
└── .gitignore
```

*The structure may evolve as the project develops.*

## Learning Objectives

- Understand binary classification using logistic regression.
- Implement the mathematical foundations of logistic regression.
- Understand gradient descent and regularisation.
- Evaluate classification performance.
- Practise applying machine learning concepts to a real-world dataset.

## Project Status

**In Progress**

This is an educational and practical machine learning project. The implementation and documentation will be updated as the project progresses.
