# Islamic Finance Calculator

A static web application for Shariah-compliant and conventional financial calculations with live market data integration and offline demo fallbacks.

## Features

- **Savings Calculator (`savings`):** Compare Islamic (Mudarabah, non-compounded) vs. Conventional (compounded) savings with monthly deposits and interactive Chart.js growth projections.
- **Mutual Funds Calculator (`mutual-funds`):** Track NAV-based returns with optional monthly SIP contributions and projected value charts.
- **Gold & Silver Calculator (`gold-silver`):** Calculate precious metal holdings and profit/loss across Tola, Gram, Ounce, and Kilogram units with purity adjustments (24K, 22K, 20K, 18K, 14K).
- **Currency Converter (`currency`):** Convert between currencies (PKR, USD, EUR, GBP, SAR, AED, JPY, CAD, AUD) and evaluate currency investment gains/losses.
- **Export & Localization:**
  - Export calculation summaries to PDF (jsPDF) and Excel (SheetJS/XLSX).
  - English (`en`) and Urdu (`ur`) UI translations (`js/language.js`).
  - Light and dark mode theme toggle (`class`-based Tailwind dark mode).
- **Live Market Data + Fallback:** Uses Netlify proxy endpoints (`/api/gold`, `/api/silver`, `/api/currency`, `/api/crypto`) configured in `netlify.toml` and `_redirects`, with automatic fallback to demo market rates when offline or running without a proxy.

## Repository Structure

```text
islamic-finance-calculator/
├── index.html                  # Main application page and calculator modal container
├── js/
│   ├── main.js                 # App state, API/demo data loader, modal controller, Mudarabah & currency helpers
│   ├── calculators.js          # HTML templates and calculation logic for all 4 calculators
│   ├── export.js               # Chart.js rendering, PDF/Excel export, and currency helpers
│   ├── language.js             # English & Urdu translations
│   └── api-config.js           # Standalone API helper reference (not loaded alongside main.js)
├── Frontend File/
│   └── css/
│       ├── tailwind.css        # Compiled static Tailwind CSS + custom component classes
│       └── styles.css          # Source custom styles, RTL helpers, and @apply component rules
├── netlify.toml                # Netlify build, security headers, and /api/* proxy redirects
├── _headers                    # Netlify HTTP security & cache headers
└── _redirects                  # Netlify API proxy rules
```

## Run Locally

Because the app fetches `/api/*` endpoints and uses browser security policies, serve it over HTTP rather than opening `index.html` via `file://`:

```bash
# Using Python
python -m http.server 8000

# Or using Node.js
npx serve .
```

Then open [http://localhost:8000](http://localhost:8000).

> **Note:** When running locally without Netlify's `_redirects` proxy, `/api/*` requests fall back automatically to built-in demo market data (`API_CONFIG.DEMO_DATA` in `js/main.js`).

## Deployment (Netlify)

This repository is pre-configured for Netlify static hosting:

- **Publish directory:** `.` (`netlify.toml`)
- **Proxy routes:** `/api/gold/*`, `/api/silver/*`, `/api/currency/*`, `/api/crypto/*`
- **Security headers:** `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Permissions-Policy`

## Tech Stack

- HTML5 & Vanilla JavaScript (ES6+)
- Tailwind CSS v3 (pre-compiled static `Frontend File/css/tailwind.css`)
- Chart.js 4, jsPDF 2, SheetJS (`xlsx`), Font Awesome 6

## License

No open-source license is currently specified; all rights are reserved by the repository owner unless stated otherwise.
