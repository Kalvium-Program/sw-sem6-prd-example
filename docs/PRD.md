# Campus Events — worked PRD

## 1. Document info

Team 12 (example); Sprint 1; DevOps; authors Casey and Sam; faculty reviewer Taylor; v1.1; Draft; 27 November 2026.

## 2. Overview and background

Campus event volunteers use Campus Events to confirm the latest room before sending attendees to a workshop. When a room moves or a release fails, a volunteer on a second laptop may have to wait for the original developer to start or recover the API. The team needs a second operator to run a current copy of the service, check changes before release, and restore it after a compatible app failure without losing event records. The API already serves event records. This project changes how the service is started, checked and recovered, not how rooms are assigned.

## 3. Target users

- **Registration volunteer (Sam):** checks the current room and directs attendees. When the API is unavailable, the volunteer has to ask someone with a working copy.
- **Student operator:** starts the service, checks changes, and handles recovery. Today those steps depend on the original developer.

## 4. Goals and success measures

- G1: A second operator starts the documented stack from a prepared fresh clone within five minutes on the lab machine.
- G2: A reviewer sees a failing check on the provided faulty PR before merge.
- G3: A second operator recovers the events route and its original dummy record after a compatible app failure.

## 5. Features and requirements

| ID | Feature | Priority |
|---|---|---|
| F1 | Start the app stack with one documented command | Must |
| F2 | Check pull requests in CI | Must |
| F3 | Retain records across app replacement | Must |
| F4 | Restore a compatible release using a runbook | Must |
| F5 | Show a short diagnostic checklist in the README | Should |

## 6. User stories and acceptance criteria

**F1 · Start the service.** As a student operator, I want to start the full stack from a fresh clone so the desk can use it without the original developer.
- From a fresh clone with documented prerequisites met, one command starts the stack without manual service starts.
- `GET /api/events` returns HTTP 200 and the expected dummy workshop and its room.

**F2:** As a reviewer, I want a PR check so I can see regressions before merging.
- A valid PR shows passing lint, build and smoke checks.
- A fixture PR with a broken events route fails the smoke check and keeps app logs.

**F3 · Keep event records.** As a registration volunteer, I want an app replacement to leave existing event records intact so I can still direct attendees to the right room.
- Given a running stack, record one dummy event ID and label, then replace only the app container.
- After app replacement, the same record is returned without re-seeding.

**F4:** As an operator, I want repeatable rollback steps so I can recover without the author.
- From the prepared compatible fault, a second operator follows the runbook and `/version` reports the recorded known-good release.
- `/api/events` returns HTTP 200 and the original dummy record without restarting PostgreSQL or deleting its volume.

## 7. Non-functional requirements

- Reliability: startup and smoke checks time out rather than hang indefinitely.
- Security: no real credentials in tracked files or logs.
- Data: only dummy event records in test evidence.

## 8. Scope

**In scope:** F1–F5 for the existing API.

**Out of scope:** Public status dashboard: terminal diagnostics meet the immediate need. Automated schema rollback: this release exercise changes only the app.

## 9. User flow and design

Operator starts stack → requests `/version` and `/api/events` → checks logs if the route fails → restores known-good app if compatible → repeats both checks.

## 10. Tech stack and architecture

Target: Docker Compose with Nginx proxy, Node.js API and PostgreSQL on a named volume. 

```text
Operator → Nginx → Node.js API → PostgreSQL → named volume
```

 GitHub Actions: checkout → lint → build → start → smoke test → retain logs on failure → clean up. With prerequisites and dummy settings prepared, start with `docker compose up -d --build --wait`. These are planned changes; the linked baseline is already working but does not claim the target CI or proxy.

## 11. Real-world exposure plan

Real users: invite two campus event volunteers to try the demo by Week 5. Ask what information they need before trusting the events response.

## 12. Milestones and weekly plan

| Week | Deliverables |
|---|---|
| 3 | F1 startup; F3 retained record |
| 4 | F2 CI checks and failure evidence |
| 5 | F4 rollback handoff; F5 if time permits; volunteer feedback |

## 13. Risks, assumptions and open questions

- Cold builds may miss the startup target: pre-pull base images and document the test conditions.
- A later schema change may break compatibility: stop and review it separately.
- Assumption: operators have Docker Compose v2 and a free local port.
- Open question: which event fields do volunteers need first?

## 14. Change log

| Version | Date | What changed | Why |
|---|---|---|---|
| v1.0 | 26 Nov 2026 | First draft included public dashboard | Explore volunteer visibility |
| v1.1 | 27 Nov 2026 | Moved dashboard to Out of scope | Prioritize CI and rollback within build weeks |
