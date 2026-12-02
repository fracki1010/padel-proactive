---
type: plan
title: Plan — Automatic tournament scheduling
description: Technical blueprint and task list for the zone phase, availability and automatic match proposal of tournaments.
tags: [sdd, plan, tournaments]
timestamp: 2026-12-01T13:00:00Z
topic: sdd
slug: programacion-automatica-torneos
status: planned
spec: ../specs/programacion-automatica-torneos.md
---

# Plan — Automatic tournament scheduling

> Spec: [programacion-automatica-torneos](../specs/programacion-automatica-torneos.md) · Status: planned

## Approach

Three layers, kept apart so the logic can be tested without a database:

1. **Pure logic** (no I/O, fixed inputs, `node --test`):
   - zone fixtures and standings (wins, set difference, game difference, draw flag);
   - playoff crossings for eight qualifiers;
   - availability intersection and the greedy proposal (day, time, court), with pending for what does not fit.
2. **Persistence and service**: zone fields on the tournament and category, a per-pair availability record, zone and phase fields on the match, and service functions that call the pure logic.
3. **Surfaces**: admin routes (zone format, proposal, confirm, manual pick), client routes (own pair availability), public schedule (all matches with phase and time), and two frontend views (player availability, public schedule tab with phase).

Reuse, do not rewrite: `generateCategoryBracket` and `recordResult` for the playoff; `tournamentBlocking` for court ownership; the existing bookings and fixed turns for occupancy; `applyPlayers` and the server-derived team name.

## Data shape (intent, not schema code)

- Tournament: `matchDurationMinutes` (default 90), `zoneCount` (default 4, admin may change per tournament).
- Category: zone phase state (`zonesGenerated`, `playoffGenerated`).
- Team: `zone` (A–D or null).
- Match: `phase` (`zone` | `playoff`), `zone`, `startTime`, `endTime`, `status` gains `pending_schedule`.
- Availability: one record per team per tournament, a list of `{date, start, end}` ranges, merged on save.

## Risk forecast

- Pure logic and tests: tier 1.
- Models and service: tier 1, unless a change touches auth or client login (then tier 2 and the change is parked for human merge).
- Routes that identify the client: reuse the existing client auth as is. Changing that auth is out of scope and would be tier 2.
- Frontend views: tier 1.

## Tasks

Each task names the spec criterion it covers. The done-check is a command or an observable state.

| # | Task | Covers | Done-check |
|---|------|--------|-----------|
| T1 | Zone fixtures: round-robin inside each zone, pairs of three, plus validation of zone count against team count | AC zone of three | Test: 12 teams → 4 zones × 3 pairs, each pair plays 2 matches, no repeats |
| T2 | Zone standings: wins, then set difference, then game difference, then flagged draw | AC standings tie-break | Test: ordering and draw flag cases |
| T3 | Playoff crossings for 8 qualifiers in the reference pattern; refuse other counts | AC crossings, suposición 8 qualifiers | Test: A1-C2, B1-D2, C1-A2, D1-B2; count 6 → refusal |
| T4 | Availability: merge overlapping ranges per pair | Edge: overlapping ranges merged | Test: merge cases |
| T5 | Availability intersection for two pairs, slot length from match duration | AC overlap proposes; AC no overlap pending | Test: overlap, no overlap, exact boundary |
| T6 | Greedy proposal: day, time and court, skipping slots taken by bookings or other tournaments; pending when none fits; a pair never gets two proposed matches at the same time | AC court booked → pending; AC pair no second match | Test: booked court skipped; double-booking prevented |
| T7 | Persistence: tournament and team and match fields; availability record | All | Model tests for defaults and validation |
| T8 | Service: generate zones, generate playoff after zones, save availability (own pair only), proposal, confirm, manual pick with warning | AC own pair only; AC confirm shows on public | Service tests with stubs |
| T9 | Routes and controller for admin and client, plus public schedule with phase | AC confirmed on public; AC pending not shown with time; AC legacy bracket unchanged | Route tests |
| T10 | Frontend: player availability view (own pair, mobile first) | Acceptance on player entry | Build and lint pass; manual check on phone width |
| T11 | Frontend: public schedule tab shows phase per match, day sections | AC visitor schedule | Build and lint pass; manual check on desktop and phone |
| T12 | Frontend: admin proposal review and confirm | AC admin confirms | Build and lint pass |

## Order and parallelism

T1–T6 are independent of persistence and can be done first. T7 before T8. T8 before T9. T10–T12 after T9. No task touches a file another parallel task touches; the work runs sequentially to keep the review small.

## Rollback

Every change is additive: new fields with defaults, a new collection, new routes. Reverting the commit removes the surface; existing tournaments keep their bracket and manual scheduling. Created data stays inert.

## Verification plan

- Backend: `node --test` on the tournament test files listed in the config, plus the new scheduling test file. Full `npm run lint` in the backend.
- Frontend: `npm run build` and eslint on the touched files.
- Manual: desktop and phone-width check of the availability view and the public schedule; screenshots kept next to the progress file.
- Not run locally: the backend integration suite needs a live server on the local port; this is recorded as a gap.
