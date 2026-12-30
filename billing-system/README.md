# Billing system

The cashier application handles sales, customer balances and kitchen orders. [Server actions](src/app/actions/) separate checkout, products, purchases, invoicing and shifts.

## Local setup

Use Node.js 22, npm and an empty, disposable PostgreSQL database. From this directory, create a local `.env` with the following keys. Replace all placeholders before starting.

```dotenv
DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/billing_demo
DIRECT_URL=postgresql://USER:PASSWORD@localhost:5432/billing_demo
JWT_SECRET=REPLACE_WITH_A_FRESH_RANDOM_SECRET
```

```sh
npm ci
npx prisma validate
npx prisma db push
npm run dev
```

Open the address printed by Next.js. Schema creation does not provision a user or license. Access to protected screens depends on the application's login and licensing configuration.

**Database limitation.** The [schema](prisma/schema.prisma) uses PostgreSQL and the [migration lock](prisma/migrations/migration_lock.toml) specifies SQLite. Use the commands above only for a new local database. Reconcile migration history before deploying to an existing database.

## Review and checks

- [Billing actions](src/app/actions/billing.ts) contain invoice creation, credit payments and kitchen ticket handling.
- [License actions](src/app/actions/license.ts) define how the application handles activation.
- Run `npm run lint` for ESLint and `npm run build` to generate the Prisma client and compile Next.js.

[Back to the project overview](../README.md)
