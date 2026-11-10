**Subsystem:** Career Events & Resources
**Version:** v6 (end of Sprint 4) · **Last updated:** 2026-11-10
**Repo:** `gmu-cs321-fall2026/Events_and_Resources` (branch `main`)

> Any change to this page is posted here within 48 hours (SOW §6).
> Full details of anything marked *(unchanged)* are in [[Interface Contract v5]] and [[Interface Contract v4]].

## What changed since v5

| Change | Who | Type |
|---|---|---|
| **New:** `DELETE /events/{id}/register`: cancel your own registration (`204`, seat freed) | Trang (PR #26) | Additive |
| **New:** `GET /events/{id}/register`: "am I registered?" (used by the event pop-up) | Trang (PR #26) | Additive |
| **New error code:** `404 NOT_REGISTERED` | Trang | Additive |
| **Live on `main`:** real Shared Core login (`AUTH_MODE=shared-core`), was "PR open" in v5 | Yasmin (PR #23) | Status |
| `AUTH_MODE` / `SHARED_CORE_URL` can be set in Docker Compose | Yasmin (PR #23) | Additive |
| CI also runs backend + frontend tests **inside our Docker image** | Yasmin (PR #24) | Internal |
| Frontend: calendar (day / week / month) reads `GET /events?from=&to=`, Resources page live (sample resources) | Trang, Yasmin | Internal (no API change) |

**Nothing was removed or renamed**, so v5 callers keep working. **Subsystem 2** doesn't need to change anything for v6.

---

## Status at a glance

| Interface | Status |
|---|---|
| `GET /events` (paging + filters), `GET /events/{id}` | **Built** (`main`) |
| `POST /events` (staff or admin) | **Built** (`main`) |
| `POST /events/{id}/register` | **Built** (`main`) |
| `DELETE /events/{id}/register` (cancel) | **Built** (`main`) *(new)* |
| `GET /events/{id}/register` (my status) | **Built** (`main`) *(new)* |
| `GET /users/{userId}/events/registered` (`userId` is a UUID) | **Built** (`main`) |
| Real Shared Core login (`AUTH_MODE=shared-core`) | **Built** (`main`) |
| CI: tests on the runner **and** inside the Docker image | **Built** (`main`) |
| `GET /resources` | **Planned** (MASON-7 / MASON-12). Resources page uses sample data until it exists |
| `GET /events?q=` keyword search | **Planned** (MASON-10) |
| `PUT` / `DELETE /events/{id}` | **Planned** |
| `GET /opportunities` | **Planned** (MASON-13). Jobs panel shows placeholders until it exists |
| Registration confirmation via Notifications | **Planned** |

No database change since v5: no need to recreate your database.

---

## Authentication

Protected requests send `Authorization: Bearer <token>`.

| Endpoint | Who can call it |
|---|---|
| `GET /events`, `GET /events/{id}` | **Anyone**, no token needed |
| `POST /events/{id}/register` | Any **logged-in** user |
| `DELETE /events/{id}/register` *(new)* | Any **logged-in** user (only ever cancels **their own** registration) |
| `GET /events/{id}/register` *(new)* | Any **logged-in** user (answers for **themselves**) |
| `GET /users/{userId}/events/registered` | The user **themselves**; **staff/admin** for anyone |
| `POST /events` | **staff** or **admin** |
| `PUT` / `DELETE /events/{id}` *(planned)* | **staff** or **admin** |

> `GET /events/{id}/register` is the one `GET /events/...` URL that **needs** a token, because the answer depends on who's asking.

### `AUTH_MODE` *(unchanged from v5, now on `main`)*

| `AUTH_MODE` | Checks tokens with | Used for |
|---|---|---|
| `fake` (default) | The 4 test tokens below | Tests, CI, local work without Shared Core |
| `shared-core` | Shared Core's `GET {SHARED_CORE_URL}/auth/validate` | Real logins, integration |

`SHARED_CORE_URL` defaults to `http://localhost:8081` (running with `./mvnw`) or `http://host.docker.internal:8081` (running in Docker). Start Shared Core on port 8081, since ours uses 8080.

```bash
AUTH_MODE=shared-core ./mvnw spring-boot:run           # from backend/
AUTH_MODE=shared-core docker compose up --build        # from the repo root
```

| Shared Core says | We return |
|---|---|
| `200 {"userId", "roles", "status": "active"}` | Request continues as that user |
| `401` (bad or expired token) | `401 UNAUTHORIZED` |
| `403`, or a `status` other than `active` | `403 ACCOUNT_SUSPENDED` |
| any other error, or no answer within 2 seconds | `503 SERVICE_DOWN` |

### Test tokens (`AUTH_MODE=fake`) *(unchanged from v5)*

| Token | User | `userId` | Roles |
|---|---|---|---|
| `student-token` | jdoe@gmu.edu | `00000000-0000-0000-0000-000000000003` | `student` |
| `student2-token` | grad@gmu.edu | `00000000-0000-0000-0000-000000000004` | `student`, `mentor` |
| `staff-token` | staff@gmu.edu | `00000000-0000-0000-0000-000000000002` | `staff` |
| `admin-token` | admin@gmu.edu | `00000000-0000-0000-0000-000000000001` | `admin` |

---

## `DELETE /events/{id}/register` — cancel registration *(new)*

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

The delete and the `-1` happen in one database statement, so a double-click can't lower the count twice.

---

## `GET /events/{id}/register` — am I registered? *(new)*

| | |
|---|---|
| **Method** | GET |
| **Auth required** | Any logged-in user |
| **Path param** | `id`: the event's id (integer) |

The event pop-up calls this when it opens, to show **Register** or **Cancel registration**.

**Response `200 OK`**
```json
{ "eventId": 3, "registered": true, "registeredAt": "2026-10-30T17:05:12" }
```
Not registered → `"registered": false, "registeredAt": null`.

| Status | `code` | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `id` isn't a number |
| 401 | `UNAUTHORIZED` | No or invalid token |
| 403 | `ACCOUNT_SUSPENDED` | *(shared-core mode)* suspended account |
| 404 | `NOT_FOUND` | No event with that `id` |
| 503 | `SERVICE_DOWN` | *(shared-core mode)* Shared Core didn't answer |

---

## Unchanged endpoints

| Endpoint | Where it's described |
|---|---|
| `GET /events`, `GET /events/{id}` | [[Interface Contract v4]] |
| `POST /events` (staff **or** admin) | [[Interface Contract v4]], role change in [[Interface Contract v5]] |
| `POST /events/{id}/register` (`userId` is a UUID) | [[Interface Contract v5]] |
| `GET /users/{userId}/events/registered` (`userId` is a UUID) | [[Interface Contract v5]] |
| `GET /resources` *(planned shape)* | [[Interface Contract v5]] |

**Tip for anyone building a calendar** (our CalendarPage does this): ask for one date range with `GET /events?from=YYYY-MM-DD&to=YYYY-MM-DD&pageSize=50`, and keep asking for `page=2, 3, …` until you have `totalCount` events.

---

## Errors: format and all codes

Format unchanged: `{"error": "...", "code": "...", "detail": "..."}`

| Status | `code` |
|---|---|
| 400 | `VALIDATION_ERROR`, `INVALID_JSON` |
| 401 | `UNAUTHORIZED` |
| 403 | `FORBIDDEN`, `ACCOUNT_SUSPENDED` |
| 404 | `NOT_FOUND`, **`NOT_REGISTERED`** *(new)* |
| 405 | `METHOD_NOT_ALLOWED` |
| 409 | `ALREADY_REGISTERED`, `EVENT_FULL` |
| 500 | `INTERNAL_ERROR` |
| 503 | `SERVICE_DOWN` |

---

## Open questions

| Question | For |
|---|---|
| Shared Core asked us to also serve `GET /events/registered/{userId}` for their gateway. Add it next to the current path? | Shared Core |
| Shared Core's pagination names are `data` / `total`; ours are `items` / `totalCount`. Which is final? | Shared Core, Q&I |
| Should Notifications get a message when a student **cancels**, like it will for registering? | Notifications |

## Planned changes (additive, won't break v6 callers)

| Change | Ticket |
|---|---|
| `GET /resources` live | MASON-12 / MASON-7 |
| `GET /events?q=` keyword search | MASON-10 |
| `GET /opportunities` + staff create/edit/delete | MASON-13 |
| `PUT` / `DELETE /events/{id}` (staff or admin) | — |
| Registration confirmation via Notifications `POST /notifications/dispatch` | waiting on Notifications |
