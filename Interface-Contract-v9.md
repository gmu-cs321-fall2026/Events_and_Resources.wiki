<html><head></head><body><h1>Subsystem 3 — Interface Contract v9</h1>
<p><strong>Subsystem:</strong> Career Events &amp; Resources<br>
<strong>Version:</strong> v9 (Sprint 5, feature freeze) · <strong>Last updated:</strong> 2026-11-24<br>
<strong>Repo:</strong> <code>gmu-cs321-fall2026/Events_and_Resources</code> · matches <code>main</code></p>
<blockquote>
<p>Any change to this page is posted here within 48 hours.
v9 only adds the <strong><code>/resources</code> endpoints</strong> (MASON-7, MASON-11, MASON-12). Everything else is unchanged from [[Interface Contract v8]].</p>
</blockquote>
<h2>What changed since v8</h2>

Change | Type
-- | --
Live: GET /resources: the public directory of approved resources, with search and filters (MASON-12) | Additive (was "coming soon")
New: POST /resources: share a resource. Students' resources start pending; staff/admin posts are approved right away (MASON-7) | Additive
New: GET /users/me/resources: the logged-in user's own resources, every status, with the reviewer's note (MASON-7) | Additive
New: PUT /resources/{id}, DELETE /resources/{id}: edit / delete your own resource while it's pending (MASON-7) | Additive
New: GET /resources?status=pending\|approved\|rejected: the review queue, staff/admin only (MASON-11) | Additive
New: PUT /resources/{id}/status: approve, deny or put back on hold, with an optional note (MASON-11) | Additive
New error code: 409 NOT_PENDING | Additive
Database: new columns on resource (UUID user_id, title, description, resource_type, industry, created_at, updated_at, reviewed_by, reviewed_at, review_note) | Internal, added automatically
Dropped: PUT / DELETE /events/{id} and the waitlist_promoted message (both "planned" in v8, neither is a requirement) | Plan change, nothing to update
Website: navigation bar with Home / Events / Resources / Jobs & Internships tabs | Internal (no API change)


**Nothing was removed or renamed**, so v8 callers keep working. **No other subsystem has to change anything for v9.**
 
---
 
## All endpoints at a glance
 
| Endpoint | Who can call it | Section |
|---|---|---|
| `GET /events`, `GET /events/{id}` | Anyone | Events |
| `POST /events` | staff, admin | Events |
| `POST` / `DELETE` / `GET /events/{id}/register` | Logged in (own registration) | Registration |
| `PUT /events/{id}/register/reminder` | Logged in (own registration) | Reminders |
| `GET /registrations/reminders` | staff, admin (Notifications) | Reminders |
| `GET /users/{userId}/events/registered` | The user, or staff/admin | Registered events |
| `GET /users/me/events/registered` | Logged in | Registered events |
| `POST` / `DELETE /events/{id}/waitlist` | Logged in (themselves) | Waitlist |
| `GET /events/{id}/waitlist`, `PUT /events/{id}/capacity` | staff, admin | Waitlist |
| `POST /session/login`, `GET /session/me` | Anyone / logged in | Login |
| `GET /opportunities`, `GET /opportunities/{id}` | Anyone | Opportunities |
| `POST /opportunities`, `PUT` / `DELETE /opportunities/{id}` | staff, admin | Opportunities |
| `GET /resources` (approved) | Anyone | Resources |
| `GET /resources?status=pending\|rejected`, `PUT /resources/{id}/status` | staff, admin | Resources |
| `POST /resources`, `GET /users/me/resources` | Logged in | Resources |
| `PUT` / `DELETE /resources/{id}` | Logged in (own, while pending) | Resources |
 
Protected requests send `Authorization: Bearer <token>`. "Logged in" = any valid token (student, mentor, staff or admin). Showing or hiding buttons on our website is only a convenience; every endpoint checks the role itself.
 
---
 
## Login and test users
 
### `AUTH_MODE`: who checks tokens
 
| `AUTH_MODE` | Tokens are checked with | Logins (`POST /session/login`) go to |
|---|---|---|
| `fake` (default) | The 4 test tokens below | Our own `FakeLoginClient` (the 4 seed users) |
| `shared-core` | Shared Core's `GET {SHARED_CORE_URL}/auth/validate` | Shared Core's `POST {SHARED_CORE_URL}/auth/login` |
 
### Test users
 
Same UUIDs, roles and password as Shared Core's seed users, so logging in works the same way in both modes.
 
