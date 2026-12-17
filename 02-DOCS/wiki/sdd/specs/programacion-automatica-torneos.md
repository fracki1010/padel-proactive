---
type: spec
title: Spec — Automatic tournament scheduling
description: WHAT and WHY for automatic tournament scheduling — zone phase, player availability, proposed match times, admin confirmation, and a public schedule view.
tags: [sdd, spec, tournaments]
timestamp: 2026-12-01T12:00:00Z
topic: sdd
slug: programacion-automatica-torneos
status: planned
---

# Spec — Automatic tournament scheduling

> Slug: `programacion-automatica-torneos` · Status: planned · Created: 2026-12-01
> Approval: **approved in autopilot** (owner, 2026-12-01: "si llevalo solo hasta le final")
> Revision 2026-12-03: adds the rounds zone format (groups of four, two crossed rounds, then octavos). Approved by the owner on 2026-12-03.
> Inherits: [constitution](../constitution.md) · Respects: [decisions log](../decisions.md)
> Reference: the club's 3ra Categoría bracket for "Torneo Diciembre 2026 - Armando Lio & Uco Padel Indoor" (PDF, zones A to D, quarterfinals, semifinals, final, times such as "Miércoles 2 - 16:00hs - C1 UP").

## Problem & why
Tournaments today have only a single-elimination bracket. Every pair is seeded straight into the first round, and match times are set by hand by the admin. Players have no way to say when they are free, so the admin coordinates times by message, one pair at a time. The club also has no public place where players can see when their matches are. The real tournaments the club runs use a zone phase first (round-robin in groups of three, the top two of each zone advancing), so the current bracket cannot represent how they play.

## Cost of not building it
Without this, the admin keeps building each schedule by hand and chasing each pair for availability. No measured figure exists yet: the owner has not timed how long this takes per tournament. The visible cost is that players do not know their match time until the admin tells them, and that a schedule can clash with a pair's availability or a court already booked, and nobody notices until the day. The cost is real but has not been quantified.

## The cheapest alternative
The admin enters match times by hand in the existing scheduling step and posts the list in a group chat. That already exists for a single match and needs no new code. It does not solve collecting availability from both pairs, does not check conflicts with a pair's free time or court bookings, and does not give players a public place to look. It remains the fallback when a match is left pending.

## Goals
- A tournament can run a zone phase in one of two formats, chosen by the admin per tournament: round-robin groups of three, then a quarterfinal bracket; or groups of four played in two crossed rounds, then an octavos bracket. Both build the playoff from the zone results.
- Each pair can enter the time ranges it is free, from the club's public page, logged in as a client.
- The system proposes a day, time and court for each match that fits both pairs' free time and the court's availability.
- The admin reviews and confirms each proposal before it becomes the schedule.
- Players can see every match time of a tournament and the phase each match belongs to, from a public page.

## Non-goals / out of scope
- No automatic messages or notifications to players about their times (a later change, see Points to clarify).
- No change to the ranking points rule or to how results are recorded in an existing single-elimination tournament.
- No payment, no registration changes, and no changes to the client login or phone matching.
- No tournament types beyond one zone phase followed by a single-elimination playoff (no double elimination, no league table without a playoff).
- No automatic rescheduling after the admin confirms; a change after confirmation is a manual admin action.
- No rest rules between matches of the same pair beyond the availability the pair entered.
- Not included "just in case": a player-facing app, drag-and-drop schedule editing, multi-club tournaments, live scores.

## Users & context
- **Club admin** creates the tournament, chooses the zone format, triggers the proposal, reviews it, and confirms or changes it. Works from the admin area on desktop.
- **Player in a pair** (a registered client of the club) logs in on the club's public page and enters their pair's free time ranges. Works mostly on a phone.
- **Anyone visiting the club page** views the tournament's playoff bracket and its full match schedule. Does not log in.

Real users come from the constitution and the club's existing client base; no personas are invented.

