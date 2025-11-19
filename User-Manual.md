# User Manual

This manual summarizes the end-to-end journey for every participant in the Squad Events ecosystem. It highlights prerequisites, shared navigation patterns, and links into the detailed role guides (Student, Organizer, Admin). Use it as the first-touch document for onboarding stakeholders or for client demos.

---

## 1. Audience & Scope

| Reader | Key Goals | Linked Guide |
| --- | --- | --- |
| Students | Register, discover events, manage tickets/friends | [Student Experience Guide](student_user_guide.md) |
| Organizers (Companies) | Publish events, monitor payouts, coordinate check-ins | [Organizer Experience Guide](organizer_user_guide.md) |
| Admins | Moderate content, monitor health/metrics, manage disputes | [Admin Experience Guide](admin_user_guide.md) |

---

## 2. Prerequisites

- Modern browser (Chromium, Firefox, Safari)
- Squad Events account or Supabase magic-link email access
- For organizers/admins: role flag approved in Supabase `profiles.role`
- Optional: Mobile device for QR scanning at venues

---

## 3. Core Navigation

1. **Launch** `https://<your-host>/` – the landing page displays featured events.
2. **Authenticate** – click *Get Started*; choose Student/Organizer/Admin tab as needed.
3. **Primary Shell** – left sidebar (desktop) or Drawer (mobile) exposes:
   - Discover Events
   - My Tickets / My Events
   - Organizer / Admin dashboards (role-scoped)
   - Notifications, Settings, and Help links
4. **Search & Filters** – accessible from the top bar on most pages, with chips for quick filtering.

---

## 4. Shared Actions

| Action | Description | Notes |
| --- | --- | --- |
| Update Profile | Avatar → Settings → Profile Info | Supports photo upload + campus metadata |
| Manage Notifications | Bell icon → toggle email/push | Persists via Supabase `profiles.preferences` |
| Access Help Center | Footer → Docs & Support | Links to this manual + role guides + deployment notes |
| Switch Role | Avatar → Switch Workspace | Only visible if Supabase user has multiple roles |

---

## 5. Troubleshooting Matrix

| Symptom | Likely Cause | Resolution |
| --- | --- | --- |
| Blank event list | Missing Supabase env vars | Confirm `VITE_SUPABASE_URL` & `VITE_SUPABASE_ANON_KEY`, reload |
| Payment modal stuck | RPC error | Check console network tab, retry; contact admin if repeated |
| Missing organizer tools | Role not approved | Ask admin to set `profiles.role = 'organizer'` |
| QR code not scanning | Offline device or stale ticket | Refresh ticket page to regenerate code |

---

## 6. Reference Flow

```mermaid
flowchart LR
  Landing --> Auth{Login / Register}
  Auth -->|Student| StudentHub[Student Dashboard]
  Auth -->|Organizer| OrgHub[Organizer Dashboard]
  Auth -->|Admin| AdminHub[Admin Command Center]
  StudentHub --> Tickets[Manage Tickets]
  OrgHub --> Events[Create & Monitor Events]
  AdminHub --> Moderation[Moderate Events]
  Tickets --> Payments[Mock Payment RPC]
  Events --> Payments
  Moderation --> Reports[System Reports]
```

---

## 7. Next Steps

1. Pick your role-specific guide and follow the steps sequentially.
2. Use the [Ticket Lifecycle](ticket_lifecycle.md) documentation when verifying mock payments or debugging check-in issues.
3. For deployment/ops questions, jump to the [Deployment Guide](deployment_guide.md).

