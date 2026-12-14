# Paisa — Personal Spending Tracker

A mobile-first, offline-capable personal finance tracker designed for Safari on iPhone.

## Features

- Income and expense tracking
- Multi-currency transactions (INR, USD, EUR, GBP and more)
- Per-transaction exchange rates to the dashboard currency
- Monthly budget and category budgets
- Transaction search and filters
- Spending analytics and month summaries
- JSON backup/restore and CSV export
- Adaptive, light and dark appearances
- Local browser storage; no account, bank connection, analytics or cloud database

## Privacy

Transactions are stored in browser local storage on the device where they are entered. Paisa does not send transaction records to GitHub or a backend server. The repository contains website source code only. If the repository is made public, its code is visible to everyone; transaction records are not included.

The app runs code served from the website origin. As with any website, a malicious change to that code could potentially read data stored by the app on that origin. Keep your GitHub account secure and review future code changes. GitHub Pages websites are public internet sites.

Clearing website data or changing the website origin can make local records inaccessible. Export a JSON backup regularly. Data does not sync automatically between devices.

Foreign-currency totals use the exchange rate entered for each transaction; rates are not fetched automatically.

## Publish with GitHub Pages

The site files are in the repository root. To publish them:

1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then click **Save**.
4. After publishing, GitHub shows the live URL in the Pages settings.

GitHub Free supports Pages for public repositories. Pages for private repositories requires a plan that includes private-repository Pages.

## Install on iPhone

1. Open the published HTTPS Pages URL in Safari.
2. Tap **Share → Add to Home Screen**.
3. Enable **Open as Web App** if shown, then tap **Add**.

## Local development

Open `index.html` in a browser. Service-worker/offline support requires HTTPS or localhost.
