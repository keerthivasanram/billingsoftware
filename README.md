# Billing and Inventory

Point-of-sale software for shops and restaurants, with GST billing, stock, customer credit and kitchen orders. A separate admin portal manages clients and licences.

## The problem

Shops and restaurants need billing, stock and customer credit to stay consistent. The software supplier also needs to control licences.

## Features

- Creates GST invoices and handles products, categories, purchases, suppliers and expenses.
- Tracks customer credit (khata) and later payments.
- Supports restaurant tables, kitchen order tickets, a kitchen display and recipe ingredients.
- Manages shifts, staff attendance, salaries, reports and Tally export.
- Receives online orders through a webhook.
- Includes a separate admin portal for clients and licences.

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 with Server Actions, React 19, TypeScript |
| Interface | Tailwind CSS, Framer Motion, Recharts |
| Database | Prisma 5 with PostgreSQL (billing) and SQLite (admin portal) |
| Login | Signed session cookie (jose), bcrypt |

## How it works

One database transaction checks stock, finds or creates the customer, creates the order and invoice, adds any credit to the customer's balance, and reduces stock. If one step fails, nothing is saved. The billing app checks its licence key with the admin portal over an API.

## Run locally

You need Node.js 22 and an empty PostgreSQL database. The two applications run separately.

**Billing system**

Create `billing-system/.env`:

```
DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/billing_demo
DIRECT_URL=postgresql://USER:PASSWORD@localhost:5432/billing_demo
JWT_SECRET=<a long random value>
```

```sh
cd billing-system
npm ci
npx prisma db push
npm run dev
```

**Admin portal**, in a second terminal. Create `admin-portal/.env` with `DATABASE_URL="file:./portal-demo.db"`.

```sh
cd admin-portal
npm ci
npx prisma generate
npx prisma db push
npm run dev -- --port 3001
```

The billing app opens at `http://localhost:3000` and the portal at `http://localhost:3001`. A new database has no users or licences, so these must be created before you can use the protected pages.

## Settings

| Setting | Purpose |
|---|---|
| `DATABASE_URL`, `DIRECT_URL` | PostgreSQL connection |
| `JWT_SECRET` | Signs the login session |
| `ADMIN_PORTAL_URL`, `NEXT_PUBLIC_ADMIN_PORTAL_URL` | Address of the admin portal used for licence checks |

Never commit real keys or passwords.

## Folder structure

| Path | Contents |
|---|---|
| `billing-system/src/app/(protected)/` | Billing, stock, customer and report pages |
| `billing-system/src/app/actions/` | Server actions for billing, stock and licences |
| `billing-system/src/app/kds/` | Kitchen display |
| `billing-system/prisma/` | Database schema |
| `admin-portal/` | Client and licence management |

The `src` and `prisma` folders at the top level are an older copy. Use `billing-system`.

## Data model

Main models: `Product`, `Customer`, `Invoice`, `InvoiceItem`, `Payment`, `PurchaseInvoice`, `Supplier`, `Order`, `Table`, `Shift`, `Ingredient`, `RecipeItem`, `Employee`.

## Current limits

The app moved from SQLite to PostgreSQL, but the old migration history and the backup and restore feature still target SQLite. There are no automated tests yet.

## More information

- [PROJECT_REPORT.md](PROJECT_REPORT.md)
- [billing-system/README.md](billing-system/README.md)
- [admin-portal/README.md](admin-portal/README.md)
