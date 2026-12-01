---
type: constitution
title: padel-proactive — Constitution
description: Project non-negotiables for padel-proactive, ratified by the owner.
tags: [sdd, constitution]
timestamp: 2026-12-01T12:00:00Z
topic: sdd
version: v1.0.0
ratified: 2026-12-01
---

# padel-proactive — Constitution

> **Ratified v1.0.0 on 2026-12-01.** The automatic quality gate (Q4) is committed on `main` in the backend (`b9af320`), the frontend (`805a899`) and the worker (`439b326`). The secret scan (S2) runs in the root and the three modules. The accessibility lint (A2) is active in the frontend (`d12146e`), with 15 open findings. The size budget (P2) is checked by hand. Decisions are in `02-DOCS/wiki/sdd/decisions.md`.

## Known facts (from onboarding)

- Goal: Ship new features faster
- Project kind: software · software scope: complex
- Assistant: Claude Code
- Technical level: technical
- Repo layout: a root repo plus three module repos, each with its own git history:
  `padel-proactive-backend`, `padel-proactive-frontend`, `padel-proactive-whatsapp-worker`.

## 1. Stack canon

- Frontend: React, Vite, TypeScript, ESLint (`padel-proactive-frontend`).
- Backend: Node.js, ESLint, `node --test` (`padel-proactive-backend`).
- WhatsApp worker: Node.js, `node --test` (`padel-proactive-whatsapp-worker`).

## 2. Quality bar

- **Q1.** A commit to a module must pass that module's lint before it lands: `npm run lint` in the module.
- **Q2.** Backend and worker commits must pass `npm test` in the module.
- **Q3.** Frontend commits must pass `npm run build` (runs `tsc -b` and `vite build`). The frontend has no test suite yet.
- **Q4.** Q1–Q3 run **automatically** on every commit, through a git hook. Nothing relies on someone remembering to run them.
  *Status: active in the working copy of each module, not yet committed.* Backend runs lint and unit tests (the server-dependent `api-sections-16-17-18` test stays out). Worker runs its tests. Frontend lints only the staged `.ts`/`.tsx` files, so legacy errors block only the files you touch.

## 3. Conventions

- **C1.** Commit messages follow Conventional Commits: `type(scope): subject`. The history already uses this form.
- **C2.** Commits and pull requests carry no AI attribution lines (fixed principle, see §5 and the fixed principles below).

## 4. Branching & shipping

- **B1.** Work goes straight to `main` in every repo: the root and the three modules. The choice is recorded in `02-DOCS/wiki/sdd/decisions.md`.
- **B2.** A commit reaches `main` only after Q1–Q4 pass.
- **B3.** Decided: `padel-proactive-whatsapp-worker`'s branch `fix/digest-date-label` keeps its 3 unmerged commits, untouched. The worker gate is on `main`. See `decisions.md`.

## 5. Security & privacy floor

- **S1.** No secret is ever committed. Environment files (`.env*`), keys (`*.pem`, `*.key`) and SSH keys are gitignored in the root repo, and each module must ignore its own.
- **S2.** A secret scan (gitleaks) runs on staged changes. The script exists in `.githooks/pre-commit`.
  *Status: active in the root repo and in each module's working copy, not yet committed in the modules.* The root `core.hooksPath` was unset until this step. The modules already pointed at `.githooks`, and their gitleaks hook is versioned.

## 6. UX / accessibility floor

- **A1.** The frontend meets WCAG 2.2 Level AA for every screen it ships.
- **A2.** `eslint-plugin-jsx-a11y` runs as part of the lint gate (Q1). A violation blocks the commit. Examples: an `<img>` without `alt`, a button or link without an accessible name, a non-interactive element with an event handler.
- **A3.** Every interactive control works with the keyboard alone, and shows a visible focus indicator.
- **A4.** Text and essential UI meet the WCAG contrast minimums (4.5:1 for body text, 3:1 for large text and UI components).
  *Status: A2 is enforced on the frontend's staged files since `d12146e`, with 15 existing findings in 7 files as open debt. A1, A3 and A4 are verified by review.*

## 7. Performance budgets

- **P1.** Baseline, measured on the frontend build dated 2026-11-05: the entry chunk `index-DF6xAVsz.js` is 1,562,017 bytes raw and 433,701 bytes gzip. It is the only JS chunk `index.html` loads, so the whole app ships in one file. Re-measure on the next build and update this line.
- **P2.** The initial JavaScript, measured gzip, must not grow past the baseline in P1. Any increase is recorded in the amendment log with the reason.
- **P3.** Screens that most users do not open on load (for example administration and configuration) are loaded on demand with `React.lazy`. The frontend has no `React.lazy` today.
  *Status: not yet enforced. The size is measured by hand until a gate checks it.*

## 8. Knowledge & decisions

- **K1.** Significant decisions are appended to `02-DOCS/wiki/sdd/decisions.md` with date, options considered and the reason.
- **K2.** Knowledge sync is on: changes under `01-TOOLS/`, `02-DOCS/wiki/` and `02-DOCS/attachments/` travel to teammates through the `rsc/knowledge` branch.

## Fixed principles

- **F1.** Git authorship belongs to the human. No `Co-Authored-By` for an AI and no "generated with" footer.
- **F2.** Every significant decision is logged (see K1).

## Definition of Done (the merge bar `verify` runs against)

A change is done when all of these hold:

1. The module's lint passes (Q1), and its tests or build pass (Q2 or Q3).
2. The secret scan is clean (S2).
3. The commit message is Conventional Commits (C1) and has no AI attribution (F1).
4. Any significant decision is logged (K1).

## Amendment log (append-only)

| Date | Version | Change | Why |
|------|---------|--------|-----|
| 2026-12-01 | draft | Draft generated by `rsc onboard`. | The SDD floor needs a constitution; ratification is the `constitution` phase's. |
| 2026-12-01 | draft | Sections 1–5, Definition of Done and fixed principles filled from the interview. Sections 6–7 left open. | Completes the interview; ratification still pending. |
| 2026-12-01 | draft | Sections 6 (accessibility, WCAG 2.2 AA) and 7 (bundle size baseline and no-growth rule) filled. | Owner chose options 1 for both. |
| 2026-12-01 | v1.0.0 | Ratified by the owner. | First ratified version. |
