# Counter POS Pro — general retail (BDT)

Responsive retail POS website with a Node.js/Express backend and SQLite database.

## Features
- Individual cashier accounts with administrator/cashier roles
- Shared inventory, SKU/barcode fields, low-stock alerts and stock movement history
- Checkout, quantities, discounts, cash change, printable receipts
- Customer directory and customer assignment to sales
- Sales history, CSV export, daily revenue/profit estimate and payment summaries
- JSON data export and server-side SQLite snapshots
- Cached web app shell and per-device offline sales queue
- Camera barcode scanning on supported browsers; manual barcode/SKU entry fallback

## Requirements
Node.js 20+, npm, modern browser. Chrome recommended for camera scanning.

## Run locally
1. Extract this project ZIP and open a terminal in the `counter_pos_pro` folder.
2. Run `npm install`.
3. Copy `.env.example` to `.env`. Change `JWT_SECRET` and `ADMIN_PASSWORD` before use.
4. Run `npm start`.
5. Visit `http://localhost:3000`. First-run defaults are `admin` / `ChangeMe123!` unless overridden in `.env`.

Database is created in `data/counter.sqlite`; server snapshots go to `backups/`.

## Use multiple devices in your shop
Run the server on one always-on shop computer. Find its private LAN IP, allow TCP port 3000 through the computer firewall for the private network only, then visit `http://SERVER-IP:3000` from other devices on the same Wi-Fi. Create separate cashier accounts in Cashiers. Do not expose port 3000 directly to the public internet. Camera scanning generally requires HTTPS or localhost; use manual barcode entry on plain HTTP LAN URLs or configure HTTPS.

## Offline limitations — read before use
The app shell is cached after it has been opened online. Offline sales are queued in local browser storage on that device and sent to the server when reconnected. Inventory edits, customer changes, reports, staff accounts and login require the server. Offline stock is not globally reserved; separate offline devices can sell the same last unit, and a queued sale can be rejected when synced. Browser storage can be cleared, losing queued transactions. Reconcile offline sales after reconnecting.

## Security and production readiness
This is a functional starter, not certified accounting or payment software. Change default credentials/secrets, use HTTPS and a secure reverse proxy, schedule encrypted off-device backups, test restoration, and configure applicable VAT/tax rules. Payment methods are recorded only; no real card or mobile-money payment is processed. In-app restore is intentionally not provided; restore only from a verified server snapshot with the server stopped. Protect downloaded backups because they contain business data.

## Main files
- `server.js`: API, database schema, authentication and backup endpoints
- `public/index.html`, `public/styles.css`, `public/app.js`: frontend
- `public/sw.js`: offline app-shell cache
