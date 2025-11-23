# Admin Experience Guide

Admins oversee approvals, analytics, and platform health. This guide delivers a structured walkthrough with screenshots for each high-impact task, ensuring consistency across onboarding sessions and client demos.

---

## 1. Journey Structure

| Stage | Screen | Objective | Core Modules |
| --- | --- | --- | --- |
| Register / Login | `/auth` modal (Admin) | Enforce privileged access | `AuthDialog`, `AdminGuard` |
| Review & Moderate Events | `/admin/events` | Approve/Reject submissions | `AdminAllEvents`, `ModerationDrawer` |
| Payments Oversight | `/admin/payments` | Track disputes & chargebacks | `AdminPayments`, `AlertsPanel` |
| Command Center | `/admin/dashboard` | Monitor KPIs & queues | `AdminDashboard`, `SystemHealthCard` |

---

## 2. Architecture Snapshot (Admin Control Plane)

Admins operate on a superset of data, combining event, organization, payments, and system telemetry streams. The diagram illustrates how moderation actions propagate.

```mermaid
flowchart LR
  AdminUI[Admin Shell] --> ModerationQueue
  ModerationQueue --> EventDrawer
  EventDrawer --> ApproveAction
  ApproveAction --> EventsTable[(events)]
  ApproveAction --> OrgsTable[(organization_applications)]
  AdminUI --> PaymentsView
  PaymentsView --> PaymentAPI[db.getPayments]
  PaymentAPI --> PaymentsTable[(payments)]
  AdminUI --> DashboardMetrics
  DashboardMetrics --> Aggregations[(profiles, tickets, registrations)]
  Aggregations --> Alerts
  Alerts --> AdminUI
```

**Notes**
- Every admin action logs to `admin_activity_log` (enable via SQL migration).
- Aggregation queries are paginated; use filters to narrow load on Supabase.
- Alerts combine Supabase logs + custom heuristics (e.g., chargeback thresholds).

---

## 3. Register / Login

1. Select **Admin** role inside the auth dialog (requires role flag in `profiles`).
2. Enter credentials; MFA is mandatory via authenticator app.
3. Successful login shows a security banner reminding to log out on shared kiosks.
4. Redirect lands on the **Admin Command Center**.
<img width="1009" height="617" alt="im2" src="https://github.com/user-attachments/assets/9f94ae40-b686-47c6-901f-b5ff73b488ce" />


**Security**
- Admin sessions expire after 15 minutes idle; keep console windows minimized.
- Audit logs capture every admin login and moderation action.

---

## 4. Event Moderation

1. Go to **Events → Pending Review**.
2. Left column lists submissions with status chips; select one to open details.
3. The drawer shows metadata, attachments, and history.
4. Click **Approve** or **Reject** (requires note); actions propagate to Supabase triggers.
<img width="1019" height="629" alt="im2" src="https://github.com/user-attachments/assets/1a1bd695-ef5f-44c1-b848-1afd81f82ffa" />

**Guidelines**
- Always verify organizer verification documents before approving paid events.
- Use **Request Changes** for ambiguous listings to notify organizers.

---

## 5. Payment Oversight

1. Open **Payments** for transaction monitoring.
2. Alert strip summarizes chargebacks and payout blocks.
3. Filter the table by status (Capturing, Paid, Refunded, Failed).
4. Selecting a row exposes the audit log of RPC calls for that transaction.
<img width="1014" height="619" alt="im3" src="https://github.com/user-attachments/assets/e96e53cb-7450-4ea0-b4cd-02cd5d40475f" />


**Escalations**
- Chargeback > $250 triggers Slack + email notifications.
- Use Supabase SQL console to reconcile `payments` and `tickets` when anomalies appear.

---

## 6. Command Center Dashboard

1. KPIs across the top: **Active Events**, **Daily Check-ins**, **New Organizations**, **Revenue**.
2. Middle panels show role mix pie chart, map of venue hotspots, and moderation queue length.
3. Right rail surfaces action cards: overdue approvals, system alerts, policy reminders.
<img width="1017" height="623" alt="img4" src="https://github.com/user-attachments/assets/ef351dd3-f246-4af1-8392-c764a8704e94" />


**Operations**
- Schedule morning reviews (9 AM) for backlog; target queue < 10.
- Use export buttons to share weekly stats with stakeholders.

---

## 7. Quick Reference

- **Tables / RPCs:** `events`, `organization_applications`, `payments`, `tickets`, `mock_process_payment`.
- **Audit Trails:** stored in Supabase `admin_activity_log` (enable via SQL script).
- **Support:** escalate to the platform squad via `#squad-events-admin`.

