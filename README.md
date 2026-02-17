# 📊 Telecom Customer Churn Prediction

## 📌 Project Overview
This is an end-to-end Machine Learning project to predict customer churn in a telecom company.

Customer churn prediction helps businesses identify customers who are likely to leave the service. By identifying such customers early, companies can take proactive retention actions and reduce revenue loss.

---

## 🎯 Business Objective
The goal of this project is to:
- Predict whether a customer will churn or not.
- Improve customer retention strategy.
- Reduce business revenue loss due to churn.

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib & Seaborn
- Scikit-learn
- XGBoost
- GridSearchCV
- Joblib

---

## 📊 Models Implemented

1. Logistic Regression  
2. Decision Tree Classifier  
3. Random Forest Classifier  
4. XGBoost (Baseline)  
5. XGBoost (Tuned using GridSearchCV) ✅ Final Model

---

## ⚖️ Handling Imbalanced Data

The dataset was imbalanced.  
To handle this:

- Used scale_pos_weight in XGBoost
- Focused on Recall and F1-score for business impact

---

## 📈 Final Model Performance (Tuned XGBoost)

| Metric     | Score |
|------------|--------|
| Accuracy   | 0.4455 |
| Recall     | 0.5909 |
| Precision  | 0.2004 |
| F1 Score   | 0.2994 |

✅ The model achieved higher Recall, which is important to identify churn customers effectively.

---

## 🔍 Why Recall is Important?

In churn prediction:
- False Negatives (missing a churn customer) are costly.
- Higher Recall ensures we identify most customers who are likely to churn.

---

## 🚀 Hyperparameter Tuning

Used GridSearchCV to optimize:
- n_estimators
- max_depth
- learning_rate
- scale_pos_weight

---

## 💾 Model Deployment Ready

The final tuned model is saved using Joblib:


The model can be loaded and used for real-time predictions.

---

## 📌 Conclusion

The Tuned XGBoost model was selected as the final model due to its superior recall performance and ability to handle imbalanced data effectively.

This project demonstrates:
- End-to-end ML workflow
- Model comparison
- Imbalance handling
- Hyperparameter tuning
- Deployment readiness

---

## 👨‍💻 Author

Kabilesh (Kabil)  
Aspiring Data Scientist | Machine Learning Enthusiast
