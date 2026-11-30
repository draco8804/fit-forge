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
| D-012 | 2026-11-30 | One AI assistant, many tools. Every action (record payment, log food, check in…) is built once as a capability-checked **tool**. A single AI assistant chooses tools from what the user says, types or photographs. Each tool is marked *auto*, *confirm* or *never-by-AI*. The same tools are exposed to outside AIs via MCP (D-008) | New AI features become "add a tool", not "build a new AI". One permission system for screens, in-app AI and external AI. Extends D-008 | Accepted |
| D-013 | 2026-11-30 | Member food logging (voice / text / photo) moves into MVP as the last stage, after owner features. Forge character, coaching and challenges stay Phase 3 | Owner asked for it; it's the first member-owned data (D-011) and a reason to open the app on non-gym days. **Amends D-006** (meal-photo calories were Phase 3) | **Superseded by D-015** — food logging stays in-app but moves after MVP |
| D-014 | 2026-11-30 | Check-in: member's pass shows a QR that changes every 30 seconds; the front desk scans it with a phone/tablet/device. Fallback: search name, tap Check in | Owner confirmed every gym has a front desk or device. A rotating code can't be screenshotted and shared | Accepted |
| D-015 | 2026-11-30 | **MVP = foundation only:** (1) design system + website, (2) roles & capabilities incl. owner sign-up and the capability-checked tools API, (3) member login (phone OTP, one identity across gyms). Front-desk features (members, payments, attendance, PT, classes) become Milestone 2 | Owner's call: get the foundation and brand right first. Note: a gym can't run on M1 alone, so the old exit test ("a week without paper") moves to M2 | Accepted |
| D-016 | 2026-11-30 | AI cost strategy: **bring your own AI** via MCP (owner's Claude/ChatGPT plan pays for those requests) **plus** a small in-app AI for the few flows used daily by staff and members, using cheap models | MCP shifts cost to owners who already pay for an AI plan. But most front-desk staff won't use Claude, and GymForce already offers a ChatGPT/Claude connector, so MCP alone is parity, not a differentiator | **Proposed — needs owner OK** |
| D-017 | 2026-11-30 | M1 role management is plain tick-box UI (copy a role, tick what it can do, set limits). AI role creation waits for M3 | "Simple is better": owners understand checkboxes; GymForce's own staff screen is a plain list with one role type per person. Build tools so AI can be added later without redesign (D-012) | Accepted |

## Open questions
- Stack confirmation (D-003)
- Brand: colours, logo, tone — do you have a design/Figma, or do we create the design system?
- Website: owner-primary with two doors (recommended) — confirm
- Spec 001 §9 questions
- D-016 AI cost strategy (bring-your-own AI + small in-app AI)
- Repo is public: keep strategy docs public, or make the repo private?
