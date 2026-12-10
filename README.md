# Heart Disease Prediction

A guided research project analyzing clinical and demographic data to predict heart disease, and examining whether risk associations differ between men and women.

## Research Questions
1. Which clinical and demographic variables predict heart disease?
2. Do the associations with heart disease differ between men and women?

## Data
- **Source:** [Heart Disease Dataset (David Lapp, Kaggle)](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset)
- **Size:** 301 unique patients after removing duplicates (163 with heart disease, 138 without; 206 men, 95 women)
- **Variables:** age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar, resting ECG, max heart rate, exercise-induced angina, ST depression, ST slope, number of major vessels, thalium test result

## Methods
**Statistical analysis**
- Descriptive statistics for all variables
- Chi-square test (sex × heart disease) with Cramér's V
- Welch's t-test (age by sex among patients) with Cohen's d
- Pearson correlation (age × resting blood pressure), overall and by sex

**Machine learning**
- Stratified 80/20 train/test split (240 / 61)
- Preprocessing pipeline: standardization + one-hot encoding, fitted on training data only
- 5 classifiers compared with stratified 5-fold cross-validation: Logistic Regression, Decision Tree, Random Forest, Histogram Gradient Boosting, XGBoost
- Hyperparameter tuning of the best model (Random Forest), optimized for F1

## Key Results
| Model | CV ROC-AUC |
|---|---|
| **Random Forest** | **0.924** |
| Logistic Regression | 0.921 |
| Hist Gradient Boosting | 0.908 |
| XGBoost | 0.904 |
| Decision Tree | 0.856 |

**Final model on the held-out test set (n = 61):** AUC 0.882 · Accuracy 0.803 · Precision 0.818 · Recall 0.818 · F1 0.818

- Most important features: max heart rate (thalach), thalium test result, chest pain type, ST depression, and number of major vessels
- Heart disease was more common among women (74.7%) than men (44.7%) in this sample: χ²(1) = 22.49, p < .001, Cramér's V = 0.27. This likely reflects how the dataset was sampled rather than the general population.

## Limitations
- Small sample (61 test observations), so metrics are sensitive to a few misclassifications
- More men than women in the sample
- No external validation; the model is not a diagnostic tool, and associations do not imply causation

## Files
- `heart_disease_analysis.ipynb` – full analysis code and outputs
- `Full_Research_Report.pdf` – full research report (Hebrew)

## Tools
Python · pandas · NumPy · scikit-learn · XGBoost · Matplotlib · Seaborn · Google Colab
