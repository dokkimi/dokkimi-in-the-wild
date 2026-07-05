## Financial and precision fields accept values with no upper/lower bounds (trillion-dollar plans, 99999999% tax, unbounded strings)

### What we observed

Across plans, taxes, coupons, wallets, billable metrics, events, and metadata, Lago accepts values that fit in the database column but have no real-world meaning. There are no upper bounds on financial amounts, no ceiling on tax or coupon percentages, no length limits on string fields, no precision constraints on decimal rates, and no range validation on timestamps. These values persist and flow into billing calculations, webhook payloads, and PDF invoice generation.

**1. No upper bound on tax rates**

We sent `POST /api/v1/taxes` with `rate: "99999999.0"`. Expected rejection or at least a sanity-check upper bound. Got 200 — the tax was created. We then assigned this tax to a customer, created a $100 one-off invoice, and verified end-to-end: the invoice was computed with `taxes_amount_cents: 9,999,999,900` (approximately $100 million in taxes on a $100 fee). The webhook delivered to our mock receiver carried the same computed amount. Also tested `rate: "250.0"` — accepted without error.

**2. 150% coupon percentage accepted**

We sent `POST /api/v1/coupons` with `percentage_rate: "150.0"`. Expected a cap at 100% or a validation error. Got 200 — the coupon was created. When applied, a 150% discount would result in a negative invoice balance (the customer receives credit rather than being charged).

**3. No upper bound on plan, add-on, and wallet amounts**

We sent `POST /api/v1/plans` with `amount_cents: 99999999999999` (approximately $1 trillion). Got 200. We did the same with `POST /api/v1/add_ons` and `POST /api/v1/wallets` with `granted_credits: "99999999999999.0"`. All accepted. While these values fit in bigint columns, downstream arithmetic (tax calculation, proration, multi-currency conversion) may overflow, and invoice PDF generation will produce nonsensical documents.

**4. Negative, zero, and far-future event timestamps accepted**

We sent `POST /api/v1/events` with `timestamp: -1` (December 31, 1969), `timestamp: 0` (January 1, 1970), and `timestamp: 32503680000` (January 1, 3000). All returned 200. Events with timestamps before the subscription's start date will never aggregate into any billing period. Events with timestamps centuries in the future will sit dormant indefinitely.

**5. No string length limits on customer fields**

We sent `POST /api/v1/customers` with a `name` field containing 10,000 characters. Got 200 — stored in full. We also tested a 250+ character email address — also accepted. These oversized values could cause rendering failures in the Lago dashboard, PDF invoice generation issues (via the Gotenberg service), and excessive payload sizes in webhook delivery.

**6. Billable metric rounding precision unbounded**

We sent `POST /api/v1/billable_metrics` with `rounding_precision: -5` and separately with `rounding_precision: 999999`. Both returned 200. A negative rounding precision could cause unexpected behavior in decimal rounding during aggregation. A precision of 999,999 could cause performance issues or memory allocation problems during BigDecimal arithmetic on usage data.

**7. Invoice metadata values have no length limit**

We created an invoice and sent `PUT /api/v1/invoices/{id}` with a metadata value of 1,000+ characters. Got 200 — stored in full. Metadata is returned in API responses, included in webhook payloads, and potentially rendered in PDF invoices. No length constraint exists at the model level.

**8. Sub-penny precision tax rates accepted**

We sent `POST /api/v1/taxes` with `rate: "0.001"`. Got 200 — the tax was created with a rate of 0.001%. Real-world tax rates are defined to at most 2-3 decimal places. Extremely precise rates could cause rounding inconsistencies when multiplied across many line items, especially given that the rate is stored as a floating-point value.

### Impact

- A 99,999,999% tax rate on a $50 charge computes approximately $50 billion in taxes — this value is delivered via webhooks and would be sent to payment providers if a payment integration is configured
- Trillion-dollar plan amounts multiplied by tax rates or prorated across partial billing periods could overflow numeric types in downstream systems (payment gateways, accounting integrations, ERP exports)
- 10,000-character customer names will break PDF invoice rendering (Gotenberg has practical layout limits) and inflate webhook payloads far beyond what receiving systems expect
- Events with timestamps in the year 3000 or 1969 will never aggregate into a billing period but will consume storage and slow down event queries indefinitely
- Unbounded rounding precision on billable metrics could cause performance degradation during usage aggregation when BigDecimal operations run at precision 999,999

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
3. A billable metric created via `POST /api/v1/billable_metrics` (for events)
4. A plan with a charge linked to the metric, and a subscription for the customer (for event ingestion)
5. An add-on created via `POST /api/v1/add_ons` (for one-off invoices)

All requests use `Authorization: Bearer {api_key}`.

**Control — valid tax rate:**

```
POST /api/v1/taxes
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "tax": {
    "name": "Standard VAT",
    "code": "standard-vat",
    "rate": "20.0"
  }
}
```

Returns 200. Confirms the endpoint is functional with a reasonable rate.

**Control — wallet with valid amount:**

```
POST /api/v1/wallets
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "wallet": {
    "external_customer_id": "cust-001",
    "name": "Normal Wallet",
    "rate_amount": "1.0",
    "currency": "USD",
    "granted_credits": "100.0"
  }
}
```

Returns 200. Reasonable amount accepted.

**Bug 1 — absurd tax rate:**

```
POST /api/v1/taxes
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "tax": {
    "name": "Absurd Tax",
    "code": "absurd-tax",
    "rate": "99999999.0"
  }
}
```

Returns 200. Also test 250%:

```
POST /api/v1/taxes
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "tax": {
    "name": "Extreme Tax",
    "code": "extreme-tax",
    "rate": "250.0"
  }
}
```

