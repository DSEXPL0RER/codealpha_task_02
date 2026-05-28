# 🚗 Car Price Prediction using Machine Learning Pipeline

An end-to-end Machine Learning project designed to predict the resale price of used cars based on historical data. This project implements a fully automated data preprocessing and feature engineering pipeline paired with a optimized **Random Forest Regressor**, achieving highly accurate predictions. 

It also includes a robust, real-time interactive inference terminal script equipped with input error validation to prevent runtime crashes from user entries.

---

## 📊 Model Performance Metrics

The model demonstrates top-tier, highly optimized performance on the unseen evaluation dataset:

| Evaluation Metric | Model Value | Performance Level |
| :--- | :---: | :--- |
| **$R^2$ Score** | **0.9595** | **Excellent** (Explains ~96% of price variance) |
| **Mean Absolute Error (MAE)** | **0.6419** | **Great** (Average prediction is off by just ~64,000 units) |
| **Root Mean Squared Error (RMSE)** | **0.9663** | **Good** (Low penalty on residual outlier predictions) |

---

## 🛠️ Key Project Features

* **Automated Preprocessing Pipeline:** Uses `ColumnTransformer` and `OneHotEncoder` to dynamically handle categorical values (`Fuel_Type`, `Selling_type`, `Transmission`) without hardcoding map indices.
* **Feature Engineering:** Derives real-time operational value (`Vehicle_Age`) dynamically from the manufacturing year.
* **Production-Grade Error Handling:** The deployment segment utilizes `while` validation loops and `try-except` blocks to catch and correct incorrect data types (e.g., text instead of numbers, out-of-bounds years, or negative numbers) in real time.
* **Model Serialization:** Saves and reloads the pipeline cleanly using `joblib` binaries.

---

## 📁 Repository Structure

```text
├── car_data.csv                    # Raw source dataset
├── car_price_predictor.ipynb       # Complete step-by-step Kaggle Notebook
├── car_price_predictor_pipeline.pkl # Saved trained pipeline binary file
└── README.md                       # Project documentation
