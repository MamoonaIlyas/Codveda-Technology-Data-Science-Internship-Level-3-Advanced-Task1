# Codveda-Technology-Data-Science-Internship-Level-3-Advanced-Task1
Task 1: Time Series Analysis

📈 Stock Price Forecasting using Time Series Analysis
This project is part of Advanced Level Task 1 of the Level 3 Data Science Internship at CodVeda Technology. The objective of this task was to analyze and forecast stock prices using classical time series techniques on historical stock data.

🔍 Objective
To perform time series analysis and build forecasting models using statistical techniques like Seasonal Decomposition, Moving Averages, Exponential Smoothing (Holt-Winters), and ARIMA for a selected stock (e.g., AAPL), based on weekly closing prices.

🧠 Techniques & Methods Used
📅 Datetime Handling & Resampling (Weekly mean prices)

📉 Time Series Decomposition: Trend, Seasonality, and Residual analysis

🔄 Smoothing Techniques:

Moving Average (52-week)

Holt-Winters Exponential Smoothing (Additive Trend & Seasonality)

🔁 Forecasting with ARIMA:

ARIMA(1,1,1) model

Model Evaluation using Mean Squared Error (MSE)

📊 Visualizations:

Line plots for closing prices

Decomposition components

Forecasts vs actual prices

Saved plots as .png

📁 Dataset
Dataset: 2) Stock Prices Data Set.csv

Columns include: date, symbol, close, etc.

Filtered for AAPL and resampled weekly for better stability.

⚙️ Libraries Used
pandas, matplotlib, numpy

statsmodels (for seasonal decomposition, exponential smoothing, ARIMA)

sklearn.metrics (for MSE calculation)

📌 Key Results
Successfully decomposed and visualized seasonality and trend in stock prices.

Applied and visualized 52-week moving average smoothing.

Achieved effective forecasting using both Exponential Smoothing and ARIMA, comparing predicted vs actual values.

Forecast performance evaluated using MSE, and visualized with overlaid plots.

📂 Outputs
stock_closing_price_plot.png

stock_price_decomposition.png

arima_forecast_plot.png

🏁 Conclusion
This task provided hands-on experience in real-world time series forecasting using classical statistical approaches. It helped build a foundational understanding of decomposition, smoothing, and predictive modeling for financial data.
