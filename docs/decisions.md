# Decision log

| ID | Date | Decision | Why | Status |
|---|---|---|---|---|
| D-001 | 2026-11-30 | Spec-driven workflow; AGENTS.md + PROGRESS.md as shared memory | Specs keep AI agents from drifting; repo is the source of truth, not chat | Accepted |
| D-002 | 2026-11-30 | MVP starts with staff & roles (spec 001) | Owner's first action; every feature depends on permissions | Accepted |
| D-003 | 2026-11-30 | Stack: Next.js (App Router) + TypeScript + Tailwind + shadcn/ui; Supabase (Postgres, Auth OTP, Row-Level Security); deploy on Vercel; PWA for mobile | RLS enforces permissions in the DB; phone OTP built in; one codebase serves web + installable mobile app | **Proposed — needs owner OK** |
| D-004 | 2026-11-30 | Capability-based RBAC; roles = bundles; multi-role per staff | Small gyms: one person, many jobs; code checks capabilities, not role names | Accepted |
| D-005 | 2026-11-30 | `branch_id` on all records from day 1 | Multi-branch later without migration | Accepted |
| D-006 | 2026-11-30 | Member AI buddy "Forge" deferred to Phase 3 | Retention feature; needs gyms on platform first | Accepted |

| D-007 | 2026-11-30 | MVP = responsive web app installable as PWA (owner + staff). Native member app later | One codebase, no app-store review, ships updates instantly; front desk often uses a laptop/tablet anyway | Accepted |
| D-008 | 2026-11-30 | AI architecture: build a capability-checked API first. In-app AI features call it; an MCP server (Phase 2) exposes the same API to outside assistants (Claude, ChatGPT) | One permission system for humans, in-app AI and external AI. MCP is a door, not the features themselves | Accepted |
| D-009 | 2026-11-30 | Capabilities can carry limits (amount, %, masked); over-limit actions become approval requests | Covers "manager can refund small amounts" without new roles | Proposed |
| D-010 | 2026-11-30 | Product rule: if a feature makes the app more powerful but significantly harder to use, it isn't finished being designed | Simplicity is our edge over feature-heavy competitors (GymForce lists 12 modules across 3 tiers) | Accepted |
| D-011 | 2026-11-30 | B2B2C foundation: a member is a global person (phone identity) linked to gyms through memberships. Gym owns membership/payment/attendance data; member owns workouts, body metrics, food, goals | "The membership belongs to the gym, the fitness journey belongs to the member." Cheap to model now, a costly migration later. Guardrails in `05-mvp-features.md` §1. A member can hold memberships at several gyms and switch between them; no gym search/marketplace (guardrail 1) | Accepted |
| D-012 | 2026-11-30 | One AI assistant, many tools. Every action (record payment, log food, check in…) is built once as a capability-checked **tool**. A single AI assistant chooses tools from what the user says, types or photographs. Each tool is marked *auto*, *confirm* or *never-by-AI*. The same tools are exposed to outside AIs via MCP (D-008) | New AI features become "add a tool", not "build a new AI". One permission system for screens, in-app AI and external AI. Extends D-008 | **Proposed — needs owner OK** |
| D-013 | 2026-11-30 | Member food logging (voice / text / photo) moves into MVP as the last stage, after owner features. Forge character, coaching and challenges stay Phase 3 | Owner asked for it; it's the first member-owned data (D-011) and a reason to open the app on non-gym days. **Amends D-006** (meal-photo calories were Phase 3) | **Proposed — needs owner OK** |

## Open questions
- Stack confirmation (D-003)
- Brand: colours, logo, tone — do you have a design/Figma, or do we create the design system?
- Website: owner-primary with two doors (recommended) — confirm
- Spec 001 §9 questions
- D-012 one-assistant-many-tools; D-013 food logging in MVP
- MVP additions S1, S2, S6 (`docs/05-mvp-features.md` §3)
- Check-in method for MVP: member scans gym's QR poster (recommended) vs desk scans member's QR
