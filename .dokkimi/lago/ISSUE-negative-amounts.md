## Plans and taxes accept negative amounts while coupons and add-ons correctly reject them

### What we observed

Lago's numericality validation is applied inconsistently across entity types. Coupons reject negative `amount_cents` with 422 (`value_is_out_of_range`), and add-ons do the same. But plans and taxes have no equivalent check — negative values are stored and flow into billing calculations. The coupon application override path also bypasses the validation that exists on coupon creation.

**1. Plans accept negative amounts**

We sent `POST /api/v1/plans` with `amount_cents: -100`. Expected 422 (consistent with how coupons and add-ons handle negative amounts). Got 200 — the plan was created with `amount_cents: -100`. We then subscribed a customer to the plan and verified at the database level that the subscription references a plan with a negative amount that would be used in invoice generation.

**2. Taxes accept negative rates**

We sent `POST /api/v1/taxes` with `rate: "-10.0"`. Expected 422 (the documentation's regex pattern `^[0-9]+.?[0-9]*$` implies non-negative values). Got 200 — the tax was created with rate `-10`. A negative tax rate would subtract from invoice totals instead of adding to them. A rate of `-100` would zero out every invoice. Lago has a dedicated credit notes system for refunds and adjustments, making negative tax rates unnecessary.

**3. Coupon application override bypasses validation**

We created a valid 20% percentage coupon, then applied it to a customer with `percentage_rate: "-50.0"` as an override at application time. Expected 422. Got 200 — the applied coupon has a -50% rate, which would increase the invoice total (surcharge instead of discount). We also tested `percentage_rate: "200.0"` as an override — also accepted — which would make the invoice total negative.

The coupon itself validates `amount_cents` with `numericality: {greater_than: 0}` at creation, but the override at application time has no validation at all on the percentage rate.

**4. Plans accept negative trial periods**

We sent `POST /api/v1/plans` with `trial_period: -30`. Expected 422. Got 200 — the plan was created with `trial_period: -30`. The value persists in the database and is used in billing period calculations. A negative trial period has no real-world meaning and could cause undefined behavior when computing subscription start dates.

**5. Coupon percentage rate can be negative at creation**

We sent `POST /api/v1/coupons` with `coupon_type: "percentage"` and `percentage_rate: "-25.0"`. Expected 422 (the documentation regex implies non-negative values). Got 200 — the coupon was created. This is distinct from Bug 3 above: here the coupon itself is created with an invalid rate, not just overridden at application time. A -25% coupon would surcharge the customer instead of discounting them.

Note: `amount_cents` on the same coupon model correctly rejects negatives. Only `percentage_rate` is missing the numericality check.

**6. Plans accept negative minimum commitment amounts**

We sent `POST /api/v1/plans` with `minimum_commitment: {amount_cents: -1000}`. Expected 422. Got 200 — the plan was created with a negative minimum commitment. A minimum commitment is supposed to set a billing floor — the customer is charged at least this amount regardless of usage. A negative floor inverts the logic and could result in credits being issued.

### Impact

- A plan with `amount_cents: -100` generates invoices that credit the customer instead of charging them — the billing pipeline uses this value directly with no downstream safety check
- A -10% tax rate reduces invoice totals; a -100% rate zeros them out entirely, bypassing Lago's credit notes system which exists for legitimate refund workflows
- A -50% coupon override surcharges the customer on every invoice the coupon applies to, with no indication in the UI or API that the "discount" is actually a price increase
- A negative trial period stored in the database is used directly in billing period date arithmetic, potentially generating invoices with nonsensical billing windows
- A negative minimum commitment could trigger the commitment logic in reverse, issuing credits when usage is below the (negative) threshold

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

**Control — negative coupon amount correctly rejected:**

```
POST /api/v1/coupons
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "coupon": {
    "name": "Negative Amount Coupon",
    "code": "neg-amount-coupon",
    "coupon_type": "fixed_amount",
    "amount_cents": -500,
    "amount_currency": "USD",
    "frequency": "once",
    "expiration": "no_expiration",
    "reusable": true
  }
}
```

Returns 422 with `value_is_out_of_range`. This confirms that negative amount validation exists and works for coupons.

**Control — negative add-on amount correctly rejected:**

```
POST /api/v1/add_ons
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "add_on": {
    "name": "Negative Add-on",
    "code": "neg-addon",
    "amount_cents": -100,
    "amount_currency": "USD"
  }
}
```

Returns 422 with `value_is_out_of_range`. Same validation exists for add-ons.

**Bug 1 — negative plan amount:**

```
POST /api/v1/plans
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "plan": {
    "name": "Negative Plan",
    "code": "neg-plan-001",
    "interval": "monthly",
    "amount_cents": -100,
    "amount_currency": "USD",
    "pay_in_advance": false
  }
}
```

Returns 200. The plan is created with `amount_cents: -100`.

**Bug 2 — negative tax rate:**

```
POST /api/v1/taxes
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "tax": {
    "name": "Negative Tax",
    "code": "negative-tax",
    "rate": "-10.0"
  }
}
```

Returns 200. The tax is created with `rate: -10`.

**Bug 3 — coupon override bypasses validation:**

First, create a valid percentage coupon:

```
POST /api/v1/coupons
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "coupon": {
    "name": "Override Test Coupon",
    "code": "override-pct-coupon",
    "coupon_type": "percentage",
    "percentage_rate": "20.0",
    "frequency": "once",
    "expiration": "no_expiration",
    "reusable": true
  }
}
```

Returns 200. Now apply it with a negative override:

```
POST /api/v1/applied_coupons
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "applied_coupon": {
    "external_customer_id": "coupon-cust-001",
    "coupon_code": "override-pct-coupon",
    "percentage_rate": "-50.0"
  }
}
```

Returns 200. The applied coupon has `percentage_rate: -50` — a surcharge instead of a discount.

Apply to another customer (or the same, if the coupon is reusable) with a 200% override:

```
POST /api/v1/applied_coupons
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "applied_coupon": {
    "external_customer_id": "coupon-cust-001",
    "coupon_code": "override-pct-coupon",
    "percentage_rate": "200.0"
  }
}
```

Returns 200. A 200% discount would make the invoice total negative.

**Bug 4 — negative trial period:**

```
POST /api/v1/plans
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "plan": {
    "name": "Negative Trial Plan",
    "code": "neg-trial-plan",
    "interval": "monthly",
    "amount_cents": 5000,
    "amount_currency": "USD",
    "pay_in_advance": false,
    "trial_period": -30
  }
}
```

Returns 200. The plan is created with `trial_period: -30`.

**Bug 5 — negative coupon percentage at creation:**

```
POST /api/v1/coupons
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "coupon": {
    "name": "Negative Pct Coupon",
    "code": "neg-pct-coupon",
    "coupon_type": "percentage",
    "percentage_rate": "-25.0",
    "frequency": "once",
    "expiration": "no_expiration",
    "reusable": true
  }
}
```

Returns 200. The coupon is created with `percentage_rate: -25`.

**Bug 6 — negative minimum commitment:**

```
POST /api/v1/plans
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "plan": {
    "name": "Neg Commitment Plan",
    "code": "neg-commit-plan",
    "interval": "monthly",
    "amount_cents": 5000,
    "amount_currency": "USD",
    "pay_in_advance": false,
    "minimum_commitment": {
      "amount_cents": -1000,
      "invoice_display_name": "Negative Minimum"
    }
  }
}
```

Returns 200. The plan is created with a negative minimum commitment.

**Database verification:**

```sql
SELECT code, amount_cents, trial_period
FROM plans
WHERE code IN ('neg-plan-001', 'neg-trial-plan', 'neg-commit-plan');
```

Shows `amount_cents: -100` for the negative plan and `trial_period: -30` for the trial plan.

```sql
SELECT code, rate
FROM taxes
WHERE code = 'negative-tax';
```

Shows `rate: -10.0`.

```sql
SELECT id, percentage_rate
FROM applied_coupons
WHERE percentage_rate < 0 OR percentage_rate > 100;
```

Shows the -50% and 200% overrides persisted at the application level.

```sql
SELECT code, percentage_rate
FROM coupons
WHERE code = 'neg-pct-coupon';
```

Shows `percentage_rate: -25.0` stored on the coupon itself.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/lago](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/lago) — `dokkimi run` reproduces it from scratch.
