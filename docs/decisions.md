# Decision log

| ID | Date | Decision | Why | Status |
|---|---|---|---|---|
| D-001 | 2026-11-30 | Spec-driven workflow; AGENTS.md + PROGRESS.md as shared memory | Specs keep AI agents from drifting; repo is the source of truth, not chat | Accepted |
| D-002 | 2026-11-30 | MVP starts with staff & roles (spec 001) | Owner's first action; every feature depends on permissions | Accepted |
| D-003 | 2026-11-30 | Stack: Next.js (App Router) + TypeScript + Tailwind + shadcn/ui; Supabase (Postgres, Auth OTP, Row-Level Security); deploy on Vercel; PWA for mobile | RLS enforces permissions in the DB; phone OTP built in; one codebase serves web + installable mobile app | **Proposed — needs owner OK** |
| D-004 | 2026-11-30 | Capability-based RBAC; roles = bundles; multi-role per staff | Small gyms: one person, many jobs; code checks capabilities, not role names | Accepted |
| D-005 | 2026-11-30 | `branch_id` on all records from day 1 | Multi-branch later without migration | Accepted |
| D-006 | 2026-11-30 | Member AI buddy "Forge" deferred to Phase 3 | Retention feature; needs gyms on platform first | Accepted |

## Open questions
- Stack confirmation (D-003)
- Brand: colours, logo, tone — do you have a design/Figma, or do we create the design system?
- Website: owner-primary with two doors (recommended) — confirm
- Spec 001 §9 questions
