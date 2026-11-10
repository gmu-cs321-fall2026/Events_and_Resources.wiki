Welcome to the Events_and_Resources wiki
 
The discovery layer of **Mason CareerLaunch**: where students find career fairs, workshops, and info sessions, register for them, and browse prep resources and opportunity postings. Career Services staff publish the content; students use it.
 
---
 
## 📄 Interface contract
 
> ### ➡️ [[Current contract: v6|Interface Contract v6]]
> Updated **2026-11-10** · Sprint 5
 
Previous (superseded): [[Interface Contract v5]] · [[Interface Contract v4]] · [[Interface Contract v3]] · [[Interface Contract v2]] · [[Interface Contract v1]]
 
Any change to the contract is posted here within **48 hours**.
 
How it runs: [[Docker and Architecture]]
 
---
 
## Endpoints at a glance
 
Status at the start of Sprint 5 (what Sprint 4 delivered).
 
| Endpoint | Who can call it | Status |
|---|---|---|
| `GET /events` (list, filters `from`, `to`, `category`, `audience`, `format`) | Anyone | ✅ Done |
| `GET /events/{id}` (detail + pop-up) | Anyone | ✅ Done |
| `POST /events` (create) | Staff or admin | ✅ Done |
| `POST /events/{id}/register` | Any logged-in user | ✅ Done |
| `DELETE /events/{id}/register` (cancel) | Any logged-in user (own registration) | ✅ Done (Sprint 4) |
| `GET /events/{id}/register` (am I registered?) | Any logged-in user | ✅ Done (Sprint 4) |
| `GET /users/{userId}/events/registered` | The user, or staff/admin | ✅ Done (`userId` is a UUID) |
| Real Shared Core login (`AUTH_MODE=shared-core`) | — | ✅ Done (Sprint 4); test tokens still the default |
| `GET /events?q=` keyword search | Anyone | ⏳ Planned |
| `PUT` / `DELETE /events/{id}` | Staff or admin | ⏳ Planned |
| `GET /resources` | Anyone | ⏳ Planned |
| `GET /opportunities` | Anyone | ⏳ Planned |
 
### Frontend pages
 
| Page | Status |
|---|---|
| Create Event form | ✅ Saves to the backend |
| Events calendar (day / week / month) + list view | ✅ Done (Sprint 4) |
| Event pop-up with Register / Cancel registration | ✅ Done (Sprint 4) |
| Resources page (search, major / class-year chips, upcoming events panel) | ✅ Done; resources are sample data until `GET /resources` exists |
| Jobs & internships panel | 🟡 Placeholder until `GET /opportunities` |
 
## For other teams
 
- **Subsystem 2 (Application Tracker):** your calendar reads `GET /users/{userId}/events/registered`. `userId` is Shared Core's **UUID**. Each item includes `date`, `time`, and `registeredAt`.
- **Shared Core:** with `AUTH_MODE=shared-core` we call your `GET /auth/validate` (we expect you on port 8081). A `401` becomes our `401`, a suspended account our `403 ACCOUNT_SUSPENDED`, and no answer within 2 s our `503 SERVICE_DOWN`.
- **Notifications:** we'll call `POST /notifications/dispatch` for registration confirmations and event reminders (planned).
- **Q&I team:** all errors use `{"error": "...", "code": "...", "detail": "..."}`. The full code list is in [[Interface Contract v6]].
---
 
## Run it locally
 
### Other teams / Q&I: Docker (API + page + database)
 
From the repo root:
```bash
docker compose up --build      # first build: 5–10 min
```
Open **http://localhost:8080** (page and API on the same port). If 8080 is busy, change the left number in `docker-compose.yml`, e.g. `"8083:8080"`.
 
Real Shared Core logins instead of test tokens:
```bash
AUTH_MODE=shared-core docker compose up --build
```
 
### Our team (development)
 
**Backend** (Spring Boot + PostgreSQL)
1. Start the database once:
   `docker run --name events-db -e POSTGRES_PASSWORD=dev -e POSTGRES_DB=events -p 5432:5432 -d postgres:17`
2. From `backend/`: `./mvnw spring-boot:run` → `http://localhost:8080`
   (real logins: `AUTH_MODE=shared-core ./mvnw spring-boot:run`)
**Frontend** (React + Vite)
- From `frontend/`: `npm install`, then `npm run dev` → `http://localhost:5173`
- No backend? `VITE_USE_MOCK=true npm run dev`
**Test tokens** (`AUTH_MODE=fake`, send as `Authorization: Bearer <token>`)
 
| Token | User | Roles |
|---|---|---|
| `student-token` | jdoe@gmu.edu (`…0003`) | `student` |
| `student2-token` | grad@gmu.edu (`…0004`) | `student`, `mentor` |
| `staff-token` | staff@gmu.edu (`…0002`) | `staff` |
| `admin-token` | admin@gmu.edu (`…0001`) | `admin` |
 
Full UUIDs are in [[Interface Contract v6]].
 
---
 
## Repo layout
 
| Folder | What's in it |
|---|---|
| `backend/.../controller/` | URLs (HTTP ↔ Java) |
| `backend/.../service/` | Business rules |
| `backend/.../repository/` | SQL |
| `backend/.../model/` | Data shapes |
| `backend/.../common/` | Error format, auth check, paging |
| `backend/.../integration/` | Talking to other subsystems (Shared Core login) |
| `frontend/src/pages/` | Create Event, Events list, Calendar, Resources |
| `frontend/src/components/` | Pop-up, Register button, resource cards, side panels |
| `frontend/src/api/` | All calls to the backend (`eventsApi.js`, `resourcesApi.js`) |
| `docs/architecture/` | Architecture decision and sketch |
| `docs/ai-log/` | AI prompt logs