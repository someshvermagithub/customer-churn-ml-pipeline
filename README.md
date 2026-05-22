# 📊 Customer Churn ML Pipeline

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-green)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

# 📌 Project Overview

Customer churn prediction is a critical business problem where companies aim to identify customers likely to leave their services.

This project presents an end-to-end Machine Learning pipeline for predicting customer churn using:

- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Preprocessing
- Machine Learning Models
- Cross Validation
- Feature Importance Analysis
- Model Saving & Prediction

The system helps businesses proactively identify high-risk customers and improve retention strategies.

---

# 🎯 Objective

The main objectives of this project are:

✅ Predict customer churn accurately  
✅ Analyze important churn-driving factors  
✅ Build scalable ML preprocessing pipelines  
✅ Compare multiple classification algorithms  
✅ Deploy a production-ready churn prediction model  

---

# 📂 Dataset Information

The dataset contains customer banking information such as demographics, account activity, balance information, and churn status.

---

## Features Used

| Feature | Description |
|---|---|
| `credit_score` | Customer credit score |
| `country` | Customer country |
| `gender` | Gender of customer |
| `age` | Customer age |
| `tenure` | Years with bank |
| `balance` | Account balance |
| `products_number` | Number of products used |
| `credit_card` | Credit card ownership |
| `active_member` | Active membership status |
| `estimated_salary` | Estimated salary |
| `churn` | Target variable |

---

# 🛠️ Technologies Used

## Programming Language
- Python

## Data Analysis
- Pandas
- NumPy

## Visualization
- Matplotlib
- Seaborn

## Machine Learning
- Scikit-learn
- XGBoost (Future Enhancement)

## Model Saving
- Joblib

## Deployment
- Streamlit
- Flask API

---

# 📊 Exploratory Data Analysis (EDA)

EDA was performed to understand customer behavior patterns and feature relationships.

---

## Visualizations Used

- KDE Distribution Plots
- Pairplots
- Violin Plots
- Countplots
- Correlation Heatmaps
- Scatterplots
- Feature Importance Charts

---

## Key Insights

- Older customers show higher churn probability
- Inactive members are more likely to churn
- Customers with fewer products churn more
- Germany has higher churn rates
- Balance and product usage strongly influence churn

---

# ⚙️ Feature Engineering

Several meaningful features were created to improve model performance.

---

## Engineered Features

| Feature | Description |
|---|---|
| `balance_per_product` | Balance divided by products used |
| `salary_balance_ratio` | Salary to balance ratio |
| `age_group` | Categorized age groups |
| `tenure_bucket` | Grouped tenure categories |
| `high_balance` | High balance indicator |

---

# 🔄 Data Preprocessing

Preprocessing was performed using Scikit-learn pipelines.

---

## Numerical Processing

- Missing value imputation
- Standard scaling

---

## Categorical Processing

- Missing value imputation
- One-hot encoding

---

## Pipeline Components

- `ColumnTransformer`
- `Pipeline`
- `SimpleImputer`
- `StandardScaler`
- `OneHotEncoder`

---

# 🤖 Machine Learning Models

The following classification models were trained and evaluated:

| Model | Description |
|---|---|
| Logistic Regression | Linear classification model |
| Random Forest | Ensemble tree-based classifier |
| Gradient Boosting | Sequential boosting model |
| AdaBoost | Adaptive boosting algorithm |
| Support Vector Machine | Margin-based classifier |

---

# 📈 Model Evaluation

Models were evaluated using Stratified K-Fold Cross Validation and multiple classification metrics.

---

## Evaluation Metrics

| Metric | Purpose |
|---|---|
| Accuracy | Overall prediction correctness |
| Precision | Correct positive predictions |
| Recall | Ability to detect churn |
| F1 Score | Balance between precision & recall |
| ROC-AUC | Overall classification performance |

---

# 🏆 Best Performing Model

## Gradient Boosting Classifier

The Gradient Boosting model achieved the best ROC-AUC performance on the dataset.

---

## Performance Summary

| Metric | Score |
|---|---|
| Accuracy | 0.868 |
| Precision | 0.780 |
| Recall | 0.489 |
| F1 Score | 0.601 |
| ROC-AUC | 0.869 |

---

# 📌 Feature Importance

The most influential features affecting churn prediction were:

- Age
- Number of Products
- Balance Per Product
- Active Membership
- Country
- Estimated Salary

---

# 💾 Model Saving

The trained pipeline is saved using Joblib.

```python
joblib.dump(
    best_pipeline,
    "model/churn_prediction_pipeline.pkl"
)
```

---

# 🔮 Prediction System

The trained model can predict:

✅ Customer churn status  
✅ Churn probability score  

for new customer data.

---

# 🚀 Future Enhancements

Future improvements planned for the project:

- Streamlit Interactive Dashboard
- Flask/FastAPI REST API
- XGBoost Integration
- Deep Learning Model
- Real-Time Prediction System
- Cloud Deployment
- Docker Containerization
- CI/CD Integration

---



# 📂 Project Structure

```text
customer-churn-ml-pipeline/
│
├── data/
│   └── customer_data.csv
│
├── notebook/
│   └── customer_churn_prediction.ipynb
│
├── model/
│   └── churn_prediction_pipeline.pkl
│

│
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

---

# ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/someshvermagithub/customer-churn-ml-pipeline.git
```

Move into project directory:

```bash
cd customer-churn-ml-pipeline
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# ▶️ Run Jupyter Notebook

```bash
jupyter notebook
```

---



# 📸 Sample Visualizations

## Correlation Heatmap
- Feature relationship analysis

## Feature Importance
- Most impactful churn features

## Confusion Matrix
- Model classification performance

---

# 📚 Key Learnings

This project demonstrates practical implementation of:

✅ Data Analysis  
✅ Feature Engineering  
✅ Machine Learning Pipelines  
✅ Classification Models  
✅ Cross Validation  
✅ Model Evaluation  
✅ Feature Importance Analysis  
✅ Deployment Preparation  

---

# 📌 Business Impact

This system can help organizations:

- Improve customer retention
- Reduce customer loss
- Increase revenue
- Build targeted marketing campaigns
- Predict high-risk customers proactively

---

## 🌐 Live Notebook View

🔗 NBViewer:  
https://nbviewer.org/github/someshvermagithub/customer-churn-ml-pipeline/blob/2e9f51723b87917733b008ced752099c020ac7c0/notebook/Customer_churn_pipline.ipynb

# 👨‍💻 Author

## Somesh Verma


- Machine Learning Enthusiast
- Python Developer
- Data Science & AI Projects

---

# 🔗 Connect With Me

- GitHub: https://github.com/someshvermagithub
- LinkedIn: https://www.linkedin.com/in/someshverma-/

---

# 📜 License

This project is licensed under the MIT License.

---

<h3 align="center">
✨ Customer Churn ML Pipeline ✨
</h3>
