# Macro‑Economic Dashboard

This project is a fully client‑side web application that visualises a curated
set of macro‑economic indicators, global markets, commodities and crypto
metrics. Built with **React**, **Chart.js**, **Bootstrap** and hosted on
GitHub Pages, it automatically fetches data from public APIs to keep the
visualisations up to date.

## Features

* **Responsive design** – Looks beautiful on a wide 34‑inch monitor while
  remaining fluid on mobile devices. A hero banner introduces the dashboard
  and the layout uses Bootstrap’s grid system to adapt cards and charts to any
  screen size.
* **Macro indicator charts** – Dozens of time‑series visualisations derived from
  the Federal Reserve’s FRED database. The app currently includes:
  - U.S. house prices (Case–Shiller index)
  - Yield‑curve slope (10‑year minus 2‑year Treasury)
  - Mortgage delinquency rate
  - Leading economic index
  - Real 10‑year Treasury yield
  - UK 10‑year gilt yield
  - U.S. credit‑to‑GDP ratio (computed from total credit and GDP series)
  - UK and U.S. unemployment rates
  - UK residential property index
  - Consumer loan delinquency rate
  - Gold price index
  - Silver price index

* **Summary cards** – At a glance, the top of the dashboard shows key summary
  statistics including the latest Fear & Greed index reading, total crypto
  market capitalisation, Bitcoin dominance, unemployment rates, property
  values, delinquency rates, yield‑curve slope and credit‑to‑GDP ratio. Changes
  from the previous observation are displayed in green/red to highlight trends.

* **Market overview** – An embedded TradingView widget displays live charts
  for major equity indices, commodities (gold, silver, crude oil, natural gas)
  and a selection of leading crypto assets. You can interact with these charts
  (zoom, switch tabs, etc.) directly within the dashboard.

* **Sliding news panel** – A floating button toggles a slide‑in panel that
  combines Yahoo Finance and CryptoCompare news feeds. Headlines are grouped
  into “Finance” and “Crypto” and update every 10 minutes.

* **Crypto ticker** – A fixed ticker at the bottom of the page shows
  live prices and 24‑hour percentage changes for the top 10 crypto assets by
  market cap. The ticker refreshes every five minutes and scrolls
  continuously across the screen.

The application is designed to be extended: additional FRED series, news
sources or crypto metrics can be added easily by editing
`js/dashboard.js`.

## Development notes

* The application is entirely static; no build step is required because it
  leverages the Babel in‑browser transpiler (`@babel/standalone`). All
  dependencies are served via CDN. To develop locally, simply open
  `index.html` in your browser or run a simple HTTP server.
* To fetch data from the FRED API client‑side, a CORS proxy (`api.allorigins.win`)
  is used. The FRED API key is embedded directly in the script; you can
  substitute your own key by editing `js/dashboard.js`.
* News and price data come from free, unauthenticated endpoints. If you plan
  to deploy at scale, consider registering for API keys and updating the
  endpoints accordingly.

## Deploying to GitHub Pages

Since the project is a static site, deploying via GitHub Pages is simple:

1. Create a new repository on GitHub (e.g. `macro-economic-dashboard`).
2. Commit the contents of the `macro_dashboard` folder to the repository.
3. In the repository settings, enable **GitHub Pages** and select the
   `main` branch as the source (or configure a `gh-pages` branch). The
   dashboard will be served from the URL shown in the settings.

Once published, the live site will automatically pull the latest data each
time it is loaded.