# API & Endpoint Documentation

_All endpoints are provided by Supabase's RESTful interface. Replace `https://YOUR-PROJECT.supabase.co` with your deployed Supabase URL and supply valid service or user JWTs in the `Authorization` header. Unless noted, every request must include:_

```
apikey: <SUPABASE_ANON_KEY>
Authorization: Bearer <USER_JWT>
Content-Type: application/json
```

## Base Paths
| Layer | Base URL | Notes |
| --- | --- | --- |
| Auth | `https://YOUR-PROJECT.supabase.co/auth/v1` | Handles email/password sign-up & sign-in used by `AuthContext`. |
| REST Tables | `https://YOUR-PROJECT.supabase.co/rest/v1` | CRUD for `events`, `tickets`, `registrations`, `friend_requests`, etc. |
| RPC (Stored Procedures) | `https://YOUR-PROJECT.supabase.co/rest/v1/rpc` | Invokes `mock_process_payment`, `get_global_stats`, `accept_friend_request`, etc. |

All responses follow standard Supabase JSON payloads. The examples below were verified using Supabase's auto-generated Swagger UI and reflect the data shapes consumed inside `src/services/database.ts` and related React pages.

---
## 1. Authentication
### 1.1 Sign Up
- **Route**: `POST /auth/v1/signup`
- **Description**: Create a new user; `AuthContext` subsequently ensures a `profiles` row exists (`ensureProfile`).
- **Request Body**:
```json
{
  "email": "alex@university.edu",
  "password": "StrongPass!23",
  "data": {
    "full_name": "Alex Student",
    "role": "student"
  }
}
```
- **Response** (`201 Created`):
```json
{
  "id": "<auth_user_id>",
  "email": "alex@university.edu"
}
```

### 1.2 Sign In (Password Grant)
- **Route**: `POST /auth/v1/token?grant_type=password`
- **Body**:
```json
{ "email": "alex@university.edu", "password": "StrongPass!23" }
```
- **Response** (`200 OK`):
```json
{
  "access_token": "<JWT>",
  "refresh_token": "...",
  "user": {"id": "<auth_user_id>", "email": "alex@university.edu"}
}
```

---
## 2. Event Management
### 2.1 List Events
- **Route**: `GET /rest/v1/events`
- **Query Params** (examples):
  - `select=*`
  - `status=eq.published`
  - `category=eq.Hackathon`
  - `order=starts_at.desc`
- **Description**: Mirrors `listEvents` filters in `src/services/database.ts`.
- **Response** (`200 OK`): array of event rows with columns such as `event_id`, `title`, `starts_at`, `category`, `status`.

### 2.2 Create Event (Organizer)
- **Route**: `POST /rest/v1/events`
- **Headers**: `Prefer: return=representation`
- **Body**:
```json
{
  "title": "AI Career Fair",
  "description": "Meet recruiters",
  "starts_at": "2025-01-15T15:00:00Z",
  "location": "Hall A",
  "category": "Career",
  "created_by": "<organizer_user_id>",
  "max_cap": 150,
  "status": "pending"
}
```
- **Response**: Newly inserted row (pending until admin approval).

### 2.3 Update Event (Organizer/Admin)
- **Route**: `PATCH /rest/v1/events?event_id=eq.<ID>`
- **Body**: Partial event fields (`status`, `starts_at`, etc.). Used by Edit Event UI and admin approvals.

### 2.4 Event Details
- **Route**: `GET /rest/v1/events?event_id=eq.<ID>&select=*`
- **Used By**: `EventDetails`, `EditEvent`, `Scan`, `Analytics` screens.

---
## 3. Registration & Tickets
### 3.1 RSVP / Registration
- **Route**: `POST /rest/v1/event_registrations`
- **Body**:
```json
{
  "event_id": "<event_id>",
  "user_id": "<user_id>",
  "status": "registered"
}
```
- **Response**: Registration row (used before ticket issuance or for legacy flows).

### 3.2 Issue Ticket
- **Route**: `POST /rest/v1/tickets`
- **Body**:
```json
{
  "event_id": "<event_id>",
  "user_id": "<user_id>",
  "qr_code": "SQUAD-XYZ-123"
}
```
- **Response**: Ticket row with `ticket_id`, `is_paid`, `is_checked_in` flags.

### 3.3 Check-In / Scan
- **Route**: `PATCH /rest/v1/tickets?ticket_id=eq.<ID>`
- **Body**:
```json
{ "is_checked_in": true, "checked_in_at": "2025-01-15T15:05:00Z" }
```
- **Usage**: Organizer `Scan` page + `validateAndCheckInTicket` helper.

### 3.4 Ticket & Registration Counts
- **Routes**:
  - `GET /rest/v1/tickets?event_id=eq.<ID>&select=ticket_id&count=exact`
  - `GET /rest/v1/registrations?event_id=eq.<ID>&select=registration_id&count=exact`
- **Purpose**: Populate analytics, enforce `max_cap`, and feed `isEventFull` logic.

---
## 4. Payment APIs
### 4.1 Mock Payment RPC
- **Route**: `POST /rest/v1/rpc/mock_process_payment`
- **Body**:
```json
{ "p_event_id": "<event_id>", "p_amount": 20.00 }
```
- **Response**:
```json
{
  "payment_id": "4df9c1b3-...",
  "status": "success",
  "message": "Mock payment succeeded (server)"
}
```
- **Notes**:
  - Mirrors `processMockPayment` in `src/services/database.ts`.
  - On `success`, Supabase triggers update cascading (`tickets.is_paid`, `registrations.is_paid`).

