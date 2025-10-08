# Diabetes Prediction using SVM

## Project Overview
This project predicts whether a person is diabetic or not based on health diagnostic measurements from the **Pima Indians Diabetes Dataset**.  
The goal is to demonstrate a complete **machine learning workflow**: data preprocessing, exploratory data analysis (EDA), model training, evaluation, and prediction.

## Dataset
- **Source:** Pima Indians Diabetes Dataset  
- **Total Records:** 768  
- **Features (8):** Pregnancies, Glucose, Blood Pressure, Skin Thickness, Insulin, BMI, Diabetes Pedigree Function, Age  
- **Target Variable:** `Outcome` (0 = Not Diabetic, 1 = Diabetic)

## Methodology
1. **Exploratory Data Analysis (EDA)**
   - Visualizations: Histogram, Correlation Heatmap, Pairplot  
   - Key insights: Glucose and BMI are strongly correlated with diabetes.
2. **Data Preprocessing**
   - Standardization using `StandardScaler`  
   - Train-test split: 80% training, 20% testing (stratified)
3. **Model Training**
   - Algorithm: Support Vector Machine (SVM) with Linear Kernel
4. **Model Evaluation**
   - Training Accuracy: **78.7%**  
   - Testing Accuracy: **77.3%**  
   - The model generalizes well and performs consistently.

## Sample Predictions
The model can predict diabetes status for new input data. Example:

```python
input_data = (5, 166, 72, 19, 175, 25.8, 0.587, 51)
# Prediction: Diabetic
input_data = (4, 110, 92, 0, 0, 37.6, 0.191, 30)
# Prediction: Not Diabetic

