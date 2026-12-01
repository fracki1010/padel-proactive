---
type: plan
title: Tournament players linked to club clients (phase 1) — technical plan
description: Technical design for spec rules R1–R5. Server resolves players on create and update; the client picker reuses the existing search.
tags: [sdd, plan, tournaments, clients]
status: draft
phase: 1 of 4
timestamp: 2026-12-01T13:30:00Z
---

# Technical plan — tournament players linked to clients

## Where the logic lives

The rules run on the **server**, so the client stays the single source of truth no matter which screen saves the team.

- `padel-proactive-backend/src/services/tournament.service.js`: `createTeam` and `updateTeam` call a new resolver right after `validateTeamInput` and before the duplicate checks. Duplicate checks then see the resolved `playerNUserId`.
- New helper `resolvePlayers({ companyId, data })`, in the same service or in `src/services/tournamentPlayers.js` if the service file gets too large.

## Resolver behavior (per player N = 1, 2)

1. **`playerNUserId` set (R1):** load `User` by `_id` with `companyId` = the tenant. Not found → `400 "Jugador no encontrado en el club"`. Found → set `playerNName = user.name` and `playerNPhone = user.phoneNumber || ""`.
2. **No `playerNUserId`, phone set (R2):** `User.findOne({ companyId, phoneNumber: { $in: phoneCandidates(phone) } })` using `phoneCandidates` from `src/utils/phoneMatch.js`. Match → set `playerNUserId`, `playerNName`, and `playerNPhone` as in step 1.
3. **Otherwise (R3):** keep the typed name and phone, no link.

Tenant scope is enforced in every query (`companyId` from `req.user`, as in the existing controllers).

## Frontend (`padel-proactive-frontend/src/features/tournaments/components/TeamList.tsx`)

- Replace the plain `Select` in `PlayerFields` with a searchable picker over `GET /users?search=&page=&limit=` (the same server search that `useClientSearch` uses). First, check whether the fixed-bookings client picker can be reused as is. If not, compose one from `useClientSearch`.
- A linked player shows name and phone read-only, with an "Desvincular" action that clears `playerNUserId`.
- Phone entry stays free text. The server applies R2 on save, so the admin sees the linked name after saving. This keeps one source of truth, at the cost of a delay in the UI.

## Tasks (each reviewed before the next)

| # | Task | Files | Done when |
|---|------|-------|-----------|
| T1 | Resolver with unit tests: linked, phone match, no match, cross-tenant, invalid id, phone shapes `549`/`54`/local | `tournament.service.js` or `tournamentPlayers.js`, new test file | Tests cover R1–R3 and criteria 1–5 of the spec |
| T2 | Wire the resolver into `createTeam` and `updateTeam` | `tournament.service.js` | Duplicate checks use resolved ids; existing tournament tests still pass (criterion 6, 7) |
| T3 | Client picker: search, read-only linked fields, unlink | `TeamList.tsx`, possibly a new picker component | Criteria 1 and 8 in the browser |
| T4 | Verification | — | Backend suite passes (`npm run test:unit`, minus `api-sections-16-17-18`), frontend `npm run build` passes, staged lint clean on touched files, manual smoke test of create, edit and unlink |

## Risks and checks before coding

- **Search tenant scope:** confirm `getUsers` only returns the caller's club when the caller is not super admin (the code reads `req.user.companyId`; T1 verifies with a test).
- **QA users:** `phoneMatch` exports `isQaUser`. Decide whether QA users should be excluded from phone matches (planning default: exclude, to match how the rest of the module treats them). Confirm before T1.
- **Backend test style:** the tournament tests exist; T1 follows their pattern. Check whether they use a real database or mocks before writing the file.
- **Gate:** the frontend gate lints only staged files. Touched files with existing errors will block the commit, so T3 must be linted in isolation before committing.
