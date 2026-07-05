## Connector HTTP errors (502/500) return misleading 200 OK with "processing" or "pending" status

### What we observed

When a payment connector returns an HTTP error (502 Bad Gateway from a CDN outage, or 500 Internal Server Error from the connector itself), Hyperswitch returns HTTP 200 to the merchant with a status that implies the operation is in progress. The actual error details are present in `error_code` and `error_message` fields, but the HTTP status code and primary status field both indicate success or progress. This affects both the payment and refund paths.

**1. Payment with connector 502 (CDN-style HTML error page)**

We sent a payment request that triggered a 502 Bad Gateway response from the connector, returning an HTML error page (`<html><body><h1>502 Bad Gateway</h1></body></html>`). Expected an HTTP error status (502 or 500) indicating the payment failed. Got HTTP 200 with `status: "processing"`. The error details were buried in `error_code: "502"` and `error_message` contained the raw HTML. No `connector_transaction_id` was returned, confirming the connector never processed the payment.

**2. Payment with connector 500 (JSON error response)**

We sent a payment request that triggered a 500 Internal Server Error with a valid JSON error body from the connector. Expected an HTTP error status indicating failure. Got HTTP 200 with `status: "processing"`. The `error_code` was `"500"` and `error_message` contained the serialized JSON error object.

**3. Refund with connector 502**

We submitted a refund for a previously succeeded payment, and the connector returned 502 Bad Gateway. Expected an HTTP error status. Got HTTP 200 with `status: "pending"`, `error_code: "502"`.

**4. Refund with connector 500**

We submitted a refund and the connector returned 500 Internal Server Error. Expected an HTTP error status. Got HTTP 200 with `status: "pending"`, `error_code: "500"`.

### Impact

- Any integration that checks the HTTP status code (the standard practice) will treat these as successful operations — the payment appears to be processing and the refund appears to be pending, when in reality neither was received by the connector
- Payments are left in a permanent "processing" state that never resolves, because no retry is triggered and the connector never received the request — these become zombie records requiring manual investigation
- Refunds marked "pending" tell the merchant the customer's money is on its way back, but the refund was never submitted to the connector — the customer never receives their refund unless someone notices
- A 502 from a CDN is unambiguous (the request never reached the connector's servers), yet it is treated the same as an ambiguous timeout where the connector might have partially processed the request

### Steps to reproduce

**Environment:**

- Hyperswitch payment router (`docker.juspay.io/juspaydotin/hyperswitch-router:latest`)
- PostgreSQL 15 with Hyperswitch schema migrations applied
- Redis
- A connector that returns HTTP 502 or 500 errors (we used DNS-level mocking to intercept `api.stripe.com` and return controlled error responses, but the bug is in how Hyperswitch handles the error, not the mock itself)

**Setup:**

Create a merchant account, API key, and configure a Stripe connector:

1. Create a merchant account via the admin API:

```
POST /accounts
Content-Type: application/json
api-key: {admin_api_key}

{
  "merchant_id": "connector-error-merchant",
  "merchant_name": "Connector Error Test",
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
  "name": "connector-error-key",
  "expiration": "never"
}
```

3. Configure the Stripe connector:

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

**Control — successful payment (connector returns 200):**

```
POST /payments
Content-Type: application/json
api-key: {api_key}

{
  "amount": 5000,
  "currency": "USD",
  "confirm": true,
  "description": "successful payment",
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

Returns HTTP 200 with `status: "succeeded"` and a valid `connector_transaction_id`. This confirms the setup works and the connector is reachable.

**Bug 1 — payment when connector returns 502 Bad Gateway (HTML):**

Arrange for the connector to return:
```
HTTP/1.1 502 Bad Gateway
Content-Type: text/html

<html><body><h1>502 Bad Gateway</h1></body></html>
```

Then send the same payment request:

```
POST /payments
Content-Type: application/json
api-key: {api_key}

{
  "amount": 5000,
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

Returns:
```
HTTP/1.1 200 OK

{
  "status": "processing",
  "error_code": "502",
  "error_message": "<html><body><h1>502 Bad Gateway</h1></body></html>",
  "connector_transaction_id": null
}
```

**Bug 2 — payment when connector returns 500 Internal Server Error (JSON):**

Arrange for the connector to return:
```
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{"error": {"code": "internal_error", "type": "api_error", "message": "Something went wrong on Stripe's end"}}
```

Send the same payment request. Returns:
```
HTTP/1.1 200 OK

{
  "status": "processing",
  "error_code": "500",
  "error_message": "{\"error\":{\"code\":\"internal_error\",\"type\":\"api_error\",\"message\":\"Something went wrong on Stripe's end\"}}",
  "connector_transaction_id": null
}
```

**Bug 3 — refund when connector returns 502:**

First, create and confirm a successful payment (as in the control case above). Extract the `payment_id`. Then arrange for the connector's refund endpoint to return 502 Bad Gateway, and submit a refund:

```
POST /refunds
Content-Type: application/json
api-key: {api_key}

{
  "payment_id": "{payment_id}",
  "amount": 777
}
```

Returns:
```
HTTP/1.1 200 OK

{
  "status": "pending",
  "error_code": "502"
}
```

**Bug 4 — refund when connector returns 500:**

Using the same succeeded payment, arrange for the connector's refund endpoint to return 500, and submit a refund:

```
POST /refunds
Content-Type: application/json
api-key: {api_key}

{
  "payment_id": "{payment_id}",
  "amount": 888
}
```

Returns:
```
HTTP/1.1 200 OK

{
  "status": "pending",
  "error_code": "500"
}
```

In all four cases, the HTTP response status is 200 and the primary status field (`status`) indicates the operation is in progress. The actual connector failure is only visible in the `error_code` and `error_message` fields.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/hyperswitch](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/hyperswitch) — `dokkimi run` reproduces it from scratch.
