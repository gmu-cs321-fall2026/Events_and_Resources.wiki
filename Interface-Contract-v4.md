# Subsystem 3 — Interface Contract v4
 
**Subsystem:** Career Events & Resources
**Version:** v4 (Sprint 3) · **Last updated:** 2026-10-27
**Repo:** `gmu-cs321-fall2026/Events_and_Resources` (branch `main`)
 
> Any change to this page is posted here within 48 hours (SOW §6).
 
## What changed since v3
 
| Change | Type |
|---|---|
| **Live:** `GET /events` with filters `from`, `to`, `category`, `audience`, `format` | Additive (was planned) |
| **Live:** `GET /events/{id}` | Additive (was planned) |
| **Live:** `POST /events` (staff only), returns the full saved Event | Additive (was in progress) |
| **New:** fixed list of audience names used by `?audience=` (see *Allowed values*) | Additive |
| `category` is now also enforced by the database (`categories` lookup table) | Clarification (same allowed values as v3) |
| Open question "fixed list or free text for `audience`?" answered: **both** (see below) | Clarification |
 
**Nothing was removed or renamed**, so v3 callers keep working. Subsystem 2 doesn't need to change anything for v4.
 
---
 
## Status at a glance
 
| Interface | Status |
|---|---|
| Standard error format `{"error", "code", "detail"}` | **Built** (`main`) |
| Auth check (401 / 403) with test tokens | **Built** (`main`) |
| `GET /events` (paging + filters) | **Built** (`main`) |
| `GET /events/{id}` | **Built** (`main`) |
| `POST /events` | **Built** (`main`) |
| `POST /events/{id}/register` | **Built** (`main`) |
| `GET /users/{userId}/events/registered` | **Built** (`main`) |
| CI: GitHub Actions on every PR into `main` | **Built** (`main`) |
| Docker: whole service (API + page + PostgreSQL) via `docker compose up --build` | **Built** (`main`) |
| Keyword search `?q=` on `GET /events` | **Planned** |
| `PUT /events/{id}`, `DELETE /events/{id}` | **Planned** |
| `GET /resources`, `GET /opportunities` | **Planned**. Database tables exist, no endpoints yet |
| Real Shared Core auth instead of test tokens | **Planned** |
 
**After pulling v4:** `schema.sql` added new tables. Recreate your database once:
```
docker rm -f events-db
docker run --name events-db -e POSTGRES_PASSWORD=dev -e POSTGRES_DB=events -p 5432:5432 -d postgres:17
```
Then from `backend/`: `./mvnw spring-boot:run` → `http://localhost:8080`. Tables, categories, audiences, and seven sample events (Oct–Dec 2026) are created at startup.
**Or run everything with Docker** (no Java needed): from the repo root, `docker compose up --build` → `http://localhost:8080`. See [[Docker and Architecture]].
 
---
 
## Authentication *(unchanged from v2)*
 
Protected requests send `Authorization: Bearer <token>`.
 
| Endpoint | Who can call it |
|---|---|
| `GET /events`, `GET /events/{id}` | **Anyone**, no token needed |
| `POST /events/{id}/register` | Any **logged-in** user |
| `GET /users/{userId}/events/registered` | Logged-in user for **their own** `userId`; **staff/admin** for anyone |
| `POST /events` | **Career Services Staff** only |
| `PUT /events/{id}`, `DELETE /events/{id}` *(planned)* | **Career Services Staff** only |
 
Test tokens until Shared Core's `/auth/validate` is ready: `student-token` (student, id 7), `student2-token` (student, id 8), `staff-token` (staff, id 1).
 
---
 
## Event object *(unchanged from v3)*
 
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
 
## `GET /events` — list events *(now live)*
 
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
 
**Examples**
```
GET /events?category=Workshop&format=Virtual       virtual workshops
GET /events?from=2026-10-27&to=2026-11-02          events that week
GET /events?audience=CS%20Majors                   events for CS Majors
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
 
## `GET /events/{id}` — one event *(now live)*
 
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
 
## `POST /events` — create an event *(now live)*
 
| | |
|---|---|
| **Method** | POST |
| **Auth required** | **Career Services Staff only** (401 without a token, 403 for other roles) - will update authentication for Admin (Admin currently 403) |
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
| 403 | `FORBIDDEN` | User isn't Career Services Staff |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |
 
Nothing is saved when any check fails.
 
---
 
## `POST /events/{id}/register` *(unchanged from v3)*
 
Auth: any logged-in user. No body; the user comes from the token.
`201` → `{ "id", "eventId", "userId", "createdAt" }`, and the event's `registeredCount` goes up by 1.
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `id` isn't a number |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 404 | `NOT_FOUND` | No event with that `id` |
| 409 | `ALREADY_REGISTERED` | Already registered for this event |
| 409 | `EVENT_FULL` | `capacity > 0` and it's reached |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |
 
The seat check and the `+1` happen in one database statement, so two users can't both take the last seat.
 
---
 
## `GET /users/{userId}/events/registered` *(unchanged from v3)*
 
Consumed by **Subsystem 2** for its calendar view. Auth: the user themselves, or staff/admin. Params `page`, `pageSize` as above. Sorted soonest first.
`200` → `{ "items": [Event + "registeredAt"], "page", "pageSize", "totalCount" }`.
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `userId`, `page`, or `pageSize` isn't a number or is out of range |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `FORBIDDEN` | A non-staff user asking for someone else's list |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |
 
---
 
## Errors: format and all codes *(unchanged)*
 
```json
{"error": "Invalid filter", "code": "VALIDATION_ERROR", "detail": "to: must be on or after from"}
```
 
| Status | `code` |
|---|---|
| 400 | `VALIDATION_ERROR`, `INVALID_JSON` |
| 401 | `UNAUTHORIZED` |
| 403 | `FORBIDDEN` |
| 404 | `NOT_FOUND` (unknown event, or a URL that doesn't exist) |
| 405 | `METHOD_NOT_ALLOWED` |
| 409 | `ALREADY_REGISTERED`, `EVENT_FULL` |
| 500 | `INTERNAL_ERROR` |
 
---
 
## Open questions for the team
 
| Question | Today's behavior |
|---|---|
| Should `POST /events` reject audience names that aren't on the list? | Accepted and saved; just not linked for filtering |
| Do we keep `registerLink`, now that the pop-up doesn't show it? | Stored, not displayed |
| `PUT`/`DELETE /events/{id}` aren't built yet: a student gets `403` (auth runs first), staff get `405` | Fine until Sprint 3's edit/delete lands |
 
## Planned changes (additive, won't break v4 callers)
 
| Sprint | Change |
|---|---|
| 3 | `GET /events?q=` keyword search (Browse search bar) |
| 3 | `PUT /events/{id}`, `DELETE /events/{id}` (staff only) |
| 3 | `GET /resources`, `GET /opportunities` (paged, with search and filters) |
| 3 | Registration confirmation via Notifications `POST /notifications/dispatch`; cancel registration |
| 2–3 | Test tokens replaced by Shared Core's `/auth/validate` |
 