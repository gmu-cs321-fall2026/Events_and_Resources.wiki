<html><head></head><body><p>Welcome to the Events_and_Resources wiki</p>
<p>The discovery layer of <strong>Mason CareerLaunch</strong>: where students find career fairs, workshops, and info sessions, register for them, and browse prep resources and opportunity postings. Career Services staff publish the content; students use it.</p>
<hr>
<h2>📄 Interface contract</h2>
<blockquote>
<h3>➡️ [[Current contract: v8|Interface Contract v8]]</h3>
<p>Updated <strong>2026-11-19</strong> · Sprint 5 · matches <code>main</code> at PR #34</p>
</blockquote>
<p>Previous (superseded): [[Interface Contract v7]] · [[Interface Contract v6]] · [[Interface contract v5]] · [[Interface Contract v4]] · [[Interface Contract v3]] · [[Interface Contract v2]] · [[Interface Contract v1]]</p>
<p>Any change to the contract is posted here within <strong>48 hours</strong>.</p>
<p>How it runs: [[Docker and Architecture]]</p>
<hr>
<h2>Endpoints at a glance</h2>
<p>Status on <code>main</code>, Sprint 5 (feature freeze Nov 24).</p>

Endpoint | Who can call it | Status
-- | -- | --
GET /events (list, filters from, to, category, audience, format) | Anyone | ✅ Done
GET /events/{id} (detail + pop-up) | Anyone | ✅ Done
POST /events (create) | Staff or admin | ✅ Done
POST / DELETE / GET /events/{id}/register (register, cancel, am I registered?) | Any logged-in user | ✅ Done; now includes remind, waitlisted, waitlistPosition
PUT /events/{id}/register/reminder (remind me the day before, MASON-24) | Any logged-in user (own registration) | ✅ Done (Sprint 5)
GET /registrations/reminders (list for Notifications) | Staff or admin | ✅ Done (Sprint 5)
POST / DELETE /events/{id}/waitlist (join / leave, MASON-18) | Any logged-in user | ✅ Done (Sprint 5)
GET /events/{id}/waitlist, PUT /events/{id}/capacity (MASON-19) | Staff or admin | ✅ Done (Sprint 5)
GET /users/{userId}/events/registered | The user, or staff/admin | ✅ Done (userId is a UUID)
GET /users/me/events/registered (My events, MASON-9) | Any logged-in user | ✅ Done (Sprint 5)
POST /session/login, GET /session/me (website login) | Anyone / any logged-in user | ✅ Done (Sprint 5)
GET/POST /opportunities, GET/PUT/DELETE /opportunities/{id} (MASON-13) | Anyone reads; staff or admin write | ✅ Done (Sprint 5)
Real Shared Core login (AUTH_MODE=shared-core) | — | ✅ Done; test tokens still the default
GET /events?q= keyword search (MASON-10) | Anyone | ✅ Done (Sprint 5)
GET /resources + submit a resource for review (MASON-7) | Anyone reads; logged-in users submit | 🔜 Coming soon
Approve resources from students (MASON-11) | Staff or admin | 🔜 Coming soon
PUT / DELETE /events/{id} | Staff or admin | 🔜 Coming soon
Registration confirmation / "you got a spot" through Notifications | — | 🔜 Coming soon

</body></html>