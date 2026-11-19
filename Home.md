<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Subsystem 3 — Interface Contract v8</h1>
<p><strong>Subsystem:</strong> Career Events &amp; Resources<br>
<strong>Version:</strong> v8 (Sprint 5) · <strong>Last updated:</strong> 2026-11-19<br>
<strong>Repo:</strong> <code>gmu-cs321-fall2026/Events_and_Resources</code> · matches <code>main</code> at PR #34 (keyword search: branch <code>Cindy</code>)</p>
<blockquote>
<p>Any change to this page is posted here within 48 hours.
v8 follows [[Interface Contract v6]] (there was no published v7). Full details of anything marked <em>(unchanged)</em> are in [[Interface Contract v6]], [[Interface contract v5]] and [[Interface Contract v4]].</p>
</blockquote>
<h2>What changed since v6</h2>

Change | Who | Type
-- | -- | --
New: POST /session/login: email + password → token (website login, works in both AUTH_MODEs) | Additive
New: GET /session/me: who does this token belong to? → userId, roles, staff  | Additive
New: PUT /events/{id}/register/reminder: turn "remind me the day before" on/off | Additive
New: GET /registrations/reminders: who turned on a reminder, for Notifications to read (staff/admin token) | Additive
New: GET /users/me/events/registered: the logged-in user's own registered events, for the "My events" calendar | Additive
New: POST /events/{id}/waitlist, DELETE /events/{id}/waitlist: join / leave the waitlist of a full event | Additive
New: GET /events/{id}/waitlist, PUT /events/{id}/capacity: see the waitlist, change capacity; open seats go to the waitlist automatically, staff or admin (MASON-19) | Additive
New: GET /events?q=resume: keyword search in title, host, location, audience and category | Additive
New: GET/POST /opportunities, GET/PUT/DELETE /opportunities/{id}: job and internship postings | Additive
New fields remind, waitlisted, waitlistPosition in GET /events/{id}/register; remind in the POST /events/{id}/register response | Additive
Behavior: cancelling a registration (DELETE /events/{id}/register) gives the freed seat to the first person on the waitlist | Behavior
New error codes: ALREADY_WAITLISTED, SPOTS_AVAILABLE (409), NOT_WAITLISTED (404) | Additive
Database: registrations.remind column, new waitlist table (both added automatically) | Internal
Website: login bar; staff buttons follow the user's real roles; Docker image starts logged out | Internal (no API change)

</body></html><!--EndFragment-->
</body>
</html># Subsystem 3 — Interface Contract v8

**Subsystem:** Career Events & Resources
**Version:** v8 (Sprint 5) · **Last updated:** 2026-11-19
**Repo:** `gmu-cs321-fall2026/Events_and_Resources` · matches `main` at PR #34 (keyword search: branch `Cindy`)

> Any change to this page is posted here within 48 hours.
> v8 follows [[Interface Contract v6]] (there was no published v7). Full details of anything marked *(unchanged)* are in [[Interface Contract v6]], [[Interface contract v5]] and [[Interface Contract v4]].

## What changed since v6

| Change | Who | Type |
|---|---|---|
| **New:** `POST /session/login`: email + password → token (website login, works in both `AUTH_MODE`s) | Additive |
| **New:** `GET /session/me`: who does this token belong to? → `userId`, `roles`, `staff` | Additive |
| **New:** `PUT /events/{id}/register/reminder`: turn "remind me the day before" on/off | Additive |
| **New:** `GET /registrations/reminders`: who turned on a reminder, for Notifications to read (staff/admin token) | Additive |
| **New:** `GET /users/me/events/registered`: the logged-in user's own registered events, for the "My events" calendar | Additive |
| **New:** `POST /events/{id}/waitlist`, `DELETE /events/{id}/waitlist`: join / leave the waitlist of a full event | Additive |
| **New:** `GET /events/{id}/waitlist`, `PUT /events/{id}/capacity`: see the waitlist, change capacity; open seats go to the waitlist automatically, staff or admin | Additive |
| **New:** `GET /events?q=resume`: keyword search in title, host, location, audience and category | Additive |
| **New:** `GET/POST /opportunities`, `GET/PUT/DELETE /opportunities/{id}`: job and internship postings | Additive |
| **New fields** `remind`, `waitlisted`, `waitlistPosition` in `GET /events/{id}/register`; `remind` in the `POST /events/{id}/register` response | Additive |
| **Behavior:** cancelling a registration (`DELETE /events/{id}/register`) gives the freed seat to the first person on the waitlist | Yasmin | Behavior |
| **New error codes:** `ALREADY_WAITLISTED`, `SPOTS_AVAILABLE` (409), `NOT_WAITLISTED` (404) | Additive |
| **Database:** `registrations.remind` column, new `waitlist` table (both added automatically) | Internal |
| Website: login bar; staff buttons follow the user's real roles; Docker image starts **logged out** | Internal (no API change) |

