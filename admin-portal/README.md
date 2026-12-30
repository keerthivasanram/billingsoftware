# Client and license administration

This Next.js application manages clients and their associated licenses. The [Prisma schema](prisma/schema.prisma) links each client to a collection of licenses. The portal uses its own SQLite database, separate from the billing application's PostgreSQL database.

## Run locally

Use Node.js 22 and npm. In this directory, create a local `.env` with a fresh database filename.

```dotenv
DATABASE_URL="file:./portal-demo.db"
```

```sh
npm ci
npx prisma generate
npx prisma db push
npm run dev -- --port 3001
```

Open [localhost:3001](http://localhost:3001). This leaves port 3000 available for the billing application. Use fictional clients for testing and keep the generated database out of version control.

## Checks

Run `npm run lint` and `npm run build` from this directory. To trace the other side of license handling, see the [billing application's license actions](../billing-system/src/app/actions/license.ts).

[Back to the project overview](../README.md)
