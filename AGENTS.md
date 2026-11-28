# Repository guidance

## Stack

- Node.js using CommonJS modules.
- Express 4 serves the API and the static browser UI.
- The UI is plain HTML, CSS, and browser JavaScript.
- Persistent application data is stored in `data/db.json` and accessed through `lib/store.js`.

## Module map

- `server.js`: configures Express, serves `public/`, mounts the routers, and serves printable invoice HTML.
- `routes/products.js`: product catalog and coupon listing endpoints.
- `routes/orders.js`: order listing, lookup, creation, and cancellation endpoints.
- `routes/customers.js`: customer listing and Khata settlement endpoint.
- `routes/reports.js`: dashboard, GST reconciliation, pricing preview, and admin export endpoints.
- `lib/store.js`: reads and writes `data/db.json` and appends audit records.
- `lib/orders.js`: creates, lists, fetches, and cancels orders.
- `lib/inventory.js`: product lookup, sellable stock checks, stock reservation/release, and inventory summary.
- `lib/pricing.js`: order subtotal, coupon discount, tax, and total calculations.
- `lib/coupons.js`: coupon normalization, validation, discount calculation, and listing.
- `lib/tax.js`: GST rate lookup and CGST/SGST split.
- `lib/ledger.js`: customer Khata balances, credit checks, order debits, and settlements.
- `lib/reports.js`: dashboard summary and invoice-to-ledger GST reconciliation.
- `lib/invoice.js`: invoice figure calculation and printable HTML rendering.
- `lib/dates.js`: date formatting, date-key normalization, and fiscal-year calculation.
- `config.js`: port, shop details, tax slabs, inventory defaults, and coupons.
- `public/index.html`, `public/js/app.js`, `public/css/style.css`: browser UI.

## Commands

- `npm start` — runs `node server.js`.
- `npm test` — currently prints `Error: no test specified` and exits with status 1; no test suite is configured by this script.

## Change rules

- Write characterization tests before changing behavior.
- Change only the module the ticket is about.
- Tests must never touch `data/db.json`.
- Add no dependencies.
