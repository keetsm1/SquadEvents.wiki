# Squad Events — System Architecture

## Overview
The Squad Events platform is a Vite + React single-page application that talks directly to Supabase for Auth, data access, realtime updates, and stored procedures. Recent work added the mock payment flow, student friend graph, admin dashboards, and organizer tooling, so the architecture diagram and documentation include every active module, their APIs, and how data traverses the system.

### Layered Architecture
1. **Client Layer (Frontend)** – React UI renders routes, handles form validation, orchestrates state, and raises payment/auth actions through contexts.@Sprint4/squad-events-pro/src/App.tsx#1-80 @Sprint4/squad-events-pro/src/contexts/AuthContext.tsx#1-190
2. **API / Service Layer** – Centralized database helpers (e.g., `db` utilities) wrap Supabase queries/mutations, enforce business rules, and manage realtime subscriptions.@Sprint4/squad-events-pro/src/services/database.ts#1-813
3. **Backend (Supabase Services)** – Supabase Auth, Postgres tables, RPCs, and storage provide persistence, security boundaries, and automation such as the mock payment function.@Sprint4/squad-events-pro/db/create_payments_and_rpc.sql#1-117 @Sprint4/squad-events-pro/DB_SCHEMA_PROPOSAL.txt#1-221

## Component Stack
- **Frontend (React SPA)** – `src/App.tsx` wires React Router, React Query, `AuthProvider`, and `PaymentProvider` so feature pages share authenticated state and payment confirmations uniformly.@Sprint4/squad-events-pro/src/App.tsx#1-80
- **Auth & Session Layer** – `AuthContext` wraps Supabase Auth; falls back to local mock users when Supabase credentials are missing.@Sprint4/squad-events-pro/src/contexts/AuthContext.tsx#1-190
- **Feature Modules**
  - Student: Search/Index, My Events, Tickets, Friends, Analytics.
  - Organizer: Create/Edit Event, Scan, Event History.
  - Admin: Dashboard, Approvals, Stats, All Events.
  - Cross-cutting: Payment modal/workflow, Navigation shell.
- **Backend/API** – Supabase Auth endpoints, table REST interfaces (`events`, `tickets`, `registrations`, `organization_applications`, `friendships`, etc.) and RPCs (`mock_process_payment`, `get_latest_payment`).@Sprint4/squad-events-pro/src/services/database.ts#1-400 @Sprint4/squad-events-pro/db/create_payments_and_rpc.sql#1-117
- **Database** – Supabase Postgres schema described in `DB_SCHEMA_PROPOSAL.txt` and reinforced by the SQL migration for payments.@Sprint4/squad-events-pro/DB_SCHEMA_PROPOSAL.txt#1-221 @Sprint4/squad-events-pro/db/create_payments_and_rpc.sql#1-117

## Architecture Diagram
```mermaid
graph TD
  subgraph Client
    Router[Router + Navigation Shell]
    Auth[AuthContext]
    Pay[PaymentContext]
    Student[Student UX — Search / Friends / Tickets]
    Organizer[Organizer UX — Create / Edit / Scan]
    Admin[Admin Dashboards & Approvals]
  end

  subgraph SupabaseBackend
    AuthSvc[Auth Service]
    REST[Table REST APIs]
    RPC[mock_process_payment & get_latest_payment]
    Realtime[Realtime Channels]
  end

  subgraph PostgresDB
    Profiles[profiles]
    Events[events + registrations + tickets]
    Friends[friendships]
    Orgs[organizations + organization_applications]
    Payments[payments]
  end

  Router --> Auth
  Router --> Student
  Router --> Organizer
  Router --> Admin
  Auth --> AuthSvc
  Pay --> RPC
  Student --> REST
  Student --> Realtime
  Organizer --> REST
  Admin --> REST
  AuthSvc --> Profiles
  REST --> Profiles
  REST --> Events
  REST --> Friends
  REST --> Orgs
  Realtime --> Friends
  RPC --> Payments
  Payments --> Events
```

## Module Responsibilities & Data Touchpoints
### Payment Experience
- `PaymentContext` scopes local payment receipts per user, exposes confirmation modals, and invokes Supabase RPCs for persistence.@Sprint4/squad-events-pro/src/contexts/PaymentContext.tsx#1-163
- `db.registerForEvent` + `db.completeMockPayment` (within `src/services/database.ts`) write to `event_registrations`, `tickets`, and call `mock_process_payment` so UI stays consistent even when offline or mocked.@Sprint4/squad-events-pro/src/services/database.ts#571-813 @Sprint4/squad-events-pro/db/create_payments_and_rpc.sql#35-117
- Supabase SQL script adds `payments` table plus `is_paid` flags on `tickets` and `registrations`, ensuring admin dashboards and attendee views can query paid status consistently.

