# Decisions log

Append-only. Each entry: date, options considered, the decision, and the reason.

## 2026-12-01 — Automatic quality gate scope (constitution Q1–Q4)

- **Options:** (1) lint and tests only on staged files, legacy errors block only the files you touch; (2) fix all frontend lint errors first; (3) leave the frontend out of the gate for now.
- **Decision:** option 1. The gate lints staged `.ts`/`.tsx` files in the frontend. The backend runs full lint and unit tests (excluding `api-sections-16-17-18`, which needs a live server on :3000). The worker runs its tests.
- **Why:** the frontend had 234 lint errors, and a blocking full-lint gate would stop every frontend commit. The backend lint and worker tests already pass.

## 2026-12-01 — Accessibility floor (constitution A2)

- **Options:** (1) WCAG 2.2 AA with `eslint-plugin-jsx-a11y` in the gate; (2) contrast and keyboard review by hand; (3) no formal floor.
- **Decision:** option 1. Installed `eslint-plugin-jsx-a11y` 6.10.2 in the frontend (commit `d12146e`).
- **Why:** it is the only part of the accessibility floor a tool can check on every commit.
- **Known debt:** 15 jsx-a11y findings in 7 files (12 `label-has-associated-control`, 3 `no-autofocus`). They block only when one of those files is staged.

## 2026-12-01 — Worker fix branch (constitution B3)

- **Options:** (1) merge `fix/digest-date-label` into `main`; (2) delete the branch; (3) leave the branch as it is and put the worker gate on `main` separately.
- **Decision:** option 3. The worker gate is committed on `main` (`439b326`). The branch keeps its 3 unmerged commits, untouched.
- **Why:** those commits add features (for example, forwarding media for receipt verification). Merging or deleting them would change `main` without review.

## 2026-12-01 — Tournament players: rules run on the server (spec R1–R3)

- **Options:** (1) the server resolves players on create and update; (2) the frontend resolves them and the server trusts the payload.
- **Decision:** option 1. The rules live in `src/services/tournamentPlayers.js`, a pure module with injected lookups, wired into `createTeam` and `updateTeam`.
- **Why:** every screen that saves a team gets the same behavior, and the client stays the source of truth.

## 2026-12-01 — Unlinking a player also clears the phone

- **Options:** (1) unlink clears only the client id; (2) unlink clears the id and the phone.
- **Decision:** option 2.
- **Why:** with option 1, the phone rule (R2) would relink the same client on the next save. The server rule is not changed: a link sent with a phone that matches a client still relinks.

## 2026-12-01 — Phone matching uses the same normalizer as client login

- **Decision:** `phoneCandidates` on the typed number, matched with `$in` on the club's clients. QA users never match.
- **Known limit:** the shared normalizer does not strip the `0` or `15` trunk prefix, so `011 5555-1234` does not match a client stored as `541155551234`. Fixing it changes login and bookings, so it is a separate change.

## 2026-12-01 — Frontend picker reuses the fixed-bookings drawer

- **Decision:** `TeamList` imports `ClientPickerDrawer` from `features/fixed-bookings`.
- **Why:** it already does server search with infinite scroll. The cost is a cross-feature import. Moving it to `components/` is a later refactor.

## 2026-12-01 — Direct-to-main workflow (constitution B1)

- **Decision:** code goes straight to `main` in the root and the three modules, as chosen at onboarding.
- **Why:** the owner's choice. The automatic gate (Q1–Q4) is what protects `main` instead of a pull-request review.
- **Note:** the modules' history contains pull-request merges (`#78`, `#90`). The choice applies from now on.

## 2026-12-01 — Team name is derived from the resolved players

- **Options:** (1) the frontend keeps sending `name` built from the typed names; (2) the server derives `name` from the resolved players on create, and on update when a player field changes; (3) the server ignores `name` and always derives it.
- **Decision:** option 2. The frontend no longer sends `name`. The server builds `"<player1Name> / <player2Name>"` after the resolver runs. Status-only edits keep the stored name.
- **Why:** the typed names were overwritten by the linked clients, so the stored name could disagree with the players shown. Deriving it on the server keeps one rule for every caller.
- **Known debt:** teams saved before this change keep their typed name. They are not migrated.