## What the user can do
- **Admin:** choose the zone format for a tournament: round-robin (default: four zones of three pairs) or rounds (four zones of four pairs); confirm the playoff bracket once the zone phase is complete; trigger the proposal of match times; confirm or reject each proposed time; resolve a pending match by picking a day, time and court by hand.
- **Player in a pair:** enter, edit and remove the time ranges their own pair is free during the tournament dates. Can only do this for a pair they belong to.
- **Visitor:** view the playoff bracket and the complete match schedule of any published tournament.
- **Not allowed:** a player cannot enter availability for another pair, cannot confirm a time, and cannot edit a match. A visitor cannot change anything. Only an admin of the club can confirm a time.

## What result they get
- In the round-robin format, the zone phase shows each zone with its three pairs, each match, and a standings table ordered by wins, then set difference, then game difference, then a draw.
- In the rounds format, each zone shows its four pairs, round one (A and B), the crossing round (X and Y), and the same standings table.
- After the round-robin zone phase, the playoff bracket shows the top two of each zone with crossings between neighbouring zones, first against first (A against B, C against D, E against F, G against H), then second against second in the same pairs, then semifinals and the final.
- After the rounds zone phase, the octavos bracket shows all four pairs of each zone. First and second of each zone follow the same crossing as above; third and fourth cross among themselves in the same pattern (third of zone A against fourth of zone C, third of zone B against fourth of zone D, third of zone C against fourth of zone A, third of zone D against fourth of zone B). Then quarterfinals, semifinals and the final.
- The public schedule lists every match in date and time order, showing the phase, the two pairs, the court and the time, as in the reference layout ("Miércoles 2 - 16:00hs - C1 UP").
- A match with no compatible time shows as pending with a notice to the admin, and does not show a time on the public schedule.

*Reference status:* the layout reference is the PDF above, which the owner supplied. The owner has not yet approved a screenshot of the new schedule view. See Points to clarify.

## What it must respect
- **Court blocking by an in-progress tournament** (see the tournament-activation conflict rule): a tournament in progress owns its courts for its dates, and the scheduling must not place a match on a court it does not own, nor move or cancel an existing booking or fixed turn.
- **Existing bookings and fixed turns** occupy courts. A proposed match must not overlap one.
- **Server-side player and team rules** (decision of 2026-12-01, tournament players): players are resolved and the team name is derived on the server. Scheduling reads teams as the server stores them.
- **Team name derived from the resolved players** (decision of 2026-12-01): a pair's display name is never typed by the client when scheduling.
- **Unlinking clears the phone** (decision of 2026-12-01): a pair whose player was unlinked has no availability from that player's old phone.
- **Phone matching limit** (decision of 2026-12-01): matching a player to a client uses the shared normalizer, which does not strip the trunk prefix. Players whose phone does not match cannot be linked to a client and cannot enter availability from the public page until the admin links them.
- **Existing single-elimination tournaments keep working**: their bracket, results and scheduling by hand do not change.
- **Public pages stay public and read-only**: the tournament pages under the club's public area keep their current access and show no private data.

## How it proves it
- Automated tests run on the scheduling and zone logic with fixed inputs: two pairs with an overlap, no overlap, a court already booked, a court owned by another tournament, a pair with no availability entered, and the standings tie-break order. Output is saved in the progress folder for the change.
- An API check runs against a test tournament with the zone phase: the proposal endpoint returns the expected times for the fixture, and the public schedule endpoint returns the same matches with their phases.
- Manual check on desktop and on a phone-width viewport for the availability page, the admin proposal review and the public schedule. Screenshots are saved next to the progress file and compared to the approved reference before the change is closed.
- Evidence remains as: test output, the API check output, and the screenshots.

