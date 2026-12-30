# Billing and inventory management

**[Project report · Billing software · Sales, stock and customer credit](PROJECT_REPORT.md)**

A point-of-sale application for product lookup, invoicing, customer credit and stock management. Restaurant workflows include table orders and kitchen order tickets (KOT). A separate admin portal manages clients and licenses.

## Where to start

| Application | Responsibility | Database |
| --- | --- | --- |
| [Billing system](billing-system/README.md) | Checkout, purchases, expenses, shifts and reports | PostgreSQL |
| [Admin portal](admin-portal/README.md) | Clients and licenses | SQLite |

Both applications use Next.js, TypeScript and Prisma. Run npm commands inside the relevant application directory. The top-level source tree has no package manifest.

## Trace a sale

1. Start at the [billing screen](billing-system/src/app/%28protected%29/billing/) and follow product selection into `searchProductsForBilling`.
2. Inspect `createInvoice` in [billing actions](billing-system/src/app/actions/billing.ts) to see how the server groups writes in a Prisma transaction.
3. Compare [Invoice, InvoiceItem and Payment](billing-system/prisma/schema.prisma) to see how the sale, individual products and payments are represented.
4. Follow `collectKhataPayment` in the same actions file for a later payment against customer credit.

## Local development

Follow the linked setup guides above. Use fresh databases, generated secrets and fictional customer data. The billing schema currently targets PostgreSQL while its existing migration history targets SQLite. The billing guide describes a disposable development setup that avoids applying the incompatible migration.
