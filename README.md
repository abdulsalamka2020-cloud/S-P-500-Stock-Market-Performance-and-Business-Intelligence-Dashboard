# S&P 500 Stock Market Performance and Business Intelligence Dashboard
**AnalystLab Africa – Experience Lab Internship, Week 6 – Track A (Data Analytics)**
Intern: Abdulsalam | Dataset: *S&P 500 Stock Prices 2014-2017.csv* (497,472 rows, 505 symbols, 1,007 trading dates)

## 1. Purpose
Help (simulated) financial researchers understand **historical** stock performance: price movements, percentage returns, volatility, trading volume and how stocks compare. Deliverables: cleaned data, an analysis notebook, an interactive Plotly Dash dashboard, KPI definitions, data-quality assessment, validation evidence and an executive summary.
> All results describe **2014–2017 history**, use **unadjusted prices** (assumed USD) and are **not investment advice or predictions**.

## 2. Tools
Python 3.10+, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn, Plotly / Dash (Playwright only for automated screenshots).

## 3. Folder structure
```
Week 6 – Abdulsalam – Data Analytics/
├── README.md
├── requirements.txt
├── data/raw/            original CSV (never modified)
├── data/processed/      sp500_clean.csv.gz  (created by script 02)
├── notebooks/           Week6_SP500_Analysis.ipynb  (executed, fully explained)
├── scripts/             01_data_inspection.py  02_data_preparation.py  03_analysis_and_visuals.py
│                        04_validation.py  05_dashboard_screenshots_and_checks.py
├── dashboard/           app.py  helpers.py  assets/style.css  requirements.txt
├── visuals/             12 analytical charts (PNG)
├── tables/              all result tables (CSV) incl. validation results
├── screenshots/         dashboard screenshots (4 pages + filtered views)
└── docs/                KPI_Definition_Sheet.xlsx  Data_Quality_Assessment.docx
                         Validation_Evidence.docx  Executive_Summary.docx  Social_Posts_and_Presentation_Outline.md
```

## 4. How to reproduce
```bash
pip install -r requirements.txt
python scripts/01_data_inspection.py        # inspect the raw data, write data-quality table
python scripts/02_data_preparation.py       # clean + create fields + save data/processed/sp500_clean.csv.gz
python scripts/03_analysis_and_visuals.py   # business questions, tables and charts
python scripts/04_validation.py             # independent validation checks
python dashboard/app.py                     # then open http://127.0.0.1:8050
```
Or open `notebooks/Week6_SP500_Analysis.ipynb` and choose *Run All* (the scripts are generated from the notebook's code cells, so both give identical results). Run commands from the project folder. Scripts 01–04 and the notebook must run in that order the first time, because the dashboard needs the cleaned file.

## 5. Dashboard
| Page | Contents |
|---|---|
| 1 Market Overview | Total symbols, records, date range, average close of selected stocks, symbol distribution, equal-weighted market index |
| 2 Stock Price Performance | Closing price trends (price or rebased), moving averages, open/high/low/close, daily price movements |
| 3 Returns & Volatility | Daily returns, average daily return, distribution, annualised and rolling volatility, comparison table |
| 4 Trading Volume Analysis | Volume trends, average volume, highest/lowest volume days, volume vs price movement |

Filters: stock-symbol multi-select and date range (apply to every page). Options bar on page 2: focus stock, price/rebased view, moving averages.

## 6. Method summary
1. **Inspection** – counts, types, missing values, duplicates, zero volume, ordering, gaps, inconsistent prices, extreme moves.
2. **Cleaning** – dates converted (US m/d/Y); sorted by symbol then date; missing prices kept blank (never 0); problems flagged, not deleted.
3. **Fields** – year, month, quarter, daily price change, daily % return = (close − previous close) ÷ previous close × 100, trading range, MA20/50/200, 30-day rolling volatility. All per stock.
4. **Clean universe** – stocks with all 1,007 days and no suspected split/spin-off (459 of 505) are the only ones ranked on total return and volatility.
5. **Analysis** – 8 business questions, 6-stock comparison (AAPL, MSFT, AMZN, JPM, XOM, JNJ), correlations, volume-vs-move analysis.
6. **Validation** – 15 independent calculation checks, 5 filter scenarios, 11 on-screen dashboard checks (all passed; see `tables/` and `docs/Validation_Evidence.docx`).

## 7. Assumptions and limitations
* Historical data only; not current market performance and not a forecast.
* Prices are not adjusted for splits, spin-offs or dividends (and adjustment looks inconsistent across stocks). Corporate-action detection is a heuristic.
* No currency column – assumed USD.
* 26 symbols have incomplete histories; 4 have small internal gaps; not all symbols were S&P 500 members throughout.
* Volume = number of shares, not money value.
* Volatility annualised with 252 trading days. Correlation is not causation.

## 8. Sources and tools attribution
Dataset supplied by AnalystLab Africa. Libraries: pandas, NumPy, Matplotlib, Seaborn, Plotly, Dash, Playwright. Analysis and code were developed with assistance from Claude (Anthropic) and reviewed by the intern.
