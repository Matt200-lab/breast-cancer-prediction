# Breast Cancer Malignancy Prediction

## Project Overview

This project applies machine learning to classify breast tumors as benign or malignant using cell nucleus measurements from the Breast Cancer Wisconsin (Diagnostic) dataset.

The primary objective is to minimize false negatives while maintaining strong predictive performance and model interpretability.

## Analytical Question

Can machine learning accurately distinguish between benign and malignant breast tumors based on cell nucleus measurements while minimizing missed malignant cases?

## Dataset

- Dataset: Breast Cancer Wisconsin (Diagnostic)
- Total observations: 569
- Predictive features: 30
- Benign cases: 357 (62.7%)
- Malignant cases: 212 (37.3%)
- Target variable: Diagnosis (0 = Benign, 1 = Malignant)

## Methodology

### Data Preparation
- Missing value and duplicate detection
- Removal of non-predictive columns
- Binary target encoding
- Stratified 80/20 train-test split
- Feature standardization using StandardScaler

### Exploratory Data Analysis
- Target variable distribution
- Feature distributions by diagnosis
- Correlation analysis
- Boxplots and pairplots
- Multicollinearity analysis

### Machine Learning Models
Five classification algorithms were developed and compared:

- Logistic Regression
- Random Forest
- Gradient Boosting
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)

### Model Optimization
Logistic Regression was selected based on its predictive performance and interpretability.

Optimization techniques included:

- GridSearchCV
- Five-fold cross-validation
- L1 regularization
- Decision threshold adjustment from 0.50 to 0.35

## Model Performance

| Metric | Before Tuning | After Tuning |
|---|---:|---:|
| Accuracy | 96.49% | 95.61% |
| Recall | 92.86% | 97.62% |
| Precision | 97.50% | 91.11% |
| F1 Score | 95.12% | 94.25% |
| AUC-ROC | 99.60% | 99.80% |
| False Negatives | 3 | 1 |

## Key Findings

- Recall increased by 4.76 percentage points.
- False negatives decreased from three to one.
- The tuned model correctly identified 41 out of 42 malignant cases in the evaluation sample.
- Higher recall was achieved at the expense of precision and overall accuracy.
- Worst radius, mean concave points, and worst texture were among the most influential features in the tuned Logistic Regression model.

## Analytical Implications

This project demonstrates the importance of selecting evaluation metrics based on the consequences of prediction errors rather than relying exclusively on accuracy.

It also illustrates how decision threshold adjustment can improve model sensitivity while introducing additional false positives.

## Limitations and Future Improvements

- The dataset contains only 569 observations.
- Decision threshold selection used the test dataset, making the reported results exploratory.
- Future work should use a separate validation dataset or nested cross-validation.
- Feature scaling should be incorporated into the cross-validation pipeline.
- External validation is necessary before considering real-world applications.
- This project is for educational and research purposes, not clinical diagnosis.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Running the Project

1. Download the notebook and data.csv.
2. Open the notebook in Google Colab.
3. Run the cells sequentially.
4. Upload data.csv when prompted.
5. The optional final prediction exercise requires an additional file named new_patients_to_predict.csv.

## Author

**Matthieu Kabemba**

Master of Science in Business Analytics  
Franklin University

[Professional Analytics Portfolio](https://matt200-lab.github.io/)

[LinkedIn](https://www.linkedin.com/in/matthieu-kabemba-193b911a5)
