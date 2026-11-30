

Interface Contract v10
 · MD
# Subsystem 3 — Interface Contract v10 (final)
 
**Subsystem:** Career Events & Resources
**Version:** v10 (Integration Sprint) · **Last updated:** 2026-11-29
**Repo:** `gmu-cs321-fall2026/Events_and_Resources`
 
> Any change to this page is posted here within 48 hours (SOW §6).
> **This page is complete on its own:** every endpoint we expose is described here, checked against the code on `main`. Earlier versions (v4–v9) are kept only as history.
 
## What changed since v9
 
| Change | Type |
|---|---|
| **Live:** registration confirmations reach Notifications (their inbox endpoint is used when their template endpoint isn't there) | Additive (was "coming soon") |
| **Live:** staff/admin review of student resources: `GET /resources?status=pending`, `PUT /resources/{id}/status` | Additive (was "coming soon") |
| **New:** CORS, so other subsystems' web pages can read our events from the browser (`CORS_ALLOWED_ORIGINS`) | Additive |
| **Correction:** "my resources" is `GET /users/me/resources` (v9 wrote `/resources/mine`) | Documentation fix |
| **Correction:** resource fields are `submittedAt`, `reviewedAt`, `reviewNote` (v9 wrote `createdAt`) | Documentation fix |
| **Dropped from the plan:** `PUT` / `DELETE /events/{id}`, a separate "you got a seat" message, `GET /events/registered/{userId}`, `data`/`total` paging names | Not built (team decision) |
 
**Nothing was removed or renamed**, so v9 callers keep working. **No other subsystem has to change anything for v10.**
 
---
 
## Status at a glance
 
| Interface | Status |
|---|---|
| `GET /events` (paging, filters, keyword `q`), `GET /events/{id}`, `POST /events` | **Built** |
| `POST` / `DELETE` / `GET /events/{id}/register`, `PUT /events/{id}/register/reminder` | **Built** |
| `GET /users/{userId}/events/registered`, `GET /users/me/events/registered` | **Built** |
| `GET /registrations/reminders` (for Notifications) | **Built** |
| `POST` / `DELETE` / `GET /events/{id}/waitlist`, `PUT /events/{id}/capacity` | **Built** |
| `POST /session/login`, `GET /session/me` | **Built** |
| `GET` / `POST /opportunities`, `GET` / `PUT` / `DELETE /opportunities/{id}` | **Built** |
| `GET` / `POST /resources`, `PUT` / `DELETE /resources/{id}`, `PUT /resources/{id}/status`, `GET /users/me/resources` | **Built** |
| Real Shared Core login (`AUTH_MODE=shared-core`) | **Built** |
| Registration confirmation via Notifications | **Built** |
| CORS for browser reads of `/users/**` and `/events/**` | **Built** |
 
---
 
## Conventions
 
- **JSON** in and out. Dates are `YYYY-MM-DD`, times are 24-hour `HH:mm`, timestamps are `YYYY-MM-DDTHH:mm:ss`, all in GMU time (`America/New_York`).
- **User ids** are Shared Core's UUIDs. **Roles** are a lowercase list: `student`, `mentor`, `staff`, `admin`.
- **Paging** on every list: query `page` (≥ 1, default 1) and `pageSize` (1–50, default 20). Response:
```json
{ "items": [ ... ], "page": 1, "pageSize": 20, "totalCount": 42 }
```
  `totalCount` counts every match across all pages. No matches → `"items": []`, still `200`.
- **Errors** always look like this (all codes are listed at the end):
```json
{ "error": "Invalid filter", "code": "VALIDATION_ERROR", "detail": "to: must be on or after from" }
```
  `detail` lists **every** problem found, separated by `; `.
 
---
 
## Authentication
 
Protected requests send `Authorization: Bearer <token>`.
 
| Endpoint | Who can call it |
|---|---|
| `GET /events`, `GET /events/{id}` | **Anyone**, no token |
| `GET /opportunities`, `GET /opportunities/{id}` | **Anyone**, no token |
| `GET /resources` (approved only) | **Anyone**, no token |
| `POST /session/login` | **Anyone** (this is how you get a token) |
| `GET /session/me` | Any **logged-in** user |
| `POST` / `DELETE` / `GET /events/{id}/register`, `PUT /events/{id}/register/reminder` | Any **logged-in** user, only for **themselves** |
| `POST` / `DELETE /events/{id}/waitlist` | Any **logged-in** user, only for **themselves** |
| `GET /users/me/events/registered`, `GET /users/me/resources` | Any **logged-in** user (their own list) |
| `POST /resources` | Any **logged-in** user |
| `PUT` / `DELETE /resources/{id}` | Any **logged-in** user, only **their own** resource, only while `pending` |
| `GET /users/{userId}/events/registered` | The user **themselves**; **staff/admin** for anyone |
| `POST /events`, `PUT /events/{id}/capacity`, `GET /events/{id}/waitlist` | **staff** or **admin** |
| `POST /opportunities`, `PUT` / `DELETE /opportunities/{id}` | **staff** or **admin** |
| `GET /resources?status=pending` or `rejected`, `PUT /resources/{id}/status` | **staff** or **admin** |
| `GET /registrations/reminders` | **staff** or **admin** (Notifications calls it with a staff/admin token) |
 
### `AUTH_MODE`
 
| `AUTH_MODE` | Tokens are checked with | `POST /session/login` goes to |
|---|---|---|
| `fake` (default) | The 4 test tokens below | Our own 4 test users |
| `shared-core` | Shared Core's `GET {SHARED_CORE_URL}/auth/validate` | Shared Core's `POST {SHARED_CORE_URL}/auth/login` |
 
| Shared Core says | We return |
|---|---|
| `200 {"userId", "roles", "status": "active"}` | Request continues as that user |
| `401` (bad or expired token) | `401 UNAUTHORIZED` |
| `403`, or a `status` other than `active` | `403 ACCOUNT_SUSPENDED` |
| Any other error, or no answer within 2 seconds | `503 SERVICE_DOWN` |
 
### Test users
 
Same UUIDs, roles and password as Shared Core's seed users, so both modes line up.
 
| Email | Password | Test token (`fake` mode) | `userId` | Roles |
|---|---|---|---|---|
| jdoe@gmu.edu | `ChangeMe123!` | `student-token` | `00000000-0000-0000-0000-000000000003` | `student` |
| grad@gmu.edu | `ChangeMe123!` | `student2-token` | `00000000-0000-0000-0000-000000000004` | `student`, `mentor` |
| staff@gmu.edu | `ChangeMe123!` | `staff-token` | `00000000-0000-0000-0000-000000000002` | `staff` |
| admin@gmu.edu | `ChangeMe123!` | `admin-token` | `00000000-0000-0000-0000-000000000001` | `admin` |
 
### CORS
 
Browser pages from another subsystem's origin may call our API with `fetch`. CORS does **not** skip login: tokens are checked as usual. Server-to-server calls don't use CORS.
 
| | |
|---|---|
| **Paths** | `/users/**`, `/events/**` |
| **Methods** | `GET` (plus the browser's `OPTIONS` pre-check) |
| **Headers** | `Authorization`, `Content-Type` |
| **Allowed origins** | `CORS_ALLOWED_ORIGINS` (comma-separated). Default `http://localhost:8083` (Application Tracker). The integration compose sets `http://localhost:8083,http://localhost:9000` (Tracker, Admin) |
 
---
 
## Login
 
### `POST /session/login`
 
| | |
|---|---|
| **Auth** | No |
| **Body** | `{"email": "staff@gmu.edu", "password": "ChangeMe123!"}` |
 
Our website logs in here; in `shared-core` mode we pass the request to Shared Core. The password is never saved or logged. The path is `/session` because Shared Core owns `/auth/*`.
 
**`200 OK`**, same shape as Shared Core's login: `{ "token": "eyJhbGciOi...", "expiresIn": 3600 }`. In `fake` mode `token` is a test token.
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `email` or `password` missing or blank |
| 400 | `INVALID_JSON` | Body isn't valid JSON |
| 401 | `UNAUTHORIZED` | Wrong email or password (the message never says which) |
| 403 | `ACCOUNT_SUSPENDED` | *(shared-core)* suspended account |
| 503 | `SERVICE_DOWN` | *(shared-core)* Shared Core didn't answer within 2 seconds, or answered with an error |
 
### `GET /session/me`
 
**Auth:** any logged-in user. **`200 OK`:** `{ "userId": "00000000-0000-0000-0000-000000000002", "roles": ["staff"], "staff": true }`. `staff` is `true` for the `staff` **or** `admin` role. Errors: `401 UNAUTHORIZED`, `403 ACCOUNT_SUSPENDED`, `503 SERVICE_DOWN`.
 
---
 
## Events
 
### Event object
 
| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | set by server | |
| `eventTitle` | string | yes | Max 200 |
| `host` | string | yes | Max 200, e.g. `"Career Services"` |
| `date` | string | yes | `YYYY-MM-DD`, a real date |
| `time` | string | yes | `HH:mm`, a real time |
| `location` | string | yes | Max 200 |
| `category` | string | yes | `Internal`, `Career Fair`, `Workshop`, `Employer Info Session`, `Networking`, `Panel` (exact match) |
| `audience` | string | yes | Max 500. Display text, e.g. `"CS Majors, IT Majors"` |
| `format` | string | yes | `In-person` or `Virtual` (exact match) |
| `registerLink` | string (URL) | no | Max 500. Blank → `null` |
| `capacity` | integer | no | `0` = unlimited (default). Can't be negative |
| `registeredCount` | integer | set by server | Never above `capacity` when `capacity > 0` |
 
**Audience names** (used by `?audience=`, case ignored): `All Students`, `Freshmen`, `Sophomores`, `Juniors`, `Seniors`, `Graduate Students`, `Alumni`, `CS Majors`, `IT Majors`, `International Students`, `First-Generation Students`, `Staff`.
When an event is saved, `audience` is split on commas and each piece that matches a name above is linked for filtering. Pieces that don't match are not an error; they just aren't filterable.
 
### `GET /events` — list events
 
**Auth:** no. **Sorting:** `date`, then `time`, then `id`, earliest first. All filters are optional and combined with AND.
 
| Param | Format | Meaning |
|---|---|---|
| `page`, `pageSize` | see Conventions | Paging |
| `from` / `to` | `YYYY-MM-DD` | Events on or after / on or before this day |
| `category` | an allowed category | Only this category |
| `audience` | an audience name | Only events linked to it (unknown name → empty list) |
| `format` | `In-person` / `Virtual` | Only this format |
| `q` | text | Keyword in title, host, location, audience or category |
 
Examples: `GET /events?from=2026-12-01&to=2026-12-31&pageSize=50` · `GET /events?category=Workshop&format=Virtual` · `GET /events?q=resume`
 
**`200 OK`:** a page of Event objects.
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Bad `page`/`pageSize`; `from`/`to` not a real date; `to` before `from`; `category` or `format` not allowed |
 
**Tip for calendars:** ask for one date range with `pageSize=50` and keep asking `page=2, 3, …` until you have `totalCount` events.
 
### `GET /events/{id}` — one event
 
**Auth:** no. **`200 OK`:** one Event. Errors: `400 VALIDATION_ERROR` (`id` not a number), `404 NOT_FOUND`.
 
### `POST /events` — create an event
 
**Auth:** staff or admin. **Body:** an Event without `id` and `registeredCount` (ignored if sent).
**`201 Created`:** the saved Event, with its `id` and `registeredCount: 0`; text trimmed. Nothing is saved if any check fails.
 
| Status | `code` | When |
|---|---|---|
| 400 | `INVALID_JSON` | Empty body, invalid JSON, or a wrong type (e.g. `"capacity": "ten"`) |
| 400 | `VALIDATION_ERROR` | Missing/blank required field, too long, bad `date`/`time`, `category`/`format` not allowed, `capacity` < 0 |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `FORBIDDEN` | Not staff or admin |
 
---
 
## Registration
 
### `POST /events/{id}/register` — register
 
**Auth:** any logged-in user; no body (the user comes from the token).
**`201 Created`:** `{ "id": 12, "eventId": 3, "userId": "00000000-0000-0000-0000-000000000003", "createdAt": "2026-10-12T19:45:03", "remind": false }`. `registeredCount` goes up by 1. The seat check and the `+1` happen in one SQL statement, so two students can't both take the last seat.
After the registration is saved, a **confirmation** is sent to Notifications (see *Calls we make*). If that fails, the registration still succeeds.
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `id` isn't a number |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 404 | `NOT_FOUND` | No event with that `id` |
| 409 | `ALREADY_REGISTERED` | Already registered for this event |
| 409 | `EVENT_FULL` | `capacity > 0` and it's reached (the student can join the waitlist) |
 
### `DELETE /events/{id}/register` — cancel
 
**Auth:** any logged-in user (only their own). **`204 No Content`.** `registeredCount` goes down by 1, in one statement. If anyone is on the waitlist, the first person gets the freed seat.
Errors: `400 VALIDATION_ERROR`, `401`, `404 NOT_FOUND`, `404 NOT_REGISTERED` (not registered, e.g. already cancelled in another tab).
 
### `GET /events/{id}/register` — my status for one event
 
**Auth:** any logged-in user (answers for themselves). **`200 OK`:**
```json
{ "eventId": 3, "registered": false, "registeredAt": null, "remind": false,
  "waitlisted": true, "waitlistPosition": 2 }
```
Not registered and not waiting → `registered: false, registeredAt: null, remind: false, waitlisted: false, waitlistPosition: null`. `waitlistPosition` 1 = next in line.
Errors: `400 VALIDATION_ERROR`, `401`, `404 NOT_FOUND`.
 
### `PUT /events/{id}/register/reminder` — "remind me the day before"
 
**Auth:** any logged-in user (their own registration). **Body:** `{"remind": true}` or `{"remind": false}`. New registrations start with it **off**. This only saves the choice; Notifications sends the reminder (see `GET /registrations/reminders`).
**`200 OK`:** the updated status (same shape as `GET /events/{id}/register`).
Errors: `400 VALIDATION_ERROR` (`remind` missing), `400 INVALID_JSON`, `401`, `404 NOT_FOUND`, `404 NOT_REGISTERED`.
 
### `GET /users/{userId}/events/registered` — a user's registered events
 
Consumed by the **Application Tracker** calendar.
 
| | |
|---|---|
| **Path param** | `userId`: a UUID |
| **Auth** | The user themselves, or staff/admin |
| **Query** | `page`, `pageSize` |
| **Sorting** | `date`, then `time`, soonest first |
 
**`200 OK`:** a page of Event objects, each with an extra `registeredAt`.
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `userId` isn't a valid UUID; bad `page`/`pageSize` |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `FORBIDDEN` | A non-staff user asking for someone else's list |
 
### `GET /users/me/events/registered` — my registered events
 
Same as above, but the user comes from the token. Used by our **My events** calendar switch. Errors: `400 VALIDATION_ERROR`, `401`.
 
### `GET /registrations/reminders` — who wants a reminder (for Notifications)
 
| | |
|---|---|
| **Auth** | staff or admin |
| **Query** | `from`, `to`: `YYYY-MM-DDTHH:mm` (GMU time). Defaults: `from` = now, `to` = `from` + 24 h. `page`, `pageSize` |
| **Sorting** | Soonest event first |
 
**`200 OK`:** students who turned the reminder **on**, for events starting between `from` and `to`:
```json
{ "items": [
    { "registrationId": 41, "userId": "00000000-0000-0000-0000-000000000003",
      "eventId": 3, "eventTitle": "Resume Workshop", "date": "2026-12-03", "time": "15:00",
      "location": "Horizon Hall 2400", "registerLink": null } ],
  "page": 1, "pageSize": 20, "totalCount": 1 }
```
`registrationId` is unique per student + event, so Notifications can use it to avoid sending the same reminder twice. A student who turns the reminder off disappears from the list.
Errors: `400 VALIDATION_ERROR` (bad `from`/`to`, `to` before `from`, bad paging), `401`, `403 FORBIDDEN`.
 
---
 
## Waitlist
 
**How it works**
- An event with `capacity > 0` is **full** when `registeredCount >= capacity`. Unlimited events (`0`) never have a waitlist.
- After `409 EVENT_FULL`, a student can join with `POST /events/{id}/waitlist`. Seats are given **first come, first served**.
- A seat opens when a registered student **cancels**, or staff/admin **raise the capacity**. The first person in line is then registered **automatically**, and a registration confirmation is sent to Notifications for them.
- No one is ever registered over capacity, and capacity can't be set below the number already registered.
### `POST /events/{id}/waitlist` — join
 
**Auth:** any logged-in user. **`201 Created`:** the user's status (same shape as `GET /events/{id}/register`), e.g. `waitlisted: true, waitlistPosition: 1`.
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `id` isn't a number |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 404 | `NOT_FOUND` | No event with that `id` |
| 409 | `ALREADY_REGISTERED` | Already registered |
| 409 | `ALREADY_WAITLISTED` | Already on this waitlist |
| 409 | `SPOTS_AVAILABLE` | The event isn't full (or is unlimited): register instead |
 
### `DELETE /events/{id}/waitlist` — leave
 
**Auth:** any logged-in user. **`204 No Content`.** Everyone behind moves up one place.
Errors: `401`, `404 NOT_FOUND`, `404 NOT_WAITLISTED` (not on the waitlist; this also happens if the student was **just given a seat**, so check `GET /events/{id}/register`).
 
### `GET /events/{id}/waitlist` — see the line
 
**Auth:** staff or admin. **`200 OK`** (not paginated; first in line first):
```json
{ "eventId": 3, "capacity": 30, "registeredCount": 30,
  "waitlist": [ { "position": 1, "userId": "00000000-0000-0000-0000-000000000003", "joinedAt": "2026-11-17T09:30:00" } ],
  "justAccepted": [] }
```
Only `userId` is returned; names and emails live in Shared Core. `justAccepted` is always `[]` here.
Errors: `400 VALIDATION_ERROR`, `401`, `403 FORBIDDEN`, `404 NOT_FOUND`.
 
### `PUT /events/{id}/capacity` — change capacity
 
**Auth:** staff or admin. **Body:** `{"capacity": 35}` (`0` = unlimited, which lets everyone waiting in). Open seats go to the next people in line, in one transaction.
**`200 OK`:** the updated waitlist (same shape as above); `justAccepted` lists who just got a seat, in order.
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `capacity` missing, negative, or lower than `registeredCount`; `id` isn't a number |
| 400 | `INVALID_JSON` | Body isn't valid JSON |
| 401 / 403 / 404 | `UNAUTHORIZED` / `FORBIDDEN` / `NOT_FOUND` | No token / a student / no such event |
 
---
 
## Resources
 
### Resource object
 
| Field | Type | Set by | Notes |
|---|---|---|---|
| `id` | integer | server | |
| `title` | string | submitter | **Required**, max 200 |
| `description` | string | submitter | Optional, max 1000 |
| `type` | string | submitter | **Required**: `Resume & Cover Letter`, `Interview Questions`, `Salary Negotiation`, `Elevator Pitch`, `Application Tips`, `Practice Tools` |
| `industry` | string | submitter | Optional, max 100 |
| `link` | string (URL) | submitter | Optional, max 500, must start with `http://` or `https://` |
| `majors` | array of strings | submitter | **At least one** audience name (case ignored), e.g. `["CS Majors"]` or `["All Students"]` |
| `sharedBy` | string | server | `"Career Services"` for staff/admin; for students the name they typed, or `"Student submission"` |
| `status` | string | server | `pending`, `approved` or `rejected`. A `status` in a submit body is ignored |
| `userId` | UUID | server | Who submitted it. **Only shown to staff/admin** (`null` for everyone else) |
| `reviewNote` | string | reviewer | The reviewer's note to the student. **Only shown to staff/admin** in the directory (`null` there for everyone else) |
| `submittedAt` | string | server | When it was submitted |
| `reviewedAt` | string | server | When it was last reviewed, or `null` |
 
### `GET /resources` — the directory (and the review queue)
 
**Sorting:** newest first.
 
| Param | Meaning |
|---|---|
| `page`, `pageSize` | Paging |
| `q` | Keyword in title, description, type or industry (max 100) |
| `major` | That audience's resources **plus** `All Students` ones (unknown name → empty list) |
| `type` | One of the types above |
| `status` | Left out or `approved`: the public directory (**anyone**). `pending` or `rejected`: the review queue (**staff/admin only**) |
 
**`200 OK`:** a page of Resource objects.
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Bad paging, unknown `type` or `status`, `q` too long |
| 403 | `FORBIDDEN` | `status=pending` or `rejected` without a staff/admin token |
 
### `POST /resources` — share a resource
 
**Auth:** any logged-in user. **Body:** `title`, `type`, `majors` (required); `description`, `industry`, `link`, `sharedBy` (optional).
**`201 Created`:** the saved Resource. **Students:** `status: "pending"`; it appears in the directory only after approval. **Staff/admin:** `status: "approved"`, `sharedBy: "Career Services"`, in the directory right away.
Errors: `400 VALIDATION_ERROR` (every problem listed in `detail`), `400 INVALID_JSON`, `401`.
 
### `PUT /resources/{id}` — edit my pending resource
 
**Auth:** logged in, **own** resource, only while `pending`. **Body:** same fields as `POST`. **`200 OK`:** the edited Resource (still `pending`).
 
### `DELETE /resources/{id}` — delete my pending resource
 
**Auth:** logged in, **own** resource, only while `pending`. **`204 No Content`.**
 
Errors for both:
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | *(PUT)* same checks as `POST`; `id` isn't a number |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `FORBIDDEN` | Someone else's resource |
| 404 | `NOT_FOUND` | No resource with that `id` |
| 409 | `NOT_PENDING` | Already approved or rejected, so it can't change |
 
The owner and `pending` checks happen in the same statement as the change, so an approval and an edit at the same moment can't both win.
 
### `PUT /resources/{id}/status` — review a resource
 
**Auth:** staff or admin. **Body:** `{"status": "approved" | "rejected" | "pending", "note": "optional, max 500"}`. `pending` puts it back **on hold** (the student can edit it again). Any status can be changed again later, e.g. an approved resource whose link broke can be put back on hold.
**`200 OK`:** the updated Resource, with `reviewNote` and `reviewedAt`.
Errors: `400 VALIDATION_ERROR` (`status` missing or not allowed, `note` too long), `400 INVALID_JSON`, `401`, `403 FORBIDDEN`, `404 NOT_FOUND`.
 
### `GET /users/me/resources` — my submissions
 
**Auth:** any logged-in user. Everything they shared, **any status**, newest first, including the reviewer's note. **`200 OK`:** a page of Resource objects. Errors: `400 VALIDATION_ERROR`, `401`.
 
---
 
## Job and internship postings
 
### Opportunity object
 
| Field | Type | Notes |
|---|---|---|
| `id` | integer | Set by server |
| `title` | string | **Required**, max 200 |
| `employer` | string | **Required**, max 200 |
| `type` | string | **Required**: `Internship`, `Full-time` or `On-campus` |
| `description` | string | **Required**, max 2000 |
| `link` | string (URL) | **Required**, max 500, must start with `http://` or `https://`. Students apply there (no applications through our platform) |
| `deadline` | string | **Required**, `YYYY-MM-DD`, can't be in the past |
| `datePosted` | string | Set by server |
 
| Endpoint | Auth | Answer |
|---|---|---|
| `GET /opportunities?q=&type=&includeClosed=&page=&pageSize=` | Anyone | `200` page. Past-deadline postings are hidden unless `includeClosed=true`. `q` searches title, employer, description and type |
| `GET /opportunities/{id}` | Anyone | `200` one posting, or `404 NOT_FOUND` |
| `POST /opportunities` | staff or admin | `201` the saved posting |
| `PUT /opportunities/{id}` | staff or admin | `200` the updated posting |
| `DELETE /opportunities/{id}` | staff or admin | `204` |
 
Errors: `400 VALIDATION_ERROR` (every bad field listed), `400 INVALID_JSON`, `401`, `403 FORBIDDEN`, `404 NOT_FOUND`.
 
---
 
## Calls we make to other subsystems
 
| To | Call | When | If it fails |
|---|---|---|---|
| **Shared Core** | `GET {SHARED_CORE_URL}/auth/validate` | Every protected request (`shared-core` mode) | `503 SERVICE_DOWN` |
| **Shared Core** | `POST {SHARED_CORE_URL}/auth/login` | `POST /session/login` (`shared-core` mode) | `503 SERVICE_DOWN` |
| **Notifications** | Registration confirmation (below) | After a registration, or when a waitlisted student gets a seat | Registration still succeeds; we log a warning |
 
**Registration confirmation**, server to server at `NOTIFICATIONS_URL` (2-second timeout):
1. **First:** `POST /api/notifications/template`
   `{ "templateId": "registration", "userId": "<UUID>", "params": { "title", "date", "time", "link" }, "title": null }`
2. **If that answers `404`** (it isn't on Notifications' `main` yet), the same message goes to their inbox:
   `POST /api/inbox/notifications`
```json
{ "title": "Registration confirmed: Mock Technical Interviews",
  "message": "You have successfully registered for Mock Technical Interviews on Tuesday, Nov 3, 2026 at 2:00 PM.",
  "notificationType": "Events" }
```
   Their inbox has no `userId`, so these messages show in one shared inbox.
3. **Any other error, or no answer:** nothing else is tried; registering still succeeds.
 
**Reminders:** we don't send them. Notifications reads `GET /registrations/reminders`.
 
---
 
## Settings
 
| Variable | Default | What it does |
|---|---|---|
| `DB_URL`, `DB_USER`, `DB_PASSWORD` | `jdbc:postgresql://localhost:5432/events`, `postgres`, `dev` | Our database |
| `AUTH_MODE` | `fake` | `fake` or `shared-core` |
| `SHARED_CORE_URL` | `http://localhost:8081` | Where Shared Core runs. In the integration compose: `http://shared-core:8080` |
| `NOTIFICATIONS_URL` | `http://localhost:8082` | Where Notifications runs. In the integration compose: `http://notifications:8080` |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:8083` | Browser origins allowed to read `/users/**` and `/events/**` |
 
---
 
## Errors: all codes
 
| Status | `code` | Meaning |
|---|---|---|
| 400 | `VALIDATION_ERROR` | A param or field is missing or wrong (`detail` lists every problem) |
| 400 | `INVALID_JSON` | The body isn't valid JSON, or a value has the wrong type |
| 401 | `UNAUTHORIZED` | No, invalid or expired token; wrong email/password |
| 403 | `FORBIDDEN` | Logged in, but not allowed (wrong role, or someone else's data) |
| 403 | `ACCOUNT_SUSPENDED` | *(shared-core)* the account is suspended |
| 404 | `NOT_FOUND` | No such event, resource or posting, or no such URL |
| 404 | `NOT_REGISTERED` | Not registered for this event |
| 404 | `NOT_WAITLISTED` | Not on this event's waitlist |
| 405 | `METHOD_NOT_ALLOWED` | That HTTP method isn't supported on this URL |
| 409 | `ALREADY_REGISTERED` | Already registered for this event |
| 409 | `EVENT_FULL` | No seats left (join the waitlist) |
| 409 | `ALREADY_WAITLISTED` | Already on this waitlist |
| 409 | `SPOTS_AVAILABLE` | Event isn't full: register instead of joining the waitlist |
| 409 | `NOT_PENDING` | The resource was already reviewed, so it can't be edited or deleted |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |
| 503 | `SERVICE_DOWN` | *(shared-core)* Shared Core didn't answer |
 
---