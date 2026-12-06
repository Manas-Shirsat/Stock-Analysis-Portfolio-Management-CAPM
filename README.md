# Stock Analysis & Portfolio Management – CAPM

## Project Overview

This project explores financial markets through Python-based data analysis, statistical modelling, and portfolio management techniques.

The objective was to develop an investment portfolio for a hypothetical client based on financial goals, historical stock performance, expected returns, and risk exposure.

The analysis evaluates stocks across four sectors:

- Aviation
- Finance
- Healthcare & Pharmaceuticals
- Technology

The S&P 500 was used as the market benchmark to assess stock performance and market-related risk.

## Project Objectives

1. Analyse historical stock price movements across different industries.
2. Compare individual stock performance against the S&P 500.
3. Calculate daily stock returns and descriptive statistics.
4. Evaluate investment risk using volatility and standard deviation.
5. Estimate stock beta using the Capital Asset Pricing Model (CAPM).
6. Calculate expected returns and construct a proposed investment portfolio.

## Tools & Technologies

| Technology | Application |
|---|---|
| Python | Financial analysis |
| Pandas | Data manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| CAPM | Expected return estimation |
| Jupyter Notebook | Analysis workflow |

## Methodology

The project followed a six-stage analytical workflow:

### 1. Library & Data Import
Imported Python libraries and historical stock price datasets.

### 2. Data Preparation
- Validated data types.
- Converted date fields into period formats.
- Checked for missing values.
- Consolidated closing prices into a common dataset.
- Used coefficient of variation to assess stock variability.

### 3. Exploratory Data Analysis
- Analysed historical stock price movements.
- Compared sector-level performance.
- Normalised stock prices to compare relative growth.
- Examined daily stock returns.
- Calculated descriptive statistics.

### 4. Risk & Return Analysis
Calculated:
- Average daily returns
- Annualised returns
- Annualised risk
- Cumulative returns
- Standard deviation
- Beta coefficients

### 5. CAPM & Portfolio Construction

Applied the Capital Asset Pricing Model to estimate expected stock returns based on systematic market risk.

Evaluated individual stocks and constructed a proposed portfolio using four selected stocks.

### 6. Portfolio Evaluation

The proposed portfolio allocation was:

| Stock | Allocation |
|---|---:|
| Alaska Air (ALK) | 20% |
| Apple (AAPL) | 50% |
| Amazon (AMZN) | 20% |
| Google (GOOG) | 10% |

**Portfolio Beta:** 1.07904

**Expected Portfolio Return:** 13.21%

## Key Findings

- Technology stocks demonstrated strong historical cumulative growth, particularly Amazon.
- Individual stocks exhibited different risk-return characteristics across sectors.
- Beta analysis helped assess each stock's sensitivity to market movements.
- The proposed portfolio combined aviation and technology exposure.
- The resulting portfolio had an estimated beta of 1.07904 and expected return of 13.21%.

## Business Application

This project demonstrates how financial data analytics can support investment decisions by combining historical performance analysis, statistical measures, market risk assessment, and portfolio construction.

## Project Structure

```text
Stock-Analysis-Portfolio-Management/
│
├── data/
│   ├── aviation/
│   ├── finance/
│   ├── healthcare/
│   └── technology/
│
├── notebooks/
│   └── stock_analysis.ipynb
│
├── visuals/
│
├── presentation/
│   └── capstone_presentation.pdf
│
├── README.md
└── requirements.txt
```

## Limitations

- Historical returns do not guarantee future performance.
- CAPM estimates depend on model assumptions and input parameters.
- Portfolio allocations are illustrative and were developed for an academic capstone project.
- The analysis should not be interpreted as personalised investment advice.

## Author

**Manas Shirsat**

Financial Data Analysis | Python | Statistical Analysis | Portfolio Management
