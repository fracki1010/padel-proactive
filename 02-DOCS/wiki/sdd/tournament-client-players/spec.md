---
type: spec
title: Tournament players linked to club clients (phase 1)
description: Draft spec. Teams link their players to existing club clients by selection or by phone number.
tags: [sdd, spec, tournaments, clients]
status: draft
phase: 1 of 4
timestamp: 2026-12-01T13:00:00Z
---

# Tournament players linked to club clients — phase 1

## Intent

Tournament teams should reference the club's real clients, so names and phones stay consistent and later features (WhatsApp notices, client-facing registration) have a reliable link.

## Current state

- A team stores each player as free text (`player1Name`, `player2Name`, phone) and an optional `player1UserId` / `player2UserId`.
- The team form already has a per-player client picker, but it loads every client of the club in one dropdown with no search, and choosing a client does not fill name or phone.

## Rules

- **R1 — Linked player, client data is the source.** When a player is linked to a client, the team's name and phone for that player come from the client. The team form shows them read-only.
- **R2 — Phone lookup.** When an admin enters a phone number for a player who is not linked, the system looks up a client of the same club with that phone, using the existing canonical phone normalization (`canonicalPhoneKey` / `normalizeCanonicalClientPhone`). A match links the player and applies R1.
- **R3 — Unlinked players stay allowed.** A player with no matching client is saved with the typed name and phone and no link.
- **R4 — Client selection replaces the dropdown.** The client picker becomes a search by name or phone, over the club's clients only. It never loads the full client list.
- **R5 — Applies on save.** The rules run whenever a team is created or saved. Existing teams are not migrated in phase 1.

## Acceptance criteria

1. Selecting a client fills name and phone read-only, and the saved team has `playerNUserId` set to that client.
2. Typing a phone that matches one client of the same club links that client and overwrites the typed name with the client's name.
3. Typing a phone with no match saves the player unlinked, with the typed name and phone.
4. The phone match uses the same normalization as client creation: `549`, `54` and local shapes of one number all match the same client.
5. A client from another club never matches (tenant scope).
6. The duplicate-player check per category still applies to linked and unlinked players.
7. Existing teams are unchanged until edited, and an edit runs R1–R3.
8. The client search returns at most a fixed number of results and never the full list.

## Out of scope (later phases)

- Client-facing public registration (phase 2).
- WhatsApp notices for registration, schedule and results (phase 3).
- Payment of the registration fee (phase 4).
- Migrating existing unlinked teams to clients (decided: no).

## Known limits

- The shared phone normalizer does not strip the trunk prefix `0` or `15`. A number typed as `011 5555-1234` is not matched to a client stored as `541155551234`. Fixing it belongs to the shared normalizer, which login and bookings also use, so it is a separate change.

## Open items

- None blocking.
