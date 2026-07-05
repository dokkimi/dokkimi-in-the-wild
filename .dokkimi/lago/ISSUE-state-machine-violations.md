## Voided invoices and terminated wallets remain mutable after terminal state transitions

### What we observed

Several resources in Lago can be modified after reaching a terminal state (voided or terminated) that should make them immutable. The API accepts mutations that change payment status, add metadata, and update fields on resources that are supposed to be frozen.

**1. Payment status changeable on voided invoices**

We voided a one-off invoice, then updated its payment status to `succeeded` via the update endpoint. Expected a 405 or 422 (consistent with how voided invoices already reject void-again and retry-payment requests). Got 200. The same works with `payment_status: "failed"`.

Setting a voided invoice's payment status to `succeeded` triggers webhook delivery (`invoice.payment_status_updated`) and downstream payment processing jobs on an invoice that was supposed to be cancelled.

**2. Terminated wallets can be updated**

We terminated a wallet, then updated its name via the update endpoint. Expected a 404 or 422. Got 200. The same works for `priority` and `expiration_at`.

This is inconsistent with how terminated wallets handle balance changes: topping up a terminated wallet with `paid_credits` or `granted_credits` correctly returns 422. But name, priority, and expiration date remain fully mutable after termination.

**3. Metadata writable on voided invoices**

We added metadata to a voided invoice via the update endpoint. Expected rejection. Got 200. There is no state check on metadata updates for any invoice status.

### Impact

- A voided invoice marked as `succeeded` triggers webhook delivery and payment processing jobs, potentially causing reconciliation errors with payment providers and double-counting in financial reports
- Terminated wallets that remain mutable can have their priority and expiration silently changed, creating confusion in wallet selection logic for customers with multiple wallets
- Metadata added to voided invoices modifies the audit trail of a cancelled document, which may violate compliance requirements for immutable financial records

### Steps to reproduce

**Environment:**

- Lago API (`getlago/api:v1.48.1`)
- PostgreSQL 15 with pg_partman (`getlago/postgres-partman:15.0-alpine`)
- Redis
- Env vars: `LAGO_DISABLE_SEGMENT=true`, `LAGO_DISABLE_WALLET_REFRESH=true`

**Database setup:**

The Lago API entrypoint runs migrations and seeds the database. The test requires:

1. An organization with a valid API key (created on boot via `LAGO_CREATE_ORG=true`)
2. A customer created via `POST /api/v1/customers` with `external_id`, `name`, `email`, and `currency: USD`
3. An add-on created via `POST /api/v1/add_ons` (needed for one-off invoices)

All requests use `Authorization: Bearer {api_key}`.

**Control — valid voided invoice behavior:**

Create a one-off invoice, void it, then confirm the void-again and retry-payment paths are correctly blocked:

```
POST /api/v1/invoices
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "invoice": {
    "external_customer_id": "inv-bug-cust-001",
    "currency": "USD",
    "fees": [
      {
        "add_on_code": "inv-bug-addon",
        "units": "1"
      }
    ]
  }
}
```

Returns 200 with `invoice.lago_id`. Void it:

```
POST /api/v1/invoices/{invoice_id}/void
Authorization: Bearer {api_key}
Content-Type: application/json
```

Returns 200. Confirm the void is enforced:

```
POST /api/v1/invoices/{invoice_id}/void
Authorization: Bearer {api_key}
Content-Type: application/json
```

Returns 405 — correctly rejects double-void.

```
POST /api/v1/invoices/{invoice_id}/retry_payment
Authorization: Bearer {api_key}
Content-Type: application/json
```

Returns 405 — correctly rejects retry on voided invoice.

**Bug 1 — payment status updated on voided invoice:**

Using the same voided invoice from above:

```
PUT /api/v1/invoices/{invoice_id}
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "invoice": {
    "payment_status": "succeeded"
  }
}
```

Returns 200. The invoice is now voided with `payment_status: succeeded`.

```
PUT /api/v1/invoices/{invoice_id}
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "invoice": {
    "payment_status": "failed"
  }
}
```

Returns 200. The payment status changes again.

**Bug 2 — terminated wallet updated:**

Create a wallet and terminate it:

```
POST /api/v1/wallets
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "wallet": {
    "external_customer_id": "wl-bug-cust-001",
    "name": "Lifecycle Test Wallet",
    "rate_amount": "1.0",
    "currency": "USD",
    "granted_credits": "100.0"
  }
}
```

Returns 200 with `wallet.lago_id`. Terminate it:

```
DELETE /api/v1/wallets/{wallet_id}
Authorization: Bearer {api_key}
```

Returns 200. Now update the terminated wallet:

```
PUT /api/v1/wallets/{wallet_id}
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "wallet": {
    "name": "Zombie Wallet Name"
  }
}
```

Returns 200 — name updated on a terminated wallet.

```
PUT /api/v1/wallets/{wallet_id}
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "wallet": {
    "priority": 1
  }
}
```

Returns 200 — priority updated on a terminated wallet.

```
PUT /api/v1/wallets/{wallet_id}
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "wallet": {
    "expiration_at": "2099-12-31T00:00:00Z"
  }
}
```

Returns 200 — expiration date updated on a terminated wallet.

**Control — terminated wallet balance is correctly protected:**

```
POST /api/v1/wallet_transactions
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "wallet_transaction": {
    "wallet_id": "{wallet_id}",
    "paid_credits": "50.0"
  }
}
```

Returns 422 — correctly rejects top-up on terminated wallet.

**Bug 3 — metadata added to voided invoice:**

Using the same voided invoice from Bug 1:

```
PUT /api/v1/invoices/{invoice_id}
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "invoice": {
    "metadata": [
      {
        "key": "ghost-key",
        "value": "ghost-value"
      }
    ]
  }
}
```

Returns 200 — metadata added to a voided invoice.

**Database verification:**

```sql
SELECT id, status, payment_status
FROM invoices
WHERE id = '{invoice_id}';
```

Shows `status: voided, payment_status: succeeded` (or `failed`, depending on which update ran last).

```sql
SELECT id, name, status, recurring_transaction_rules
FROM wallets
WHERE id = '{wallet_id}';
```

Shows `status: terminated` with `name: Zombie Wallet Name`.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/lago](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/lago) — `dokkimi run` reproduces it from scratch.
