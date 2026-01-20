# 🎬 Movie Data Analysis using Machine Learning

This project evaluates **multiple Machine Learning models** to determine the best approach for the given movie dataset.  
Both **classification** and **regression** models were trained and compared using appropriate evaluation metrics.

---

## 📌 Project Objective

- Experiment with **many ML models**
- Compare **classification vs regression** performance
- Select the **best performing model** based on results

---

## 🛠️ Tech Stack

- Python 3
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Jupyter Notebook

---

## 📂 Project Structure

```

Movie_Classification_ML/
│
├── Movie_Classification.ipynb
├── README.md

````

---

## 🔍 Models Used

### 🧮 Classification Models (Accuracy Score)

| Model | Accuracy |
|------|----------|
| Logistic Regression | 52.75% |
| K-Nearest Neighbors (KNN) | 60.63% |
| Support Vector Machine (SVM) | 55.11% |
| Random Forest Classifier | 60.63% |
| Decision Tree Classifier | 59.05% |
| Naive Bayes | 59.05% |
| **XGBoost Classifier** | **65.35%** |

---

### 📈 Regression Models (R² Score)

| Model | R² Score |
|------|----------|
| Linear Regression | 0.64 |
| K-Nearest Neighbors Regressor | 0.51 |
| Support Vector Regressor (SVR) | 0.00 |
| Random Forest Regressor | 0.84 |
| Decision Tree Regressor | 0.73 |
| **XGBoost Regressor** | **0.88** |

---

## 📊 Model Evaluation

- **Classification models** were evaluated using **Accuracy Score**
- **Regression models** were evaluated using **R² Score**

---

## ✅ Final Conclusion

After experimenting with **multiple classification and regression models**:

- Classification models achieved a maximum accuracy of **65.35%**
- Regression models achieved a higher performance, with **XGBoost Regressor reaching an R² score of 0.88**

🎯 **Final Result:**  
The **Regression approach**, specifically **XGBoost Regressor**, is the **best performing model** for this dataset.

---

## ▶️ How to Run the Project

1. Clone the repository
```bash
git clone https://github.com/karkuvelpg/Movie_Classification_ML.git
cd Movie_Classification_ML
````

2. Install required libraries

```bash
pip install pandas numpy scikit-learn xgboost
```

3. Open and run the notebook

```bash
jupyter notebook Movie_Classification.ipynb
```

---

## 🎓 Learning Outcomes

* Hands-on experience with **multiple ML algorithms**
* Model comparison and selection
* Understanding **classification vs regression**
* Working with tree-based and boosting models
* Practical use of evaluation metrics

---

## 🔮 Future Improvements

* Hyperparameter tuning
* Feature engineering
* Cross-validation
* Model deployment using API

---

## 👨‍💻 Author

**Karkuvel P**
M.Sc Mathematics
Data Science | Machine Learning | Python

---

⭐ If you find this project useful, please give it a star!

```
Just tell me 👌
```
