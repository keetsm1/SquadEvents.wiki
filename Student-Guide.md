# Student Experience Guide

This manual walks a student from the first visit to managing tickets and friends. Follow the numbered stages in order; each subsection pairs written steps with a labeled mock screenshot captured from the current UI shell. Replace the mock images with live screenshots before shipping to production if branding changes.

---

## 1. Journey Structure

| Stage | Primary Screen | Goal | Key Routes |
| --- | --- | --- | --- |
| Register / Login | `/auth` modal | Authenticate with Supabase or mock mode | `AuthDialog`, `AuthContext` |
| Discover & Join Events | `/events`, `/event/:id` | Browse, filter, and register | `SearchEvents`, `EventDetails` |
| Payment Flow | Modal overlay | Confirm seats, trigger mock payment RPC | `PaymentContext`, `mock_process_payment` |
| Dashboard Navigation | `/dashboard`, `/my-tickets` | View tickets, manage friends, find QR codes | `MyTickets`, `Friends`, `Notifications` |

---

## 2. Architecture Snapshot

Student-facing surfaces talk directly to Supabase via typed database helpers. The diagram below highlights how data flows during a typical session.

```mermaid
flowchart LR
  User[Student UI] --> Auth(AuthContext)
  Auth --> Supabase[(Supabase Auth)]
  User --> Pages[SearchEvents / EventDetails]
  Pages --> DBHelpers[db.ts helpers]
  DBHelpers --> Tables[(events + registrations + tickets)]
  User --> PaymentModal
  PaymentModal --> RPC[mock_process_payment RPC]
  Tables --> Realtime[(Realtime Feeds)]
  Realtime --> User
```

**Key Takeaways**
- `AuthContext` ensures session tokens exist before database calls fire.
- `db` helpers abstract table names so pages only deal with typed responses.
- Realtime channels refresh tickets/friends without manual refreshes.

---

## 3. Register / Login

1. Click **Get Started** or any protected action to open the auth dialog.
2. Enter Concordia email + password or choose the one-click mock profile for demos.
3. Approve Supabase magic-link (production) or continue immediately (mock mode).
4. On success, you land on the `Index` page with personalized hero content.
<img width="919" height="628" alt="image1" src="https://github.com/user-attachments/assets/589ecbc1-5519-4f8f-bd17-c1979d73defd" />


**Tips**
- Use the *Remember me* toggle for repeated demos.
- If Supabase credentials fail, check `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY`.

---

## 4. Join an Event

1. Open **Discover Events** (`/events`) to load cards filtered by campus, date, tags.
2. Use the left filter rail or quick chips (Today, Free, Friends Attending).
3. Click a card to open **Event Details** and review schedule, map, ticket types.
4. Press **Join Event** to launch the registration drawer.
5. Select ticket quantity (honors remaining capacity) and continue to checkout.
<img width="892" height="620" alt="image" src="https://github.com/user-attachments/assets/f3fe8132-c43c-4c07-aeb0-53045700536f" />



**Shortcuts**
- Bookmark events with the ⭐ icon to surface them in **Starred Events**.
- Invite friends directly from the details panel once registered.

---

## 5. Payment Flow

1. The checkout modal pre-fills your profile and ticket summary.
2. Pick a payment method (Saved Card, Apple/Google Pay, Mock Card).
3. Confirm terms, then click **Confirm & Pay** to call `mock_process_payment`.
4. Wait for the “Ticket confirmed” toast; the modal closes automatically.
<img width="854" height="626" alt="image00" src="https://github.com/user-attachments/assets/644d3d5e-a773-4c87-9c4b-6769d82fe0ce" />

**Verification**
- Check **My Tickets** for the new QR code entry.
- Payment failures surface inline errors from the RPC response.

---

## 6. Dashboard Navigation

1. From the global nav, open **My Tickets** for upcoming events.
2. Expand a ticket to reveal QR codes and “Share pass” link.
3. Switch to **Friends** to accept requests or view friends’ events.
4. Use the notification bell to review payment receipts and event updates.
<img width="919" height="625" alt="image4" src="https://github.com/user-attachments/assets/de2639d5-aead-46c0-801e-25140ef6d129" />


**Troubleshooting**
- Empty lists usually mean Supabase session expired—re-login via avatar menu.
- When offline, previously cached tickets remain visible (React Query cache).

---

## 7. Quick Reference

- **Primary data tables:** `events`, `event_registrations`, `tickets`, `friendships`.
- **Where to report issues:** `#squad-events-support` Slack channel with screenshot + console log.
- **Next steps for students:** share referral link, update profile photo, follow organizations.

