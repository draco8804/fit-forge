# 01 — Research (30 Nov 2026)

## 1. How software gets built in the AI era

**Spec-driven development (SDD) is the mainstream practice.** You write a structured, behaviour-oriented
spec *before* an AI agent writes code. Without a maintained spec, requirements scatter across chat history
and become hard to review or hand off ([Vercel](https://vercel.com/i/spec-driven-development)).
GitHub's Spec Kit had ~150k stars by Nov 2026 ([Taskade](https://www.taskade.com/blog/spec-driven-development)).

The loop most teams use: **intent → spec → plan → tasks → build → verify**, and you don't move on until the
current phase is validated ([Addy Osmani](https://addyosmani.com/blog/good-spec/)).

Practical takeaways we adopt:
- **AGENTS.md** is converging as the "README for agents" across tools
  ([Trilogy AI](https://trilogyai.substack.com/p/the-six-pillars-of-spec-driven-work)). Claude Code reads
  CLAUDE.md, so our CLAUDE.md just imports AGENTS.md.
- A small AGENTS.md beats a big one — Vercel's evals used a compressed 8 KB index.
- A spec states intent but cannot *force* the agent to follow it. Anything that must always hold
  belongs in scripts/tests/CI ([Vercel](https://vercel.com/i/spec-driven-development)).
- The 2026 problem is **drift, not speed** — agents produce working-looking code fast; specs + tests keep
  it on target ([AI Tech Connect](https://dev.to/rishi_kora/spec-driven-development-with-ai-coding-agents-the-2026-playbook-4c32)).

**How this repo applies it:** `docs/specs/NNN/{spec,plan,tasks}.md`, `PROGRESS.md` as session memory,
`docs/decisions.md` as the decision log, permission rules enforced as tests.

## 2. Design principles for 2026 SaaS

1. **Calm design** — minimal chrome, focus on the work (Linear is the reference)
   ([saasui.design](https://saasui.design/blog/7-saas-ui-design-trends-2026)).
2. **Intent first, dashboard second** — a command bar / plain-language input as a first-class surface;
   one dataset reported +27% first-week retention vs dashboard-first
   ([Clockwise data via CompleteAI](https://completeaitraining.com/news/intent-based-interfaces-outperform-saas-dashboards-by-27-in/)).
   Treat as directional, not proven.
3. **Visible AI** — when AI acts, show what it did, its confidence, and how to undo/intervene.
4. **No empty dashboards** — new users must land on something useful (seed data, setup checklist)
   ([Userpilot](https://userpilot.com/blog/ux-trends)).
5. **Mobile-first, WhatsApp-native** (our addition for India): the owner lives on his phone and WhatsApp.

## 3. Market & competitors

- Core features are table stakes: membership, billing, scheduling, reporting. Differences show up in
  **usability, reliability, support, and fit to the gym's model**
  ([GeekChamp](https://geekchamp.com/?p=250948)).
- Common complaints when owners switch: clunky interfaces, unresponsive support, rigid systems
  ([Gymdesk](https://gymdesk.com/blog/paper-to-software-switch-gym-owners)).
- **GymForce** (India, our reference): 48 features across 3 tiers; WhatsApp alerts, biometric
  (ESSL/ZKTeco), payroll and multi-branch gated to higher tiers. Full inventory captured in chat 30 Nov.
- **Staff roles in the market:** Gymflow uses Owner / Manager / Reception / Trainer
  ([Gymflow](https://support.gymflow.io/en/articles/8587615-manage-staff-roles)); PushPress uses
  cumulative Front Desk → Coach → Admin ([PushPress](https://www.pushpress.com/blog/how-to-train-your-gym-staff-on-your-software));
  GymMaster ships role templates, starts staff at minimal access
  ([GymMaster](https://www.gymmaster.com/user-manual/manual_staffmembers_add_staff_details_permissions));
  Gymdesk: only the owner can add/remove staff, change billing, or change permissions
  ([Gymdesk](https://docs.gymdesk.com/en/help/docs/managers)). Glofox needs a second account for someone who is
  both receptionist and trainer — a gap we can fix.

## 4. Evidence behind our differentiators

- **Silent churn:** 53% of gym members stop attending without cancelling
  ([Zenoti](https://www.zenoti.com/thecheckin/ai-member-retention-for-gyms)). Visit-frequency drop is one of the
  strongest churn signals ([Glofox](https://www.glofox.com/blog/ai-churn-prediction/)).
- **UPI AutoPay** covers gym memberships; ₹15,000 per-debit cap without re-auth; mandates crossed 1.27B
  in Nov 2025 ([Razorpay](https://razorpay.com/blog/master-recurring-payments-upi-autopay-guide/),
  [Razorpay](https://razorpay.com/blog/?p=26979)). UPI Collect is deprecated for new AutoPay registrations from
  28 Feb 2026 — build on intent flow ([Razorpay docs](https://razorpay.com/docs/payments/payment-gateway/s2s-integration/recurring-payments/upi)).
- **Photo calorie AI:** NIH-led test of 4 apps (incl. Cal AI, MyFitnessPal) found calories and fat
  underestimated by ~⅓ (250–345 kcal per meal) ([HealthDay](https://www.healthday.com/health-news/nutrition/how-accurate-are-photo-based-calorie-apps-4-are-put-to-the-test)).
  → If we build it, show ranges and ask the user to confirm portions.
- **Two-audience websites:** pick a primary audience and give the other its own section
  ([Apexure](https://www.apexure.com/landing-page-examples/handyman-hound-landing-page)); "two clear doors in the
  hero" outperform one generic headline ([Contra](https://contra.com/community/lddDIgb9-designing-a-two-path-website-for-pregnant)).