| Email | Password | Test token (`fake` mode) | `userId` | Roles |
|---|---|---|---|---|
| jdoe@gmu.edu | `ChangeMe123!` | `student-token` | `00000000-0000-0000-0000-000000000003` | `student` |
| grad@gmu.edu | `ChangeMe123!` | `student2-token` | `00000000-0000-0000-0000-000000000004` | `student`, `mentor` |
| staff@gmu.edu | `ChangeMe123!` | `staff-token` | `00000000-0000-0000-0000-000000000002` | `staff` |
| admin@gmu.edu | `ChangeMe123!` | `admin-token` | `00000000-0000-0000-0000-000000000001` | `admin` |
 
---
 
 
## `POST /session/login` — log in
 
| | |
|---|---|
| **Method** | POST |
| **Auth required** | No |
| **Body** | `{"email": "staff@gmu.edu", "password": "ChangeMe123!"}` |
 
Our website logs in here instead of calling Shared Core directly: in Docker the website is served by our backend, which already knows `SHARED_CORE_URL`. The password is passed on once and never saved or logged. The path is `/session`, not `/auth`, because Shared Core owns `/auth/*` in the gateway.
 
**Response `200 OK`**, the same shape as Shared Core's `POST /auth/login`:
```json
{ "token": "eyJhbGciOi...", "expiresIn": 3600 }
```
In `fake` mode, `token` is one of the test tokens (e.g. `staff-token`).
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `email` or `password` missing or blank |
| 400 | `INVALID_JSON` | The body isn't valid JSON |
| 401 | `UNAUTHORIZED` | Wrong email or password (the message never says which) |
| 403 | `ACCOUNT_SUSPENDED` | *(shared-core mode)* the account is suspended |
| 503 | `SERVICE_DOWN` | *(shared-core mode)* Shared Core didn't answer within 2 seconds, or answered with an error |
 
---
 
## `GET /session/me` — who am I?
 
| | |
|---|---|
| **Method** | GET |
| **Auth required** | Any logged-in user |
 
The website calls this right after logging in, to know which buttons to show. Showing or hiding a button is only a convenience: every staff-only endpoint still checks the role itself.
 
**Response `200 OK`**
```json
{ "userId": "00000000-0000-0000-0000-000000000002", "roles": ["staff"], "staff": true }
```
`staff` is `true` for the `staff` **or** `admin` role.
 
| Status | `code` | When |
|---|---|---|
| 401 | `UNAUTHORIZED` | No, invalid or expired token |
| 403 | `ACCOUNT_SUSPENDED` | *(shared-core mode)* suspended account |
| 503 | `SERVICE_DOWN` | *(shared-core mode)* Shared Core didn't answer |
 
---
 
## Lists and paging
 
Every list answers in the same shape: `{ "items": [...], "page": 1, "pageSize": 20, "totalCount": 57 }`.
`page` ≥ 1 (default 1), `pageSize` 1–50 (default 20). `totalCount` counts every match across all pages. No matches → `"items": []`, `"totalCount": 0`, still `200`.
 
**Tip for calendars** (our CalendarPage does this): ask for one date range with `GET /events?from=YYYY-MM-DD&to=YYYY-MM-DD&pageSize=50`, and keep asking for `page=2, 3, …` until you have `totalCount` events.
 
---
 
## Event object
 
| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | set by server | |
| `eventTitle` | string | yes | Max 200 chars |
| `host` | string | yes | Max 200 chars, e.g. `"Career Services"` |
| `date` | string | yes | `YYYY-MM-DD`, must be a real date |
| `time` | string | yes | 24-hour `HH:mm`, must be a real time |
| `location` | string | yes | Max 200 chars |
| `category` | string | yes | One of the categories below (exact match) |
| `audience` | string | yes | Max 500 chars. Display text, e.g. `"CS Majors, IT Majors"` |
| `format` | string | yes | `In-person` or `Virtual` (exact match) |
| `registerLink` | string (URL) | no | Max 500 chars. Blank → `null` |
| `capacity` | integer | no | `0` = unlimited (default). Can't be negative |
| `registeredCount` | integer | set by server | Starts at `0`. Never above `capacity` when `capacity > 0` |
 
### Allowed values
 
**`category`** (exact match): `Internal`, `Career Fair`, `Workshop`, `Employer Info Session`, `Networking`, `Panel`
 
**`format`** (exact match): `In-person`, `Virtual`
 
**Audience names** (used by `?audience=`; upper/lower case ignored):
`All Students`, `Freshmen`, `Sophomores`, `Juniors`, `Seniors`, `Graduate Students`, `Alumni`, `CS Majors`, `IT Majors`, `International Students`, `First-Generation Students`, `Staff`
 
### How `audience` works
 
- The `audience` **field** stays free text, so the event pop-up shows exactly what staff typed.
- When an event is created, the text is split on commas and each piece that matches an audience name above is linked to the event. `"CS Majors, IT Majors"` → linked to both.
- Pieces that don't match a name are **not an error**. The event still saves, but it won't appear under that `?audience=` filter.
---
 
