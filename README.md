# NIFTY50 Stock Market Analysis

## Project Overview

This project analyzes historical NIFTY50 stock market data using Python.  
The goal of this project is to explore stock price trends, calculate returns, identify top-performing stocks, and visualize market growth patterns over time.

## Dataset

The dataset contains historical stock market data of NIFTY50 companies, including:

- Date
- Symbol
- Open price
- High price
- Low price
- Close price
- Volume
- VWAP
- Trades
- Deliverable Volume
- Percentage Deliverable

## Tools and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Steps Performed

1. Imported required Python libraries
2. Loaded the NIFTY50 dataset
3. Performed initial data exploration
4. Checked dataset shape, missing values, duplicates, and data types
5. Converted the Date column into datetime format
6. Cleaned column names
7. Handled missing values in the Trades column
8. Standardized old stock symbols with updated names
9. Calculated daily returns
10. Calculated cumulative returns
11. Identified top-performing stocks
12. Visualized stock performance using charts
13. Analyzed yearly market growth trends

## Key Insights

- Identified top stocks based on cumulative return
- Compared long-term stock performance
- Analyzed yearly market average portfolio growth
- Observed how different NIFTY50 stocks performed over time

## Project Files

```text
NIFTY50-Stock-Market-Analysis/
│
├── NIFTY50_Stock_Analysis.ipynb
├── README.md
├── requirements.txt
└── data/
    └── NIFTY50_all.csv