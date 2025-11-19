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

## 2. Register / Login

1. Select **Admin** role inside the auth dialog (requires role flag in `profiles`).
2. Enter credentials; MFA is mandatory via authenticator app.
3. Successful login shows a security banner reminding to log out on shared kiosks.
4. Redirect lands on the **Admin Command Center**.

![Admin Login Screen](images/admin-register-login.png)

**Security**
- Admin sessions expire after 15 minutes idle; keep console windows minimized.
- Audit logs capture every admin login and moderation action.

---

## 3. Event Moderation

1. Go to **Events → Pending Review**.
2. Left column lists submissions with status chips; select one to open details.
3. The drawer shows metadata, attachments, and history.
4. Click **Approve** or **Reject** (requires note); actions propagate to Supabase triggers.

![Admin Event Review](images/admin-manage-event.png)

**Guidelines**
- Always verify organizer verification documents before approving paid events.
- Use **Request Changes** for ambiguous listings to notify organizers.

---

## 4. Payment Oversight

1. Open **Payments** for transaction monitoring.
2. Alert strip summarizes chargebacks and payout blocks.
3. Filter the table by status (Capturing, Paid, Refunded, Failed).
4. Selecting a row exposes the audit log of RPC calls for that transaction.

![Admin Payment Oversight](images/admin-payment-flow.png)

**Escalations**
- Chargeback > $250 triggers Slack + email notifications.
- Use Supabase SQL console to reconcile `payments` and `tickets` when anomalies appear.

---

## 5. Command Center Dashboard

1. KPIs across the top: **Active Events**, **Daily Check-ins**, **New Organizations**, **Revenue**.
2. Middle panels show role mix pie chart, map of venue hotspots, and moderation queue length.
3. Right rail surfaces action cards: overdue approvals, system alerts, policy reminders.

![Admin Dashboard](images/admin-dashboard.png)

**Operations**
- Schedule morning reviews (9 AM) for backlog; target queue < 10.
- Use export buttons to share weekly stats with stakeholders.

---

## 6. Quick Reference

- **Tables / RPCs:** `events`, `organization_applications`, `payments`, `tickets`, `mock_process_payment`.
- **Audit Trails:** stored in Supabase `admin_activity_log` (enable via SQL script).
- **Support:** escalate to the platform squad via `#squad-events-admin`.

