
# 🧠 Time Series Forecasting Project with ARIMA, SARIMA, Prophet, and LSTM

This project demonstrates how to build, compare, and evaluate different time series forecasting models on a real-world sales dataset. The goal is to predict the next 30 days of sales using both traditional and deep learning approaches.

---

## 📦 Models Used

1. **ARIMA** – Autoregressive Integrated Moving Average (statistical model)
2. **SARIMA** – Seasonal ARIMA, capturing seasonality patterns
3. **Prophet** – Additive regression model developed by Facebook
4. **LSTM** – Long Short-Term Memory neural network using TensorFlow

---

## ⚙️ Workflow

### 1. **Data Preparation**
- Loaded historical sales data
- Reframed it as a supervised learning problem
- Created time-based features (day, month, year)
- Split data into training and test sets

### 2. **Model Building**
- **ARIMA** and **SARIMA** used traditional time series modeling from `statsmodels`
- **Prophet** used trend + seasonality decomposition
- **LSTM** model built using TensorFlow/Keras with a sequential architecture and trained on lag features

### 3. **Model Training**
- ARIMA & SARIMA fitted with optimal lag/seasonal parameters
- Prophet required only a `ds` and `y` column
- LSTM was trained for 20 epochs using scaled and reshaped input

### 4. **Forecasting and Visualization**
- Forecasted next 30 days with all 4 models
- Compared results using a multi-line plot:
    - Actual Sales (black)
    - LSTM Forecast (purple)
    - Prophet Forecast (blue)
    - SARIMA Forecast (green)
    - ARIMA Forecast (yellow)

---

## 📊 Final Output

![Forecast Comparison](/comparison.png)

---

## ✅ Results

| Model     | Strengths                               | Limitations                        |
|-----------|------------------------------------------|-------------------------------------|
| ARIMA     | Simple, good baseline                    | Doesn’t handle seasonality well     |
| SARIMA    | Captures seasonal patterns               | Sensitive to parameter tuning       |
| Prophet   | Easy to use, interpretable               | Not always the most accurate        |
| LSTM      | Handles complex, non-linear relationships| Needs more data and tuning          |


---



## 📅 Project Date

Completed on: August 17, 2025

---

## 👨‍💻 Built With

- Python
- pandas, numpy
- statsmodels, fbprophet, matplotlib
- TensorFlow / Keras

---

## ✍️ Author

Abdul Mussavir – Data Analyst / Aspiring Data Scientist

---

