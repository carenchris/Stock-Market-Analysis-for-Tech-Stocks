# Stock Market Analysis of Technology Companies

## Project Overview

This project analyses the historical stock market performance of four major technology companies: Apple (AAPL), Amazon (AMZN), Alphabet/Google (GOOGL), and Microsoft (MSFT).

Using Python and financial data analysis techniques, the project explores stock price movements, daily returns, moving averages, correlations, investment risk, and machine learning-based stock price prediction.

The aim is to understand historical stock behaviour and explore how data analysis and machine learning can be applied to financial markets.

## Research Questions

This project seeks to answer six main questions:

1. What was the change in stock prices over time?
2. What was the average daily return of each stock?
3. What were the moving averages of the different stocks?
4. What was the correlation between the daily returns of different stocks?
5. How much value do we put at risk by investing in a particular stock?
6. How can we use Machine Learning to attempt to predict future stock behaviour?

## Companies Analysed

| Company | Stock Ticker |
|---|---|
| Apple | AAPL |
| Amazon | AMZN |
| Alphabet (Google) | GOOGL |
| Microsoft | MSFT |

## Dataset

- **Source:** Yahoo Finance
- **Data collection:** Python `yfinance` library
- **Period:** December 2021 – December 2026
- **Observations:** 1,255 trading records
- **Features:** Opening price, highest price, lowest price, closing price, and trading volume for each company.

The analysis primarily uses adjusted closing prices to examine stock performance.

## Tools and Technologies

- **Python** – Programming language
- **Jupyter Notebook** – Development environment
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical calculations
- **Matplotlib** – Data visualisation
- **Seaborn** – Statistical visualisation
- **yfinance** – Downloading financial market data
- **Scikit-learn** – Machine Learning and model evaluation

## Project Analysis and Methodology

### 1. Stock Price Analysis

Examined historical stock closing prices to understand how each company's stock performed over the five-year period.

Calculated absolute and percentage price changes to compare their performance.

### 2. Daily Returns Analysis

Calculated daily percentage returns using the percentage change in closing prices.

Compared the average daily returns of the four companies to identify which stock had the highest and lowest average daily return.

### 3. Moving Averages

Calculated 10-day and 50-day moving averages to identify short-term and longer-term price trends.

Used visualisations to compare stock prices with their moving averages.

### 4. Correlation Analysis

Calculated the correlation between the daily returns of the four stocks.

Used a correlation matrix, heatmap, joint plots, and pair plots to explore relationships between stock movements.

### 5. Value at Risk (VaR)

Applied the Historical Simulation method to estimate potential daily investment losses at a 95% confidence level.

Used the 5th percentile of historical daily returns to calculate the one-day Value at Risk for each company.

### 6. Machine Learning: Stock Price Prediction

Developed a Linear Regression model to predict Google's closing stock price using the previous trading day's closing price.

The dataset was divided into:
- 80% training data
- 20% testing data

Evaluated model performance using:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

Also compared the model against a simple baseline that uses the previous day's closing price as the prediction.

## Key Findings

- **Stock price growth:** Apple recorded the highest percentage price increase over the analysed period, at approximately 97.43%.
- **Average daily returns:** Google recorded the highest average daily return at approximately 0.0712%.
- **Moving averages:** The 10-day moving average responded more quickly to recent price movements than the 50-day moving average.
- **Correlation:** Amazon and Google had the strongest positive correlation, approximately 0.62.
- **Investment risk:** Amazon had the highest estimated one-day 95% historical VaR at approximately 3.42%, while Apple had the lowest at approximately 2.72%.
- **Machine Learning:** The Linear Regression model achieved an MAE of approximately $5.08 and an RMSE of approximately $7.25. The baseline model achieved a slightly lower MAE of approximately $4.98.

## Machine Learning Evaluation

The Linear Regression model did not outperform the baseline model.

This shows that using only the previous day's closing price was not sufficient to improve prediction accuracy.

Although the model was successfully developed and evaluated, its performance could potentially be improved by introducing additional features, such as historical returns, moving averages, and trading volume.

## Conclusion

This project provided an opportunity to apply Python, statistical analysis, data visualisation, financial risk measurement, and introductory Machine Learning techniques to real-world stock market data.

The analysis revealed differences in historical stock performance, daily returns, correlations, and estimated investment risk among the four technology companies.

The Machine Learning exercise also demonstrated the importance of evaluating predictive models against simple baselines rather than assuming that a more advanced method will always perform better.

## Future Improvements

- Explore additional financial indicators and features.
- Experiment with other Machine Learning algorithms.
- Improve stock price prediction performance.
- Extend the analysis to other industries and companies.
- Explore portfolio diversification and investment risk.

---

**Disclaimer:** This project is for educational and analytical purposes only. The findings are based on historical data and should not be considered financial advice or investment recommendations.