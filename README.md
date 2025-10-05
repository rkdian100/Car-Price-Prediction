# 🚗 Car Price Prediction using Machine Learning

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Machine Learning](https://img.shields.io/badge/ML-XGBoost-green.svg)](https://xgboost.readthedocs.io/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Machine Learning Internship Project | Unified Mentor Pvt. Ltd. | Aug-Oct 2025**

---

## 📊 Project Overview

This project develops a **high-performance machine learning model** to predict used car prices based on features like brand, year, fuel type, transmission, engine capacity, and mileage.

### 🎯 Key Results
- **R² Score:** 0.8424 (84.24% variance explained)
- **RMSE:** $6,937.22
- **MAE:** $4,150.73
- **Model:** XGBoost with optimized hyperparameters

---

## 🚀 Features

✅ **Comprehensive Data Preprocessing**
- Missing value imputation (median/mode strategies)
- StandardScaler for numerical features
- One-Hot Encoding for categorical variables
- Feature engineering (vehicle age calculation)

✅ **Advanced Model Training**
- GridSearchCV with 81 hyperparameter combinations
- 3-fold cross-validation
- Comparison of Linear Regression, Random Forest, and XGBoost

✅ **Production-Ready Pipeline**
- Scikit-learn Pipeline architecture
- Model serialization with joblib
- Deployment-ready preprocessing transformations

---

## 📁 Project Structure

```
Car-Price-Prediction/
│
├── carprice.ipynb              # Main Jupyter notebook
├── vehicle_price_xgb_model.pkl # Trained model
├── model_metrics.csv           # Performance metrics
├── Car_Price_Prediction_Report.pdf  # Detailed report
├── requirements.txt            # Dependencies
└── README.md                   # This file
```

---

## 🛠️ Technologies Used

**Programming Language:** Python 3.x

**Libraries:**
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn, XGBoost
- **Visualization:** Matplotlib, Seaborn
- **Model Tuning:** GridSearchCV

**Development Tools:** Jupyter Notebook, Anaconda, Git

---

## 📥 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/das-endures/Car-Price-Prediction.git
cd Car-Price-Prediction
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Notebook
```bash
jupyter notebook carprice.ipynb
```

---

## 📊 Model Performance

| Model | RMSE ($) | R² Score |
|-------|----------|----------|
| Linear Regression | ~15,000 | 0.72 |
| Random Forest | ~12,000 | 0.79 |
| **XGBoost (Final)** | **6,937.22** | **0.8424** |

### Best Hyperparameters
- `n_estimators`: 500
- `max_depth`: 8
- `learning_rate`: 0.05
- `subsample`: 0.8
- `colsample_bytree`: 0.8

---

## 💡 Key Learnings

- End-to-end ML pipeline development
- Hyperparameter optimization with GridSearchCV
- Production-ready model architecture using Pipelines
- Advanced preprocessing with ColumnTransformer
- Model evaluation using multiple metrics (MAE, RMSE, R²)

---

## 📝 Usage Example

```python
import joblib
import pandas as pd

# Load trained model
model = joblib.load('vehicle_price_xgb_model.pkl')

# Prepare input data (example)
car_data = pd.DataFrame({
    'make': ['Toyota'],
    'model': ['Camry'],
    'year': [2020],
    'mileage': [25000],
    'fuel': ['Gasoline'],
    'transmission': ['Automatic'],
    # ... other features
})

# Predict price
predicted_price = model.predict(car_data)
print(f"Predicted Price: ${predicted_price[0]:,.2f}")
```

---

## 📄 Documentation

📘 **[View Full Report](Car_Price_Prediction_Report.pdf)**

The report includes:
- Detailed methodology
- Data preprocessing steps
- Model comparison analysis
- Hyperparameter tuning results
- Challenges and solutions

---

## 🎓 Author

**Raj Kamal Das**  
Machine Learning Intern | Unified Mentor Pvt. Ltd.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/raj-kamal-das)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black)](https://github.com/das-endures)

---

## 🙏 Acknowledgments

Special thanks to **Unified Mentor Pvt. Ltd.** and mentors:
- **Mr. Mukul Dev**
- **Mr. Manish Bahal**

For their invaluable guidance and support throughout this project.

---

## 📜 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🔗 Links

- **Repository:** [github.com/das-endures/Car-Price-Prediction](https://github.com/das-endures/Car-Price-Prediction)
- **Dataset:** [Kaggle Car Price Dataset](https://www.kaggle.com/)
- **Company:** [Unified Mentor Pvt. Ltd.](https://www.unifiedmentor.com/)

---

**⭐ If you found this project helpful, please give it a star!**

---

*Last Updated: October 2025*
