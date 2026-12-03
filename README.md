#  Cardiovascular Disease Prediction

An end-to-end machine learning pipeline that predicts the presence of cardiovascular disease from patient health records, built as part of the *Corizo AI Internship*.

Five classification models are trained, evaluated and compared on the Kaggle Cardiovascular Disease dataset.

---

##  Project Overview

| Item | Details |
|------|---------|
| *Problem type* | Binary classification (cardio: 0 = no disease, 1 = disease) |
| *Dataset* | cardio_train.csv (Kaggle Cardiovascular Disease dataset) |
| *Raw size* | 70,000 rows × 13 columns |
| *After cleaning* | 62,674 rows |
| *Train / Test split* | 80 / 20 stratified (50,139 train / 12,535 test) |
| *Environment* | Jupyter Notebook (Python) |

---

##  Models Used

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Support Vector Machine (SVM)
4. Decision Tree
5. Random Forest

---

##  Results

| Model | Accuracy |
|-------|----------|
| *SVM*  | *72.99%* |
| Random Forest | 72.76% |
| Decision Tree | 72.09% |
| Logistic Regression | 72.01% |
| KNN | 71.38% |

*Best model:* SVM, with Random Forest a very close second.

> Note: SVM is computationally heavy on a dataset of this size, so training takes noticeably longer than the other models.

---

##  Workflow


Data Loading → Data Cleaning → EDA → Preprocessing / Scaling
      → Stratified Train-Test Split → Model Training
      → Evaluation & Comparison → Prediction


---

##  Repository Structure


├── cardio_train.csv
├── Cardiovascular_Disease_Prediction.ipynb
├── README.md
└── requirements.txt


---

##  Installation & Usage

bash
# 1. Clone the repository
git clone https://github.com/<subhipundir>/<Projects>.git
cd <Projects>

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch Jupyter and run the notebook
jupyter notebook


### requirements.txt


numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter


---

##  Dataset Features

| Feature | Description |
|---------|-------------|
| age | Age of the patient |
| gender | Gender |
| height | Height (cm) |
| weight | Weight (kg) |
| ap_hi | Systolic blood pressure |
| ap_lo | Diastolic blood pressure |
| cholesterol | Cholesterol level |
| gluc | Glucose level |
| smoke | Smoking status |
| alco | Alcohol intake |
| active | Physical activity |
| cardio | *Target*: presence of cardiovascular disease |

---

##  Tech Stack

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

---

##  Future Improvements

- Hyperparameter tuning (GridSearchCV / RandomizedSearchCV)
- Try boosting models (XGBoost, LightGBM)
- Feature engineering (e.g., BMI, pulse pressure)
- Deploy as a web app (Streamlit / Flask)

---

##  Author

*Subhi Pundir*
B.Tech (AI & ML), Amity University
Corizo AI Internship

---

##  License

This project is for educational purposes. Dataset credit: Kaggle Cardiovascular Disease dataset.


