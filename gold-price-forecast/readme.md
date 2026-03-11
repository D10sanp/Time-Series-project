# 🟡 Gold Price Forecasting using ARIMA

## 📌 Project Overview

Gold is one of the most valuable commodities traded in global financial markets. Its price fluctuates due to several factors such as inflation, economic conditions, interest rates, and geopolitical events.  

This project focuses on **forecasting future gold prices** using historical data through a **time series forecasting technique called Autoregressive Integrated Moving Average (ARIMA)**.  

The goal is to **analyze past gold price trends** and build a model that can predict **future gold prices**.

---

## 📊 Dataset

The dataset used in this project contains **historical gold prices recorded monthly in USD**.  

**Dataset Source:** [Gold Prices Dataset](https://github.com/datasets/gold-prices)

**Dataset Columns:**

| Column | Description |
|--------|-------------|
| Date   | Date of gold price record |
| Price  | Gold price in USD |

## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn

## 📈 Project Workflow

The project follows these steps:

- **1️⃣ Data Collection**
  - Load the historical gold price dataset from an online source.

- **2️⃣ Data Preprocessing**
  - Convert `Date` column to datetime.
  - Set date as index.
  - Select `Price` column.

- **3️⃣ Data Visualization**
  - Visualize the gold price trend over time.

- **4️⃣ Train-Test Split**
  - Split the dataset into training and testing sets.

- **5️⃣ Model Building**
  - Build a time series forecasting model using **ARIMA**.

- **6️⃣ Model Evaluation**
  - Evaluate model performance using **Root Mean Squared Error (RMSE)**.

- **7️⃣ Forecasting**
  - Predict future gold prices using the trained ARIMA model.

## 📊 Visualization

The project generates the following visualizations:

- Historical gold price trend
- Actual vs Predicted gold prices
- Forecasted future prices

---

## 📈 Model Performance

Model evaluation is performed using:

- **RMSE (Root Mean Squared Error)**
  - Lower RMSE indicates better prediction performance.

---

## 🚀 Results

The ARIMA model successfully captures the historical trend in gold prices and generates future forecasts.  

This model can be used for:

- Financial analysis
- Commodity price forecasting
- Investment strategy insights

## 📂 Project Structure

gold-price-forecast/
```│
├── Gold_Price.ipynb # Jupyter Notebook with ARIMA model
├── README.md # Project documentation
└── requirements.txt # Required Python packages
```
## Installation

1️⃣ Clone the repository

```bash
  git clone https://github.com/D10sanp/Time-Series-project.git
  cd Time-Series-project
```
2️⃣ Install required libraries

 ```bash
 pip install -r requirements.txt
```   
3️⃣ Run the notebook

Open the notebook in Jupyter Notebook or Google Colab and execute all cells.

## 🎯 Skills Demonstrated

This project demonstrates:

- Time Series Analysis
- Data Preprocessing
- Forecasting Models
- Data Visualization
- Machine Learning Workflow

---

## 🔮 Future Improvements

Potential improvements for this project:

- Hyperparameter tuning for ARIMA
- Use advanced models like **Long Short-Term Memory (LSTM)**
- Deploy forecasting model as a web app
- Add real-time gold price data
