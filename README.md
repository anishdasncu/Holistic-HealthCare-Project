

# **🩺 AI-Powered Healthcare Triage System**



📌 Overview
This project implements a Healthcare Triage Console that uses Machine Learning and Natural Language Processing (NLP) to assess patient risk levels based on symptom descriptions and vital signs.
The system simulates a real-world triage workflow, helping healthcare providers quickly identify High, Medium, or Low risk patients.

🚀 Features
Synthetic Healthcare Dataset (1,200 records) with diseases, symptoms, vitals, and risk categories.

Text Preprocessing: TF-IDF vectorization, lemmatization, stopword removal.

Clinical Feature Engineering: Age, Temperature, Oxygen saturation, Blood Pressure, Heart Rate, Diabetes history.

Class Balancing: SMOTE oversampling to handle imbalanced risk categories.

Machine Learning Models: Logistic Regression & Random Forest with Macro F1 = 1.0.

Interactive Triage Console UI: Patient intake form + automated risk read-out.

📊 Dataset
Size: 1,200 records

Attributes:

Symptoms (text)

Disease (categorical)

Risk (Low / Medium / High)

Age, Gender, Temperature, Oxygen, Blood Pressure, Heart Rate, Diabetes history

🛠️ Tech Stack
Languages: Python

Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, NLTK, WordCloud, Imbalanced-learn

ML Techniques: TF-IDF, Feature Engineering, SMOTE, Logistic Regression, Random Forest

Visualization: WordCloud, Distribution plots, Correlation matrix, Confusion matrix


📈 Results
Macro F1 Score: 1.0

Accuracy: 100% on test data

Insights:

Vitals strongly correlate with risk levels.

Text-based symptom descriptions significantly improve predictive accuracy.

🖼️ Visualizations
Patient Risk Distribution

Disease Distribution

Age, Temperature, Oxygen, Blood Pressure, Heart Rate Histograms

Correlation Matrix

WordCloud of Symptoms