Returns 200.

To verify downstream computation, assign the 99,999,999% tax to a customer and create a one-off invoice:

```
POST /api/v1/customers
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "customer": {
    "external_id": "tax-test-cust",
    "name": "Tax Test Customer",
    "email": "tax@test.com",
    "currency": "USD",
    "tax_codes": ["absurd-tax"]
  }
}
```

```
POST /api/v1/invoices
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "invoice": {
    "external_customer_id": "tax-test-cust",
    "currency": "USD",
    "fees": [
      {
        "add_on_code": "test-addon",
        "units": "1"
      }
    ]
  }
}
```

The response includes `taxes_amount_cents: 9999999900` (on a $100 add-on).

**Bug 2 — 150% coupon:**

```
POST /api/v1/coupons
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "coupon": {
    "name": "150% Coupon",
    "code": "over-100-coupon",
    "coupon_type": "percentage",
    "percentage_rate": "150.0",
    "frequency": "once",
    "expiration": "no_expiration",
    "reusable": true
  }
}
```

Returns 200. The coupon is created with `percentage_rate: 150`.

**Bug 3 — trillion-dollar plan:**

```
POST /api/v1/plans
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "plan": {
    "name": "Trillion Dollar Plan",
    "code": "trillion-plan",
    "interval": "monthly",
    "amount_cents": 99999999999999,
    "amount_currency": "USD",
    "pay_in_advance": false
  }
}
```

Returns 200.

Trillion-dollar add-on:

```
POST /api/v1/add_ons
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "add_on": {
    "name": "Huge Add-on",
    "code": "huge-addon",
    "amount_cents": 99999999999999,
    "amount_currency": "USD"
  }
}
```

Returns 200.

Trillion-credit wallet:

```
POST /api/v1/wallets
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "wallet": {
    "external_customer_id": "cust-001",
    "name": "Huge Wallet",
    "rate_amount": "1.0",
    "currency": "USD",
    "granted_credits": "99999999999999.0"
  }
}
```

Returns 200.

**Bug 4 — invalid event timestamps:**

Requires an active subscription with a billable metric. Send events:

```
POST /api/v1/events
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "event": {
    "transaction_id": "evt-neg-ts-001",
    "external_subscription_id": "sub-001",
    "code": "api_calls",
    "timestamp": -1
  }
}
```

Returns 200. Timestamp maps to December 31, 1969.

```
POST /api/v1/events
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "event": {
    "transaction_id": "evt-future-ts-001",
    "external_subscription_id": "sub-001",
    "code": "api_calls",
    "timestamp": 32503680000
  }
}
```

Returns 200. Timestamp maps to January 1, 3000.

**Bug 5 — oversized customer name:**

```
POST /api/v1/customers
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "customer": {
    "external_id": "longname-cust-001",
    "name": "AAAAAAAAAA... [10,000 'A' characters total]",
    "email": "long@test.com",
    "currency": "USD"
  }
}
```

Returns 200. The 10,000-character name is stored in full.

Oversized email:

```
POST /api/v1/customers
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "customer": {
    "external_id": "longemail-cust-001",
    "name": "Long Email Customer",
    "email": "aaa...aaa@test.com [250+ characters total]",
    "currency": "USD"
  }
}
```

Returns 200.

**Bug 6 — billable metric rounding precision:**

```
POST /api/v1/billable_metrics
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "billable_metric": {
    "name": "Negative Precision Metric",
    "code": "neg-precision-metric",
    "aggregation_type": "sum_agg",
    "field_name": "amount",
    "rounding_precision": -5
  }
}
```

Returns 200.

```
POST /api/v1/billable_metrics
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "billable_metric": {
    "name": "Huge Precision Metric",
    "code": "huge-precision-metric",
    "aggregation_type": "sum_agg",
    "field_name": "amount",
    "rounding_precision": 999999
  }
}
```

Returns 200.

**Bug 7 — invoice metadata with no length limit:**

Create an invoice, then add oversized metadata:

```
PUT /api/v1/invoices/{invoice_id}
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "invoice": {
    "metadata": [
      {
        "key": "oversized",
        "value": "BBBBBBBB... [1,000+ 'B' characters total]"
      }
    ]
  }
}
```

Returns 200. The full value is stored and returned in subsequent GET requests.

**Bug 8 — sub-penny tax precision:**

```
POST /api/v1/taxes
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "tax": {
    "name": "Sub-penny Tax",
    "code": "sub-penny-tax",
    "rate": "0.001"
  }
}
```

Returns 200. The tax is created with `rate: 0.001`.

**Database verification:**

```sql
SELECT code, rate FROM taxes WHERE code IN ('absurd-tax', 'extreme-tax', 'sub-penny-tax');
```

Shows rates of `99999999.0`, `250.0`, and `0.001`.

```sql
SELECT code, amount_cents FROM plans WHERE code = 'trillion-plan';
```

Shows `amount_cents: 99999999999999`.

```sql
SELECT code, rounding_precision FROM billable_metrics
WHERE code IN ('neg-precision-metric', 'huge-precision-metric');
```

Shows `rounding_precision: -5` and `rounding_precision: 999999`.

```sql
SELECT external_id, length(name) as name_length FROM customers WHERE external_id = 'longname-cust-001';
```

Shows `name_length: 10000`.

```sql
SELECT i.lago_id, i.taxes_amount_cents
FROM invoices i
JOIN customers c ON c.id = i.customer_id
WHERE c.external_id = 'tax-test-cust';
```

Shows `taxes_amount_cents: 9999999900` — the billing pipeline computed and stored $100 million in taxes on a $100 charge.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/lago](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/lago) — `dokkimi run` reproduces it from scratch.
