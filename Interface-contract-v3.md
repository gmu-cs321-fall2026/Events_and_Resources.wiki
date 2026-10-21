**Subsystem:** Career Events & Resources
**Version:** v3 (Sprint 3) · **Last updated:** 2026-10-20
**Repo:** `gmu-cs321-fall2026/Events_and_Resources` (branch `main`)
 
> Any change to this page is posted here within 48 hours (SOW §6).
 
## What changed since v2
 
| Change | Type |
|---|---|
| **Renamed:** Event field `tag` → `category` (same allowed values) | ⚠️ **Breaking** |
| **New Event fields:** `audience`, `format` | Additive |
| `capacity` and `registeredCount` are now part of every Event the frontend creates and shows | Clarification (fields existed in v2) |
| `GET /users/{userId}/events/registered` items now use `category` and include `audience`, `format` | ⚠️ **Breaking** (because of the rename) |
 
**Who this breaks:** anything that reads `tag`. That includes **Subsystem 2 (Application & Readiness Tracker)**, which reads our registered-events list. They need to read `category` instead. This page must be posted for them within 48 hours.
 
---
 
## Status at a glance
 
| Interface | Status |
|---|---|
| Standard error format `{"error", "code", "detail"}` | **Built** (`main`) |
| Auth check (401 / 403) with test tokens | **Built** (`main`) |
| `POST /events/{id}/register` | **Built** (`main`) |
| `GET /users/{userId}/events/registered` | **Built** (`main`), returns v3 fields |
| Database `events` table with v3 columns | **Built** (`main`) |
| Create Event form (frontend) with v3 fields | **Built** (`main`) |
| `POST /events` | **In progress**  |
| `GET /events`, `GET /events/{id}` | **Planned**. The frontend already calls them |
 
**After pulling v3:** the `events` table changed, and `CREATE TABLE IF NOT EXISTS` won't update an existing table. Recreate your database once:
```
docker rm -f events-db
docker run --name events-db -e POSTGRES_PASSWORD=dev -e POSTGRES_DB=events -p 5432:5432 -d postgres:17
```
Then from `backend/`: `./mvnw spring-boot:run`. Tables and three sample events are created at startup.
 
---
 
## Event object (v3)
 
| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | set by server | |
| `eventTitle` | string | yes | e.g. `"Resume Workshop"` |
| `host` | string | yes | Employer or office running the event, e.g. `"Career Services"` |
| `date` | string | yes | `YYYY-MM-DD`, e.g. `"2026-10-20"` |
| `time` | string | yes | 24-hour `HH:mm`, e.g. `"15:00"` |
| `location` | string | yes | e.g. `"Horizon Hall 2400"` |
| `category` | string | yes | **Renamed from `tag`.** Exactly one of: `Internal`, `Career Fair`, `Workshop`, `Employer Info Session`, `Networking`, `Panel` |
| `audience` | string | yes | **New.** Who the event is for, as text (max 500 chars), e.g. `"All Students"`, `"CS majors"` |
| `format` | string | yes | **New.** `In-person` or `Virtual` |
| `registerLink` | string (URL) | no | May be `null`. Stored, but not shown in the event pop-up (students register with the Register button) |
| `capacity` | integer | no | Max seats. `0` = unlimited (the default). Blank on the form → `0` |
| `registeredCount` | integer | set by server | Seats taken so far. Starts at `0`. Never above `capacity` when `capacity > 0` |
 
**Example**
```json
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
```
 
**What students see in the event pop-up:** category, title, host, date, time, location, format, audience, and, only when `capacity > 0`, **"Spots: x / capacity registered"**. The count goes up right after a successful registration.
 
---
 
## `POST /events/{id}/register` — register for an event *(unchanged from v2)*
 
| | |
|---|---|
| **Method** | POST |
| **Auth required** | Yes, any logged-in user |
| **Path param** | `id`: the event's id (integer) |
| **Request body** | None. The user comes from the token |
 
**Response `201 Created`**
```json
{ "id": 1, "eventId": 3, "userId": 7, "createdAt": "2026-10-12T22:24:56.052153" }
```
On success the event's `registeredCount` goes up by 1.
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `id` isn't a number |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 404 | `NOT_FOUND` | No event with that `id` |
| 409 | `ALREADY_REGISTERED` | This user is already registered for this event |
| 409 | `EVENT_FULL` | `capacity > 0` and `registeredCount` has reached it |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |
 
The seat check and the `+1` happen in one database statement, so two users can't both take the last seat.
 
---
 
## `GET /users/{userId}/events/registered` — a user's registered events *(fields updated)*
 
Consumed by **Subsystem 2** for its calendar view.
 
| | |
|---|---|
| **Method** | GET |
| **Auth required** | Yes: the user themselves, or staff/admin |
| **Query params** | `page` (≥ 1, default 1) · `pageSize` (1–50, default 20) |
| **Sorting** | By event `date`, then `time`, soonest first |
 
**Response `200 OK`**: v3 Event objects, each with `registeredAt`.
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
      "registeredCount": 1,
      "registeredAt": "2026-10-20T22:31:38"
    }
  ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 1
}
```
No registrations → `"items": []`, `"totalCount": 0`, still `200`.
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `userId`, `page`, or `pageSize` isn't a number or is out of range |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `FORBIDDEN` | A non-staff user asking for someone else's list |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |
 
---
 
## `POST /events` — create an event *(in progress, branch `Cindy`)*
 
| | |
|---|---|
| **Method** | POST |
| **Auth required** | Career Services Staff only (401 without a token, 403 for other roles) |
| **Request body** | A v3 Event **without** `id` and `registeredCount` |
 
**Request body the Create Event page sends**
```json
{
  "eventTitle": "Resume Workshop",
  "host": "Career Services",
  "date": "2026-10-20",
  "time": "15:00",
  "location": "Horizon Hall 2400",
  "audience": "All Students",
  "format": "In-person",
  "category": "Workshop",
  "registerLink": null,
  "capacity": 30
}
```
 
**Response `201 Created`**: the saved v3 Event with its new `id` and `registeredCount: 0`.
 
| Status | `code` | When |
|---|---|---|
| 400 | `INVALID_JSON` | Body is empty or not valid JSON |
| 400 | `VALIDATION_ERROR` | A required field is missing or blank; bad `date`/`time`; `category` or `format` not an allowed value; `capacity` < 0. `detail` names the bad field |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `FORBIDDEN` | User isn't Career Services Staff |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |
 
 
---
 
## `GET /events` and `GET /events/{id}` *(planned)*
 
| Endpoint | Auth | Response |
|---|---|---|
| `GET /events?page=&pageSize=` | None | `200 { "items": [Event, ...], "page", "pageSize", "totalCount" }`, sorted by `date`, then `time` |
| `GET /events/{id}` | None | `200` one v3 Event · `404 NOT_FOUND` if no such event |
 
Paging rules and errors are the same as v2.
 
---
 
## Errors: format and all codes *(unchanged from v2)*
 
```json
{"error": "This event is full", "code": "EVENT_FULL", "detail": ""}
```
 
| Status | `code` |
|---|---|
| 400 | `VALIDATION_ERROR`, `INVALID_JSON` |
| 401 | `UNAUTHORIZED` |
| 403 | `FORBIDDEN` |
| 404 | `NOT_FOUND` |
| 405 | `METHOD_NOT_ALLOWED` |
| 409 | `ALREADY_REGISTERED`, `EVENT_FULL` |
| 500 | `INTERNAL_ERROR` |
 
Authentication and test tokens (`student-token`, `student2-token`, `staff-token`) are unchanged from v2.
 