Welcome to the Events_and_Resources wiki

# Subsystem 3 — Interface Contract v1
 
**Subsystem:** Career Events & Resources
**Version:** v1 (Sprint 1) · **Last updated:** 2026-09-28
 
> Any change to this page is posted here within 48 hours (SOW §6).
 
## Status at a glance
 
| Interface | Status |
|---|---|
| Event object (`frontend/src/models/Event.js`) | **Live** |
| `getEvents()` / `createEvent()` in `frontend/src/api/eventsApi.js` | **Live**, frontend only (saves to the browser's `localStorage`) |
| `GET /events` (HTTP) | **Planned**, not callable yet |
| `POST /events` (HTTP) | **Planned**, not callable yet |
 
**Other teams cannot call us yet.** Sprint 1 events are stored in each user's browser, so the Java backend has no HTTP endpoints. The HTTP sections below describe the shape we are building toward, so other teams can plan against it now.
 
**Running it:** `docker build -t events-resources .` then `docker run -p 5173:5173 events-resources`, and open `http://localhost:5173`.
 
---
 
## Event object (v1)
 
| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | set by server | **HTTP only.** Not in `Event.js` yet; the server assigns it. |
| `eventTitle` | string | yes | e.g. `"Resume Workshop"` |
| `host` | string | yes | Employer or office running the event, e.g. `"Career Services"` |
| `date` | string | yes | `YYYY-MM-DD`, e.g. `"2026-10-20"` |
| `time` | string | yes | 24-hour `HH:mm`, e.g. `"15:00"` |
| `location` | string | yes | e.g. `"Horizon Hall"` |
| `tag` | string | yes | Exactly one of: `Internal`, `Career Fair`, `Workshop`, `Employer Info Session`, `Networking`, `Panel` |
| `registerLink` | string (URL) | no | In the model, but the Create Event form doesn't collect it yet. May be absent. |
 
**Example**
```json
{
  "eventTitle": "Capital One Tech Talk",
  "host": "Capital One",
  "date": "2026-10-20",
  "time": "15:00",
  "location": "Horizon Hall",
  "tag": "Employer Info Session"
}
```
 
---
 
## Frontend API (live): `frontend/src/api/eventsApi.js`
 
Used inside our own frontend only.
 
| Function | Input | Returns | Used by |
|---|---|---|---|
| `getEvents()` | none | Array of Event objects (empty array if none saved) | `EventsPage.jsx` → one `EventCard.jsx` per event |
| `createEvent(event)` | One Event object | The same Event object, after saving it | `CreateEventPage.jsx` |
 
Storage: browser `localStorage`, key `careerEvents`. Events exist only in the browser that created them. When the HTTP endpoints below go live, these two functions will call them instead. The pages won't need to change.
 
---
 
## `GET /events` — list events *(planned)*
 
| | |
|---|---|
| **Method** | GET |
| **Auth required** | No in v1. Revisited in Sprint 2 once Shared Core's roles are confirmed. |
| **Query params** | `page` (integer ≥ 1, default 1) · `pageSize` (integer 1–50, default 20) |
| **Sorting** | By `date`, then `time`, earliest first |
 
**Response `200 OK`**
```json
{
  "items": [
    {
      "id": 1,
      "eventTitle": "Capital One Tech Talk",
      "host": "Capital One",
      "date": "2026-10-20",
      "time": "15:00",
      "location": "Horizon Hall",
      "tag": "Employer Info Session",
      "registerLink": "https://example.com/register"
    }
  ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 1
}
```
No events → `"items": []`, `"totalCount": 0`, still `200`.
 
**Errors** (format: `{"error": "...", "code": "...", "detail": "..."}`)
 
| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `page` < 1 or not a number; `pageSize` outside 1–50 or not a number |
| 405 | `METHOD_NOT_ALLOWED` | Any method other than GET or POST on `/events` |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |
 
---
 
## `POST /events` — create an event *(planned)*
 
| | |
|---|---|
| **Method** | POST |
| **Auth required** | No in v1. **Career Services Staff only** once Shared Core auth is in (Sprint 2–3). |
| **Request body** | One Event object **without** `id` |
 
**Request**
```json
{
  "eventTitle": "Capital One Tech Talk",
  "host": "Capital One",
  "date": "2026-10-20",
  "time": "15:00",
  "location": "Horizon Hall",
  "tag": "Employer Info Session"
}
```
 
**Response `201 Created`**: the saved event with its new `id`.
```json
{
  "id": 1,
  "eventTitle": "Capital One Tech Talk",
  "host": "Capital One",
  "date": "2026-10-20",
  "time": "15:00",
  "location": "Horizon Hall",
  "tag": "Employer Info Session"
}
```
 
**Errors**
 
| Status | `code` | When |
|---|---|---|
| 400 | `INVALID_JSON` | Body is empty or not valid JSON |
| 400 | `VALIDATION_ERROR` | A required field is missing or blank; `date` isn't `YYYY-MM-DD`; `time` isn't `HH:mm`; `tag` isn't one of the allowed values. `detail` names each bad field, e.g. `"eventTitle: required; tag: not an allowed value"` |
| 500 | `INTERNAL_ERROR` | Unexpected server failure |
 
---
 
## Planned changes (additive, won't break v1 callers)
 
| Sprint | Change |
|---|---|
| 2 | `GET /events` and `POST /events` go live on the Java backend; `eventsApi.js` switches to calling them |
| 2 | New Event fields: `category`, `audience`, `format` (`in-person` / `virtual`), `capacity`, `registeredCount` |
| 2 | `GET /events` filters: `from`, `to`, `category`, `audience`, `format`, `q` (keyword search) |
| 2 | `GET /events/{id}`, `POST /events/{id}/register`, `GET /users/{userId}/events/registered` |
| 2 | Shared Core auth: `401` without a valid token; `403` if a non-staff user calls `POST /events` |
| 3 | `PUT /events/{id}`, `DELETE /events/{id}` (staff only); `GET /resources`, `GET /opportunities` |


## Tech stack

| Layer | Tool | What it does |
|---|---|---|
| Frontend | React (Vite) | What the user sees |
| HTTP / API | Spring Boot | Receives requests from React (e.g. `GET /events`) and sends back JSON |
| Backend logic | Java | Business rules (validation, capacity checks, etc.) |
| Database access | JDBC | Lets Java read and write data in PostgreSQL |
| Database | PostgreSQL | Stores the data permanently |

**Request flow:** React → Spring Boot → Java services → JDBC → PostgreSQL
 