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

## 2026-12-01 — Zone matches live in their own collection (programacion automatica)

- **Options:** (1) store zone matches in the bracket collection with a zone round; (2) a new collection for zone matches; (3) change the bracket's unique index.
- **Decision:** option 2. `TournamentZoneMatch` is a new collection. The bracket collection gets only additive fields (`startTime`, `endTime`, `scheduleStatus`).
- **Why:** the bracket collection has a unique index on (category, round, position). Changing it on production data needs a migration, which is tier 2.

## 2026-12-01 — Game difference is optional in the zone tie-break (programacion automatica)

- **Decision:** game scores are optional. Without them, a tie on wins and sets is flagged for a manual draw, and the playoff is refused while the tie stands.
- **Why:** results stored so far only carry sets.
- **Known gap:** there is no screen yet to record a manual draw. An unresolved tie blocks the playoff.

## 2026-12-01 — A pair belongs to a client by normalized phone (programacion automatica)

- **Decision:** a logged-in client may edit a pair when the normalized phone of their account matches one of the pair's players.
- **Why:** no link exists between a client account and a team player. This inherits the trunk-prefix limit recorded in the phone matching decision above.

## 2026-12-01 — The playoff is defined only for eight qualifiers (programacion automatica)

- **Decision:** four zones give eight qualifiers, with the reference crossings. Any other count is refused. No byes are created.

## 2026-12-01 — Unscheduled matches are pending state, not errors (programacion automatica)

- **Decision:** a match with no compatible time or court gets `scheduleStatus: pending`. The public schedule shows no time for it. The admin resolves it by hand.

## 2026-12-01 — Manual draw resolves zone ties (programacion automatica)

- **Options:** (1) leave the tie flagged and block the playoff; (2) the admin orders the tied teams, stored per zone on the category; (3) break ties by registration order.
- **Decision:** option 2. The order only breaks ties no criterion separates, and it resolves a tie only when it covers every member of the tied group. It is refused once the playoff exists.
- **Why:** option 1 leaves a real tournament stuck. Option 3 is arbitrary and can override the rules the owner set.

## 2026-12-02 — Availability is entered per player as unavailable blocks (programacion automatica)

- **Options:** (1) one pair-level record of free ranges, loaded by one account; (2) per-player records, each player marks the times they do not work; (3) keep free ranges per player.
- **Decision:** option 2. Each player's account stores its own unavailable blocks. The free time of a player is the club's day window (the span of its active time slots) minus those blocks. A pair plays in the intersection of its two players' free time. A pair where a player has not saved anything is not scheduled: the match stays pending.
- **Why:** the owner asked for each player to enter the times they do not work, and the partner may not share the account. Storing blocks keeps the window a server rule: changing club hours changes the free time without rewriting what the players entered.
- **Consequence:** records saved before this change have no player and are ignored. The test pair must enter its blocks again.

## 2026-12-02 — The club day runs to midnight when a slot crosses it (programacion automatica)

- **Decision:** a slot that ends at or before its start runs past midnight, so the club day window ends at 24:00. Tournament matches still never cross midnight.
- **Why:** the club's real slots run to 00:30. Ending the window at 23:00 dropped the evening part of the day from the schedule.

## 2026-12-18 — Eight zones of two pairs: the winner of a zone plays the loser of the opposite zone (programacion automatica)

- **Decision:** a format with eight zones of two pairs. Each zone plays one match. The two pairs of every zone go to octavos (sixteen pairs). Zone A meets zone E, B meets F, C meets G and D meets H, in both directions: first of one zone against second of the other.
- **Why:** the owner asked for it. It gives sixteen playoff pairs, so it extends the 2026-12-01 rule of eight qualifiers to this format only.
- **Consequence:** the four-zone rule above still applies to four zones. The spec and the zone-count validation do not yet cover this format; see the open conflict below.

## 2026-12-19 — The format recommendation is one drawer, computed on open (programacion automatica)

- **Decision:** the format drawer computes the options when it opens, with no extra click. It shows the recommended format first and the other options below, each with its explanation, matchdays and phases. "Recalcular" applies a new minutes-per-day value.
- **Why:** the owner wanted the recommendation to be the first thing read, not an action to trigger.

## 2026-12-19 — A format must fit the tournament days exactly (programacion automatica)

- **Decision:** the format planner counts the tournament days inclusively (24 to 27 December is four days). An option is recommended only when its matchdays fit that count exactly. Zone formats for sixteen pairs need at least five days, so a four-day tournament gets only the direct bracket.
- **Why:** the planner was built on this rule before today; this entry records it so the owner can change the count of days if the tournament dates change.

## OPEN CONFLICT 2026-12-19 — Pairs with no entered availability: pending (spec) or free (code)

- **Status:** pending the owner's decision. Not yet decided.
- **Recorded rule:** the 2026-12-02 entry above says a pair where a player has not saved anything is not scheduled, and the match stays pending.
- **Code today:** `tournamentSchedule.service.js` calls `pairFreeRanges` with `missingAsFree: true`. A player with nothing saved counts as free all club day, and the match is marked as unverified.
- **To decide:** keep the code (free all day, flagged) and record it as a new decision, or revert to pending as the spec says.
