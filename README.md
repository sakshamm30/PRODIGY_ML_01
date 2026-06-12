# 🏠 PRODIGY_ML_01 - House Price Prediction using Linear Regression

## 📌 Project Overview
This project implements a **Linear Regression** model to predict house prices based on:
- 📏 Square Footage (`GrLivArea`)
- 🛏️ Number of Bedrooms (`BedroomAbvGr`)
- 🛁 Number of Full Bathrooms (`FullBath`)

The model is trained using the **Kaggle House Prices** dataset and evaluated using standard regression metrics.

---

## 🚀 Features
- Data preprocessing using **Pandas**
- Linear Regression model using **Scikit-learn**
- Train-test split for model evaluation

- Prediction of house prices
- Performance evaluation using:
  - Mean Absolute Error (MAE)
  - Mean Squared Error (MSE)
  - Root Mean Squared Error (RMSE)
  - R² Score
- Comparison table showing **Actual vs Predicted Prices**

---

## 📂 Dataset

The dataset used in this project is the **House Prices: Advanced Regression Techniques** dataset from Kaggle.

Download it here:
https://www.kaggle.com/c/house-prices-advanced-regression-techniques/data

The `train.csv` file should be placed in the project directory before running the code.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab / Jupyter Notebook / VS Code

---

## 📦 Installation

Install the required libraries using:

```bash
pip install pandas numpy scikit-learn
```

---

## ▶️ How to Run

1. Clone this repository.
2. Download the `train.csv` dataset from Kaggle.
3. Place `train.csv` in the project folder.
4. Open the notebook or Python script.
5. Run all cells to train the model and generate predictions.

---

## 📊 Model Evaluation

The model is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

A comparison table of **Actual Price** and **Predicted Price** is also generated.

---

## 🔍 Example Prediction

| Square Footage | Bedrooms | Bathrooms | Predicted Output |
|---------------:|---------:|----------:|-----------------:|
| 2000 | 3 | 2 | Estimated House Price |

---

## 📁 Project Structure

```
PRODIGY_ML_01/
│── train.csv
│── Untitled7.ipynb
│── README.md
```

---

## 🎯 Objective

The goal of this project is to build a simple and interpretable machine learning model that predicts house prices using key property features and demonstrates the basics of supervised learning with Linear Regression.

---

## 👨‍💻 Author

**Saksham Parmar**

GitHub: https://github.com/sakshamm30
