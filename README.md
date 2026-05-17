# NSE Swing Trader 📈

A fully automated swing trade signal engine for Indian stocks (NSE).  
Scans all **Nifty 100 (large-cap) + Nifty Midcap 150** stocks (~250 stocks) daily for technical confluence buy signals and
serves results through a clean, standalone HTML dashboard — no backend server needed.

---

## What this does

- Fetches 1-year daily OHLCV data for 100 NSE stocks using `yfinance`
- Computes EMA, RSI, MACD, ATR, and Volume Ratio in pure pandas (no ta-lib)
- Generates BUY signals only when **all five conditions** align simultaneously
- Outputs `signals.json` that the HTML dashboard reads directly
- Runs automatically via GitHub Actions twice a day on market weekdays

---

## Quick Start (Local)

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/nse-swing-trader.git
cd nse-swing-trader

# 2. Install Python dependencies
pip install -r requirements.txt

# 3. Run the scanner (takes 15-25 minutes for ~250 stocks)
python app.py

# 4. Serve the dashboard (required for fetch() to work)
python -m http.server 8000

# 5. Open in browser
# Navigate to http://localhost:8000
```

> **Note:** You cannot simply double-click `index.html` in most browsers because
> `fetch('signals.json')` is blocked on the `file://` protocol. The
> `python -m http.server 8000` step solves this.

---

## Deploy to GitHub Pages

1. **Create a new public GitHub repository** (e.g. `nse-swing-trader`)

2. **Push your files:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/nse-swing-trader.git
   git push -u origin main
   ```

3. **Enable GitHub Pages:**
   - Go to your repo → **Settings** → **Pages**
   - Under *Source* select **Deploy from a branch**
   - Set branch to `main` and folder to `/ (root)`
   - Click **Save**

4. After a minute your dashboard will be live at:
   `https://YOUR_USERNAME.github.io/nse-swing-trader/`

---

## Enable GitHub Actions Automation

The workflow file at `.github/workflows/update_signals.yml` is already configured.

**How it works:**
| Schedule | IST Time | Purpose |
|---|---|---|
| `0 13 * * 1-5` | 6:30 PM weekdays | Post-close scan |
| `30 0 * * 1-5` | 6:00 AM weekdays | Pre-market scan |

**To enable it:**
1. Push the `.github/` folder to your repo (already done if you followed above)
2. Go to your repo → **Actions** tab → click **"I understand my workflows, go ahead and enable them"**
3. The workflow will run automatically. You can also trigger it manually via **Run workflow**.

**Permissions required:**  
The workflow needs write access to commit `signals.json` back to the repo.  
Go to **Settings → Actions → General → Workflow permissions** and select **"Read and write permissions"**.

---

## Understanding the Signals

Each signal card contains the following fields:

| Field | Description |
|---|---|
| **Entry** | Latest closing price — place your buy order near this level |
| **Stop Loss** | Entry minus 2× ATR — hard exit if price falls here |
| **Stop Loss %** | Stop loss as a % of entry price |
| **Target 1** | Risk:Reward of 1:1.5 — book 50–60% of position here |
| **Target 2** | Risk:Reward of 1:2.5 — trail stop on remainder |
| **Hold Days** | Estimated holding period based on ATR volatility |
| **RSI** | Relative Strength Index (14-period) — valid zone: 45–65 |
| **Volume Ratio** | Today's volume ÷ 20-day average — must be ≥ 1.5× |
| **MACD** | Days since the MACD line crossed above the signal line |
| **ATR %** | Average True Range as % of price — measures volatility |
| **Confidence** | High (80–100) or Medium (60–79) — Low signals are filtered out |
| **⚠️ Warning** | Corporate event (earnings/dividend) within 30 days — higher risk |

### Signal Generation Logic

A BUY signal requires ALL of the following simultaneously:

```
✅ EMA21 > EMA50            — Uptrend confirmed (golden cross)
✅ Price > EMA21            — Price above short-term trend
✅ RSI between 45 and 65   — Momentum sweet spot
✅ MACD bullish crossover  — Within last 3 candles
✅ Volume Ratio ≥ 1.5×     — Institutional participation
✅ Avg daily volume > 5L   — Sufficient liquidity
✅ No blocking corp. action — No ex-div/earnings within 7 days
✅ Confidence score ≥ 60   — At least Medium grade
```

### Confidence Score Breakdown

| Condition | Points |
|---|---|
| RSI in 50–60 (sweet spot) | +25 |
| RSI in 45–50 or 60–65 | +15 |
| Volume ratio > 2.0× | +25 |
| Volume ratio 1.5–2.0× | +15 |
| MACD histogram rising 3 days | +25 |
| MACD histogram rising 1–2 days | +15 |
| Price > EMA21 by more than 1% | +25 |
| Price > EMA21 by less than 1% | +15 |

---

## Disclaimer

> This tool is for **educational and informational purposes only**.  
> It does not constitute financial advice and is not registered with SEBI.  
> Swing trading involves significant risk of capital loss.  
> Past signal performance does not guarantee future results.  
> Always conduct your own research and consult a qualified financial advisor before investing.
