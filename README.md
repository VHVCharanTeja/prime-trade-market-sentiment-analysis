# PrimeTrade AI Internship Assignment

## Trader Performance Analysis Using Market Sentiment

This project was developed as part of the PrimeTrade AI internship assignment.

The objective of this analysis is to study how cryptocurrency trader performance changes under different market sentiment conditions using historical trading data and the Bitcoin Fear & Greed Index.

---

## Project Objective

To analyze whether trader behavior and profitability vary during:

* Extreme Fear
* Fear
* Neutral
* Greed
* Extreme Greed

The analysis focuses on finding useful patterns between market sentiment and trading performance.

---

## Datasets Used

### Historical Trader Data

Contains:

* Account
* Coin
* Execution Price
* Trade Size
* Trade Direction
* Closed Profit and Loss (PnL)
* Timestamp

### Fear & Greed Index

Contains:

* Date
* Sentiment Value
* Sentiment Classification

---

## Steps Performed

### 1. Data Loading

Loaded both datasets into Jupyter Notebook using pandas.

### 2. Data Cleaning

* Converted timestamps
* Standardized date format
* Checked missing values

### 3. Data Merging

Merged trader data with sentiment data using date.

### 4. Exploratory Data Analysis

Performed:

* Profit Analysis
* Win Rate Analysis
* Trade Size Analysis
* Sentiment Distribution
* Coin Performance Analysis

### 5. Visualization

Generated charts for:

* Average Profit by Sentiment
* Trade Count by Sentiment
* Win Rate Comparison
* Correlation Heatmap
* Top Coins by Profit

---

## Key Findings

* Trade performance changed across sentiment conditions.
* Extreme Greed showed stronger trade success rates.
* Fear periods had larger average trade sizes.
* Market sentiment influenced trader behavior but was not the only factor affecting profit.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* VS Code

---

## Project Structure

primetrade_assignment/

├── data/

├── prime_trade_analysis.ipynb

├── final_merged_dataset.csv

├── requirements.txt

├── README.md

└── .gitignore

---

## How to Run

Install required packages:

pip install -r requirements.txt

Open notebook:

jupyter notebook

Run:

prime_trade_analysis.ipynb

---

## Future Improvements

* Predictive analytics
* Machine learning models
* Market trend forecasting

---

## Author

**VEERELLA HIMA VENKATA CHARAN TEJA**

GitHub:
https://github.com/VHVCHARANTEJA

---

If you found this project useful or interesting, consider giving it a ⭐ on GitHub.

Feedbacks and suggestions are always welcome.
