# ShopLedger

ShopLedger is a small Node.js and Express application for shop billing and order tracking. Its browser interface combines a point-of-sale order form with order history, customer Khata accounts, inventory visibility, and GST reconciliation.

## Features

- Browse products and view prices, HSN/GST slabs, and sellable stock.
- Create cash, UPI, or Khata orders with coupon discounts and GST calculations.
- View and cancel orders, and open printable HTML invoices.
- Track registered customers' credit balances and record settlements.
- Review inventory summaries and compare stored order totals with invoice calculations.

## Stack and layout

- Node.js with CommonJS modules.
- Express 4 serves the API and static browser UI.
- The UI uses HTML, CSS, and browser JavaScript.
- Application records are persisted in `data/db.json` through `lib/store.js`.

```text
server.js             Express app and route mounting
config.js             Port, shop details, tax slabs, inventory defaults, coupons
routes/               products, orders, customers, and reports endpoints
lib/                  storage, orders, inventory, pricing, coupons, tax,
                      customer ledger, reports, invoices, and date helpers
public/               browser UI
data/db.json          products, customers, orders, settlements, audit log
```

## Requirements

- Node.js and npm

## Run locally

Install the dependencies declared in `package.json`, then start the app:

```sh
npm install
npm start
```

The server listens on port `3000` by default. Set the `PORT` environment variable to use another port. Open [http://localhost:3000](http://localhost:3000) in a browser.

## API overview

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/products` | List products; supports category and search filters. |
| `GET` | `/api/coupons` | List active coupons. |
| `GET` | `/api/orders` | List orders with status, search, and date filters. |
| `GET` | `/api/orders/:id` | Fetch one order. |
| `POST` | `/api/orders` | Place an order. |
| `POST` | `/api/orders/:id/cancel` | Cancel an order. |
| `GET` | `/api/customers` | List customers and recent settlements. |
| `POST` | `/api/customers/:id/settle` | Record a Khata settlement. |
| `GET` | `/api/reports/dashboard` | Get dashboard figures and recent audit entries. |
| `GET` | `/api/reports/gst-reconciliation` | Compare order-ledger and invoice calculations. |
| `POST` | `/api/pricing/preview` | Preview order pricing and coupon status. |
| `GET` | `/api/admin/export` | Export the stored data when supplied the configured key. |
| `GET` | `/orders/:id/invoice` | Render a printable HTML invoice. |

## Tests

The current `package.json` test script is a placeholder: `npm test` prints `Error: no test specified` and exits with status 1. No test suite is configured by that script.