## `GET /events` — list events
 
| | |
|---|---|
| **Method** | GET |
| **Auth required** | No |
| **Sorting** | By `date`, then `time`, then `id`, earliest first |
 
**Query params** (all optional, combined with AND)
 
| Param | Format | Meaning |
|---|---|---|
| `page` | integer ≥ 1, default 1 | Which page |
| `pageSize` | integer 1–50, default 20 | Events per page |
| `from` | `YYYY-MM-DD` | Events on or after this day |
| `to` | `YYYY-MM-DD` | Events on or before this day |
| `category` | one allowed category | Only this category |
| `audience` | an audience name | Only events linked to this audience (case ignored) |
| `format` | `In-person` or `Virtual` | Only this format |
| `q` | text | Keyword in the title, host, location, audience or category (case ignored) |
 
**Examples**
```
GET /events?category=Workshop&format=Virtual       virtual workshops
GET /events?from=2026-10-27&to=2026-11-02          events that week
GET /events?audience=CS%20Majors                   events for CS Majors
GET /events?q=resume                               "resume" anywhere in the event
```
 
**Response `200 OK`**
```json
{
  "items": [
    {
      "id": 3,
      "eventTitle": "Capital One Tech Talk",
      "host": "Capital One",
      "date": "2026-10-22",
      "time": "17:30",
      "location": "Johnson Center",
      "category": "Employer Info Session",
      "audience": "All Students",
      "format": "Virtual",
      "registerLink": null,
      "capacity": 1,
      "registeredCount": 0
    }
  ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 1
}
```
`totalCount` counts every event that matches the filters, across all pages. No matches (including an audience name that isn't on the list) → `"items": []`, `"totalCount": 0`, still `200`.
 
**Errors**
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `page` < 1 or not a number; `pageSize` outside 1–50 or not a number; `from`/`to` not a real `YYYY-MM-DD` date; `to` before `from`; `category` or `format` not an allowed value. `detail` lists every bad param, e.g. `"from: must be a real date in YYYY-MM-DD format; format: must be one of In-person, Virtual"` |
| 405 | `METHOD_NOT_ALLOWED` | Any method other than GET or POST on `/events` |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |
 
---
 
## `GET /events/{id}` — one event
 
| | |
|---|---|
| **Method** | GET |
| **Auth required** | No |
| **Path param** | `id`: the event's id (integer) |
 
**Response `200 OK`**: one Event object (same shape as an item above).
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `id` isn't a number, e.g. `/events/abc` |
| 404 | `NOT_FOUND` | No event with that `id` |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |
 
---
## `POST /events` — create an event
 
| | |
|---|---|
| **Method** | POST |
| **Auth required** | **staff** or **admin** (401 without a token, 403 for other roles) |
| **Request body** | An Event **without** `id` and `registeredCount` (if sent, they're ignored) |
 
**Request**
```json
{
  "eventTitle": "Resume Workshop",
  "host": "Career Services",
  "date": "2026-10-20",
  "time": "15:00",
  "location": "Horizon Hall 2400",
  "category": "Workshop",
  "audience": "All Students",
  "format": "In-person",
  "registerLink": null,
  "capacity": 30
}
```
 
**Response `201 Created`**: the saved Event with its new `id` and `registeredCount: 0`. Text fields come back with leading/trailing spaces trimmed.
 
| Status | `code` | When |
|---|---|---|
| 400 | `INVALID_JSON` | Body is empty, not valid JSON, or a value has the wrong type (e.g. `"capacity": "ten"`) |
| 400 | `VALIDATION_ERROR` | A required field is missing or blank; a text field is too long; `date`/`time` not real or wrong format; `category` or `format` not allowed; `capacity` < 0. `detail` lists every bad field, e.g. `"eventTitle: required; capacity: cannot be negative (use 0 for unlimited)"` |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `FORBIDDEN` | User isn't staff or admin |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |
 
Nothing is saved when any check fails.
 
---
 
## `POST /events/{id}/register` — register
 
| | |
|---|---|
| **Method** | POST |
| **Auth required** | Any logged-in user. No body; the user comes from the token |
 
**Response `201 Created`**, and the event's `registeredCount` goes up by 1. `remind` is always `false` for a new registration.
```json
{ "id": 12, "eventId": 3, "userId": "00000000-0000-0000-0000-000000000003",
  "createdAt": "2026-10-12T19:45:03", "remind": false }
```
After the registration is saved, we send a **confirmation through Notifications** (see **Calls we make to other subsystems**). If Notifications is down, registering still succeeds.
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `id` isn't a number |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `ACCOUNT_SUSPENDED` | *(shared-core mode)* the account is suspended |
| 404 | `NOT_FOUND` | No event with that `id` |
| 409 | `ALREADY_REGISTERED` | Already registered for this event |
| 409 | `EVENT_FULL` | `capacity > 0` and it's reached. The student can join the waitlist |
| 503 | `SERVICE_DOWN` | *(shared-core mode)* Shared Core didn't answer |
 
The seat check and the `+1` happen in one database statement, so two users can't both take the last seat.
 
---
 
## `DELETE /events/{id}/register` — cancel registration
 
| | |
|---|---|
| **Method** | DELETE |
| **Auth required** | Any logged-in user |
| **Path param** | `id`: the event's id (integer) |
| **Body** | None. The user comes from the token, so you can only cancel your own registration |
 
**Response `204 No Content`**, empty body. The event's `registeredCount` goes down by 1.
 
```
DELETE /events/3/register
Authorization: Bearer student-token
```
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `id` isn't a number |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `ACCOUNT_SUSPENDED` | *(shared-core mode)* suspended account |
| 404 | `NOT_FOUND` | No event with that `id` |
| 404 | `NOT_REGISTERED` | You aren't registered for this event (e.g. already cancelled in another tab) |
| 503 | `SERVICE_DOWN` | *(shared-core mode)* Shared Core didn't answer |
 
The delete and the `-1` happen in one database statement, so a double-click can't lower the count twice. **The freed seat goes to the first person on the waitlist**, if anyone is waiting.
 
---
 
## `GET /events/{id}/register` — am I registered?
 
| | |
|---|---|
| **Method** | GET |
| **Auth required** | Any logged-in user (their own status) |
 
The event pop-up calls this when it opens, to show **Register**, **Cancel registration** or the waitlist buttons.
 
**Response `200 OK`**
```json
{ "eventId": 3, "registered": false, "registeredAt": null, "remind": false,
  "waitlisted": true, "waitlistPosition": 2 }
```
- Not registered and not waiting → `"registered": false, "registeredAt": null, "remind": false, "waitlisted": false, "waitlistPosition": null`.
- `waitlistPosition` 1 = next to get a seat.
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `id` isn't a number |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `ACCOUNT_SUSPENDED` | *(shared-core mode)* suspended account |
| 404 | `NOT_FOUND` | No event with that `id` |
| 503 | `SERVICE_DOWN` | *(shared-core mode)* Shared Core didn't answer |
 
---
 
## `PUT /events/{id}/register/reminder` — set a reminder
 
| | |
|---|---|
| **Method** | PUT |
| **Auth required** | Any logged-in user |
| **Path param** | `id`: the event's id (integer) |
| **Body** | `{"remind": true}` to turn the reminder on, `{"remind": false}` to turn it off |
 
The user comes from the token, so you can only change **your own** reminder. New registrations start with the reminder **off**. This only saves the choice; Notifications sends the reminder (see `GET /registrations/reminders`).
 
**Response `200 OK`**, the updated status (same shape as `GET /events/{id}/register`):
```json
{ "eventId": 3, "registered": true, "registeredAt": "2026-10-30T17:05:12", "remind": true,
  "waitlisted": false, "waitlistPosition": null }
```
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `remind` missing from the body, or `id` isn't a number |
| 400 | `INVALID_JSON` | The body isn't valid JSON |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `ACCOUNT_SUSPENDED` | *(shared-core mode)* suspended account |
| 404 | `NOT_FOUND` | No event with that `id` |
| 404 | `NOT_REGISTERED` | You aren't registered for this event |
| 503 | `SERVICE_DOWN` | *(shared-core mode)* Shared Core didn't answer |
 
---
 
## `GET /registrations/reminders` — who wants a reminder
 
Notifications reads this list, decides when to send each reminder, and remembers which ones it already sent.
 
| | |
|---|---|
| **Method** | GET |
| **Auth required** | staff or admin |
| **Query** | `from`, `to`: `YYYY-MM-DDTHH:mm` in GMU time (`America/New_York`). Left out: `from` = now, `to` = `from` + 24 hours. `page` (default 1), `pageSize` (default 20, max 50) |
| **Sorting** | Soonest event first |
 
Example: `GET /registrations/reminders?from=2026-11-20T09:00&to=2026-11-21T09:00`
 
**Response `200 OK`**: students who turned the reminder **on**, for events starting between `from` and `to`:
```json
{
  "items": [
    { "registrationId": 41, "userId": "00000000-0000-0000-0000-000000000003",
      "eventId": 3, "eventTitle": "Resume Workshop", "date": "2026-11-21", "time": "08:30",
      "location": "Horizon Hall", "registerLink": null }
  ],
  "page": 1, "pageSize": 20, "totalCount": 1
}
```
- `registrationId` is unique per student + event, so Notifications can use it to avoid sending the same reminder twice.
- `date` and `time` use the same format as our Event object, in GMU local time.
- A student who turns the reminder off disappears from the list.
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `from`/`to` not `YYYY-MM-DDTHH:mm`, `to` before `from`, or `page`/`pageSize` out of range |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `FORBIDDEN` | Not staff or admin |
 
---
 
## `GET /users/{userId}/events/registered` — a user's registered events
 
Used by the **Application & Readiness Tracker** for its calendar view.
 
| | |
|---|---|
| **Path param** | `userId`: **a UUID**, e.g. `00000000-0000-0000-0000-000000000003` |
| **Auth** | The user themselves, or staff/admin |
| **Query params** | `page`, `pageSize` |
| **Sorting** | By event `date`, then `time`, soonest first |
 
**Response `200 OK`**: `{ "items": [Event + "registeredAt"], "page", "pageSize", "totalCount" }`
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `userId` isn't a valid UUID; `page`/`pageSize` out of range |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `FORBIDDEN` | A non-staff user asking for someone else's list |
| 403 | `ACCOUNT_SUSPENDED` | *(shared-core mode)* suspended account |
| 503 | `SERVICE_DOWN` | *(shared-core mode)* Shared Core didn't answer |
 
---
 
## `GET /users/me/events/registered` — my registered events
 
| | |
|---|---|
| **Method** | GET |
| **Auth required** | Any logged-in user |
| **Query** | `page` (default 1), `pageSize` (default 20, max 50) |
 
The same list as `GET /users/{userId}/events/registered`, but the user comes from the token, so the website doesn't need to know its own `userId`. Used by the **My events** switch on our calendar.
 
**Response `200 OK`**: `{ "items": [...], "page", "pageSize", "totalCount" }`, items in the same shape as `GET /users/{userId}/events/registered` (including `date`, `time`, `registeredAt`).
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `page` or `pageSize` out of range |
| 401 | `UNAUTHORIZED` | No or invalid token |
 
---
 
## How the waitlist works
 
- An event with `capacity > 0` is **full** when `registeredCount >= capacity`. `capacity` 0 means unlimited, and an unlimited event never has a waitlist.
- When `POST /events/{id}/register` answers `409 EVENT_FULL`, the student can join the waitlist with `POST /events/{id}/waitlist`.
- People get seats **first come, first served** (in the order they joined).
- **A seat opens in two ways**, and the first person in line is registered **automatically**, with no extra step:
  1. Staff/admin **raise the capacity** (`PUT /events/{id}/capacity`), e.g. 30 → 35 lets in up to 5 people from the waitlist.
  2. A registered student **cancels** (`DELETE /events/{id}/register`).
- "Override a waitlisted spot" = staff/admin raise the capacity. **No one is ever registered over capacity**, and capacity can't be set below the people already registered.
- - A student who gets a seat also gets the registration confirmation through Notifications, and `GET /events/{id}/register` shows `registered: true`. Notifications has no "you got a spot" template yet, so we use `registration` (see Open questions).
- Handing out a seat locks the event row (`SELECT ... FOR UPDATE`), so a new registration can't take a seat ahead of the waitlist.
---
 
## `POST /events/{id}/waitlist` — join the waitlist
 
| | |
|---|---|
| **Method** | POST |
| **Auth required** | Any logged-in user |
| **Path param** | `id`: the event's id (integer) |
| **Body** | none |
 
**Response `201 Created`**, the user's status (same shape as `GET /events/{id}/register`):
```json
{ "eventId": 3, "registered": false, "registeredAt": null, "remind": false,
  "waitlisted": true, "waitlistPosition": 1 }
```
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `id` isn't a number |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 404 | `NOT_FOUND` | No event with that `id` |
| 409 | `ALREADY_REGISTERED` | You're already registered for this event |
| 409 | `ALREADY_WAITLISTED` | You're already on this event's waitlist |
| 409 | `SPOTS_AVAILABLE` | The event isn't full (or is unlimited): register instead |
 
---
 
## `DELETE /events/{id}/waitlist` — leave the waitlist
 
| | |
|---|---|
| **Method** | DELETE |
| **Auth required** | Any logged-in user |
| **Path param** | `id`: the event's id (integer) |
 
**Response `204 No Content`.** Everyone behind you moves up one place.
 
| Status | `code` | When |
|---|---|---|
| 401 | `UNAUTHORIZED` | No or invalid token |
| 404 | `NOT_FOUND` | No event with that `id` |
| 404 | `NOT_WAITLISTED` | You aren't on the waitlist. This also happens if you were **just given a seat**, so check `GET /events/{id}/register` |
 
---
 
## `GET /events/{id}/waitlist` — see an event's waitlist
 
| | |
|---|---|
| **Method** | GET |
| **Auth required** | staff or admin |
| **Path param** | `id`: the event's id (integer) |
| **Sorting** | First in line first (`position` 1, 2, 3…) |
 
**Response `200 OK`**
```json
{
  "eventId": 3,
  "capacity": 30,
  "registeredCount": 30,
  "waitlist": [
    { "position": 1, "userId": "00000000-0000-0000-0000-000000000003", "joinedAt": "2026-11-17T09:30:00" },
    { "position": 2, "userId": "00000000-0000-0000-0000-000000000004", "joinedAt": "2026-11-17T09:41:12" }
  ],
  "justAccepted": []
}
```
- Not paginated: one event's waitlist is short, and staff need the whole line in order.
- Only `userId` (Shared Core's UUID). Names and emails live in Shared Core.
- `justAccepted` is always `[]` here (it's filled by `PUT /events/{id}/capacity`).
- Empty waitlist → `"waitlist": []`, still `200`.
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `id` isn't a number |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `FORBIDDEN` | A student |
| 404 | `NOT_FOUND` | No event with that `id` |
 
---
 
## `PUT /events/{id}/capacity` — change capacity
 
| | |
|---|---|
| **Method** | PUT |
| **Auth required** | staff or admin |
| **Path param** | `id`: the event's id (integer) |
| **Body** | `{"capacity": 35}`. `0` = unlimited (lets **everyone** on the waitlist in) |
 
After saving, every open seat goes to the next person in line, in one transaction.
 
**Response `200 OK`**: the updated waitlist (same shape as `GET /events/{id}/waitlist`). `justAccepted` lists who just moved from the waitlist into a seat, in order.
 
Example: capacity 30, 30 registered, 1 person waiting. Send `{"capacity": 35}`:
```json
{
  "eventId": 3,
  "capacity": 35,
  "registeredCount": 31,
  "waitlist": [],
  "justAccepted": ["00000000-0000-0000-0000-000000000003"]
}
```
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `capacity` missing or negative (`detail`: `capacity`); lower than `registeredCount` (we never remove registered students); `id` isn't a number |
| 400 | `INVALID_JSON` | The body isn't valid JSON |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `FORBIDDEN` | A student |
| 404 | `NOT_FOUND` | No event with that `id` |
 
---
 
## `/opportunities` — job and internship postings
 
| Endpoint | Auth | Answer |
|---|---|---|
| `GET /opportunities?q=&type=&includeClosed=&page=&pageSize=` | Anyone | `200` `{ items, page, pageSize, totalCount }` |
| `GET /opportunities/{id}` | Anyone | `200` one posting, or `404 NOT_FOUND` |
| `POST /opportunities` | staff or admin | the saved posting |
| `PUT /opportunities/{id}` | staff or admin | the updated posting |
| `DELETE /opportunities/{id}` | staff or admin | no body |
 
A posting: `{ id, title, employer, type, description, link, deadline, datePosted }`. `type` is `Internship`, `Full-time` or `On-campus`. By default, postings past their `deadline` are hidden; `includeClosed=true` shows them too.
 
---
 
## Resource object
 
| Field | Type | Set by | Notes |
|---|---|---|---|
| `id` | integer | server | |
| `title` | string | submitter | **Required**, max 200 |
| `description` | string | submitter | Optional, max 2000 |
| `type` | string | submitter | **Required**. One of `Resume & Cover Letter`, `Interview Questions`, `Salary Negotiation`, `Elevator Pitch`, `Application Tips`, `Practice Tools` (exact match) |
| `industry` | string | submitter | Optional, max 100, e.g. `"Technology"` |
| `link` | string (URL) | submitter | Optional, max 500, must start with `http://` or `https://` |
| `majors` | array of strings | submitter | **1 to 12** audience names from the `audiences` table, e.g. `["CS Majors"]` or `["All Students"]` |
| `sharedBy` | string | server | `"Career Services"` for staff/admin, `"Student submission"` for students |
| `status` | string | server | `pending`, `approved` or `rejected`. A `status` sent in a `POST`/`PUT /resources` body is ignored |
| `userId` | UUID string | server (from the token) | Who shared it. **`null` in the public directory** |
| `reviewNote` | string | staff/admin | The reviewer's note, e.g. why it was denied. **`null` in the public directory** |
| `submittedAt` | string | server | `YYYY-MM-DDTHH:mm:ss` |
| `reviewedAt` | string | server | When staff/admin last changed the status; `null` until then |
 
**Example** (as the student who shared it sees it in `GET /users/me/resources`)
```json
{
  "id": 6,
  "title": "My Capital One interview tips",
  "description": "What the technical round covered and how I prepared.",
  "type": "Interview Questions",
  "industry": "Technology",
  "link": "https://example.com/tips",
  "majors": ["CS Majors"],
  "sharedBy": "Student submission",
  "status": "rejected",
  "userId": "00000000-0000-0000-0000-000000000003",
  "reviewNote": "Please link to the original article instead of a copy.",
  "submittedAt": "2026-11-20T01:45:12",
  "reviewedAt": "2026-11-21T09:10:00"
}
```
 
---
 
## `GET /resources` — the resource directory / review queue *(new in v9)*
 
| | |
|---|---|
| **Method** | GET |
| **Auth required** | No for approved resources; **staff/admin** for `status=pending` or `rejected` |
| **Sorting** | Approved: newest first. Pending / rejected: **oldest first**, so nobody waits forever |
 
| Query param | Format | Meaning |
|---|---|---|
| `page`, `pageSize` | integer | Same rules as `GET /events` (default 1 and 20, max 50) |
| `q` | text, max 100 | Keyword in the title, description, type or industry (case ignored) |
| `major` | an audience name | That audience's resources |
| `type` | one of the types above | Only that type |
| `status` | `approved` (default), `pending`, `rejected` | Which list. Anything but `approved` needs staff/admin |
 
Examples: `GET /resources?major=CS%20Majors&type=Interview%20Questions` · `GET /resources?status=pending` (staff)
 
**Response `200 OK`**: `{ "items": [Resource, ...], "page", "pageSize", "totalCount" }`. In the public list (`approved`), `userId` and `reviewNote` are `null`.
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `page`/`pageSize` out of range, unknown `type` or `status`, `q` longer than 100 characters |
| 401 | `UNAUTHORIZED` | `status=pending`/`rejected` with no or an invalid token |
| 403 | `FORBIDDEN` | `status=pending`/`rejected` from a student |
 
---
 
## `POST /resources` — share a resource *(new in v9, MASON-7)*
 
| | |
|---|---|
| **Method** | POST |
| **Auth required** | Any logged-in user |
| **Body** | `title`, `type`, `majors` (required); `description`, `industry`, `link` (optional). Other fields are ignored |
 
```json
{
  "title": "My Capital One interview tips",
  "type": "Interview Questions",
  "industry": "Technology",
  "link": "https://example.com/tips",
  "description": "What the technical round covered.",
  "majors": ["CS Majors"]
}
```
 
**Response `201 Created`**: the saved Resource.
- **Students:** `status` is `pending` and `sharedBy` is `"Student submission"`. It shows in `GET /resources` only after staff approve it.
- **Staff / admin:** `status` is `approved` and `sharedBy` is `"Career Services"`; it's in the directory right away.
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Missing/too-long `title`, missing or unknown `type`, no `majors` or an unknown audience name, bad `link`. `detail` lists every problem, e.g. `"title: required; link: must start with http:// or https://"` |
| 400 | `INVALID_JSON` | The body isn't valid JSON |
| 401 | `UNAUTHORIZED` | No or invalid token |
 
---
 
## `GET /users/me/resources` — my submissions *(new in v9, MASON-7)*
 
| | |
|---|---|
| **Method** | GET |
| **Auth required** | Any logged-in user |
| **Query** | `page` (default 1), `pageSize` (default 20, max 50) |
| **Sorting** | Newest first |
 
Every resource the logged-in user shared, **whatever its status**, including `reviewNote`. This is how a student sees whether their resource was approved or denied, and why.
 
**Response `200 OK`**: `{ "items": [Resource, ...], "page", "pageSize", "totalCount" }`
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `page` or `pageSize` out of range |
| 401 | `UNAUTHORIZED` | No or invalid token |
 
---
 
## `PUT /resources/{id}` and `DELETE /resources/{id}` — edit / delete my pending resource *(new in v9, MASON-7)*
 
| | |
|---|---|
| **Method** | `PUT` (body: same fields as `POST /resources`) or `DELETE` |
| **Auth required** | Any logged-in user, only **their own** resource |
 
`PUT` replaces `title`, `type`, `description`, `industry`, `link` and `majors`; `sharedBy` and `status` don't change. **Response:** `PUT` → `200 OK` with the edited Resource (still `pending`); `DELETE` → `204 No Content`.
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | *(PUT)* same field checks as `POST`; `id` isn't a number |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `FORBIDDEN` | The resource belongs to someone else |
| 404 | `NOT_FOUND` | No resource with that `id` |
| 409 | `NOT_PENDING` | The resource was already approved or rejected, so it can't change |
 
The owner and `pending` checks happen in the same database statement as the change, so an approval and an edit at the same moment can't both win.
 
---
 
## `PUT /resources/{id}/status` — review a resource *(new in v9, MASON-11)*
 
| | |
|---|---|
| **Method** | PUT |
| **Auth required** | staff or admin |
| **Body** | `{"status": "approved" \| "rejected" \| "pending", "note": "..."}` |
 
```json
{ "status": "rejected", "note": "Please link to the original article instead of a copy." }
```
 
- `approved` = posted in the public directory. `rejected` = denied. `pending` = put back on hold (the student can edit it again).
- `note` is optional (max 500) and the student sees it in `GET /users/me/resources`.
- A status can be changed again later, e.g. to take down an approved resource whose link broke.
**Response `200 OK`**: the updated Resource, with `reviewNote` and `reviewedAt` set.
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `status` missing or not one of the three, `note` over 500 characters |
| 400 | `INVALID_JSON` | The body isn't valid JSON |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `FORBIDDEN` | Not staff or admin |
| 404 | `NOT_FOUND` | No resource with that `id` |
 
---
 
## Calls we make to other subsystems
 
| To | Call | When | If it fails |
|---|---|---|---|
| **Shared Core** | `GET {SHARED_CORE_URL}/auth/validate` | Every protected request (`shared-core` mode) | `503 SERVICE_DOWN` |
| **Shared Core** | `POST {SHARED_CORE_URL}/auth/login` | `POST /session/login` (`shared-core` mode) | `503 SERVICE_DOWN` |
| **Notifications** | `POST {NOTIFICATIONS_URL}/api/notifications/template` with `{"templateId": "registration", "userId", "params": {"title", "date", "time", "link"}}` | After a registration is saved: `POST /events/{id}/register`, or a waitlisted student gets a seat. Sent only after the database commit | Registration still succeeds (`201`); we log a warning. 2 s timeout, no retry |
 
### Assumptions (no answer yet)
 
| Assumption | Asked | If it changes |
|---|---|---|
| Notifications runs on port **8082** locally (theirs and ours both default to 8080) | Notifications, Shared Core | Set `NOTIFICATIONS_URL` |
| Shared Core runs as `shared-core:8081` in the combined docker-compose | Shared Core | Set `SHARED_CORE_URL` |
| The gateway routes `/session/*` to us | Shared Core | We'd rename the path |
 
---
 
## Settings
 
| Variable | Default | What it does |
|---|---|---|
| `AUTH_MODE` | `fake` | `fake` or `shared-core` |
| `SHARED_CORE_URL` | `http://localhost:8081` (Docker: `http://host.docker.internal:8081`) | Where Shared Core runs |
| `NOTIFICATIONS_URL` | `http://localhost:8082` (Docker: `http://host.docker.internal:8082`) | Where Notifications runs (registration confirmations) |
| `VITE_DEV_TOKEN` (website build) | *(empty)* | Empty = start logged out and use the login bar. A test token (fake mode only) starts already logged in |
 
---
 
## Errors: format and all codes
 
Every error answers with `{"error": "...", "code": "...", "detail": "..."}`. `detail` lists every problem at once, e.g. `"title: required; link: must start with http:// or https://"`.
 
| Status | `code` |
|---|---|
| 400 | `VALIDATION_ERROR`, `INVALID_JSON` |
| 401 | `UNAUTHORIZED` |
| 403 | `FORBIDDEN`, `ACCOUNT_SUSPENDED` |
| 404 | `NOT_FOUND`, `NOT_REGISTERED`, `NOT_WAITLISTED` |
| 405 | `METHOD_NOT_ALLOWED` |
| 409 | `ALREADY_REGISTERED`, `EVENT_FULL`, `ALREADY_WAITLISTED`, `SPOTS_AVAILABLE`, `NOT_PENDING` *(new in v9)* |
| 500 | `INTERNAL_ERROR` |
| 503 | `SERVICE_DOWN` |
 
---
 
## Open questions
 
| Question | For |
|---|---|
| Will your moderation dashboard read `GET /resources?status=pending` and call `PUT /resources/{id}/status` (staff/admin token) when an admin decides? | Admin |
| Should a student get a notification when their resource is approved or rejected? If so, which template? | Notifications |
| Will you read `GET /registrations/reminders` on a timer? Which staff/admin token will you use? | Notifications |
| Does your admin dashboard want waitlist numbers (e.g. waiting count per event) for reporting? | Admin |
| When can your calendar switch to UUIDs, real tokens and our URL? What origin should our CORS allow? | Application Tracker |
| When will the combined docker-compose exist, and what service names and ports should each team use? | Shared Core |
| Notifications' real path is `/api/notifications/template`, but your docs list `/notifications/dispatch`. Which will the gateway route? | Shared Core, Notifications |
 