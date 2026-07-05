## Stripe-compatible API silently defaults mandate amount to 0 when field is omitted

### What we observed

When creating a payment through the Stripe compatibility endpoint (`/vs/v1/payment_intents`) with `mandate_data` that includes customer acceptance and mandate type but no explicit amount, Hyperswitch returns HTTP 200 and creates a mandate with `amount: 0` instead of returning a validation error.

**1. Missing mandate amount silently becomes $0.00**

We created a payment for $65.40 (amount: 6540) via the Stripe-compatible form-encoded endpoint, including `mandate_data[mandate_type]=single_use` and `mandate_data[customer_acceptance][type]=online` but no mandate amount field. Expected HTTP 400 because the mandate amount is a required financial field for single-use mandates. Got HTTP 200 — the payment was created successfully and the response showed `mandate_data.mandate_type.single_use.amount: 0`. The mandate was created with a $0.00 amount despite the payment itself being for $65.40.

### Impact

- A $0 mandate amount is silently persisted as valid financial data — the merchant receives no warning that a critical field defaulted to zero
- Merchants migrating from Stripe's API (which requires explicit mandate amounts) may omit the field expecting a validation error, and instead get a mandate that may block or misauthorize future recurring charges
- Downstream connectors interpret a $0 mandate differently — some may reject future charges entirely, others may allow unbounded charges, creating unpredictable behavior across different payment processors

### Steps to reproduce

**Environment:**

- Hyperswitch payment router (`docker.juspay.io/juspaydotin/hyperswitch-router:latest`)
- PostgreSQL 15 with Hyperswitch schema migrations applied
- Redis
- A Stripe connector configured in test mode (this bug is specific to the Stripe compatibility API layer)

**Setup:**

Create a merchant account, API key, configure a Stripe connector, and create a customer. The Stripe compatibility endpoint requires a customer ID for mandate creation.

1. Create a merchant account via the admin API:

```
POST /accounts
Content-Type: application/json
api-key: {admin_api_key}

{
  "merchant_id": "mandate-bug-merchant",
  "merchant_name": "Mandate Bug Test",
  "merchant_details": {
    "primary_contact_person": "Test",
    "primary_email": "test@example.com"
  }
}
```

2. Create an API key for the merchant:

```
POST /api_keys/{merchant_id}
Content-Type: application/json
api-key: {admin_api_key}

{
  "name": "mandate-bug-key",
  "expiration": "never"
}
```

3. Configure the Stripe connector with recurring payments enabled:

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
          "maximum_amount": 68607706,
          "recurring_enabled": true,
          "installment_payment_enabled": true
        }
      ]
    }
  ]
}
```

4. Create a customer:

```
POST /customers
Content-Type: application/json
api-key: {api_key}

{
  "email": "mandate-test@example.com",
  "name": "Mandate Bug Test Customer"
}
```

Extract the `customer_id` from the response.

**Control — payment without mandate data:**

```
POST /vs/v1/payment_intents
Content-Type: application/x-www-form-urlencoded
api-key: {api_key}

amount=6540&currency=usd&confirm=true&capture_method=automatic&customer={customer_id}&payment_method=card&payment_method_data[type]=card&payment_method_data[card][number]=4242424242424242&payment_method_data[card][exp_month]=10&payment_method_data[card][exp_year]=2028&payment_method_data[card][cvc]=123
```

Returns 200 with the payment created. This confirms the endpoint and connector are working correctly.

**Bug — mandate data without amount field:**

```
POST /vs/v1/payment_intents
Content-Type: application/x-www-form-urlencoded
api-key: {api_key}

amount=6540&currency=usd&confirm=true&capture_method=automatic&customer={customer_id}&payment_method=card&payment_method_data[type]=card&payment_method_data[card][number]=4242424242424242&payment_method_data[card][exp_month]=10&payment_method_data[card][exp_year]=2028&payment_method_data[card][cvc]=123&setup_future_usage=off_session&mandate_data[customer_acceptance][type]=online&mandate_data[customer_acceptance][online][ip_address]=127.0.0.1&mandate_data[customer_acceptance][online][user_agent]=test-agent&mandate_data[mandate_type]=single_use
```

Returns HTTP 200. The response body includes:

```
amount: 6540                                     (payment amount — correct)
mandate_data.mandate_type.single_use.amount: 0   (mandate amount — silently defaulted to 0)
```

The mandate amount should be a required field when `mandate_type=single_use` is specified. Instead of rejecting the request, the API creates a $0.00 mandate.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/hyperswitch](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/hyperswitch) — `dokkimi run` reproduces it from scratch.
