# MediBuddy Insurance Analysis and Charge Prediction

Analysis of health insurance data to find which factors drive insurance charges, and a machine learning model that predicts the amount spent per policy.

## Dataset

Two Excel files (1,338 policies), joined on `Policy no.`:

- **Medibuddy Insurance Data Price** – age, sex, BMI, charges in INR
- **Medibuddy insurance data personal details** – children, smoker, region

## Tools

Python, Jupyter Notebook, pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## Key Findings

| Factor | Finding |
| --- | --- |
| Smoking | Smokers' average charges are ₹32,050 vs ₹8,434 for non-smokers (about 3.8×) |
| Age | Charges rise from ₹9,398 (18–30) to ₹17,200 (46–64) |
| BMI | Obese customers (BMI > 30) have about 50% higher charges than normal-BMI customers |
| Gender, region, children | Only small differences |

Average amount spent per policy: **₹13,270**

## Machine Learning Model

| Model | Test R² | Test RMSE (INR) |
| --- | --- | --- |
| Gradient Boosting (tuned) | **0.881** | **4,306** |
| Gradient Boosting | 0.879 | 4,331 |
| Random Forest | 0.865 | 4,574 |
| Linear Regression | 0.784 | 5,796 |
| Decision Tree | 0.697 | 6,861 |

- 5-fold cross-validation average R²: 0.841
- Hyperparameters tuned with GridSearchCV (54 combinations)
- Feature importance: Smoker 69%, BMI 18%, Age 12%

## Recommendations

1. Price policies mainly on smoking status, age and BMI.
2. Charge higher premiums for smokers.
3. Offer discounts for customers with a healthy BMI.
4. Gender and region need not be used for separate policies.

## How to Run

1. Install the libraries:
 ```
     pip install -r requirements.txt
 ```
2. Keep the notebook and both Excel files in the same folder.
3. Open `Medibuddy_Analysis.ipynb` in Jupyter and run all cells.

## What the Notebook Includes

- Answers to all 8 business questions, each with a short written explanation
- Statistical tests (t-test, ANOVA, correlation) to check whether differences are significant
- Notes on small groups (4–5 children, underweight) whose results are not reliable
- Comparison of 4 machine learning models, with cross-validation and GridSearchCV tuning
