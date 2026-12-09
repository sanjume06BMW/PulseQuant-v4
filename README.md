# PulseQuant v4 · Signal & Risk Desk

A standalone static website. This upgrade **draws workflow design inspiration** from [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills), especially its risk/discipline checks, trading journal, and post-trade review approach. It does not bundle, execute, or claim compatibility with the upstream Claude Skills packages.

## Deploy free on GitHub Pages
1. Extract the ZIP.
2. Upload `index.html` and `app.js` into the root of your own public GitHub repository, e.g. `pulsequant-live`.
3. Repository **Settings > Pages > Deploy from a branch > main > /(root) > Save**.
4. Open the published URL displayed by GitHub Pages.

## New in v4
- **Pre-trade discipline gate**: checks live/broker feed, news, stop/size and personal rules. No automatic trade execution.
- **Local trade journal**: record observations, export CSV, and clear saved entries.
- **BTC historical candle retrieval** and browser backtesting; Gold uses imported actual OHLC CSV.
- BTC technical BUY/SELL/WAIT signals with $300 movement objective; Gold $7 objective using your PrimeXBT 70-pip convention.
- Live BTC reference data via Binance public endpoints (subject to regional/network access); Gold TradingView chart is indicative, not a live OHLC data feed.

## Gold CSV
Use actual, properly licensed XAUUSD data and verify quotes against PrimeXBT. Headers: `timestamp,open,high,low,close`, oldest first, at least 85 candles. The imported Gold signal is **historical**, not live.

## Signal method
EMA20/50, RSI14, 20-candle breakout, ATR14 stop and minimum 1.2 reward/risk. Signals require 60 closed candles. Backtest enters at next bar open, assumes 24-bar horizon, stop-first same-bar conflict, non-overlapping trades and simplified fee/slippage of 2 bps each side. It excludes PrimeXBT spread, swaps, funding, leverage and execution conditions.

## Important limitations
- **No demonstrated 95% accuracy**, no calibrated directional probabilities, no forward or out-of-sample validation.
- No live Gold signals, no always-on push alerts, no brokerage execution.
- GDELT news is a separate display, not part of the signal score.
- No automated whale, ETF, social-media or liquidation event scoring.
- Journal entries stay in local browser storage on the device, not in GitHub or a server. Export them regularly. Never enter passwords or API keys in journal notes.
- Browser notifications work only while the page is open and permission is granted.

## Upstream license and attribution
The referenced upstream repository is MIT licensed. This implementation was independently written based on publicly documented concepts, not copied from its skill scripts. Its workflows are aimed primarily at disciplined investment/swing-trading research, not a proven short-horizon BTC/Gold prediction service.
