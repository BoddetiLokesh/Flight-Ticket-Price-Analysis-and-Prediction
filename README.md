# Flight-Ticket-Price-Analysis-and-Prediction

# ✈️ Flight Ticket Price Analysis and Prediction

An end-to-end data science project that explores what drives Indian domestic airfares and predicts ticket prices with machine learning.

![Python](https://img.shields.io/badge/Python-3-blue) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange) ![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-f7931e)

## 📌 Problem Statement
Flight pricing is complex and hard to predict, which makes it difficult for travellers to know when and what to book. This project identifies the factors that influence fares and builds a model to estimate them.

## 📊 Dataset
Source: [Flight Price Prediction (Kaggle)](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction)

| Property | Value |
|---|---|
| Records (after removing 2 duplicates) | 300,259 |
| Airlines | 8 |
| Cities | 6 |
| Classes | Economy, Business |
| Journey dates | February to March 2022 |

## 🔄 Workflow
1. **Data preparation:** merge the Economy and Business files and remove duplicates
2. **Cleaning and feature engineering:** price, stops, journey date, departure and arrival time, flight duration, days left
3. **Exploratory analysis:** univariate, bivariate, multivariate and correlation
4. **Modelling:** 70/15/15 train, validation and test split
5. **Evaluation:** test scores, per-class scores and permutation importance
6. **Prediction:** save the model and estimate a fare

## 💡 Key Insights
- **Class is the strongest factor:** median fare is about ₹53,200 in Business and ₹5,800 in Economy.
- **Booking late costs more**, especially in Economy during the last two to three weeks.
- **More stops go with higher median fares** within each class.
- **Airline gaps are partly class mix:** only Vistara and Air India have Business fares in this data.

## 🤖 Model Performance
Validation set comparison:

| Model | MAE (₹) | RMSE (₹) | R² |
|---|---|---|---|
| **Random Forest** | **943** | **2,381** | **0.989** |
| Hist Gradient Boosting | 1,545 | 2,687 | 0.986 |
| Decision Tree | 1,066 | 2,733 | 0.985 |
| Linear Regression | 4,502 | 6,695 | 0.913 |
| Baseline (mean) | 19,740 | 22,655 | 0.000 |

**Random Forest on the test set:** MAE ₹949, RMSE ₹2,379, R² 0.989 (Economy 0.878, Business 0.914).

## 🛠️ Tech Stack
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, joblib, Jupyter Notebook

## 📁 Project Structure
```
├── Flight_Price_Prediction_End_to_End.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## 🚀 Getting Started
1. Clone or download this repository.
2. Install the dependencies: `pip install -r requirements.txt`
3. Download the dataset from Kaggle and place `economy.csv` and `business.csv` in the project folder.
4. Run `jupyter notebook`, open the notebook and select **Run All**.

## ⚠️ Limitations
- Scores come from a random split, so errors on unseen dates or routes are likely to be larger.
- `days_left` assumes fares were collected on 10 February 2022.
- The data is from 2022, so predictions do not reflect current fares.

## 👤 Author
**Lokesh Boddeti** | Batch 556A, Innomatics Research Labs
