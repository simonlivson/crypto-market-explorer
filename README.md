# Crypto Market Explorer: Cycles, Altseasons and Coins That Break Away From Bitcoin

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://crypto-market-explorer.streamlit.app/)

**Live demo:** https://crypto-market-explorer.streamlit.app/

**Hugging Face demo:** https://huggingface.co/spaces/SimonIL/crypto-market-explorer (Gradio-Lite, runs in the browser; first load can take 10–30 seconds)

## Screenshots

**Overview:** key numbers and the risk vs return bubble chart

![Overview page](images/overview.png)

**Altseason:** ETH/BTC ratio with altseasons highlighted

![Altseason page](images/altseason.png)

**Correlation & beta:** correlation heatmap and beta table

![Correlation and beta page](images/correlation.png)

**Hypothesis scorecard:** every verdict computed from the data

![Hypothesis scorecard page](images/scorecard.png)

## Short Description
Crypto moves in cycles, and most coins follow Bitcoin. But in some phases altcoins
outperform ("altseason"), and some coins break away from Bitcoin for months (like
Hyperliquid and Zcash in 2025). I combine long-term Bitcoin/Ethereum history with live
CoinGecko API data on 12 coins to study the market cycle, detect altseasons, and find
when and why coins break away. Results are shown in a report-style notebook and an
interactive Streamlit dashboard.


## Results at a glance

Every coin is compared with Bitcoin over the same window (last 365 days, 12 coins). A naive “altcoins always beat Bitcoin” view is the baseline I wanted to test.

| Comparison | Result |
|---|---|
| Bitcoin return (baseline) | −18.6%, volatility 43.6% (lowest of the 12 coins) |
| Coins vs that baseline | ZEC +188%, HYPE +116%, XMR +92%; ETH −20%, ADA −74% |
| Broad altseason (at least 75% of the 12 coins beating Bitcoin over 90 days) | 15 of 274 days |
| Breakaway days by theme | Privacy 61, DEX/Perps 28, AI 17 (chi-square p ≈ 9e-40) |
| Hypothesis scorecard | H1, H6 and H8 supported; H2, H3, H4, H5 and H7 partly supported; none rejected |