## Behaviour
- **Main path:** the admin picks the zone format and the tournament's pairs are split into zones. Pairs enter their free ranges. The admin triggers the proposal. The system proposes one day, time and court per match of the zone phase that fits both pairs' free ranges and the court's availability, and marks the others pending. The admin confirms each proposal. Once every zone match is confirmed or resolved, the admin confirms the playoff bracket, and the playoff matches get the same treatment.
- **Rounds format:** each zone plays round one (P1 vs P2 and P3 vs P4 in a four-pair zone), then two crossing matches: X is the winner of the first match against the loser of the second, and Y is the loser of the first against the winner of the second. Each pair plays exactly two matches. Standings use the same tie-break order, and all four pairs of each zone go to the octavos.
- **Edge cases:**
  - A pair entered no availability: its matches go to pending with a notice; no time is proposed for them.
  - Two pairs share no free time that fits a match duration: the match goes to pending.
  - A court is already booked or owned by another in-progress tournament at the only compatible time: that slot is skipped and the next compatible one is used; if none exists, the match goes to pending.
  - A pair entering a range that overlaps itself: the ranges are merged, not rejected.
  - A zone size other than three (round-robin) or four (rounds): refused with a clear error when the admin chooses the format.
  - A tie in the standings: resolved by the order in the Goals section (wins, set difference, game difference), then by a draw made by the admin, shown as a manual step.
  - In the rounds format, if all four pairs of a zone end with one win, only set and game difference decide the order; a remaining tie is shown as a manual draw. See Points to clarify.
  - Re-running the proposal after a confirmation does not change confirmed matches; only pending or unconfirmed matches are proposed again.
- **Error paths:**
  - Failed proposal: the admin sees that the proposal did not complete, and nothing is changed.
  - A player who is not in the pair, or an unknown pair: sees a generic "no tenés permiso para editar esta pareja" message. The message does not reveal whether the pair exists.
  - A confirmation that conflicts with a booking made after the proposal: the confirmation is refused and the match returns to pending with a notice to the admin. Existing bookings are never changed.

- **Shared courts across categories (decided by the owner, 2026-12-17):** all categories of one tournament share its courts. The proposal runs over every category at once, so a court and a pair's free time are checked against matches from every category of that tournament, not one category at a time. A pair that appears in two categories is never proposed two matches at the same time.

## Acceptance criteria
- Given a tournament with twelve pairs and four zones of three, When the admin triggers the zone phase, Then each zone holds three pairs and every pair plays two zone matches, once against each other pair in its zone.
- Given two zone matches with standings tied on wins, When the standings are shown, Then the pair with the larger set difference is listed first, and a remaining tie is flagged for a manual admin draw.
- Given a round-robin zone phase where each zone has finished, When the admin confirms the playoff bracket, Then the eight playoff pairs are the top two of each zone, paired first-of-zone-A against first-of-zone-B, first-of-zone-C against first-of-zone-D, first-of-zone-E against first-of-zone-F, first-of-zone-G against first-of-zone-H, and the seconds of the same zone pairs against each other.
- Given two pairs whose entered free ranges overlap for a match duration on a court with no booking, When the admin triggers the proposal, Then the match is proposed on that day, time and court, and the pair cannot have a second proposed match at the same time.
- Given two pairs with no overlapping free time, When the admin triggers the proposal, Then the match is marked pending with a notice to the admin and no time is shown on the public schedule.
- Given a court with an existing booking covering the only compatible time, When the admin triggers the proposal, Then that time is not proposed and the match is marked pending.
- Given a tournament with sixteen pairs in the rounds format, When the admin triggers the zone phase, Then each zone holds four pairs and plays exactly four matches: A and B first, then X (winner of A against loser of B) and Y (loser of A against winner of B).
- Given a rounds-format zone that has finished, When the admin confirms the playoff, Then the octavos pair first of zone A against second of zone C, first of zone B against second of zone D, first of zone C against second of zone A, first of zone D against second of zone B, third of zone A against fourth of zone C, third of zone B against fourth of zone D, third of zone C against fourth of zone A, and third of zone D against fourth of zone B, and all sixteen pairs advance.
- Given a rounds-format zone where all four pairs end with one win, When the standings are shown, Then they are ordered by set difference, then game difference, and any remaining tie is flagged for a manual admin draw.
- Given a pair that is not the player's own, When a player tries to enter availability for it, Then the entry is refused with the generic message, and nothing is stored.
- Given a proposed match, When the admin confirms it, Then the match shows as confirmed and appears on the public schedule with its date, start time, end time, court and phase.
- Given a visitor on the public tournament page, When they open the schedule, Then they see every confirmed match in date and time order, showing its phase, pairs, court and time, and pending matches are not shown with a time.
- Given a single-elimination tournament created before this change, When it is opened in the admin area, Then its bracket and manual scheduling work as before.

