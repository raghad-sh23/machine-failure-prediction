# Predicting Industrial Machine Failures Using Machine Learning

## Project Overview

This project investigates the application of machine learning to industrial machine failure prediction using operating measurements and predictive maintenance data.

The objective is to identify patterns associated with machine failures, compare classification algorithms, and evaluate their potential to support data-driven maintenance decisions.

## Course Information

- **Course:** CS3072 – Data Sciences
- **University:** Effat University
- **Semester:** Fall 2026

### Team Members

- Jana Alayoobi
- Raghad Shamma

## Dataset

The project uses the AI4I 2020 Predictive Maintenance Dataset obtained from the UCI Machine Learning Repository.

- 10,000 observations
- 14 original columns
- 6 original predictors
- 4 engineered predictors
- 1 target variable
- No missing values
- No duplicate rows

The dataset is synthetic and designed to represent realistic industrial operating conditions.

**Source:** [UCI Machine Learning Repository](https://doi.org/10.24432/C5HS5C)

## Data Codebook

### Original Predictor Variables

| Variable | Data Type | Unit | Description |
|---|---|---|---|
| Type | Categorical | L, M, H | Product quality category: low, medium, or high. |
| Air temperature | Continuous | Kelvin (K) | Temperature of the surrounding air. |
| Process temperature | Continuous | Kelvin (K) | Temperature during machine operation. |
| Rotational speed | Discrete numeric | rpm | Rotational speed of the machine. |
| Torque | Continuous | Nm | Rotational force applied during operation. |
| Tool wear | Discrete numeric | Minutes | Accumulated tool usage time. |

### Engineered Predictor Variables

| Variable | Data Type | Unit | Description |
|---|---|---|---|
| Temperature Difference | Continuous | K | Process temperature minus air temperature. |
| Mechanical Power | Continuous | Watts (W) | Torque multiplied by angular speed in radians per second. |
| Wear-Torque Interaction | Continuous | min × Nm | Tool wear multiplied by torque. |
| Wear-Speed Interaction | Discrete numeric | min × rpm | Tool wear multiplied by rotational speed. |

### Target Variable

| Variable | Data Type | Values | Description |
|---|---|---|---|
| Machine failure | Binary categorical | 0, 1 | Indicates whether a machine failure occurred: 0 = No Failure, 1 = Failure. |

### Excluded Variables

| Variable | Description | Reason for Exclusion |
|---|---|---|
| UDI | Unique record identifier | Identifier with no meaningful operational information. |
| Product ID | Unique product identifier | Identifier rather than an operational measurement. |
| TWF | Tool Wear Failure | Potential target leakage. |
| HDF | Heat Dissipation Failure | Potential target leakage. |
| PWF | Power Failure | Potential target leakage. |
| OSF | Overstrain Failure | Potential target leakage. |
| RNF | Random Failure | Potential target leakage. |

### Feature Encoding

The categorical product type variable was converted into numerical form using one-hot encoding. Two binary columns, Type_L and Type_M, were retained, with Type_H serving as the reference category.

The final modeling dataset contains 11 encoded predictor columns representing six original predictors and four engineered predictors, along with one binary target variable.

## Methodology

1. Data loading and inspection
2. Data cleaning and feature selection
3. Feature engineering
4. Exploratory data analysis
5. Categorical encoding and feature scaling
6. Stratified training and testing split
7. Machine learning model implementation
8. Model evaluation and comparison
9. Feature importance analysis

## Machine Learning Models

- Majority-class Baseline
- Logistic Regression
- Decision Tree
- Random Forest

Balanced class weights were applied to the three machine learning models to address class imbalance.

## Results

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Baseline | 96.60% | 0.00% | 0.00% | 0.00% |
| Logistic Regression | 86.15% | 18.24% | 88.24% | 30.23% |
| Decision Tree | 95.05% | 39.31% | 83.82% | 53.52% |
| Random Forest | 99.05% | 96.23% | 75.00% | 84.30% |

Random Forest achieved the highest accuracy, precision, and F1-score among the evaluated models. Logistic Regression achieved the highest recall.

## Key Findings

- Higher torque, tool wear, and mechanical power were associated with machine failures.
- Rotational speed was the most important predictor in the Random Forest model.
- Engineered features accounted for 41.9% of total Random Forest feature importance.
- Random Forest correctly identified 51 out of 68 actual failures, generating only two false alarms.
- Accuracy alone was insufficient for evaluating performance due to class imbalance.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- GitHub

## Repository Contents

- `CS3072_Machine_Failure_Prediction.ipynb`: Complete project notebook, including code, visualizations, analysis, results, discussion, and references.
- `README.md`: Project documentation.

## How to Run the Project

1. Open the Jupyter notebook in Google Colab.
2. Select Runtime > Run all.
3. The dataset will be downloaded automatically from the UCI Machine Learning Repository.

No manual dataset upload is required.

[Open Notebook in Google Colab](https://colab.research.google.com/github/raghad-sh23/Machine-Failure-Prediction/blob/main/CS3072_Machine_Failure_Prediction.ipynb)

## Limitations

The dataset is synthetic, and the models were evaluated using a single stratified training and testing split. Further validation using real-world industrial data is necessary before practical deployment.

## Conclusion

This project demonstrates the potential of machine learning to support predictive maintenance through the classification of industrial machine failures and the identification of relevant operating conditions.
