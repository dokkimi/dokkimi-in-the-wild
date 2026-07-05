## ROLLING_WINDOW booking period not enforced server-side — direct API bookings bypass the restriction

### What we observed

Event types configured with `periodType = ROLLING_WINDOW` and a short `periodDays` value (e.g., 2 days) can be booked arbitrarily far into the future via the `POST /api/book/event` endpoint. The frontend calendar correctly hides slots beyond the rolling window, but the server accepts any date submitted directly.

**1. Booking 90 days beyond the allowed window succeeds**

We created an event type with `periodType = 'rolling_window'` and `periodDays = 2` (only the next 2 bookable days should be available). We then submitted a booking request for a slot 90 days in the future via `POST /api/book/event`. Expected a 400 error indicating the requested time is outside the allowed booking period. Got 200 — the booking was accepted.

We verified at the database level that the booking was persisted with `status = 'accepted'` and a `startTime` 90 days in the future, well beyond the 2-day rolling window.

**2. Other period types ARE enforced**

For comparison, `ROLLING` (rolling number of calendar days) and `RANGE` (fixed date range) period types correctly reject out-of-bounds bookings server-side. Only `ROLLING_WINDOW` is affected.

### Impact

- The ROLLING_WINDOW feature provides no actual restriction for API-originated bookings — anyone who can construct a POST request can book any future date
- Self-serve scheduling pages that rely on ROLLING_WINDOW to limit how far ahead clients can book (e.g., "only show the next 2 available days") are trivially bypassed
- Calendar integrations and third-party tools that book via the API are not subject to the restriction the event owner configured

### Steps to reproduce

**Environment:**

- Cal.diy web app (`calcom/cal.com:latest`, port 3000)
- PostgreSQL 15 (database: `calendso`)
- Redis 7
- Env: `CALCOM_TELEMETRY_DISABLED=1`, `NODE_ENV=production`

**Database setup:**

After creating the initial admin user via `POST /api/auth/setup`, seed the following:

1. A Schedule row linked to user ID 1 with `name = 'Working Hours'` and `timeZone = 'UTC'`
2. An Availability row linked to the schedule with `days = [0,1,2,3,4,5,6]` (all days), `startTime = '00:00:00'`, `endTime = '23:59:00'`
3. Update the user: `defaultScheduleId = 1`, `completedOnboarding = true`, `timeZone = 'UTC'`
4. An EventType row with:
   - `title = '30 Min Meeting'`, `slug = '30min'`, `length = 30`
   - `userId = 1`, `scheduleId = 1`
   - `periodType = 'rolling_window'`, `periodDays = 2`, `periodCountCalendarDays = true`
   - `minimumBookingNotice = 0`, `hidden = false`
5. A row in `_user_eventtype` linking user ID 1 to event type ID 1

The booking endpoint is unauthenticated (it accepts bookings from guests).

**Control — booking within the allowed window:**

```
POST /api/book/event HTTP/1.1
Host: calcom:3000
Content-Type: application/json

{
  "eventTypeId": 1,
  "start": "2026-07-05T10:00:00.000Z",
  "end": "2026-07-05T10:30:00.000Z",
  "timeZone": "UTC",
  "language": "en",
  "metadata": {},
  "responses": {
    "name": "Near Future Booker",
    "email": "nearfuture@dokkimi-test.com"
  }
}
```

Returns 200. This date is within the next 2 bookable days, confirming the event type and schedule are configured correctly.

**Bug — booking 90 days beyond the rolling window:**

```
POST /api/book/event HTTP/1.1
Host: calcom:3000
Content-Type: application/json

{
  "eventTypeId": 1,
  "start": "2026-10-01T14:00:00.000Z",
  "end": "2026-10-01T14:30:00.000Z",
  "timeZone": "UTC",
  "language": "en",
  "metadata": {},
  "responses": {
    "name": "Far Future Booker",
    "email": "farfuture@dokkimi-test.com"
  }
}
```

Returns 200. The slot is ~90 days in the future — far beyond the 2-day rolling window — yet the booking is accepted.

Expected: 400 or 403 indicating the requested time is outside the booking period.
Actual: 200 OK with a confirmed booking.

**Database verification:**

```sql
SELECT count(*)::int AS booking_count
FROM "Booking"
WHERE "eventTypeId" = 1
  AND "startTime" = '2026-10-01 14:00:00'
  AND status = 'accepted'
```

Returns `booking_count = 1`, confirming the out-of-bounds booking was persisted in the database as an accepted booking.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/cal-diy](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/cal-diy) — `dokkimi run` reproduces it from scratch.