### Friends Graph
- `Friends` page composes friends list, incoming requests, and friends' events via `db.getFriends`, `db.getIncomingFriendRequests`, and `db.getFriendsEvents`, then subscribes to realtime channels on `event_registrations` / `registrations` for live updates.@Sprint4/squad-events-pro/src/pages/Friends.tsx#1-400 @Sprint4/squad-events-pro/src/services/database.ts#1393-1438
- Supabase tables touched: `friendships`, `profiles`, `event_registrations`, `events`.

### Admin Governance
- `pages/admin/Dashboard.tsx` aggregates counts from `events`, `profiles`, `registrations`, `tickets`, and `organization_applications`, then highlights pending approvals and low-registration events.@Sprint4/squad-events-pro/src/pages/admin/Dashboard.tsx#1-360
- Other admin routes reuse `db` helpers for approve/reject workflows and event audits (see `ApproveEvents`, `ApproveCompanies`, `AllEvents`, `Stats`).@Sprint4/squad-events-pro/src/App.tsx#41-75

### Organizer Tools
- Organizer UX leverages `db.createEvent`, `db.updateEvent`, and QR scan endpoints to manage lifecycle; role enforcement is handled server-side via `profiles.role` checks before writes.@Sprint4/squad-events-pro/src/services/database.ts#624-720
- Supabase `organizations` and `organization_applications` tables gate organizer approvals surfaced in the Admin dashboard.

## Component Deep Dive
### Frontend
- **React + TypeScript** compose reusable UI modules and page-level flows, backed by React Router for navigation.@Sprint4/squad-events-pro/src/App.tsx#1-80
- **Tailwind + Shadcn UI** provide consistent design tokens and components (see `tailwind.config.ts` and `components/ui`).@Sprint4/squad-events-pro/tailwind.config.ts#1-120
- **React Hook Form + Zod** (declared dependencies) support typed validation for signup, event creation, and payment forms.@Sprint4/squad-events-pro/package.json#13-84
- **Context API** (AuthContext, PaymentContext) exposes global session/payment state for any page that requires it.@Sprint4/squad-events-pro/src/contexts/AuthContext.tsx#1-190 @Sprint4/squad-events-pro/src/contexts/PaymentContext.tsx#1-163

### API / Service Layer
- **Supabase Client Helpers** in `src/services/database.ts` encapsulate CRUD for events, tickets, friendships, analytics, and organizer workflows.@Sprint4/squad-events-pro/src/services/database.ts#571-813
- **Custom Business Logic** ensures role-based restrictions (e.g., students cannot create events, organizer approvals required) prior to database writes.@Sprint4/squad-events-pro/src/services/database.ts#624-720
- **Realtime Subscriptions** propagate updates (friends attending events, registration changes) through Supabase channels for responsive UI states.@Sprint4/squad-events-pro/src/pages/Friends.tsx#134-175

### Backend
- **Supabase (PostgreSQL)** hosts normalized tables: `profiles`, `events`, `tickets`, `registrations`, `friendships`, `organization_applications`, plus `payments` defined in SQL migrations.@Sprint4/squad-events-pro/DB_SCHEMA_PROPOSAL.txt#15-214 @Sprint4/squad-events-pro/db/create_payments_and_rpc.sql#7-117
- **Authentication & Authorization** rely on Supabase Auth (email/password + metadata) with profiles ensuring downstream RLS policies can evaluate user roles.@Sprint4/squad-events-pro/src/services/database.ts#68-136
- **File Storage** leverages Supabase buckets for event imagery and avatar uploads (configured via Supabase project; referenced in profile/event schemas for URL storage).@Sprint4/squad-events-pro/DB_SCHEMA_PROPOSAL.txt#20-95

## Security & Compliance
- **Row Level Security (RLS)** recommendations in the schema proposal guard per-user access across profiles, events, tickets, and friendships; enable these to enforce multi-tenant boundaries.@Sprint4/squad-events-pro/DB_SCHEMA_PROPOSAL.txt#185-208
- **JWT Sessions** provided by Supabase Auth secure client ↔ server calls while contexts persist sessions locally for resilient UX.@Sprint4/squad-events-pro/src/contexts/AuthContext.tsx#62-188
- **Input Validation** uses Zod schemas (declared deps) and React Hook Form before invoking service calls, minimizing malformed writes (see signup/event forms under `src/components` and `src/pages`).

