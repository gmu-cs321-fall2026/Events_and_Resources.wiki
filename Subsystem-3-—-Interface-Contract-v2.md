**Subsystem:** Career Events & Resources
**Version:** v2 (Sprint 2) · **Last updated:** 2026-10-12
**Repo:** `gmu-cs321-fall2026/Events_and_Resources`

> Any change to this page is posted here within 48 hours (SOW §6).

## What changed since v1

| Change | Type |
|---|---|
| **New:** `POST /events/{id}/register`: register the logged-in user | Additive |
| **New:** `GET /users/{userId}/events/registered`: events a user registered for (for Subsystem 2's calendar) | Additive |
| **New:** auth rules: `401` without a valid token, `403` for non-staff on staff-only endpoints | Additive (public reads unchanged) |
| **New Event fields:** `capacity`, `registeredCount` | Additive |
| **New error codes:** `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `ALREADY_REGISTERED`, `EVENT_FULL` | Additive |

Nothing from v1 was removed or renamed, so v1 callers keep working.

## Status at a glance

| Interface | Status |
|---|---|
| Standard error format `{"error", "code", "detail"}` | **Built**, on branch `Yasmin` (PR to `main` pending) |
| Auth check (401 / 403) | **Built**, on branch `Yasmin`. Uses **test tokens** until Shared Core's auth is ready |
| `POST /events/{id}/register` | **Built**, on branch `Yasmin` |
| `GET /users/{userId}/events/registered` | **Built**, on branch `Yasmin` |
| `GET /events`, `GET /events/{id}`, `POST /events` | **Planned** (teammate building) |

**Running the backend:**
1. Start PostgreSQL once: `docker run --name events-db -e POSTGRES_PASSWORD=dev -e POSTGRES_DB=events -p 5432:5432 -d postgres:17`
2. From `backend/`: `./mvnw spring-boot:run` → `http://localhost:8080`

Tables and three sample events are created automatically at startup.

---

## Authentication (new in v2)

Every protected request sends a token:
```
Authorization: Bearer <token>
```

| Endpoint | Who can call it |
|---|---|
| `GET /events`, `GET /events/{id}` | **Anyone**, no token needed |
| `POST /events/{id}/register` | Any **logged-in** user |
| `GET /users/{userId}/events/registered` | Logged-in user for **their own** `userId`; **staff/admin** for anyone |
| `POST /events` | **Career Services Staff** only |
| `PUT /events/{id}`, `DELETE /events/{id}` *(Sprint 3)* | **Career Services Staff** only |

| Status | `code` | When |
|---|---|---|
| 401 | `UNAUTHORIZED` | No `Authorization` header, it doesn't start with `Bearer `, or the token isn't valid |
| 403 | `FORBIDDEN` | Valid token, but the user's role isn't allowed (e.g. a student calling `POST /events`, or viewing another student's registrations) |

**Test tokens (until Shared Core's `/auth/validate` is ready):**

| Token | User |
|---|---|
| `student-token` | student, id `7` |
| `student2-token` | student, id `8` |
| `staff-token` | Career Services Staff, id `1` |

These are a stand-in. When Shared Core's auth is live, real tokens replace them with no change to any endpoint. **Open questions for Shared Core:** token format, the exact four role names (we use `STUDENT`, `MENTOR`, `STAFF`, `ADMIN` for now), and the `/auth/validate` response shape.

---

## Event object (v2)

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | set by server | |
| `eventTitle` | string | yes | e.g. `"Resume Workshop"` |
| `host` | string | yes | Employer or office running the event, e.g. `"Career Services"` |
| `date` | string | yes | `YYYY-MM-DD`, e.g. `"2026-10-20"` |
| `time` | string | yes | 24-hour `HH:mm`, e.g. `"15:00"` |
| `location` | string | yes | e.g. `"Horizon Hall"` |
| `tag` | string | yes | Exactly one of: `Internal`, `Career Fair`, `Workshop`, `Employer Info Session`, `Networking`, `Panel` |
| `registerLink` | string (URL) | no | May be `null` |
| `capacity` | integer | no | **New.** Max seats. `0` = unlimited (the default) |
| `registeredCount` | integer | set by server | **New.** Seats taken so far. Never above `capacity` when `capacity > 0` |

**Example**
```json
{
  "id": 3,
  "eventTitle": "Capital One Tech Talk",
  "host": "Capital One",
  "date": "2026-10-22",
  "time": "17:30",
  "location": "Johnson Center",
  "tag": "Employer Info Session",
  "registerLink": null,
  "capacity": 1,
  "registeredCount": 0
}
```

Planned (not built yet): `category`, `audience`, `format` (`in-person` / `virtual`).

---

## `POST /events/{id}/register` — register for an event *(new)*

| | |
|---|---|
| **Method** | POST |
| **Auth required** | Yes, any logged-in user |
| **Path param** | `id`: the event's id (integer) |
| **Request body** | None. The user comes from the **token**, never from the body |

**Response `201 Created`**
```json
{
  "id": 1,
  "eventId": 3,
  "userId": 7,
  "createdAt": "2026-10-12T22:24:56.052153"
}
```
On success the event's `registeredCount` goes up by 1.

**Errors**

| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `id` isn't a number, e.g. `/events/abc/register` |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 404 | `NOT_FOUND` | No event with that `id` |
| 409 | `ALREADY_REGISTERED` | This user is already registered for this event |
| 409 | `EVENT_FULL` | `capacity > 0` and `registeredCount` has reached it |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |

**Capacity and simultaneous requests:** the seat check and the `+1` happen in one database statement, so two users can't both take the last seat. (Tested: 50 simultaneous requests on a 30-seat event → exactly 30 succeeded.)

---

## `GET /users/{userId}/events/registered` — a user's registered events *(new)*

Consumed by **Subsystem 2 (Application & Readiness Tracker)** for its calendar view.

| | |
|---|---|
| **Method** | GET |
| **Auth required** | Yes: the user themselves, or staff/admin |
| **Path param** | `userId`: whose list (integer) |
| **Query params** | `page` (integer ≥ 1, default 1) · `pageSize` (integer 1–50, default 20) |
| **Sorting** | By event `date`, then `time`, soonest first |

**Response `200 OK`**: Event objects, each with `registeredAt` (when this user registered).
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
      "tag": "Employer Info Session",
      "registerLink": null,
      "capacity": 1,
      "registeredCount": 1,
      "registeredAt": "2026-10-12T22:24:56"
    }
  ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 1
}
```
No registrations → `"items": []`, `"totalCount": 0`, still `200`.

**Errors**

| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `userId`, `page`, or `pageSize` isn't a number; `page` < 1; `pageSize` outside 1–50 |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `FORBIDDEN` | A non-staff user asking for someone else's list |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |

---

## `GET /events` — list events *(planned, unchanged from v1)*

| | |
|---|---|
| **Method** | GET |
| **Auth required** | No |
| **Query params** | `page` (integer ≥ 1, default 1) · `pageSize` (integer 1–50, default 20) |
| **Sorting** | By `date`, then `time`, earliest first |

**Response `200 OK`**: `{ "items": [Event, ...], "page", "pageSize", "totalCount" }`, where each item is the v2 Event object above (now including `capacity` and `registeredCount`).

| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `page` < 1 or not a number; `pageSize` outside 1–50 or not a number |
| 405 | `METHOD_NOT_ALLOWED` | Any method other than GET or POST on `/events` |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |

---

## `POST /events` — create an event *(planned; auth rule now set)*

| | |
|---|---|
| **Method** | POST |
| **Auth required** | **Yes, Career Services Staff only** (401 without a token, 403 for other roles) |
| **Request body** | One Event object **without** `id` and `registeredCount`. `capacity` optional (default `0` = unlimited) |

**Response `201 Created`**: the saved event with its new `id` and `registeredCount: 0`.

| Status | `code` | When |
|---|---|---|
| 400 | `INVALID_JSON` | Body is empty or not valid JSON |
| 400 | `VALIDATION_ERROR` | A required field is missing or blank; `date` isn't `YYYY-MM-DD`; `time` isn't `HH:mm`; `tag` isn't allowed; `capacity` < 0. `detail` names each bad field |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `FORBIDDEN` | User isn't Career Services Staff |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |

---

## Errors: format and all codes

Every error from every endpoint:
```json
{"error": "This event is full", "code": "EVENT_FULL", "detail": ""}
```
`error` is for people, `code` is for code to check, and `detail` gives extra information (e.g. the bad field) or `""`.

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

## Planned changes (additive, won't break v2 callers)

| Sprint | Change |
|---|---|
| 2 | `GET /events`, `GET /events/{id}`, `POST /events` go live; new Event fields `category`, `audience`, `format`; `GET /events` filters `from`, `to`, `category`, `audience`, `format`, `q` |
| 2–3 | Test tokens replaced by Shared Core's real `/auth/validate` |
| 3 | Registration confirmation sent through Notifications `POST /notifications/dispatch`; cancel/edit registration |
| 3 | `PUT /events/{id}`, `DELETE /events/{id}` (staff only); `GET /resources`, `GET /opportunities` |
