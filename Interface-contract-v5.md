<h1 dir="ltr">Subsystem 3 — Interface Contract v5</h1>

<p dir="ltr"><strong>Subsystem:</strong> Career Events &amp; Resources
<strong>Version:</strong> v5 (Sprint 4) · <strong>Last updated:</strong> 2026-11-07 · <strong>Superseded by</strong> [[Interface Contract v6]]
<strong>Repo:</strong> <code dir="ltr">gmu-cs321-fall2026/Events_and_Resources</code></p>

<blockquote dir="ltr">
<p dir="ltr">Any change to this page is posted here within 48 hours (SOW §6).</p>

</blockquote>

<h2 dir="ltr">What changed since v4</h2>

<div dir="ltr">
Change | Type
-- | --
User ids are UUIDs (Shared Core's ids), not numbers. Affects the {userId} path in GET /users/{userId}/events/registered and userId in the registration response | ⚠️ Breaking
Roles are lowercase and a list, matching Shared Core: student, mentor, staff, admin | Clarification (internal)
Admins may create events too (staff or admin) | Additive
Real Shared Core login: with AUTH_MODE=shared-core, every protected request is checked with Shared Core's GET /auth/validate | Additive
New errors: 403 ACCOUNT_SUSPENDED, 503 SERVICE_DOWN | Additive
Test tokens now map to Shared Core's seed users (UUIDs); new admin-token | Clarification
Planned: GET /resources (shape below), used by the Resources page | Planned

</div>Subsystem 3 — Interface Contract v5

Subsystem: Career Events & Resources Version: v5 (Sprint 4) · Last updated: 2026-11-07 · Superseded by [[Interface Contract v6]] Repo: gmu-cs321-fall2026/Events_and_Resources

Any change to this page is posted here within 48 hours (SOW §6).

What changed since v4
Change	Type
User ids are UUIDs (Shared Core's ids), not numbers. Affects the {userId} path in GET /users/{userId}/events/registered and userId in the registration response	⚠️ Breaking
Roles are lowercase and a list, matching Shared Core: student, mentor, staff, admin	Clarification (internal)
Admins may create events too (staff or admin)	Additive
Real Shared Core login: with AUTH_MODE=shared-core, every protected request is checked with Shared Core's GET /auth/validate	Additive
New errors: 403 ACCOUNT_SUSPENDED, 503 SERVICE_DOWN	Additive
Test tokens now map to Shared Core's seed users (UUIDs); new admin-token	Clarification
Planned: GET /resources (shape below), used by the Resources page	Planned

Who this breaks: anything that sends a numeric userId. Subsystem 2 (Application & Readiness Tracker) reads GET /users/{userId}/events/registered for its calendar: send Shared Core's user UUID instead of a number. Everything else is unchanged.

Status at a glance
Interface	Status
GET /events (paging + filters), GET /events/{id}	Built (main)
POST /events (staff or admin)	Built (main)
POST /events/{id}/register	Built (main), userId is a UUID
GET /users/{userId}/events/registered	Built (main), {userId} is a UUID
UUID user ids + lowercase role list	Built (main)
Real Shared Core login (AUTH_MODE=shared-core)	Built (branch Yasmin, PR open)
GET /resources	Planned. Resources page uses sample data until it exists
GET /events?q= keyword search	Planned (MASON-10)
PUT / DELETE /events/{id}	Planned
GET /opportunities	Planned (MASON-13)
Cancel registration	In progress (branch Trang)

After pulling v5: registrations.user_id is now UUID. Recreate your local database once:

docker rm -f events-db
docker run --name events-db -e POSTGRES_PASSWORD=dev -e POSTGRES_DB=events -p 5432:5432 -d postgres:17

With Docker Compose instead: docker compose down -v then docker compose up --build.

Authentication

Protected requests send Authorization: Bearer <token>.

Endpoint	Who can call it
GET /events, GET /events/{id}, GET /resources	Anyone, no token needed
POST /events/{id}/register	Any logged-in user
GET /users/{userId}/events/registered	The user themselves; staff/admin for anyone
POST /events	staff or admin
PUT / DELETE /events/{id} (planned)	staff or admin
Which login check runs: AUTH_MODE
AUTH_MODE	Checks tokens with	Used for
fake (default)	The 4 test tokens below	Tests, CI, local work without Shared Core
shared-core	Shared Core's GET {SHARED_CORE_URL}/auth/validate (default http://localhost:8081)	Real logins, integration

Shared Core's answers and what we return:

Shared Core says	We return
200 {"userId", "roles", "status": "active"}	Request continues as that user
401 (bad or expired token)	401 UNAUTHORIZED
403 ACCOUNT_SUSPENDED	403 ACCOUNT_SUSPENDED
any other error, or no answer within 2 seconds	503 SERVICE_DOWN
Test tokens (AUTH_MODE=fake)

Same UUIDs and roles as Shared Core's seed users, so data lines up with real logins.

Token	User	userId	Roles
student-token	[jdoe@gmu.edu](mailto:jdoe@gmu.edu)	00000000-0000-0000-0000-000000000003	student
student2-token	[grad@gmu.edu](mailto:grad@gmu.edu)	00000000-0000-0000-0000-000000000004	student, mentor
staff-token	[staff@gmu.edu](mailto:staff@gmu.edu)	00000000-0000-0000-0000-000000000002	staff
admin-token	[admin@gmu.edu](mailto:admin@gmu.edu)	00000000-0000-0000-0000-000000000001	admin
Event object (unchanged from v4)

id, eventTitle, host, date (YYYY-MM-DD), time (HH:mm), location, category, audience, format (In-person / Virtual), registerLink, capacity (0 = unlimited), registeredCount. Allowed values for category, format and audience names: see [[Interface Contract v4]].

POST /events/{id}/register (response changed)

Auth: any logged-in user. No body; the user comes from the token.

Response 201 Created: userId is now a UUID string.

json
{ "id": 1, "eventId": 3, "userId": "00000000-0000-0000-0000-000000000003", "createdAt": "2026-11-06T22:06:32.271357" }
Status	code	When
400	VALIDATION_ERROR	id isn't a number
401	UNAUTHORIZED	No or invalid token
403	ACCOUNT_SUSPENDED	(shared-core mode) the account is suspended
404	NOT_FOUND	No event with that id
409	ALREADY_REGISTERED	Already registered for this event
409	EVENT_FULL	capacity > 0 and it's reached
503	SERVICE_DOWN	(shared-core mode) Shared Core didn't answer
GET /users/{userId}/events/registered (path changed)

Consumed by Subsystem 2 for its calendar.

	
Path param	userId: a UUID, e.g. 00000000-0000-0000-0000-000000000003
Auth	The user themselves, or staff/admin
Query params	page (≥ 1, default 1) · pageSize (1–50, default 20)
Sorting	By event date, then time, soonest first
GET /users/00000000-0000-0000-0000-000000000003/events/registered?page=1&pageSize=20

Response 200 OK: { "items": [Event + "registeredAt"], "page", "pageSize", "totalCount" } (same shape as v4).

Status	code	When
400	VALIDATION_ERROR	userId isn't a valid UUID (detail: "userId: must be a valid UUID"); page/pageSize out of range
401	UNAUTHORIZED	No or invalid token
403	FORBIDDEN	A non-staff user asking for someone else's list
403	ACCOUNT_SUSPENDED	(shared-core mode) suspended account
503	SERVICE_DOWN	(shared-core mode) Shared Core didn't answer
POST /events (who can call it changed)

Unchanged from v4, except staff or admin may call it (was staff only). Other roles get 403 FORBIDDEN.

GET /resources (planned)

Public. Returns approved resources only (student submissions stay hidden while pending; submissions are MASON-7). Shape agreed as a starting point; field names may be adjusted with MASON-7.

Param	Meaning
page, pageSize	Paging, same rules as GET /events
q	Keyword, matched in title, description, industry, type (case ignored)
major	An audience name, e.g. CS Majors, Juniors. Returns that audience's resources plus ones for All Students
type	One of Resume & Cover Letter, Interview Questions, Salary Negotiation, Elevator Pitch, Application Tips, Practice Tools

Response 200 OK

json
{
  "items": [
    {
      "id": 1,
      "title": "Tech resume checklist",
      "description": "One-page format, project bullets that show impact...",
      "type": "Resume & Cover Letter",
      "industry": "Technology",
      "link": "https://...",
      "majors": ["CS Majors", "IT Majors"],
      "sharedBy": "Career Services",
      "status": "approved"
    }
  ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 1
}
Errors: format and all codes

Format unchanged: {"error": "...", "code": "...", "detail": "..."}

Status	code
400	VALIDATION_ERROR, INVALID_JSON
401	UNAUTHORIZED
403	FORBIDDEN, ACCOUNT_SUSPENDED (new)
404	NOT_FOUND
405	METHOD_NOT_ALLOWED
409	ALREADY_REGISTERED, EVENT_FULL
500	INTERNAL_ERROR
503	SERVICE_DOWN (new)
Open questions
Question	For
Shared Core asked us to also serve GET /events/registered/{userId} for their gateway. Add it next to the current path?	Shared Core
Shared Core's pagination names are data / total; ours are items / totalCount. Which is final?	Shared Core, Q&I
Final resource field names (title, description, type, industry, majors, sharedBy)	MASON-7 (Jean)
Planned changes (additive, won't break v5 callers)
Change	Ticket
GET /resources live	MASON-12 / MASON-7
GET /events?q= keyword search	MASON-10
GET /opportunities + staff create/edit/delete	MASON-13
Cancel registration	MASON-23
Registration confirmation via Notifications POST /notifications/dispatch	waiting on Notifications