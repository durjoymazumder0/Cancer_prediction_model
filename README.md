Cancer Prediction Model
A machine learning project that predicts cancer diagnosis using patient health data and lifestyle factors.
Overview
This project implements a Random Forest classifier to predict cancer diagnosis based on various patient features including age, BMI, genetic risk, lifestyle factors, and medical history. The model achieves 92% accuracy on the test dataset.
Dataset
Source: Kaggle - Cancer Prediction Dataset
Features

Age: Patient age
Gender: Patient gender (0/1)
BMI: Body Mass Index
Smoking: Smoking status (0/1)
Genetic Risk: Genetic predisposition level (0/1/2)
Physical Activity: Hours of physical activity
Alcohol Intake: Alcohol consumption level
Cancer History: Family history of cancer (0/1)
Diagnosis: Target variable (0 = No Cancer, 1 = Cancer)

Model Performance
Random Forest Classifier

Accuracy: 92%
Precision:

No Cancer (0): 91%
Cancer (1): 92%


Recall:

No Cancer (0): 96%
Cancer (1): 85%


F1-Score:

No Cancer (0): 93%
Cancer (1): 89%



Requirements
pandas
scikit-learn
matplotlib
seaborn

If want to use my code:
https://github.com/yourusername/cancer_prediction.git