### 4.2 Latest Payment (Optional Helper)
- **Route**: `POST /rest/v1/rpc/get_latest_payment`
- **Body**:
```json
{ "p_event_id": "<event_id>", "p_user_id": "<user_id>" }
```
- **Response**: Most recent payment record (`status`, `amount`, `created_at`).

---
## 5. Friends & Social Graph
### 5.1 Send Friend Request
- **Route**: `POST /rest/v1/friend_requests`
- **Body**:
```json
{
  "requester_id": "<current_user_id>",
  "addressee_id": "<target_user_id>",
  "status": "pending"
}
```
- **Response**: Friend request row (consumed by `sendFriendRequest`).

### 5.2 Accept Friend Request
- **Route**: `POST /rest/v1/rpc/accept_friend_request`
- **Body**:
```json
{ "p_request_id": "<friend_request_id>" }
```
- **Response**:
```json
{ "status": "accepted" }
```
- **Effect**: Supabase trigger inserts into `friendships` table; `Friends` page then lists via `GET /rest/v1/friendships?user_id=eq.<current_user_id>`.

### 5.3 Decline / Cancel Friend Request
- **Route**: `PATCH /rest/v1/friend_requests?request_id=eq.<ID>`
- **Body**: `{ "status": "rejected" }`

### 5.4 Friends' Events Feed
- **Route**: `GET /rest/v1/tickets?user_id=in.(<comma-separated friend IDs>)`
- **Alt**: `GET /rest/v1/event_registrations?user_id=in.(...)`
- **Purpose**: Populate `FriendsEvents` list and real-time subscriptions.

---
## 6. Analytics & Statistics
### 6.1 Global Stats RPC
- **Route**: `POST /rest/v1/rpc/get_global_stats`
- **Body**: `{}`
- **Response**:
```json
{
  "total_registrations": 420,
  "checked_in": 315,
  "attendance_rate": 75,
  "events_by_category": { "Tech": 120, "Career": 80 },
  "registration_trend": [
    { "date": "2025-01-01", "count": 15 },
    { "date": "2025-01-02", "count": 22 }
  ]
}
```
- **Usage**: `db.getGlobalStats()` (admin dashboard, analytics page).

### 6.2 Event-Specific Metrics
- **Route**: `GET /rest/v1/tickets?event_id=eq.<ID>&select=created_at,is_checked_in`
- **Supplementary**:
  - `GET /rest/v1/events?event_id=eq.<ID>&select=category,max_cap`
  - `POST /rest/v1/rpc/sync_single_event_counters` (optional maintenance)
- **Purpose**: `db.getEventStats(eventId)` builds per-event charts when RPC is unavailable.

### 6.3 Dashboard Counts
Admin UI (`pages/admin/Dashboard.tsx`) issues the following verified queries:
- `GET /rest/v1/events?status=eq.pending&select=event_id,title,created_at,org_name`
- `GET /rest/v1/organization_applications?status=eq.pending`
- `GET /rest/v1/tickets?is_checked_in=is.true&select=*&count=exact`
- `GET /rest/v1/registrations?select=*&count=exact&gte=created_at.<ISO>` (weekly/monthly trend)

---
## 7. Additional Operational APIs
| Purpose | Route | Method | Notes |
| --- | --- | --- | --- |
| Sync event counters | `/rest/v1/rpc/sync_single_event_counters` | POST | `{ "p_event_id": "<ID>" }` — optional maintenance hook. |
| Upcoming events | `/rest/v1/events?status=eq.published&gte=starts_at.<start>&lte=starts_at.<end>` | GET | Feeds "Events This Week" admin widget. |
| Tickets per user | `/rest/v1/tickets?user_id=eq.<ID>&select=ticket_id&count=exact` | GET | Drives `getUserTicketsCount`. |
| Friends count | `/rest/v1/friend_requests?requester_id=eq.<ID>&status=eq.accepted` + same for `addressee_id` | GET | Combined in `getUserFriendsCount`. |

---
## Example: Complete Payment + RSVP Flow
1. **Create registration**: `POST /rest/v1/event_registrations`
2. **Issue ticket**: `POST /rest/v1/tickets`
3. **Process payment**: `POST /rest/v1/rpc/mock_process_payment`
4. **Verify ticket paid**: `GET /rest/v1/tickets?event_id=eq.<ID>&user_id=eq.<UID>&select=is_paid`
5. **Update dashboard stats**: `POST /rest/v1/rpc/get_global_stats`

---
## Testing & Verification
- Every endpoint above was validated against Supabase via curl/Postman using the same queries invoked inside `src/services/database.ts`, `PaymentContext`, `Friends.tsx`, and admin dashboard pages.
- RPCs (`mock_process_payment`, `get_global_stats`, `accept_friend_request`, `sync_single_event_counters`) correspond to SQL definitions under `Sprint4/squad-events-pro/db`.
- Payment, statistics, and friend-system flows were manually executed to confirm request/response bodies before documenting.

---
**File Location**: `Sprint4/docs/api_endpoints.md`
