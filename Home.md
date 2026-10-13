Welcome to the Events_and_Resources wiki

The discovery layer of **Mason CareerLaunch**: where students find career fairs, workshops, and info sessions, register for them, and browse prep resources and opportunity postings. Career Services staff publish the content; students use it.

---

## 📄 Interface contract

> ### ➡️ [[Current contract: v2|Subsystem 3 — Interface Contract v2]]
> Updated **2026-10-12** · Sprint 2

Previous: [[Subsystem 3 — Interface Contract v1]] (Sprint 1, superseded)

Any change to the contract is posted here within **48 hours** (SOW §6).

---

## Endpoints at a glance

Status from the Sprint 2 board (Sprint 2: Basic event register, Sep 29 – Oct 13).

| Endpoint | Who can call it | Status | Jira |
|---|---|---|---|
| `GET /events` (list) | Anyone | 🟡 In progress: filters `from`, `to`, `category`, `audience`, `format` | MASON-31 |
| `GET /events/{id}` (detail + pop-up) | Anyone | ✅ Done | MASON-32 |
| `POST /events` (create) | Career Services Staff | 🟡 In progress; auth rule (403 for non-staff) ✅ done | MASON-28, MASON-34 |
| `POST /events/{id}/register` | Any logged-in user | ✅ Done | MASON-33, MASON-6 |
| `GET /users/{userId}/events/registered` | The user, or staff/admin | ✅ Done | MASON-33 |
| Auth: 401 without token, 403 for non-staff | — | ✅ Done (test tokens until Shared Core is ready) | MASON-34 |
| Frontend ↔ backend connection | — | ✅ Done | MASON-27 |
| PostgreSQL storage | — | 🟡 In progress | MASON-35 |
| `GET /resources`, `GET /opportunities` | TBD | ⏳ Sprint 3 | — |

Full request/response details and every error code: [[Subsystem 3 — Interface Contract v2]].

## For other teams

- **Subsystem 2 (Application Tracker):** your calendar reads `GET /users/{userId}/events/registered`. Each item includes `date`, `time`, and `registeredAt`.
- **Notifications:** we'll call `POST /notifications/dispatch` for registration confirmations and event reminders (Sprint 3).
- **Shared Core:** we use test tokens until your `/auth/validate` is ready. We still need your token format, role names, and central DB details.
- **Q&I team:** all errors use `{"error": "...", "code": "...", "detail": "..."}`.

---

## Run it locally
### Other teams / Q&I (container)
From the repo root:
`docker build -t events-resources .` then `docker run -p 5173:5173 events-resources` → `http://localhost:5173`

⚠️ **Current limitation:** the container runs the **frontend only**. The backend (Spring Boot + PostgreSQL) isn't in the container yet. We're working on it. Until then, see "Our team (development)" below to run the backend.

### Our team (development)
**Backend** (Spring Boot + PostgreSQL)
1. Start the database once:
   `docker run --name events-db -e POSTGRES_PASSWORD=dev -e POSTGRES_DB=events -p 5432:5432 -d postgres:17`
2. From `backend/`: `./mvnw spring-boot:run` → `http://localhost:8080`

**Frontend** (React + Vite)
- From `frontend/`: `npm install`, then `npm run dev` → `http://localhost:5173`
- No backend? `VITE_USE_MOCK=true npm run dev`

**Test tokens** (send as `Authorization: Bearer <token>`)

| Token | User |
|---|---|
| `student-token` | Student, id 7 |
| `student2-token` | Student, id 8 |
| `staff-token` | Career Services Staff, id 1 |

---

## Repo layout

| Folder | What's in it |
|---|---|
| `backend/.../controller/` | URLs (HTTP ↔ Java) |
| `backend/.../service/` | Business rules |
| `backend/.../repository/` | SQL |
| `backend/.../model/` | Data shapes |
| `backend/.../common/` | Error format, auth check, paging |
| `backend/.../integration/` | Talking to other subsystems |
| `frontend/src/` | React pages, components, API calls |
| `docs/architecture/` | Architecture decision and sketch |
| `docs/ai-log/` | AI prompt logs (one per commit) |