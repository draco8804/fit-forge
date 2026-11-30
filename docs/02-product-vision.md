# 02 — Product vision

## One line
**FitForge lets a gym owner run his gym from WhatsApp and his phone — and tells him which members are
quietly slipping away before they leave.**

## Who, in order
1. **Owner** — pays us. Busy, on the floor, on his phone. Worries: cash leakage, unpaid renewals, staff he
   can't watch, members who disappear.
2. **Staff** — front desk, trainers, manager. Needs fast, simple screens with only what their job requires.
3. **Member** — wants check-in, payments, progress, and a reason to keep coming back.

## Design principles (FitForge-specific)
1. **Owner sees money and people in 5 seconds.** Home = today's collections, renewals due, members missing.
2. **Push, don't pull.** Important things arrive on WhatsApp; the owner shouldn't need to open the app.
3. **One person, many hats.** A staff member can hold several roles (trainer + front desk) — no second account.
4. **Every rupee has a name.** Every payment records who collected it and how.
5. **Ask, don't hunt.** A command bar: "who hasn't paid this month?", "add member Ravi 3-month plan".
6. **Calm UI.** Few colours, big tap targets, no feature clutter. Hide what a role can't use.
7. **Honest AI.** AI suggests; humans confirm money and messages. Show ranges, not fake precision.
8. **Power without complexity (D-010).** If a feature makes us more powerful but harder to use, it isn't designed yet.
9. **Gym owns the membership; member owns the journey (D-011, proposed).** No marketplace or other-gym ads inside a gym's member experience.

## Unique features — shortlist (keep it uncluttered)
Each one is tied to a real pain. ★ = in MVP.

| # | Feature | Pain it solves | Why it's different |
|---|---|---|---|
| ★1 | **Missing Members radar** | 53% of members stop coming without cancelling | Rule-based in MVP (no ML): "usually 4×/week, not seen 10 days". One-tap WhatsApp nudge from staff. |
| ★2 | **Owner's Daily Brief on WhatsApp** | Owner doesn't open dashboards | 9 PM: today's collections by staff, tomorrow's renewals, 5 missing members. Reply-able. |
| ★3 | **Cash accountability / shift close** | Cash leakage at front desk | Every cash payment tagged to staff; end-of-shift "I have ₹X" vs system total; owner sees mismatches. |
| ★4 | **Multi-hat staff & capability roles** | Small gyms: one person does 3 jobs | Roles are capability bundles; a person can hold several; owner edits defaults in plain language. |
| 5 | **UPI AutoPay memberships** | Chasing renewals every month | Member approves once; renews automatically under ₹15k cap. Phase 2. |
| 6 | **Ask FitForge (command bar)** | Owners hate menus | Natural-language search + actions, permission-aware. Search in MVP, actions Phase 2. |
| 7 | **"Forge" — member AI buddy** | Members drop off, feel unseen | Friendly character: streaks, check-in nudges, meal photo → calorie *range*, trainer-approved plans. Phase 3. |
| 8 | **Self-serve freeze/pause** | Members cancel when travelling | Pause instead of quit; owner sets rules. Phase 2. |

What we deliberately **don't** do early: website builder, loyalty points, inventory, multi-branch management
UI (but the data model supports branches from day 1).

## Website story — recommendation
Two stories is **not** too complicated if structured right:
- **Owner is the primary audience** (he pays). Hero speaks to him.
- One shared line, then **two doors**: "I run a gym" / "I train at a gym".
- Owner path = a story of his day: *6 AM opens shutter → front desk collects cash → 2 regulars stop coming →
  9 PM WhatsApp brief tells him all of it.* Show, don't list 48 features.
- Member path = short, warm, character-led (Forge), ending in "Ask your gym for FitForge" / find a gym.
- Member side stays small until the member app exists (Phase 2–3). Don't build two full sites now.

## Member AI buddy "Forge" — recommendation
Good idea, wrong time. It's a **member retention** feature, and retention only matters once gyms are on the
platform. Park it for Phase 3, but design the brand character now so the website and app feel consistent.
When built: calorie estimates shown as ranges with portion confirmation (photo apps underestimate by ~⅓),
and the gym's trainer stays in the loop — that's our angle vs Cal AI: *the buddy is connected to your real gym
and trainer*.