## Build & Deployment
- **Vite Tooling** delivers rapid dev, optimized builds, and preview workflows through `package.json` scripts (`dev`, `build`, `preview`).@Sprint4/squad-events-pro/package.json#6-12
- **CI/CD Ready** – The project structure (single SPA + Supabase backend) supports pipeline automation for lint/build/test before deploying static assets to hosts such as Vercel or Netlify.
- **Environment Configuration** – Supabase keys are consumed via `import.meta.env` inside `src/lib/supabase.ts`, making deployments configurable per environment.@Sprint4/squad-events-pro/src/lib/supabase.ts#1-21

## Testing & Performance
- **Automated Flows** – Python scripts under `test-cases/` exercise sign-up, company creation, and event flows against the running stack, forming the basis for integration/E2E coverage.@Sprint4/squad-events-pro/test-cases/company-sign-up.py#1-200
- **Performance Techniques** – React Query caching, lazy route loading, memoized friend/event lists, and localStorage caching (e.g., payment receipts, recently joined events) keep perceived latency low.@Sprint4/squad-events-pro/src/services/database.ts#19-66 @Sprint4/squad-events-pro/src/contexts/PaymentContext.tsx#32-120
- **Build Optimizations** – Vite, code splitting, and Tailwind tree-shaking reduce bundle size, while assets (avatars, event images) rely on external CDNs/Supabase storage for fast delivery.

## API Surface Map
| Module | Resource / Endpoint | Method | Purpose |
| --- | --- | --- | --- |
| Auth | `supabase.auth.signUp`, `supabase.auth.signInWithPassword` | POST | Register/login users; ensures `profiles` row exists via `ensureProfile`.@Sprint4/squad-events-pro/src/services/database.ts#68-136 |
| Student Search & Events | `supabase.from('events').select` | GET | Filterable event catalog with category/date/org filters and status normalization.@Sprint4/squad-events-pro/src/services/database.ts#310-369 |
| Event Creation | `supabase.from('events').insert` | POST | Organizer event submissions, auto-marked `pending` until admin approval.@Sprint4/squad-events-pro/src/services/database.ts#624-720 |
| Tickets / Registrations | `supabase.from('event_registrations')`, `supabase.from('tickets')` | POST/GET | RSVP creation, QR issuance, attendance tracking (consumed by MyTickets, Analytics, Scan pages).@
| Friends | `supabase.from('friendships')`, `supabase.from('profiles')`, Supabase realtime subscriptions on `event_registrations` | GET/POST | Manage social graph, show friend presence at events.
| Payments | `rpc.mock_process_payment` + `rpc.get_latest_payment` | RPC | Persist mock payments, mark registrations/tickets paid, retrieve recent receipts.@Sprint4/squad-events-pro/db/create_payments_and_rpc.sql#35-115 |
| Admin Insights | `supabase.from('events')`, `supabase.from('organization_applications')`, `supabase.from('registrations')`, `supabase.from('tickets')`, `supabase.from('profiles')` | GET | Dashboards for approvals, KPIs, low registration warnings.@Sprint4/squad-events-pro/src/pages/admin/Dashboard.tsx#33-360 |

## User Flow Mapping
### Student / Attendee
1. **Authenticate** via Supabase (or mock) through `AuthContext`. Session stored in `localStorage` for offline resilience.@Sprint4/squad-events-pro/src/contexts/AuthContext.tsx#62-188
2. **Discover events** using Search/Index pages backed by `listEvents` filters.
3. **RSVP & Pay** – Create registration/ticket, invoke `mock_process_payment`, then surface confirmation via `PaymentContext` modal.
4. **Monitor friends** – Friends UI fetches connections, listens to realtime event attendance to highlight shared events.
5. **View tickets & scan** – My Tickets + Scan flows use stored QR data (tickets table) plus role checks for scanning.

### Organizer
1. **Apply/Approve** – Organizations submit applications (stored in `organization_applications`), admins approve them.
2. **Create & edit events** – Organizer pages call `db.createEvent` / `db.updateEvent`, which enforce role and org ownership before writing.
3. **Check-in** – Scan page consumes `tickets` table to mark attendance.

### Admin
1. **Dashboard insights** – Aggregated counts for users, events, registrations, check-ins, and pending approvals load on entry.
2. **Approval workflows** – Admin navigates to Approve Events/Companies pages to transition items from `pending` to `published/approved`.
3. **Risk monitoring** – Low registration and upcoming event widgets aid proactive organizer support.

## Notes & Next Steps
1. **Diagram source control** – Diagram lives as Mermaid in this Markdown so it can be rendered in GitHub/Docs; export to PNG for slide decks if needed.
2. **API catalog coverage** – As Supabase Row Level Security rules evolve, update this document with links to policy files or SQL migrations.
3. **Telemetry hooks** – Consider adding tracing/analytics callouts (e.g., for payment retries) to the architecture once instrumentation lands.
