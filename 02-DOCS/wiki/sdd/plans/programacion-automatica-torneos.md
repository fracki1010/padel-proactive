---
type: plan
title: Plan — Automatic tournament scheduling
description: Technical blueprint and task list for the zone phase in two formats (round-robin of three, rounds of four), availability, automatic match proposal and the playoff of eight or sixteen pairs.
tags: [sdd, plan, tournaments]
timestamp: 2026-12-03T12:00:00Z
topic: sdd
slug: programacion-automatica-torneos
status: planned
spec: ../specs/programacion-automatica-torneos.md
---

# Plan — Automatic tournament scheduling

> Spec: [programacion-automatica-torneos](../specs/programacion-automatica-torneos.md) · Status: planned · Revision 2026-12-03: adds the rounds zone format (groups of four, two crossed rounds, octavos).

## Approach

Three layers, kept apart so the logic can be tested without a database:

1. **Pure logic** (no I/O, fixed inputs, `node --test`):
   - zone fixtures for both formats (round-robin of three; rounds of four with the crossing matches X and Y);
   - standings (wins, set difference, game difference, draw flag), shared by both formats;
   - playoff crossings for eight qualifiers (quarterfinals) and for sixteen pairs (octavos);
   - availability intersection and the greedy proposal (day, time, court), with pending for what does not fit.
2. **Persistence and service**: a zone format on the tournament, zone and phase fields on the match, a round number for the rounds format, a per-pair availability record, and service functions that call the pure logic.
3. **Surfaces**: admin routes (zone format, proposal, confirm, manual pick), client routes (own pair availability), public schedule (all matches with phase and time), and frontend views (format choice, player availability, public schedule with phase, admin review).

Reuse, do not rewrite: `computeZoneStandings` for both formats; `generateCategoryBracket` and `recordResult` for the playoff; `tournamentBlocking` for court ownership; the existing bookings and fixed turns for occupancy; `applyPlayers` and the server-derived team name.

**Finding from reading the code (2026-12-03):** `generatePlayoff` in `src/services/tournamentSchedule.service.js` (around line 363) hardcodes `bracketSize: 8` and the rounds 2 and 3. The octavos format needs a sixteen-team skeleton with rounds 1 to 4. `bracket.service.js` already supports sizes up to 64, so the change is in the service, not in the bracket builder. `playoffCrossings` in `tournamentScheduling.js` (line 138) only defines the eight-team case.

## Data shape (intent, not schema code)

- Tournament: `matchDurationMinutes` (default 90), `zoneCount` (default 4, admin may change per tournament), `zoneFormat` (`round_robin` default | `rounds`).
- Category: zone phase state (`zonesGenerated`, `playoffGenerated`), `bracketSize` (8 or 16, set by the format).
- Team: `zone` (A–D or null).
- Zone match: `round` (1 or 2, for the rounds format; always 1 for round-robin), `zone`, `phase` (`zone`).
- Match: `phase` (`zone` | `playoff`), `zone`, `startTime`, `endTime`, `status` gains `pending_schedule`.
- Availability: one record per team per tournament, a list of `{date, start, end}` ranges, merged on save.

## Risk forecast

- Pure logic and tests: tier 1.
- Models and service: tier 1, unless a change touches auth or client login (then tier 2 and the change is parked for human merge).
- The playoff service change (`generatePlayoff`) touches existing bracket generation for single-elimination tournaments: tier 1, but the legacy path needs its own test.
- Routes that identify the client: reuse the existing client auth as is. Changing that auth is out of scope and would be tier 2.
- Frontend views: tier 1.

## Tasks

Each task names the spec criterion it covers. The done-check is a command or an observable state.

| # | Task | Covers | Done-check |
|---|------|--------|-----------|
| T1 | Zone fixtures for both formats: round-robin inside zones of three (existing `buildZoneFixtures`), and rounds fixtures for zones of four: round one (A, B), then crossing matches X (winner A vs loser B) and Y (loser A vs winner B), generated once round one finishes; refuse any zone size other than three or four | AC zone of three; AC rounds of four | Test: 12 teams → 4 zones × 3 pairs, 2 matches each; 16 teams → 4 zones × 4 pairs, 4 matches each, X and Y built from the right results; zone size 5 refused |
| T2 | Zone standings: wins, then set difference, then game difference, then flagged draw. Reused for both formats | AC standings tie-break; AC rounds tie with one win each | Test: ordering and draw flag cases; four pairs with one win each → draw flagged |
| T3 | Playoff crossings: keep the eight-pair function; add the sixteen-pair octavos crossings (1st and 2nd as today, 3rd and 4th among themselves in the same pattern); refuse other counts | AC crossings; AC octavos crossings; suposición 3rd/4th pattern | Test: A1-C2, B1-D2, C1-A2, D1-B2; A3-C4, B3-D4, C3-A4, D3-B4; count 6 → refusal |
| T4 | Availability: merge overlapping ranges per pair | Edge: overlapping ranges merged | Test: merge cases |
| T5 | Availability intersection for two pairs, slot length from match duration | AC overlap proposes; AC no overlap pending | Test: overlap, no overlap, exact boundary |
| T6 | Greedy proposal: day, time and court, skipping slots taken by bookings or other tournaments; pending when none fits; a pair never gets two proposed matches at the same time | AC court booked → pending; AC pair no second match | Test: booked court skipped; double-booking prevented |
| T7 | Persistence: tournament `zoneFormat`; category `bracketSize`; zone match `round`; team `zone`; match fields; availability record. Defaults keep existing tournaments on round-robin | All; AC legacy bracket unchanged | Model tests for defaults and validation; an existing tournament loads with `round_robin` |
| T8 | Service: generate zones by format; create round-two crossing matches for the rounds format once round one ends; generate the playoff with bracket size 8 or 16 by format, keeping the single-elimination path unchanged; save availability (own pair only); proposal; confirm; manual pick with warning | AC own pair only; AC confirm shows on public; AC octavos; AC legacy bracket | Service tests with stubs, including a legacy single-elimination bracket that still generates eight-slot rounds |
| T9 | Routes and controller for admin and client, plus public schedule with phase. Admin sets the format when generating zones; refuses a format change once zones exist | AC confirmed on public; AC pending not shown with time; AC legacy bracket unchanged | Route tests |
| T10 | Frontend: format choice when the admin generates zones (round-robin default, rounds option) | AC admin chooses format | Build and lint pass |
| T11 | Frontend: player availability view (own pair, mobile first) | Acceptance on player entry | Build and lint pass; manual check on phone width |
| T12 | Frontend: public schedule shows phase per match, day sections | AC visitor schedule | Build and lint pass; manual check on desktop and phone |
| T13 | Frontend: admin proposal review and confirm; octavos bracket view with sixteen slots | AC admin confirms; AC octavos bracket | Build and lint pass |

## Order and parallelism

T1–T6 are pure logic and can be done first, in any order. T7 before T8. T8 before T9. T10–T13 after T9. No task touches a file another parallel task touches; the work runs sequentially to keep the review small.

## Rollback

Every change is additive: new fields with defaults, a new collection, new routes, a new zone format that defaults to the current behaviour. Reverting the commit removes the surface; existing tournaments keep their bracket and manual scheduling. Created data stays inert.

## Verification plan

- Backend: `node --test` on the tournament test files listed in the config, plus the new scheduling test file. Full `npm run lint` in the backend.
- Frontend: `npm run build` and eslint on the touched files.
- Manual: desktop and phone-width check of the availability view and the public schedule; screenshots kept next to the progress file.
- Not run locally: the backend integration suite needs a live server on the local port; this is recorded as a gap.
