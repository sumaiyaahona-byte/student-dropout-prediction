# Student Dropout & Academic Success Prediction

This repository contains the Jupyter notebook **"Are the students getting dropped out?"**, which builds and evaluates multiclass classification models to predict whether higher education students will **Dropout**, remain **Enrolled**, or **Graduate**.

## Dataset Overview

- **Records:** 4,424 student records
- **Original Schema:** 37 columns (36 input features + 1 target column `Target`)
- **Target Classes:** `Dropout`, `Enrolled`, `Graduate` (3-class classification)[cite: 2]
- **Encoded Features:** 244 features after one-hot encoding (`drop_first=True`) across 18 categorical columns[cite: 2]
- **Train / Test Split:** 75% / 25% stratified split (`3,318` training samples, `1,106` test samples)[cite: 2]

## Methodology

1. **Preprocessing:** Categorical features are one-hot encoded (`drop_first=True`), and numerical features are scaled using `StandardScaler`[cite: 2].
2. **Model Training & Cross-Validation:** Three classifiers are evaluated using 5-fold cross-validation:
   - **Logistic Regression**
   - **Decision Tree Classifier** (`max_depth=4`)
   - **Random Forest Classifier** (`n_estimators=200`, `max_depth=None`, `max_features="sqrt"`)[cite: 2]
3. **Evaluation Metrics:** Models are compared on training accuracy, test accuracy, and test **Macro F1** to account for class imbalance[cite: 2].

## Results

| Model | Train Accuracy | Test Accuracy | Test Macro F1 |
| :--- | :---: | :---: | :---: |
| Logistic Regression | 0.8186 | 0.7541 | 0.6783 |
| Decision Tree (`max_depth=4`) | 0.7495 | 0.7450 | 0.6399 |
| Random Forest (`n_estimators=200`, `max_depth=None`, `max_features="sqrt"`) | 1.0000 | 0.7749 | 0.6827 |[cite: 2]