- Given two categories in the same tournament that both need the only court free at 18:00, When the admin triggers the proposal for all categories, Then only one of the two matches takes that court at 18:00 and the other is proposed at another compatible time or marked pending.
- Given one player who is registered as a pair in two categories of the same tournament, When the proposal runs, Then no two of that player's matches are proposed at overlapping times.

## Points to clarify
- **suposición tomada** — One match lasts 90 minutes by default; the admin can set another duration per tournament. *Base:* the reference shows start times only, and 90 minutes is the usual padel slot. *Riesgo:* a wrong default shortens or lengthens every proposed slot, so the admin must check it before the proposal. Resolved in clarify (autopilot). review-after.
- **suposición tomada** — The playoff needs exactly 8 qualifiers. If the zone format gives another number, the admin is refused the playoff until the zone format is changed; no byes are created. *Base:* the reference uses 8 qualifiers and the crossing pattern needs them. *Riesgo:* a club may expect byes in some formats, which this does not provide. Resolved in clarify (autopilot). review-after.
- **suposición tomada** — The admin can set a match time by hand on any day, time and court that does not conflict with court bookings or the owning tournament; the pairs' free ranges are not enforced for a manual pick, and the admin sees a warning when a pair's free time does not cover it. *Base:* the admin must be able to resolve pending matches, which the owner requested. *Riesgo:* a manual pick can contradict a pair's availability, which is why the warning is shown. Resolved in clarify (autopilot). review-after.
- **suposición tomada** — The public schedule uses the reference layout: one section per day, each match with time, court, pairs and phase. *Base:* the owner's reference PDF. *Riesgo:* the owner has not approved a screenshot; if the layout is rejected, only the view changes, not the data. Resolved in clarify (autopilot). review-after.
- **suposición tomada** — The default zone format is four zones of three pairs in round-robin, and the admin can choose the rounds format (four zones of four pairs) per tournament. *Base:* the owner's stated default, the reference PDF, and the owner's request for a second format on 2026-12-03. *Riesgo:* a zone of any other size is refused, not supported; the zone and crossing rules need a change in the Behaviour section for that.
- **suposición tomada** — A pair with no entered availability produces pending matches, not an error for the whole tournament. *Base:* the owner's decision that matches with no compatible slot stay pending until the admin resolves them. *Riesgo:* a tournament can stall in pending if pairs never enter availability, so the admin needs a visible count of pending matches.
- **suposición tomada** — Tie-breaks in the zone phase are: wins, then set difference, then game difference, then a manual draw. *Base:* the owner's stated order. *Riesgo:* if the club uses a different order for some categories, the standings logic changes.
- **suposición tomada** — In the rounds format, third and fourth place cross among themselves in the same pattern as first and second. *Base:* the owner confirmed this octavos pattern on 2026-12-03. *Riesgo:* no tournament has run in this format yet, so the 3rd and 4th pattern is untested in practice. review-after.
- **pregunta abierta** — In the rounds format, if all four pairs of a zone end with one win, is a tie-break by set and game difference alone acceptable, or should the club use another rule? The acceptance criteria for that case stay provisional until the owner answers.
- **decisión diferida** — Sending the proposed or confirmed times to players by message. Out of this cycle on purpose; the public schedule is the first channel.
- **decisión diferida** — Automatic rescheduling after confirmation. Out of this cycle on purpose.
- **área no formulable** — Rules for rest between matches of the same pair across days, once the club has played several tournaments with this feature. Not sharp enough to phrase yet.
- **suposición tomada** — One player in two categories is identified by the same key used for the circuit ranking (user id, or name plus phone). *Base:* the ranking already uses this key. *Riesgo:* a player registered under two different names is not detected as the same person. review-after.
