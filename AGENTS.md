# AGENTS.md — FitForge

Rules for any AI coding agent (Claude Code, Codex, Cursor, Gemini) working in this repo.
Keep this file short. Detail lives in `docs/`.

## What we are building
FitForge: gym management software for independent gyms (India-first), built for the **owner first**,
then staff, then members. See `docs/02-product-vision.md`.

## How we work (spec-driven)
1. **Intent** — a feature starts as a folder `docs/specs/NNN-name/`.
2. **Spec** — `spec.md`: user stories, rules, acceptance criteria. Human approves before code.
3. **Plan** — `plan.md`: data model, API, screens, files touched.
4. **Tasks** — `tasks.md`: small, ordered, checkable tasks.
5. **Build** — one task at a time; tests alongside.
6. **Verify** — acceptance criteria checked; `PROGRESS.md` updated.

Never write code for a feature whose `spec.md` is not marked `Status: Approved`.

## Memory
- `PROGRESS.md` — what's done, what's next. Read it first, update it last, every session.
- `docs/decisions.md` — every decision with date and reason. Don't re-litigate settled ones.

## Non-negotiables
- Permissions are checked on the **server** (and in DB policies), never only in the UI.
- Every money record stores who collected it (`collected_by_staff_id`) and how.
- Mobile-first: every owner/front-desk screen must work on a 360px-wide phone.
- Money in paise (integers), times in UTC, display in Asia/Kolkata.
- No secrets in the repo. Use `.env.local` (gitignored).

## Stack
See `docs/decisions.md` (D-003). Do not add a new dependency without noting why in the PR.
