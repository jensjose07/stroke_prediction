# Stroke Prediction Model

A machine learning project to predict stroke risk using logistic regression.

## Dataset
- Original data: `stroke.csv`
- Features: age, glucose level, BMI, hypertension, heart disease, etc.
- Target: stroke (0 or 1)

## Model
- Algorithm: Logistic Regression
- Optimization: Balanced class weights + SMOTE + Random Undersampler
- Optimal threshold: 0.42
- Test set performance:
  - Accuracy: 80.82%
  - Precision: 15.88%
  - Recall: 68%
  - F1 Score: 0.2576

## Files
- `stroke_prep.ipynb` - Main notebook with data preprocessing and model training
- `stroke.csv` - Original dataset
- `stroke_cleaned.csv` - Cleaned data
- `stroke_encoded.csv` - Encoded categorical variables
- `stroke_train_balanced.csv` - Balanced training set

## Usage
Run all cells in `stroke_prep.ipynb` to preprocess data and train the model.
