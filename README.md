# DCF Valuation Engine 📈

A Discounted Cash Flow (DCF) stock valuation tool built from scratch in **Excel** and **Python**. The engine pulls live financial data from Yahoo Finance, computes WACC via CAPM, and performs sensitivity analysis, reverse DCF (bisection), and a 10,000-run Monte Carlo simulation.

**Author:** Aanya Singla — Grade 11

---

## Features

- **Live Data via `yfinance`**: Automatically pulls Free Cash Flow, Debt, Cash, Shares, Beta, and Interest Expense for any stock ticker.
- **CAPM → WACC**: Calculates cost of equity using the Capital Asset Pricing Model and blends it with after-tax cost of debt.
- **Base DCF Model**: Projects 5 years of Free Cash Flow, discounts to present value, and calculates Terminal Value via the Gordon Growth Model.
- **5×5 Sensitivity Analysis**: Displays intrinsic value across a grid of WACC (4%–8%) × FCF growth (2%–6%).
- **Reverse DCF (Bisection)**: Uses a numerical root-finding algorithm to solve for the FCF growth rate implied by the current market price.
- **Monte Carlo Simulation**: Runs 10,000 randomized simulations using normal distributions for WACC and growth, outputting percentile ranges and a probability of undervaluation.
- **Real-World Data Handling**: Handles missing/NaN values (e.g., Apple's missing interest expense row in Yahoo Finance), invalid tickers, and prevents terminal-value division blow-ups.

---

## Results (Live Data as of December 2026)

| Ticker | WACC | DCF Value | Market Price | TV % of EV | Implied Growth | MC Median | Prob. Undervalued |
|--------|------|-----------|--------------|------------|----------------|-----------|-------------------|
| **PEP** | 5.30% | $205.34 | $141.93 | 87.72% | -2.72% | $204.39 | 89.1% |
| **KO** | 5.37% | $41.10 | $94.07 | 87.44% | +21.70% | $40.66 | 2.1% |
| **AAPL** | 9.48% | $144.06 | $345.67 | 72.56% | +25.82% | $144.25 | 0.0% |

*Note: DCF intrinsic values are highly sensitive to WACC and terminal growth assumptions.*


---

## Key Insights & Limitations

1. **Terminal Value Dominance**: Terminal value accounts for **72%–88%** of enterprise value across these stocks. This means the valuation is heavily driven by the long-term growth assumption rather than the 5-year projection.
2. **WACC Sensitivity**: For PepsiCo, assuming a 7% discount rate yielded $116.57/share, while the CAPM-derived 5.30% WACC yielded $205.34/share — a 76% swing from a single assumption change.
3. **Reverse DCF Sanity Check**: At market prices, Coca-Cola and Apple imply 5-year FCF growth rates of ~22% and ~26% respectively under their calculated WACCs, highlighting how much optimism is priced into mature/tech stocks.
4. **Data Cleaning**: Live financial APIs often return `nan` or missing fields (Apple had `nan` for interest expense). The tool includes defensive checks to handle these gracefully.
5. **Philosophy**: A DCF is a framework for organizing assumptions and thinking about value, not an oracle for predicting stock prices.

---

## Repository Structure

- `PepsiCo_DCF_Model.xlsx` — The original Excel DCF model with sensitivity table and sanity checks
- `DCF_Valuation_Engine_v3.ipynb` — Full universal Python engine (built in Google Colab)
- `screenshots/` — Outputs and Monte Carlo histograms for PEP, KO, and AAPL
- `v1/v2` Python scripts — Early iterations (hardcoded PepsiCo & interactive CLI)

---

## How to Run Locally

1. Open the `.ipynb` notebook in **Google Colab** or **Jupyter**.
2. Run the setup cell (`!pip install yfinance matplotlib`).
3. Run all cells in order. When prompted, enter any ticker (e.g., `PEP`, `KO`, `AAPL`).

---

## Built With

- **Python 3** — `yfinance`, `matplotlib`, `random`, `statistics`
- **Excel** — Initial financial model & verification
- **Google Colab** — Development environment
