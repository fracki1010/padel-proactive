---
type: progress
title: Progress — Automatic tournament scheduling
slug: programacion-automatica-torneos
timestamp: 2026-12-01T18:00:00Z
---

# Progress — Automatic tournament scheduling

Spec: [programacion-automatica-torneos](../specs/programacion-automatica-torneos.md) · Plan: [plan](../plans/programacion-automatica-torneos.md)

## Done

- T1–T6 pure logic in `padel-proactive-backend/src/services/tournamentScheduling.js`, 23 tests in `src/tests/tournamentScheduling.test.js` (all pass).
- T7 models: `TournamentZoneMatch`, `TournamentAvailability`, zone and schedule fields on `Tournament` and `TournamentMatch`.
- T8 service: `tournamentSchedule.service.js` (zones, results, standings, playoff, availability, proposal, confirm, manual pick).
- T9 routes: admin zone and schedule routes; client routes for the pair's own availability; public schedule with phase per match.
- Validation: zone count and match duration, 2 tests.
- T10 player availability page (`PublicAvailabilityPage.tsx`), linked from the public tournament schedule tab.
- T11 public schedule shows the phase of each match.
- T12 admin panel `ZonePhasePanel.tsx`, mounted in the schedule tab of the tournament detail.

## Verification

- Backend lint: pass. Tournament test suite (config apply command plus validation): 208 pass, 0 fail.
- Frontend build: pass. ESLint on every touched frontend file: pass. The 4 `jsx-a11y` errors in `CategoryList`, `ScheduleMatchModal` and `TournamentFormModal` are preexisting debt in untouched files.
- `rsc risk` on the change: tier 1, no human approval required.

## Second pass (manual draw and database tests)

- Manual draw for zone ties: admin orders tied teams per zone; server resolves ties only for full groups; refused after the playoff. 3 pure tests added (26 total).
- Database-backed tests `src/tests/tournamentSchedule.db.test.js` (4 tests, all pass against a local MongoDB 7 on a non-production port). They skip without `TEST_MONGO_URI`.
- Backend suite: 211 pass, 4 skipped (database tests without the variable). Frontend build pass.

## Not verified

- Routes over HTTP: the service is tested against a real database, but the HTTP layer is not.
- The UI was not run in a browser: the local preview is blocked by CORS on the production API, and the new endpoints are not deployed.
- The UI in a browser, on desktop and phone width.

## Decision queue

- [review-after] Q2 — Match duration 90 minutes by default (spec clarify). Confirm with the club.
- [review-after] Q3 — Playoff only for eight qualifiers (four zones). Confirm the club never needs byes.
- [review-after] Q4 — Public schedule layout taken from the reference PDF. The owner has not approved a screenshot.
- [review-after] Q5 — Playoff matches are confirmed through the same panel. The public bracket does not show the proposed time until confirmed.
