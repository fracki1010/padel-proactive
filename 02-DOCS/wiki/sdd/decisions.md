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

## 2026-12-01 — Direct-to-main workflow (constitution B1)

- **Decision:** code goes straight to `main` in the root and the three modules, as chosen at onboarding.
- **Why:** the owner's choice. The automatic gate (Q1–Q4) is what protects `main` instead of a pull-request review.
- **Note:** the modules' history contains pull-request merges (`#78`, `#90`). The choice applies from now on.