The verdicts are computed from the data, not typed in. Full charts are in the [live dashboard](https://crypto-market-explorer.streamlit.app/) and in the notebook.

A [2-minute walkthrough](https://www.loom.com/share/3f9a7b6fe8574a77a53f3e8563038c97) of the dashboard is also available.

## Problem Statement
For an investor, owning many coins only spreads the risk if those coins don't all move
with Bitcoin. I want to find out with real data in which market phases diversification
in crypto is real, and which coins are just "Bitcoin in disguise".

### Hypotheses
**Part A: The big picture (long-term history)**
1. Bitcoin follows a roughly 4-year cycle: about 3 bull years and 1 bear year.
2. Bull and bear phases have significantly different returns and volatility.
3. Altseasons (ETH/BTC rising, most altcoins beating Bitcoin) happen late in bull phases.

**Part B: Inside the current phase (last 365 days, 12 coins)**
4. Altcoins are highly correlated with Bitcoin.
5. Altcoins amplify Bitcoin's moves (beta > 1).
6. Some coins break away from Bitcoin: a rolling 30/90-day correlation reveals periods
   when they stop following it.
7. Breakaways come with unusual trading volume.
8. Breakaways cluster by theme (e.g. privacy coins, DEX/perps, AI coins).

## Data Sources
- **CoinGecko API** (external source): daily price, market cap and volume for 12 coins:
  BTC, ETH, SOL, BNB, XRP, DOGE, ADA, LINK, HYPE, ZEC, XMR, TAO (last 365 days).
- **BTC and ETH full daily history (CSV)**: long-term prices for the cycle and
  altseason analysis.
- **coin_categories.csv**: my own file with each coin's theme (Layer 1, Payments, Meme,
  Oracle, DEX/Perps, Privacy, AI), merged with the price data.
- Raw API responses are saved as JSON, cleaned data as CSV in the `data/` folder.

## Tech Stack
Python, pandas, NumPy, requests, Matplotlib, Seaborn, Plotly, SciPy, Streamlit,
Jupyter Notebook / Google Colab, Git & GitHub.

## Project Structure
```
crypto-market-explorer/
├── data/            # raw JSON and cleaned CSV files
├── notebooks/       # crypto_analysis.ipynb (the main report)
├── app/             # app.py (Streamlit dashboard)
├── requirements.txt
└── README.md
```

## How to Run the Project
### Option 1: Google Colab (easiest)
1. Open `notebooks/crypto_analysis.ipynb` on GitHub and click "Open in Colab".
2. Run all cells from top to bottom (Runtime → Run all).

### Option 2: On my own computer
1. Clone the repo:
   ```bash
   git clone https://github.com/simonlivson/crypto-market-explorer.git
   cd crypto-market-explorer
   ```
2. Install the libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the notebook in VS Code or Jupyter and run all cells.
4. Start the dashboard:
   ```bash
   streamlit run app/app.py
   ```

No API key or environment variables are needed (CoinGecko's free tier).

## Run the App
From the repo root I install the libraries and start the dashboard:
```bash
pip install -r requirements.txt
streamlit run app/app.py
```
It runs offline from the files in `data/`, so no API key or internet connection is needed.

The sidebar has six pages:
- **Overview**: key numbers for BTC and an interactive risk vs return bubble chart
- **Price & drawdowns**: any coin's price with bull/bear phases shaded, plus its drawdown
- **Monthly returns**: year-by-month heatmap for BTC or ETH
- **Altseason**: ETH/BTC ratio with altseasons highlighted and my 12-coin altseason score
- **Correlation & beta**: correlation heatmap, beta table and 30/90-day rolling correlation with breakaway days
- **Hypothesis scorecard**: the verdict for each hypothesis, computed from the data

## Main Features
- Bitcoin market cycles: bull and bear phases marked from peak to bottom, with their length, returns and volatility
- Altseason detection: ETH/BTC ratio and an "altseason score" (share of coins beating Bitcoin over 90 days)
- Fetch daily market data for 12 coins from the CoinGecko API
- Clean the data: missing values, duplicates, data types and outliers
- Beta to Bitcoin: how much each coin moves when Bitcoin moves 1%
- Rolling correlation with Bitcoin to detect breakaway periods
- Volume and return behavior during breakaways, compared by theme
- Statistical tests with SciPy to check each hypothesis
- Interactive dashboard: pick coins and a date range, see correlations and charts update

## Main Findings
- **Cycles:** since 2013 Bitcoin's bull phases lasted about **2.9 years** and its bear phases about **1.0 year** (each bear fell 77–85%). Bull and bear days differ clearly in average return (Welch t-test p < 0.001), but only slightly in volatility (Levene p = 0.048).
- **Scorecard:** H1, H6 and H8 are **supported**, H2, H3, H4, H5 and H7 are **partly supported**, and none are rejected. The verdicts are computed from the data, not typed in.
- **Risk vs return (last 365 days):** ZEC **+188%**, HYPE **+116%** and XMR **+92%** led. BTC returned **−18.6%** a year with **43.6%** volatility, the lowest of the 12 coins. ETH returned −20% and ADA −74%.
- **Altseason:** my 12-coin altseason score was at or above 75% on only **15 of 274 days**, so a broad altseason was rare this year.
- **Breakaways cluster by theme:** Privacy had **61** breakaway days, DEX/Perps **28** and AI **17** (chi-square p ≈ 9e-40).

## Team Members
- Simon Livson, solo project (data collection, analysis, dashboard)

## Limitations

- Part B covers 12 coins over about a year, not the whole market or a full cycle.
- “Breakaway” depends on the rolling-correlation window I chose (30 and 90 days). A different window would change the day counts.
- Correlation and beta describe how coins moved together; they do not explain why, and they are not a trading signal.
- CoinGecko’s free API and my own cycle dates are sources of measurement error.
- Past cycle lengths and theme clusters may not repeat.

This is a research project, not financial advice.

## How I built this

- I designed the eight hypotheses, chose the 12 coins and their theme groups, picked the statistical tests (Welch t-test, Levene, beta, rolling correlation, chi-square), and wrote the interpretation of the results.
- I used an AI coding assistant to help scaffold the Streamlit app, draft the README structure, and speed up plotting boilerplate. I read and edited that code before it went into the repo.
- I worked in feature branches and pull requests, so the commit history shows how the analysis and the dashboard grew, rather than one large dump.
- The dashboard runs from saved data files, with no API key in the repo.

