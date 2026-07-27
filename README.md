

# **🩺 AI-Powered Healthcare Triage System**



📌 Overview
This project implements a Healthcare Triage Console that uses Machine Learning and Natural Language Processing (NLP) to assess patient risk levels based on symptom descriptions and vital signs.
The system simulates a real-world triage workflow, helping healthcare providers quickly identify High, Medium, or Low risk patients.

🚀 Features
1,Synthetic Healthcare Dataset (1,200 records) with diseases, symptoms, vitals, and risk categories.

2.Text Preprocessing: TF-IDF vectorization, lemmatization, stopword removal.

3.Clinical Feature Engineering: Age, Temperature, Oxygen saturation, Blood Pressure, Heart Rate, Diabetes history.

4.Class Balancing: SMOTE oversampling to handle imbalanced risk categories.

5.Machine Learning Models: Logistic Regression & Random Forest with Macro F1 = 1.0.

6.Interactive Triage Console UI: Patient intake form + automated risk read-out.

📊 Dataset
1.Size: 1,200 records

Attributes:

2.Symptoms (text)

3.Disease (categorical)

4.Risk (Low / Medium / High)

5.Age, Gender, Temperature, Oxygen, Blood Pressure, Heart Rate, Diabetes history

🛠️ Tech Stack
Languages: Python

1.Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, NLTK, WordCloud, Imbalanced-learn

2.ML Techniques: TF-IDF, Feature Engineering, SMOTE, Logistic Regression, Random Forest

3.Visualization: WordCloud, Distribution plots, Correlation matrix, Confusion matrix


📈 Results
Macro F1 Score: 1.0

Accuracy: 100% on test data

Insights:

1.Vitals strongly correlate with risk levels.

2.Text-based symptom descriptions significantly improve predictive accuracy.

🖼️ Visualizations
1.Patient Risk Distribution

2.Disease Distribution

3.Age, Temperature, Oxygen, Blood Pressure, Heart Rate Histograms

4.Correlation Matrix

5.WordCloud of Symptoms
