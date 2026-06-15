# 📈 Tesla Stock Price Time Series Analysis

A Data Analytics project that performs **trend analysis**, **seasonality detection**, and **future price forecasting** on Tesla's historical stock data using Python and the ARIMA model.

---

## 📌 Project Overview

This project analyzes Tesla's historical stock prices to uncover long-term trends, seasonal patterns, and predict future closing prices — using classical time series techniques including Moving Averages and ARIMA forecasting.

---

## 📂 Repository Structure

```
tesla-stock-analysis/
│
├── Tesla_Stock_Analysis.ipynb    # Main Jupyter Notebook
├── README.md                     # Project documentation
└── requirements.txt              # Python dependencies
```

> **Note:** Dataset (`Tesla.csv`) is not included. Download it from Kaggle — link below.

---

## 📊 Dataset

- **Source:** [Kaggle - Tesla Stock Price Dataset](https://www.kaggle.com/datasets/timoboz/tesla-stock-data-from-2010-to-2020)
- **Primary Feature Used:** `Close` (Daily Closing Price)
- **Index:** `Date` (converted to datetime and set as index)

---

## 🔍 Project Workflow

| Step | Description |
|---|---|
| 1. Data Loading | Load CSV, parse dates, set as index |
| 2. EDA | Explore shape, columns, initial stats |
| 3. Visualization | Plot historical closing prices |
| 4. Trend Analysis | 30-day & 90-day Moving Averages |
| 5. Seasonality Detection | Additive seasonal decomposition (period=30) |
| 6. Train/Test Split | 80% train, 20% test |
| 7. ARIMA Model | Build & fit ARIMA(5,1,0) |
| 8. Forecast | Predict on test set + 30-day future forecast |
| 9. Evaluation | MAE, MSE, RMSE |
| 10. Save Output | Export forecast to `Tesla_Forecast.csv` |

---

## 🤖 Model Used

### ARIMA (AutoRegressive Integrated Moving Average)
- **Order:** (5, 1, 0) — AR=5, Differencing=1, MA=0
- Trained on 80% of historical closing prices
- Evaluated on held-out 20% test set

### Evaluation Metrics
| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| MSE | Mean Squared Error |
| RMSE | Root Mean Squared Error |

---

## 📈 Visualizations

- Tesla Closing Price over time
- Trend Analysis — 30-day & 90-day Moving Averages
- Seasonal Decomposition (Trend + Seasonal + Residual)
- Actual vs Predicted Prices (Test Set)
- 30-Day Future Forecast

---

## 💡 Key Insights

- Tesla exhibited strong **long-term growth** over the analyzed period
- **30-day MA** captured short-term market momentum
- **90-day MA** revealed the overall bullish long-term trend
- Seasonal decomposition uncovered **recurring price patterns**
- ARIMA successfully generated a **30-day future price forecast**
- Overall growth percentage computed from first to last available price

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-blue)
![Statsmodels](https://img.shields.io/badge/Statsmodels-ARIMA-green)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Metrics-orange?logo=scikit-learn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)

---

## ⚙️ Installation & Usage

1. **Clone the repo**
   ```bash
   git clone https://github.com/R-Harshitha06/tesla-stock-analysis.git
   cd tesla-stock-analysis
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Download the dataset**
   - Download `Tesla.csv` from [Kaggle](https://www.kaggle.com/datasets/timoboz/tesla-stock-data-from-2010-to-2020)
   - Place it in the project folder

4. **Run the notebook**
   ```bash
   jupyter notebook Tesla_Stock_Analysis.ipynb
   ```

5. **Output**
   - Forecast saved as `Tesla_Forecast.csv` in the project folder

---

## 👩‍💻 Author

**R. Harshitha**  
B.Tech CSE (AI & ML) | SVCET, Chittoor  
📧 rharshitha1103@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/harshitha-r-6017a8347) | [GitHub](https://github.com/R-Harshitha06)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
