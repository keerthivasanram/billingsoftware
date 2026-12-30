# Billing software · Sales, stock and customer credit

The billing application helps cashiers record sales while keeping stock and customer balances consistent. Restaurant staff can also prepare kitchen tickets. A separate administration application manages client licenses.

## A customer buys on credit

1. The cashier finds a product, enters the quantity and selects the customer. The invoice action checks each tracked product against the quantity requested.
2. The sale records invoice details and updates stock in a database transaction. A credit sale increases the customer balance. Products configured for unlimited stock are exempt from the normal deduction.
3. When the customer pays later, the collection action records the payment and reduces the outstanding balance. The original sale and the later collection remain distinct events.

## A reconciliation example

Start with ten units and a zero customer balance. Sell two units at ₹100 each on credit with no taxes or discounts. Expected stock is eight and the expected balance is ₹200. A subsequent ₹75 collection should leave ₹125 outstanding and stock should remain eight.

## Suggested demo

Repeat the sale using a quantity above the remaining stock. Check that the action reports insufficient stock and that no extra invoice, balance change or stock deduction remains. Run this exercise only with fictional records.

## Scope and limitations

The billing Prisma schema targets PostgreSQL while its initial migration history specifies SQLite. Resolve that mismatch before deploying migrations. The independent admin portal uses its own SQLite database.

## Explore the implementation

- [Checkout and payment actions](billing-system/src/app/actions/billing.ts)
- [Sales data model](billing-system/prisma/schema.prisma)
- [License data model](admin-portal/prisma/schema.prisma)

[Return to the README](README.md)
