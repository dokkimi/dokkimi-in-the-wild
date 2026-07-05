## Concurrent refunds can exceed captured payment amount (TOCTOU race condition)

### What we observed

When two refund requests for the same payment are sent simultaneously, both can succeed even when their combined total exceeds the captured amount. The refund validation checks the sum of existing refunds before creating a new one, but two concurrent requests both read the same refund history and both pass validation independently.

**1. Both refunds succeed, total exceeds capture**

We created a $100 payment and sent two $60 refund requests simultaneously. Expected at least one to be rejected, since their combined total exceeds the captured amount. Both returned 200 with `status: "succeeded"`. We verified at the database level that the total refunded amount ($120) exceeds the $100 capture.

### Impact

- Merchants lose real money — both refunds are forwarded to the payment connector and processed independently, resulting in the merchant being debited more than the original payment
- The race is trivially exploitable by anyone with a valid payment ID and API key, since no rate limiting or locking prevents concurrent refund submissions
- The bug exists entirely within Hyperswitch's validation layer, before any connector is called, so it affects all configured connectors (Stripe, Adyen, Braintree, etc.)

### Steps to reproduce

**Environment:**

- Hyperswitch payment router (`docker.juspay.io/juspaydotin/hyperswitch-router:latest`)
- PostgreSQL 15 with Hyperswitch schema migrations applied
- Redis
- A payment connector configured in test mode (we used Stripe, but any connector works since the bug is pre-connector)

**Setup:**

Create a merchant account, API key, and configure a payment connector. These are standard Hyperswitch setup steps:

1. Create a merchant account via the admin API:

```
POST /accounts
Content-Type: application/json
api-key: {admin_api_key}

{
  "merchant_id": "race-test-merchant",
  "merchant_name": "Race Condition Test",
  "merchant_details": {
    "primary_contact_person": "Test",
    "primary_email": "test@example.com"
  }
}
```

Returns 200 with the merchant ID.

2. Create an API key for the merchant:

```
POST /api_keys/{merchant_id}
Content-Type: application/json
api-key: {admin_api_key}

{
  "name": "race-test-key",
  "expiration": "never"
}
```

Returns 200 with an `api_key` value. Use this key for all subsequent requests.

3. Configure a payment connector (Stripe shown, but any connector works):

```
POST /account/{merchant_id}/connectors
Content-Type: application/json
api-key: {api_key}

{
  "connector_type": "payment_processor",
  "connector_name": "stripe",
  "connector_account_details": {
    "auth_type": "HeaderKey",
    "api_key": "sk_test_..."
  },
  "test_mode": true,
  "payment_methods_enabled": [
    {
      "payment_method": "card",
      "payment_method_types": [
        {
          "payment_method_type": "credit",
          "card_networks": ["Visa"],
          "minimum_amount": 1,
          "maximum_amount": 68607706
        }
      ]
    }
  ]
}
```

**Control — single refund within limits:**

Create a $100.00 payment and confirm it:

```
POST /payments
Content-Type: application/json
api-key: {api_key}

{
  "amount": 10000,
  "currency": "USD",
  "confirm": true,
  "payment_method": "card",
  "payment_method_type": "credit",
  "payment_method_data": {
    "card": {
      "card_number": "4242424242424242",
      "card_exp_month": "12",
      "card_exp_year": "2030",
      "card_holder_name": "Test User",
      "card_cvc": "123"
    }
  }
}
```

Returns 200 with `status: "succeeded"`. Extract the `payment_id`.

Submit a single $60.00 refund:

```
POST /refunds
Content-Type: application/json
api-key: {api_key}

{
  "payment_id": "{payment_id}",
  "amount": 6000
}
```

Returns 200 with `status: "succeeded"`. This is correct — $60 is within the $100 captured amount.

A second $60.00 refund submitted sequentially after the first correctly returns 400 because $60 + $60 = $120 exceeds the $100 capture. The validation works for sequential requests.

**Bug — two refunds sent simultaneously:**

Repeat the setup with a fresh $100.00 payment. Then send two $60.00 refund requests at the same time (concurrent HTTP requests, not sequential):

Request A:
```
POST /refunds
Content-Type: application/json
api-key: {api_key}

{
  "payment_id": "{payment_id}",
  "amount": 6000
}
```

Request B (sent simultaneously):
```
POST /refunds
Content-Type: application/json
api-key: {api_key}

{
  "payment_id": "{payment_id}",
  "amount": 6000
}
```

Both return HTTP 200 with `status: "succeeded"`. Neither is rejected.

**Database verification:**

```sql
SELECT
  COALESCE(SUM(refund_amount), 0)::text AS total_refunded,
  COUNT(*)::text AS refund_count
FROM refund
WHERE payment_id = '{payment_id}'
  AND refund_status NOT IN ('failure', 'transaction_failure');
```

Result: `total_refunded = 12000`, `refund_count = 2`. The payment has been refunded $120.00 against a $100.00 capture.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/hyperswitch](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/hyperswitch) — `dokkimi run` reproduces it from scratch.
