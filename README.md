# 🎓 EduAnalytica – Student Dropout Risk Prediction System
 
**[ Live Demo](https://student-dropout-risk.onrender.com/)**
 
![EduAnalytica ](Home.png)
 
EduAnalytica is a machine learning-powered web application that predicts student dropout risk using academic performance, engagement, attendance, and financial indicators.
 
The system is designed as an **early-warning analytical tool** to help identify at-risk students based on probabilistic modeling.
 
---
 
## 🎯 Business Use Case
 
This system can help:
- Universities detect early dropout risk
- Academic advisors intervene earlier
- Improve student retention rates
 
## 🔐 Disclaimer
 
This system is trained using a Portuguese higher education dataset. The prediction output is a probabilistic estimate intended for:
 
* Research purposes
* Early-warning analysis
* Academic exploration
 
It should not be used as a final decision-making system.
 
---
 
## ⬇️ Installation
 
Python Version: 3.10.0
 
1. Clone the repository: `git clone https://github.com/vaishnav-source/student-dropout-risk.git`
2. Create virtual environment: `python -m venv venv`
3. Activate virtual environment: `venv\Scripts\activate`
4. Install dependencies: `pip install -r requirements.txt`
5. Run the application: `python app.py`
 
## 🚀 Features
 
- 📊 Real-time dropout risk prediction
- 🧠 Machine Learning model (XGBoost)
- 🎯 5-feature optimized model for web deployment
- 🔐 Terms & Disclaimer popup system
- 📈 Risk visualization with dynamic circular progress UI
- ⚠ Intelligent validation & warning system
- 💡 Explanation bullets for risk factors
- 🌐 Flask backend API
- 🎨 Modern TailwindCSS UI
 
---
 
## 🧪 Try These Sample Inputs
 
| Field | Test 1 | Test 2 |
| :--- | :---: | :---: |
| Attendance | 65 | 20 |
| Average score | 14 | 8 |
| Engagement | High | Low |
| Submission gap | 0 | 5 |
| Fees status | Up to date | Pending |
| **Dropout risk** | **4.74% (Low)** | **98.79% (High)** |
 
---
 
## 📊 Final Web Model (5 Features)
 
| Feature | Description |
|---|---|
| `attendance` | Attendance percentage (trained on a proxy from enrolled units) |
| `submission_gap` | Assignment delay proxy |
| `avg_score` | Average academic score (0–20 scale) |
| `fees_status` | Tuition status (1 = Up to date, 0 = Pending) |
| `engagement` | Encoded engagement level (High=2, Medium=1, Low=0) |
 
---
 
## 🔧 Feature Engineering Process
 
From the original Portuguese student dataset:
 
```python
# Attendance proxy
df["attendance_pct"] = (
    (df["Curricular units 1st sem (enrolled)"] +
     df["Curricular units 2nd sem (enrolled)"]) /
    (df["Curricular units 1st sem (enrolled)"].max() +
     df["Curricular units 2nd sem (enrolled)"].max())
) * 100
 
# Average score
df["avg_score"] = (
    df["Curricular units 1st sem (grade)"] +
    df["Curricular units 2nd sem (grade)"]
) / 2
 
# Engagement index (grouped into Low / Medium / High for the web model)
df["engagement_index"] = (
    (df["Curricular units 1st sem (approved)"] +
     df["Curricular units 2nd sem (approved)"]) /
    (df["Curricular units 1st sem (enrolled)"] +
     df["Curricular units 2nd sem (enrolled)"] + 1)
)
 
# Submission gap proxy
df["submission_gap"] = (
    df["Curricular units 1st sem (without evaluations)"] +
    df["Curricular units 2nd sem (without evaluations)"]
)
 
# Fees status
df["fees_status"] = df["Tuition fees up to date"]
```
 
## 🖥️ Tech Stack
 
### Backend
 
* Flask
* Scikit-learn
* XGBoost
* Pandas
* NumPy
 
### Frontend
 
* HTML
* TailwindCSS
* JavaScript (Vanilla)
 
## 📁 Project Structure
 
```
student-dropout-risk/
│
├── model/
│   └── xgboost_web_model.pkl
├── templates/
│   ├── index.html
│   └── about.html
├── app.py
├── README.md
└── requirements.txt
```
 
## 📐 System Architecture Diagram
 
```
User Input → Frontend (HTML/JS) → Flask API → XGBoost Model → JSON Response → UI Update
```
 
## 📊 Model Evaluation Table
 
Compared on a 20% test split using **all 36 dataset features** (not the 5-feature web model):
 
| Model | Accuracy | Recall | F1 Score | ROC-AUC |
|---|:---:|:---:|:---:|:---:|
| Logistic Regression | 0.87 | 0.72 | 0.79 | 0.91 |
| Decision Tree | 0.77 | 0.66 | 0.67 | 0.74 |
| Random Forest | 0.85 | 0.68 | 0.77 | 0.90 |
| XGBoost (used for web app) | 0.86 | 0.73 | 0.79 | 0.90 |
| LightGBM | 0.86 | 0.72 | 0.78 | - |
 
XGBoost had the highest recall by a small margin, which matters for catching at-risk students.
 
## 📌 [Students Dropout Dataset](https://www.kaggle.com/datasets/mahwiz/students-dropout-and-academic-success-dataset)
 