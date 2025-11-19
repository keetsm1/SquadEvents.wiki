# Ticket Lifecycle Documentation

This document explains how a ticket moves through Squad Events—from creation during checkout to validation at the venue and archival in analytics. Use it for debugging payment issues, reconciling attendance, or onboarding new developers.

---

## 1. Lifecycle Stages

| Stage | Trigger | Description | Tables / Services |
| --- | --- | --- | --- |
| Request Submitted | Student clicks **Join Event** | Registration drawer collects quantity + attendee context | UI state only |
| Payment Pending | Checkout modal confirms payment method | `mock_process_payment` RPC invoked | Supabase RPC |
| Ticket Issued | RPC success | Rows inserted into `event_registrations` & `tickets` | `tickets`, `event_registrations`, `payments` |
| Delivery | UI toast + email | Student sees QR code in **My Tickets**; email sent (future work) | Frontend + notification service |
| Check-in | Organizer scans QR | `tickets.checked_in_at` updated | `tickets`, `registrations` |
| Post-Event Archival | Event end + payout | Dashboard aggregates revenue + attendance | `payments`, `events`, analytics views |

---

## 2. Lifecycle Diagram

```mermaid
stateDiagram-v2
  [*] --> Requested
  Requested --> PaymentPending: Confirm checkout
  PaymentPending --> Issued: mock_process_payment success
  PaymentPending --> Failed: RPC error / declined
  Issued --> Delivered: Ticket available in My Tickets
  Delivered --> CheckedIn: QR scanned & validated
  CheckedIn --> Settled: Event closed, payout processed
  Failed --> [*]
  Settled --> [*]
```

---

## 3. Data Touchpoints

| Table / RPC | Fields Updated | Notes |
| --- | --- | --- |
| `event_registrations` | `id`, `user_id`, `event_id`, `status` | Tracks seat claims per user |
| `tickets` | `id`, `registration_id`, `is_paid`, `checked_in_at` | `is_paid` toggled when payment succeeds |
| `payments` | `id`, `status`, `amount`, `receipt_url` | Created via `mock_process_payment` |
| `mock_process_payment` | n/a | Wraps inserts + emits payment status |
| `get_latest_payment` | returns | Used in dashboards to show recent revenue |

---

## 4. Error Handling

- **PaymentPending → Failed**
  - Causes: invalid card, RPC exception, network failure.
  - UX: inline error message, option to retry.
  - Logs: Supabase function logs + browser console.
- **Delivered → CheckedIn**
  - Failure: QR mismatch or expired event.
  - Mitigation: ensure scanner device online; refresh event metrics.
- **Settled**
  - Payout mismatches flagged in organizer dashboard; reconcile with Supabase `payments`.

---

## 5. Monitoring & Alerts

- React Query caches show pending/confirmed tickets; stale states auto-refetch after 30 seconds.
- Admin dashboards monitor:
  - Tickets issued vs. checked-in
  - Chargebacks flagged by `payments.status = 'disputed'`
  - Events exceeding capacity
- Add Grafana dashboard (future work) by pulling Supabase logs via API.

---

## 6. Related Documents

- [Student Experience Guide](student_user_guide.md) — covers the RSVP UI.
- [Organizer Experience Guide](organizer_user_guide.md) — explains scanner + payouts.
- [Deployment Guide](deployment_guide.md) — ensures env vars for payments are set.

