# Portfolio Dashboard (Single Page App)

This repository contains a React + Vite single-page application that provides a stock & crypto portfolio dashboard with 4 portfolios:
- TD RRSP
- CIBC
- RBC Mary
- Crypto

Features
- Add/edit/remove positions (ticker, qty, buy price, buy date).
- Live current prices via public endpoints (Yahoo Finance for stocks, CoinGecko for crypto).
- Historical data to compute MACD (12,26,9) and simple SMA series.
- Buy/Hold/Sell suggestion based on MACD crossovers.
- Intraday P/L (current vs previous close) and all-time P/L (current vs buy price).
- Charts using Chart.js.
- Data persisted locally using localStorage.
- Build output configured to `docs/` so you can publish via GitHub Pages easily.

Important notes about data sources and CORS
- Crypto current price & historicals: CoinGecko public API (no API key).
- Stocks current price & historicals: Yahoo Finance public endpoints are used:
  - Current quotes: https://query1.finance.yahoo.com/v7/finance/quote?symbols=...
  - Historical chart: https://query1.finance.yahoo.com/v8/finance/chart/{symbol}?range=1y&interval=1d
- CORS warning: Yahoo’s public endpoints sometimes block direct browser requests due to CORS. If you see CORS errors in the browser console:
  - Option A (quick): Run a CORS proxy during development (e.g., local CORS proxy) or use a free proxy like `https://thingproxy.freeboard.io/fetch/` (use at your own risk).
  - Option B (recommended for production): Use a small serverless proxy (AWS Lambda, Vercel Serverless Function or Cloudflare Worker) to make the API requests server-side, then serve to the client.
  - Option C (best for long-term): Register a free API key service (e.g., Finnhub or Alpha Vantage) and update `src/utils/api.js` to use that provider. Keys stored client-side are visible to others — for privacy use a serverless proxy.

Installation (local)
1. Clone repository:
   git clone https://github.com/Unknownmaq/New-portfolio.git
2. Install:
   npm install
3. Run dev server:
   npm run dev
4. Open http://localhost:5173

Build & Deploy to GitHub Pages (docs/ approach)
1. Ensure `vite.config.js` sets `base: './'` (already set).
2. Build to docs/:
   npm run build
   This writes static files to the `docs/` folder.
3. Commit and push to GitHub.
4. On GitHub, go to repo Settings → Pages and set source to "main branch / docs folder".
5. Your site will be available at https://<your-username>.github.io/New-portfolio (allow a minute or two).

If GitHub Pages won't load due to API CORS issues, consider hosting the frontend on Netlify or Vercel and using a serverless function to proxy the stock data.

How to replace or add API keys (optional)
- If you prefer Alpha Vantage / Finnhub: add a small proxy server or update `src/utils/api.js` to call the provider endpoints and provide your key. For security, don't commit private keys to the repo — use environment variables or server-side proxy.

Customizations you may want
- Add authentication (so data is saved server-side).
- Add more indicators (RSI, Bollinger Bands).
- Add CSV import/export for positions (easy to add).
- Add per-portfolio currency and per-position notes.

Troubleshooting
- If prices show as `—`, open the browser console and check the network requests (CORS failures are the most common cause).
- If charts don't show historical data, confirm the historical endpoint returned data and wasn't blocked.

Enjoy! If you'd like, I can:
- Push this code to the repo for you (I need repo creation/push permissions or a collaborator invite), or
- Provide a small serverless proxy function to avoid CORS, or
- Swap Yahoo endpoints for another paid provider if you give an API key.