# Paisa — Personal Spending Tracker

A mobile-first, offline-capable personal finance tracker. It is designed for Safari on iPhone and can be added to the Home Screen.

## Features

- Income and expense tracking
- Multi-currency transactions (INR, USD, EUR, GBP and more)
- Per-transaction exchange rates to the dashboard currency
- Monthly overall budget and category budgets
- Transaction search and filters
- Spending analytics and month summaries
- JSON backup/restore and CSV export
- Adaptive, light and dark appearances
- Local browser storage; no account, bank connection, analytics or cloud database

## Privacy

Transaction records are stored in the browser's local storage on the device where they are entered. The website does not send transaction data to GitHub or a server. The public repository contains only website source code. Anyone can inspect or change the public source code, so verify updates before using it with sensitive data.

Clearing website data or changing the website's origin can make existing local records inaccessible. Export a JSON backup regularly. Data does not automatically sync between devices.

Foreign-currency amounts are converted using the exchange rate entered on each transaction. Rates are not fetched automatically.

## Publish

The GitHub Actions workflow in `.github/workflows/pages.yml` deploys the root folder to GitHub Pages on each push to `main`.

To enable it:
1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Ensure the repository is public when using GitHub Free, or use a plan that supports Pages from private repositories.
4. Open the Pages URL shown in the repository settings after the workflow succeeds.

## Install on iPhone

1. Open the published HTTPS Pages URL in Safari.
2. Tap **Share → Add to Home Screen**.
3. Enable **Open as Web App** if shown, then tap **Add**.

## Local development

Open `index.html` in a browser. Service-worker/offline installation requires HTTPS or localhost.
