# Water Quality Prediction and Analysis

Predicts the Potability label (0 or 1) from nine water measurements
using Logistic Regression, Decision Tree and Random Forest.

## Run
pip install pandas numpy matplotlib scikit-learn joblib notebook
jupyter notebook Water_Quality_Prediction_and_Analysis.ipynb

## Result
Random Forest scored best: accuracy 0.649, F1 0.482.
Always predicting non-potable gives 0.61, so predictive power is weak.

## Limitation
This is a learning project, not proof that water is safe to drink.
