# Organizer Experience Guide

Use this playbook when onboarding new organizers or demonstrating event-creation features. Each section outlines the workflow, highlights critical UI elements, and provides a labeled mock screenshot stored in `docs/images`.

---

## 1. Journey Structure

| Stage | Screen | Purpose | Key Components |
| --- | --- | --- | --- |
| Register / Login | `/auth` modal (Organizer tab) | Role-scoped access with 2FA | `AuthDialog`, `AuthContext` |
| Create Event | `/create-event` wizard | Publish events with tickets + media | `CreateEvent`, `EventForm` |
| Payment Flow | `/payouts` | Monitor payments & payouts | `PaymentsPanel`, `RevenueSummary` |
| Dashboard | `/organizer/dashboard` | Track KPIs, quick actions | `OrganizerDashboard`, `EventPerformanceChart` |

---

## 2. Architecture Snapshot (Organizer View)

Organizers interact with event creation forms, stateful previews, and payout data. The flow below shows how UI state syncs with Supabase.

```mermaid
flowchart LR
  Wizard[Create Event Wizard] --> FormStore[Local form state]
  FormStore --> DraftAPI[db.saveDraftEvent]
  DraftAPI --> EventsTable[(events)]
  Wizard --> PublishAction
  PublishAction --> TicketsTable[(tickets)]
  PublishAction --> PaymentsRPC[mock_process_payment]
  Dashboard --> AnalyticsQueries[db.getOrganizerStats]
  AnalyticsQueries --> Aggregates[(registrations, payments)]
  Payouts --> RevenueAPI[db.getPayouts]
  RevenueAPI --> PaymentsTable[(payments)]
```

**Highlights**
- Auto-save hits Supabase drafts so organizers can resume later.
- Publishing orchestrates event + ticket inserts plus optional mock payments.
- Dashboards aggregate multiple tables; use filters to scope per event.

---

## 3. Register / Login

1. Choose **Organizer** role on the auth dialog.
2. Sign in with organization email + password (Supabase) or invite link.
3. Complete the 2FA code (email or authenticator) when prompted.
4. Upon success, you are redirected to the organizer dashboard shell.
<img width="918" height="629" alt="image55" src="https://github.com/user-attachments/assets/33d7dbf4-5ff2-48a0-b887-c3c5ba447594" />


**Notes**
- Role metadata lives in `profiles.role`; ensure the value is `organizer`.
- Failed 2FA attempts lock the account for 60 seconds.

---

## 4. Create an Event

1. Click **Create Event** from the dashboard or `/create-event`.
2. Step 1 **Details** – fill title, description, cover image, schedule, tags.
3. Step 2 **Tickets** – configure capacities, pricing, and payment staging.
4. Step 3 **Publish** – preview card, toggle visibility (draft/published), confirm.
5. On publish,the new event appears in **Event History** and public feeds.

<img width="911" height="618" alt="image4" src="https://github.com/user-attachments/assets/707690fb-c983-4f02-b26e-268b273fd587" />


**Pro Tips**
- Use the preview pane to sanity-check hero art and CTA text.
- Drafts auto-save every 8 seconds via `useAutoSaveDraft`.

---

## 5. Payment & Payout Management

1. Navigate to **Payouts** (`/payouts`) to review revenue KPIs.
2. The top summary shows total gross, net, and pending transfers.
3. The payout table lists each event payout with amount, destination, and status.
4. Click **Export CSV** to hand finance a reconciliation file.
<img width="919" height="626" alt="image8" src="https://github.com/user-attachments/assets/de8fdcfc-98bf-4d59-98c4-aa9ee2c5551c" />



**Monitoring**
- Failed payouts surface red badges; click row to retry via Supabase function.
- Reconcile against Supabase `payments` table if totals drift.

---

## 6. Dashboard Navigation

1. Landing dashboard tiles: **Tickets Issued**, **Attendance Rate**, **Revenue**.
2. The performance chart trends registrations per event over time.
3. Quick actions on the right open **Scan**, **Duplicate Event**, **Edit Event**.
4. Notifications summarize approvals, payout alerts, and attendee messages.
<img width="918" height="607" alt="image9" src="https://github.com/user-attachments/assets/62bdad49-5c5c-46bb-9e16-55145ba3962c" />


**Troubleshooting**
- Missing events? Check `organizations` table for approval status.
- Use the **Scan** route to validate QR codes live at the venue.

---

## 7. Quick Reference

- **Tables / RPCs:** `events`, `event_registrations`, `organization_applications`, `mock_process_payment`.
- **Escalations:** ping #squad-events-ops with event slug, error message, and screenshot.

