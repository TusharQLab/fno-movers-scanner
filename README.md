# F&O Fall & Momentum Scanner

Scans the NSE F&O universe (213 stocks, loaded from a CSV/Excel file) and ranks the Top 30 fallers and Top 30 gainers over the last 3 completed daily candles.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TusharQLab/fno-fall-momentum-scanner/blob/main/notebooks/FNO_Fall_Scanner.ipynb)

## Features
- ~500 trading days of daily OHLCV per stock (yfinance `.NS` tickers, benchmark `^NSEI`)
- Completed candles only (today's candle is used only after 16:00 IST)
- Calendar alignment against NIFTY; stale or incomplete stocks are excluded and reported
- Metrics: 3C/5C return, volume expansion (last 3 vs prior 50), RS vs NIFTY 50, 1D return, RSI(14), ATR(14), % from 52W high/low, 50/200-DMA position, volume flags
- Market breadth and sector statistics (median, std dev, % falling, sector concentration)
- Built-in integrity checks (ranking order, sector counts, percentage totals, date alignment)

## Output
`3_Fno_mov_DD-MM-YYYY.xlsx` with sheets: **Top 30** | **Industry Summary** | **Top 30 Gainers** | **Market Breadth**

An example is in `sample_output/`.

## How to run
1. Click the Colab badge above
2. Run the cells in order
3. When prompted, upload `data/fno_universe.xlsx` (columns: `Underlying`, `Symbol`, `Industry_Sector`)
4. The Excel report downloads automatically

## Method
- 3-candle return = last close / close 3 candles earlier - 1
- Volume expansion = avg volume of last 3 candles / avg volume of the preceding 50 candles
- RS vs NIFTY 50 = stock 3-candle return - NIFTY 3-candle return (same dates)
- RSI and ATR use Wilder smoothing (period 14)

## Limitations
- Data source is yfinance (free, unofficial), not exchange-grade
- Screening tool only, not trading advice. No backtesting included.

## Stack
Python, pandas, NumPy, yfinance, openpyxl, tqdm, Google Colab
