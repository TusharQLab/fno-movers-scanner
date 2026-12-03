# F&O Fall & Momentum Scanner

**A Python-based quantitative market screening tool for analysing 3-day price movements, momentum, volume expansion, relative strength, and market breadth across the NSE Futures & Options (F&O) universe.**

[![Open In Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TusharQLab/fno-movers-scanner/blob/main/notebooks/FNO_Movers_Scanner_3Day.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Market](https://img.shields.io/badge/Market-NSE%20India-orange)
![Analysis](https://img.shields.io/badge/Analysis-Quantitative%20Screening-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## Overview

The **F&O Fall & Momentum Scanner** is a quantitative market-screening project designed to analyse stocks in the NSE Futures & Options universe and identify stocks exhibiting relatively strong downside or upside price movements.

The scanner processes approximately 213 F&O stocks using historical daily OHLCV data and ranks:

- **Top 30 Losers:** Stocks with the weakest recent price performance.
- **Top 30 Gainers:** Stocks with the strongest recent price performance.

Beyond basic price rankings, the scanner incorporates volume expansion, relative strength against the NIFTY 50, technical indicators, industry-level statistics, and overall market breadth.

The objective is to transform raw market data into a structured research report that makes market behaviour easier to analyse.

## Key Features

### 1. Market Data Collection
- Approximately 500 trading days of historical daily OHLCV data.
- Yahoo Finance (`yfinance`) as the market data source.
- NSE stock symbols mapped to Yahoo Finance `.NS` tickers.
- NIFTY 50 benchmark (`^NSEI`).
- Completed daily candles used for analysis.

### 2. Price Momentum Analysis
- 3-candle percentage return.
- 5-candle percentage return.
- 1-day percentage return.
- Top 30 losers and Top 30 gainers.
- Ranking based on recent price performance.

### 3. Volume Analysis
- Average volume of the latest 3 candles.
- Comparison against the preceding 50-candle average.
- Volume expansion ratio.
- Volume-based flags to identify unusual trading activity.

### 4. Relative Strength Analysis
- Stock performance relative to NIFTY 50.
- Benchmark comparison using aligned trading dates.
- Identification of relative outperformers and underperformers.

### 5. Technical Indicators
- RSI (14).
- ATR (14).
- Percentage distance from 52-week high and low.
- Position relative to 50-day moving average.
- Position relative to 200-day moving average.

### 6. Industry & Market Analysis
- Industry-wise median returns.
- Industry-wise return standard deviation.
- Percentage of stocks falling.
- Sector concentration analysis.
- Overall market breadth statistics.

### 7. Data Integrity & Validation
- Ranking order validation.
- Industry count verification.
- Percentage total checks.
- Trading-date alignment checks.
- Reporting of stale, incomplete, or excluded stock data.

---

## Repository Structure

```text
fno-movers-scanner/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── FNO_Movers_Scanner_3Day.ipynb
│
├── data/
│   ├── fno_universe.xlsx
│   │
│   └── screenshots/
│       ├── Industry_Summary.png
│       ├── Market Bredth.png
│       ├── Top 30 Gainers.png
│       └── Top 30 Losers.png
│
└── sample_output/
    └── (Example Excel reports, when available)
```

---

## Getting Started

There are two ways to run the scanner.

### Option 1: Google Colab (Recommended)

No local Python installation is required.

**Step 1. Open the notebook**

Click the button below:

[![Open In Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TusharQLab/fno-movers-scanner/blob/main/notebooks/FNO_Movers_Scanner_3Day.ipynb)

**Step 2. Run the notebook**

Execute the notebook cells sequentially, from top to bottom.

**Step 3. Upload the stock universe**

When prompted, upload:

`data/fno_universe.xlsx`

The input Excel file should contain the following columns:

| Column | Description |
|---|---|
| `Underlying` | Stock's underlying name |
| `Symbol` | NSE trading symbol |
| `Industry_Sector` | Industry or sector classification |

**Step 4. Generate the report**

The notebook fetches historical market data, performs calculations, applies data-integrity checks, and generates the Excel report.

Follow the notebook's download instructions to obtain the generated report.

### Option 2: Run Locally

**Prerequisites**

- Python 3.10 or later.
- Internet connection.
- Git (optional).

**Step 1. Clone the repository**

```bash
git clone https://github.com/TusharQLab/fno-movers-scanner.git
```

**Step 2. Navigate to the project directory**

```bash
cd fno-movers-scanner
```

**Step 3. Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5. Open the scanner**

Navigate to:

`notebooks/FNO_Movers_Scanner_3Day.ipynb`

**Step 6. Provide the input dataset**

When prompted, provide the path to:

`data/fno_universe.xlsx`

Execute the notebook cells in order and follow the output instructions to generate your Excel report.

> Note: Local execution requires the notebook's input-loading and output-saving paths to be compatible with your local environment.

---

## Methodology

The scanner calculates several metrics to evaluate recent stock behaviour.

| Metric | Calculation |
|---|---|
| 3-Candle Return | (Latest Close / Close 3 candles earlier − 1) × 100 |
| 5-Candle Return | (Latest Close / Close 5 candles earlier − 1) × 100 |
| Volume Expansion | Average volume of latest 3 candles / Average volume of preceding 50 candles |
| Relative Strength | Stock 3-candle return − NIFTY 50 3-candle return |
| RSI | Wilder's RSI with a 14-period lookback |
| ATR | Wilder's Average True Range with a 14-period lookback |
| 52-Week High/Low | Percentage distance from the rolling 52-week high and low |

**Trading session handling:** The scanner uses completed daily candles. The current day's candle is considered only after 16:00 IST, subject to the notebook's data-availability and validation checks.

**Data alignment:** Stock returns are compared with NIFTY 50 over aligned trading dates to reduce misleading comparisons caused by mismatched observations.

---

## Output & Sample Results

The scanner generates an Excel report containing the results of the analysis.

### Excel Workbook Sheets

| Sheet | Description |
|---|---|
| Top 30 | 30 stocks with the weakest recent performance |
| Industry Summary | Industry-level performance and statistics |
| Top 30 Gainers | 30 stocks with the strongest recent performance |
| Market Breadth | Overall market participation and breadth statistics |

### Sample Visualisations

The `data/screenshots/` directory contains screenshots illustrating the type of analysis and reports generated by the scanner.

**Top 30 Losers**

![Top 30 Losers](data/screenshots/Top%2030%20Losers.png)

**Top 30 Gainers**

![Top 30 Gainers](data/screenshots/Top%2030%20Gainers.png)

**Industry Summary**

![Industry Summary](data/screenshots/Industry_Summary.png)

**Market Breadth**

![Market Breadth](data/screenshots/Market%20Bredth.png)

These images are provided for demonstration and visual representation of the scanner's output.

---

## Important Disclaimer

**This project is intended strictly for educational, analytical, and quantitative research purposes.**

### 1. Not Investment or Trading Advice

This scanner is a market-screening and research tool. It does not provide investment recommendations, trading signals, buy/sell calls, or personalised financial advice.

The appearance of a stock in the Top 30 Losers or Top 30 Gainers list does not imply that the stock should be bought, sold, shorted, or traded in any manner.

A stock showing a significant price decline is not necessarily a short-selling opportunity, and a stock showing strong positive momentum is not necessarily a buying opportunity.

### 2. Sample Data & Visualisation Disclaimer

The files provided inside the `data/` and `sample_output/` directories are included solely for demonstration, testing, reproducibility, and visual representation of the project's functionality.

- `data/fno_universe.xlsx` is an example input dataset demonstrating the expected stock-universe structure.
- Files inside `data/screenshots/` are illustrative screenshots of the scanner's reports.
- Any Excel reports provided inside `sample_output/` are example outputs generated for demonstration.

**The input dataset, sample reports, stock rankings, and screenshots are NOT investment recommendations, trading calls, or suggestions to buy or sell any security.**

They should not be interpreted as current market information or assumed to represent the latest NSE F&O universe.

### 3. Data Source Disclaimer

Market data is obtained through Yahoo Finance using the `yfinance` Python library.

Yahoo Finance is an unofficial data source and is not an exchange-authorised market data feed. Data may be delayed, incomplete, adjusted, missing, or subject to changes.

The accuracy and availability of the generated results depend on the underlying data source.

### 4. No Performance Guarantee

This project does not establish that any identified pattern has a statistical trading edge or will generate profitable results.

The scanner's rankings should not be interpreted as predictive probabilities or evidence of a profitable strategy.

No historical strategy backtesting, transaction-cost modelling, slippage analysis, or live-trading validation is implied by the scanner's rankings.

### 5. User Responsibility

Users are responsible for independently verifying data, understanding the calculations, evaluating risks, and complying with applicable market regulations.

The author accepts no responsibility for financial losses or decisions made using this project.

---

## Limitations & Future Improvements

The current version has the following limitations:

- Relies on Yahoo Finance rather than an official exchange-grade data feed.
- Data availability and quality depend on the external provider.
- No built-in historical strategy backtesting.
- No brokerage, slippage, taxes, or transaction-cost modelling.
- No automated execution or order placement.
- Rankings are descriptive measurements of historical price behaviour, not predictive probabilities.

Potential future improvements include:

- Historical backtesting of momentum and reversal hypotheses.
- More advanced relative-strength and volume-based filters.
- Automated daily report generation.
- Historical sector rotation analysis.
- Additional market regime and volatility analysis.
- Integration with reliable exchange-grade market data.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| yfinance | Historical market data retrieval |
| OpenPyXL | Excel workbook generation |
| tqdm | Progress monitoring |
| Google Colab / Jupyter | Notebook execution and research |

---

## Contributing

Suggestions, bug reports, improvements, and discussions are welcome.

If you would like to contribute:

1. Fork this repository.
2. Create a new branch for your changes.
3. Make your improvements.
4. Submit a Pull Request describing your changes.

Please ensure that changes preserve the integrity of the calculations and data-validation procedures.

## Author

**TusharQLab**

GitHub: [@TusharQLab](https://github.com/TusharQLab)

Repository: [F&O Movers Scanner](https://github.com/TusharQLab/fno-movers-scanner)

If you find this project useful for learning, research, or experimentation, consider giving the repository a ⭐ on GitHub.

---

*Built for quantitative market research, systematic analysis, and learning through data.*
