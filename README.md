# Drug Classification using Machine Learning

This project demonstrates how to classify drugs based on patient information using various Machine Learning algorithms. The goal is to predict the type of drug that might be appropriate for a patient given their attributes.

---

##  Project Overview
- **Problem**: Predict the drug type based on patient features such as Age, Sex, Blood Pressure (BP), Cholesterol level, and Na-to-K ratio.
- **Dataset**: Drug classification dataset 
- **Techniques Used**:
  - Data Cleaning & Preprocessing
  - Exploratory Data Analysis (EDA)
  - Feature Encoding
  - Model Training & Evaluation
  - Performance Comparison

---

##  Tools & Libraries
- **Python**
- **Pandas**, **NumPy** – Data manipulation
- **Matplotlib**, **Seaborn** – Visualization
- **Scikit-learn** – Machine Learning models and evaluation metrics

---

##  Visualizations
- Drug distribution by category
- Age vs Na-to-K ratio
- Confusion matrix for models
---
## Performance Comparision

- Random Forest Classifier
  Accuracy score: 97.5 %, 
  F-1 Score :  0.975, 
  Precision Score :  0.98125, 
  Recall Score :  0.975

- AdaBoost Clasifier
  Accuracy Score : 82.5 %, 
  F-1 Score :  0.762, 
  Precision Score :  0.7232142857142857, 
  Recall Score :  0.825
  
## Future Improvements

- Try more advanced models (XGBoost, LightGBM)
- Perform Hyperparameter Tuning
- Deploy model using FastAPI or Streamlit
