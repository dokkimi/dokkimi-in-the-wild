## Duplicate wallet top-ups accepted with no idempotency protection

### What we observed

When the same wallet top-up request is sent twice in sequence with an identical payload, both succeed and create separate transactions. The wallet balance reflects both, effectively charging the customer twice.

We created a wallet with 10 granted credits, then sent `POST /api/v1/wallet_transactions` with `paid_credits: "100.0"` twice. Both returned 200 with different transaction IDs. The wallet balance showed 210 total credits (10 granted + 100 + 100 paid).

This contrasts with `POST /api/v1/events`, which has a `transaction_id` field for idempotency and correctly rejects duplicates with 422 `value_already_exist`. Wallet transactions have no equivalent idempotency mechanism.

### Impact

- Network retries or client-side double-submits on wallet top-ups create duplicate charges with no way to deduplicate after the fact, since there is no idempotency key to reject the second request
- Unlike event ingestion (which has built-in idempotency), wallet transactions silently accept every submission as a new charge
- The duplicate is indistinguishable from an intentional second top-up, making it difficult to detect and reverse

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

All requests use `Authorization: Bearer {api_key}`.

**Control — event idempotency works correctly:**

Lago's event ingestion endpoint rejects duplicate `transaction_id` values with 422 `value_already_exist`. This confirms that idempotency protection exists elsewhere in the system — wallet transactions are the gap.

**Bug — duplicate wallet top-ups:**

Create a wallet:

```
POST /api/v1/wallets
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "wallet": {
    "external_customer_id": "wl-bug-cust-001",
    "name": "Idempotency Test Wallet",
    "rate_amount": "1.0",
    "currency": "USD",
    "granted_credits": "10.0"
  }
}
```

Returns 200 with `wallet.lago_id`. Send the same top-up request twice:

```
POST /api/v1/wallet_transactions
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "wallet_transaction": {
    "wallet_id": "{wallet_id}",
    "paid_credits": "100.0"
  }
}
```

First request returns 200 with a transaction ID. Send the identical request again:

```
POST /api/v1/wallet_transactions
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "wallet_transaction": {
    "wallet_id": "{wallet_id}",
    "paid_credits": "100.0"
  }
}
```

Returns 200 with a different transaction ID. Fetch the wallet to verify:

```
GET /api/v1/wallets/{wallet_id}
Authorization: Bearer {api_key}
```

The `balance_cents` and `credits_balance` reflect both transactions. The wallet started with 10 granted credits, then received 100 + 100 paid credits, for a total of 210.

**Database verification:**

```sql
SELECT id, wallet_id, amount, credit_amount, status
FROM wallet_transactions
WHERE wallet_id = '{wallet_id}'
ORDER BY created_at;
```

Shows two separate transaction rows with identical amounts.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/lago](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/lago) — `dokkimi run` reproduces it from scratch.
