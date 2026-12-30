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

## Model Evolution (v1 → v2 → v3)
- **v1 (pepsico_dcf_v1.py):** Hardcoded PepsiCo to verify Excel math ($116.57 at 7% WACC / 4% growth). Limitation: no reusability.
- **v2 (dcf_tool_v2.py):** Reusable `dcf()` function with interactive input and sanity check. Limitation: manually chosen 7% discount rate, manual data entry.
- **v3 (dcf_valuation_engine_v3.ipynb):** Live `yfinance` data, CAPM-WACC, 5×5 sensitivity, bisection reverse DCF, 10,000-run Monte Carlo, and `nan`/invalid-ticker guards.

**Assumption Check:** PepsiCo's 5-year historical FCF CAGR is **11.04%**. Using 4% in the base case is deliberately conservative to avoid extrapolating a post-pandemic surge forever.


## Results (Live Data as of December 2026)

| Ticker | WACC | DCF Value | Market Price | TV % of EV | Implied Growth | MC Median | Prob. Undervalued |
|---|---|---|---|---|---|---|---|
| **PEP** | 4.95% | $222.16 | $141.93 | 89.13% | -4.05% | $218.87 | 91.0% |
| **KO** | 5.37% | $41.10 | $94.07 | 87.44% | +21.70% | $40.66 | 2.1% |
| **AAPL** | 9.48% | $144.06 | $345.67 | 72.56% | +25.82% | $143.98 | 0.0% |

*Note: DCF intrinsic values are highly sensitive to WACC and terminal growth assumptions.*


---

## Key Insights & Limitations

1. **Terminal Value Dominance**: Terminal value accounts for **72.6%–89.1%** of enterprise value across these stocks. This means the valuation is heavily driven by the long-term growth assumption rather than the 5-year projection.
2. **WACC Sensitivity**: For PepsiCo, assuming a 7% discount rate yielded $116.57/share, while the CAPM-derived 4.95% WACC yielded $222.16/share — a 91% swing from a single assumption change.
3. **Reverse DCF Sanity Check**: At current prices, Apple implies ~26% 5-year FCF growth under its 9.48% WACC — far above a flat 4% assumption. (Coca-Cola was excluded due to the fairlife acquisition and stale trailing FCF data.)
4. **Data Cleaning**: Live financial APIs often return `nan` or missing fields (Apple had `nan` for interest expense). The tool includes defensive checks to handle these gracefully.
5. **Philosophy**: A DCF is a framework for organizing assumptions and thinking about value, not an oracle for predicting stock prices.

---

## Repository Structure

- `PepsiCo_DCF_Model.xlsx` — The original Excel DCF model with sensitivity table and sanity checks
- `DCF_Valuation_Engine_v3.ipynb` — Full universal Python engine (built in Google Colab)
- Outputs and Monte Carlo histograms for PEP and AAPL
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
