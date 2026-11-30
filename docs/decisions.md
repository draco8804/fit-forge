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
| D-010 | 2026-11-30 | Visual direction locked: website **1B "soft"**: light-grey canvas, white glass surfaces, black primary buttons, four muted pastels with fixed meanings (sage = paid, mustard = due, lavender = trial, blush = lapsed), Geist type. Tokens in `docs/05-design-system.md` | Founder picked it over the bold-gradient 1A; calm and gender-neutral, avoids black+neon fitness clichés; pastels double as status colours on the dashboard | Accepted |
| D-011 | 2026-11-30 | Member app may be more colourful than the owner dashboard (same pastel family, used larger) | Owner side needs calm and readability; member side needs warmth and motivation | Accepted |
| D-012 | 2026-11-30 | Mascot "Forge": funny, no glow. Character design parked until after the website | Founder preference; website comes first | Accepted |
| D-013 | 2026-11-30 | Brand hero colour: **forge orange** #E8501F (buttons/text use #C8410E for contrast). Pastels stay for status tiles and the calm canvas. Not saffron (#FF9933); never pair large orange and green areas | Founder wants an orange character (Duolingo-style ownership). Research: gym software is generic blue/teal; premium fitness brands commit to one bold colour (`docs/04-design-research.md`, Phase 1c). Red-orange reads as energy, avoids saffron's political/religious meaning | Accepted |
| D-014 | 2026-11-30 | Website hero art: anime-style sunrise island above the clouds, two original lifters (bald man with orange sweatband, ponytailed woman) doing a back double-biceps pose, smiling bouncing kettlebells/dumbbells, squat rack, bench with tablet. Made with Higgsfield | Calm world + bold brand; funny and ownable; no stock-gym-photo look; tablet enables a scroll-zoom into the product. Original characters only (no existing cartoon IP) | Accepted |

## Open questions
- Stack confirmation (D-003)
- ~~Brand colours~~ → D-010. Logo and tone still open.
- Website: owner-primary with two doors (recommended) — confirm
- Spec 001 §9 questions