**Nothing was removed or renamed**, so v6 callers keep working. **No other subsystem has to change anything for v8.**
**Notifications:** we don't post reminders to you; you read `GET /registrations/reminders` when you're ready to send them. See [[Reminders](https://claude.ai/chat/eca987cb-e3c1-4b91-aa32-d72c57d54f0a#get-registrationsreminders--who-wants-a-reminder-new)](#get-registrationsreminders--who-wants-a-reminder-new).

---

## Status at a glance

| Interface | Status |
|---|---|
| `GET /events` (paging + filters), `GET /events/{id}`, `POST /events` | **Built** (`main`) *(unchanged)* |
| `GET /events?q=` keyword search | **Built** (branch `Cindy`) *(new)* |
| `POST` / `DELETE` / `GET /events/{id}/register` (with `remind`, `waitlisted`) | **Built** (`main`) |
| `PUT /events/{id}/register/reminder`, `GET /registrations/reminders` | **Built** (`main`) *(new)* |
| `POST /session/login`, `GET /session/me` | **Built** (`main`) *(new)* |
| `GET /users/{userId}/events/registered`, `GET /users/me/events/registered` | **Built** (`main`) |
| `GET/POST /opportunities`, `GET/PUT/DELETE /opportunities/{id}` | **Built** (`main`) *(new)* |
| `POST` / `DELETE` / `GET /events/{id}/waitlist`, `PUT /events/{id}/capacity` | **Built** (`main`) *(new)* |
| Real Shared Core login (`AUTH_MODE=shared-core`) | **Built** (`main`) *(unchanged)* |
| `GET /resources`, student submissions | **Coming soon** |
| Staff approval of student resources | **Coming soon** |
| `PUT` / `DELETE /events/{id}` | **Coming soon** |
| Registration confirmation / "you got a spot" via Notifications | **Coming soon** |

**Database:** after pulling v8, restart the backend (`docker compose up --build`). `schema.sql` adds the `remind` column (`ADD COLUMN IF NOT EXISTS`) and the `waitlist` table (`CREATE TABLE IF NOT EXISTS`) by itself, so **no need to recreate your database**.

---

## Authentication

Protected requests send `Authorization: Bearer <token>`.

| Endpoint | Who can call it |
|---|---|
| `GET /events`, `GET /events/{id}` | **Anyone**, no token needed |
| `GET /opportunities`, `GET /opportunities/{id}` *(new)* | **Anyone**, no token needed |
| `POST /session/login` *(new)* | **Anyone** (this is how you get a token) |
| `GET /session/me` *(new)* | Any **logged-in** user |
| `POST /events/{id}/register` | Any **logged-in** user |
| `DELETE /events/{id}/register`, `GET /events/{id}/register` | Any **logged-in** user (only **their own** registration) |
| `PUT /events/{id}/register/reminder` *(new)* | Any **logged-in** user (only **their own** registration) |
| `POST /events/{id}/waitlist`, `DELETE /events/{id}/waitlist` *(new)* | Any **logged-in** user (only **themselves**) |
| `GET /users/me/events/registered` *(new)* | Any **logged-in** user (their own list) |
| `GET /users/{userId}/events/registered` | The user **themselves**; **staff/admin** for anyone |
| `GET /events/{id}/waitlist` *(new)* | **staff** or **admin** (not public, even though it's a GET) |
| `PUT /events/{id}/capacity` *(new)* | **staff** or **admin** |
| `GET /registrations/reminders` *(new)* | **staff** or **admin** (Notifications calls it with a staff/admin token) |
| `POST /events`, `PUT` / `DELETE /events/{id}` *(coming soon)* | **staff** or **admin** |
| `POST /opportunities`, `PUT` / `DELETE /opportunities/{id}` *(new)* | **staff** or **admin** |

### `AUTH_MODE` *(unchanged from v6)*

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

## `GET /events?q=` — keyword search *(new)*

Same endpoint, paging, response and errors as in [[Interface Contract v6]], with one more optional filter:

| Query param | Example | What it does |
|---|---|---|
| `q` | `?q=resume` | Events with the word in the title, host, location, audience or category. Works together with the other filters (`from`, `to`, `category`, `audience`, `format`) |

---

## `POST /session/login` — log in *(new)*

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

## `GET /session/me` — who am I? *(new)*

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

## `PUT /events/{id}/register/reminder` — set a reminder *(new)*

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

## `GET /registrations/reminders` — who wants a reminder *(new)*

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
- A student finds out they got a seat through `GET /events/{id}/register` (`registered` becomes `true`), and the event appears in their registered events. No notification is sent yet (see [[Open questions](https://claude.ai/chat/eca987cb-e3c1-4b91-aa32-d72c57d54f0a#open-questions)](#open-questions)).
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

## `/opportunities` — job and internship posting

| Endpoint | Auth | Answer |
|---|---|---|
| `GET /opportunities?q=&type=&page=&pageSize=` | Anyone | `200` `{ items, page, pageSize, totalCount }` |
| `GET /opportunities/{id}` | Anyone | `200` one posting, or `404 NOT_FOUND` |
| `POST /opportunities` | staff or admin | the saved posting |
| `PUT /opportunities/{id}` | staff or admin | the updated posting |
| `DELETE /opportunities/{id}` | staff or admin | no body |

A posting: `{ id, title, employer, type, description, link, deadline, datePosted }`. `type` is `Internship`, `Full-time` or `On-campus`.

---

## Changed responses *(additive)*

**`GET /events/{id}/register`** now includes `remind`, `waitlisted` and `waitlistPosition`:
```json
{ "eventId": 3, "registered": false, "registeredAt": null, "remind": false,
  "waitlisted": true, "waitlistPosition": 2 }
```
- Not registered and not waiting → `"registered": false, "registeredAt": null, "remind": false, "waitlisted": false, "waitlistPosition": null`.
- `waitlistPosition` 1 = next to get a seat.
- Errors unchanged from [[Interface Contract v6]].

**`POST /events/{id}/register`** (`201 Created`) now includes `remind`, always `false` for a new registration:
```json
{ "id": 12, "eventId": 3, "userId": "00000000-0000-0000-0000-000000000003",
  "createdAt": "2026-10-12T19:45:03", "remind": false }
```
Errors unchanged from [[Interface contract v5]].

**`DELETE /events/{id}/register`**: response unchanged (`204`). New behavior: the freed seat goes to the first person on the waitlist, if anyone is waiting.

---

## Calls we make to other subsystems

| To | Call | When | If it fails |
|---|---|---|---|
| **Shared Core** | `GET {SHARED_CORE_URL}/auth/validate` | Every protected request (`shared-core` mode) | `503 SERVICE_DOWN` |
| **Shared Core** | `POST {SHARED_CORE_URL}/auth/login` *(new)* | `POST /session/login` (`shared-core` mode) | `503 SERVICE_DOWN` |
| **Notifications** | *none right now* | Reminders are read by Notifications. `NotificationsClient` (`POST /api/notifications/template`) is kept for the coming registration confirmation and "you got a spot" messages | — |

### Assumptions (no answer yet)

| Assumption | Asked | If it changes |
|---|---|---|
| Notifications runs on port **8082** locally (theirs and ours both default to 8080) | Notifications, Shared Core | Set `NOTIFICATIONS_URL` |
| Shared Core runs as `shared-core:8081` in the combined docker-compose | Shared Core | Set `SHARED_CORE_URL` |
| The gateway routes `/session/*` to us | Shared Core | We rename the path before the freeze |

---

## Settings

| Variable | Default | What it does |
|---|---|---|
| `AUTH_MODE` | `fake` | `fake` or `shared-core` *(unchanged)* |
| `SHARED_CORE_URL` | `http://localhost:8081` (Docker: `http://host.docker.internal:8081`) | Where Shared Core runs *(unchanged)* |
| `NOTIFICATIONS_URL` *(new)* | `http://localhost:8082` (Docker: `http://host.docker.internal:8082`) | Where Notifications runs (for the coming confirmations) |
| `VITE_DEV_TOKEN` (website build) | *(empty)* **changed** | Empty = start logged out and use the login bar. A test token (fake mode only) starts already logged in. Was `student-token` |

---

## Errors: format and all codes

Format unchanged: `{"error": "...", "code": "...", "detail": "..."}`. **New codes in v8 are marked.**

| Status | `code` |
|---|---|
| 400 | `VALIDATION_ERROR`, `INVALID_JSON` |
| 401 | `UNAUTHORIZED` |
| 403 | `FORBIDDEN`, `ACCOUNT_SUSPENDED` |
| 404 | `NOT_FOUND`, `NOT_REGISTERED`, `NOT_WAITLISTED` *(new)* |
| 405 | `METHOD_NOT_ALLOWED` |
| 409 | `ALREADY_REGISTERED`, `EVENT_FULL`, `ALREADY_WAITLISTED` *(new)*, `SPOTS_AVAILABLE` *(new)* |
| 500 | `INTERNAL_ERROR` |
| 503 | `SERVICE_DOWN` |

---

## Planned changes before the freeze

All additive: v8 callers keep working.

| Change | Why | For |
|---|---|---|
| **Pagination:** every list also returns `data` + `total`, next to `items` + `totalCount` | Shared Core's `conventions.md` standard. `items`/`totalCount` stay until the Integration Sprint | Everyone; Tracker reads `items` today |
| **Second path:** `GET /events/registered/{userId}`, same as `GET /users/{userId}/events/registered` | Shared Core's gateway owns `/users` | Tracker, Shared Core |
| **CORS** for the Tracker's calendar page | Their page calls us from another origin | Tracker (waiting on their page's URL) |
| Registration confirmation via `POST /api/notifications/template` (`registration`) | SOW: confirmation on registering | Notifications |
| "You got a spot" message when someone moves off the waitlist (`waitlist_promoted` template) | MASON-18: "student can get an update on that waitlisted spot" | Notifications |
| `GET /resources` live; student submit; staff approve (`pending` / `approved` / `rejected`) | MASON-7, MASON-11 | Admin |
| `PUT` / `DELETE /events/{id}` (staff or admin) | — | — |

## Open questions

| Question | For |
|---|---|
| Will you read `GET /registrations/reminders` on a timer? Which staff/admin token will you use to call it? | Notifications |
| Can you add `userId` to the template request and deliver to that user's inbox? | Notifications |
| Can you add a `waitlist_promoted` template (params: `title`, `date`, `time`, `location`)? | Notifications |
| Should Notifications get a message when a student **cancels**? *(from v6)* | Notifications |
| Will your moderation queue read `GET /resources?status=pending`, and will you call `PUT /resources/{id}/status` when an admin decides? | Admin |
| Does your admin dashboard want waitlist numbers (e.g. waiting count per event) for reporting? | Admin |
| Your calendar still sends user `"7"`, `student-token`, and a relative URL. When can you switch to UUIDs, real tokens and our URL? What origin should our CORS allow? | Application Tracker |
| When will the combined docker-compose exist, and what service names and ports should each team use? | Shared Core |
| Notifications' real path is `/api/notifications/template`, but your docs list `/notifications/dispatch`. Which will the gateway route? | Shared Core, Notifications |