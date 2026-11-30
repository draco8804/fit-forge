# 05 — MVP feature list (draft)

**Status:** Feature catalogue · **Date:** 30 Nov 2026

> **Scope update (D-015):** the MVP is now **foundation only**: design system + website, roles & capabilities, member login. Everything else in this doc is the full feature catalogue, sequenced into milestones M2–M4 in `03-roadmap.md` (visual: `index.html`). Check-in uses a 30-second rotating QR scanned at the front desk (D-014). Food logging stays in-app, in M4.
**Builds on:** `02-product-vision.md`, `03-roadmap.md`, `04-market-research.md`, spec 001
**Product rule (D-010):** *If a feature makes the app more powerful but significantly harder to use, we haven't finished designing it.*

---

## 1. Strategy on one page

### Copy the basics, compete on everything around them
GymForce shows what Indian owners already pay for: 12 modules across 3 tiers (Growth, Pro, Enterprise), all priced on request ([gymforce.in](https://gymforce.in), read 30 Nov 2026). That is useful **evidence of demand**: features many owners pay for are less risky to build. But matching them only makes us equal. Nobody switches gyms' software to get the same thing.

So the MVP has two layers:
- **Table stakes:** the smallest set of GymForce-equivalent features a gym needs to drop paper and Excel.
- **Reasons to switch:** a few AI-first features that GymForce doesn't do, or hides in expensive tiers.

### What "AI-first" means for us
**Not** a chatbot bolted onto menus. GymForce already has a ChatGPT/Claude connector that answers questions and takes confirmed actions (read on gymforce.in, 30 Nov 2026). So "talk to your gym data" is **not** a differentiator any more.

For us, AI-first means: **the AI does the boring work, and a person confirms in one tap.**
1. Typing is replaced by photo, voice and short sentences (Hindi + English).
2. The app comes to the owner (WhatsApp brief); he doesn't have to dig through screens.
3. AI suggests; people approve anything involving money or messages (vision principle 7).
4. Every AI feature has a measurable outcome: minutes saved, rupees recovered, members back.

### The B2B2C idea — "the membership belongs to the gym, the fitness journey belongs to the member"
**My view: strong idea, real trap, so build the foundation now and the member features later.**

- **Why it's strong:** It gives members a reason to use our app on their own (workouts, progress, history follow them). It builds a network that GymForce, as a pure B2B tool, can't. And over time it could open a second revenue stream (member subscriptions).
- **The trap:** Gym owners deeply distrust platforms that build their own relationship with "their" members. ClassPass is the cautionary tale: studios complained it sold their classes back to them at a discount, and it faced a class-action lawsuit over listing businesses without consent ([VICE](https://www.vice.com/en/article/classpass-said-angry-studios-are-a-vocal-minorityhere-are-35-more-of-them/), [PYMNTS](https://www.pymnts.com/legal/2021/fitness-app-classpass-unfairly-targeted-small-businesses/)). If an owner sees FitForge as "the app that helps my members leave", he won't sell it to them.
- **Guardrails (proposed):**
  1. **No marketplace, no ads for other gyms, ever,** inside a gym's member experience.
  2. **Clear data split:** gym-owned = membership, payments, attendance, staff notes. Member-owned = workouts, body measurements, food, goals, profile. The gym can see the member-owned data while the member is with them (with consent); the member keeps it if they leave.
  3. **The receiving gym benefits:** a new member arrives with their history, so the trainer starts on day 1 instead of from zero. That makes portability a selling point to owners, not a threat.
- **Legal note [V]:** India's DPDP Act does **not** give a right to data portability (unlike GDPR) ([Bird & Bird](https://cm.twobirds.com/en/insights/2023/global/decrypting-indias-new-data-protection-law-key-insights-and-lessons-learned)). So member-owned data is a product choice we make, not something the law requires. Fitness and body data still needs clear consent.
- **What this changes today:** only the data model. A member is a **global person** (identified by phone number), linked to a gym through a **membership**. Spec 001 already does this for staff ("a phone number can be staff at multiple gyms"). **Accepted as D-011.**
- **Several gyms, one person:** a member can hold memberships at more than one gym (e.g. home gym in Pune, another in Mumbai) and switch between them in the app, like switching WhatsApp accounts. **There is no gym search by city** in MVP, because a directory of gyms is a marketplace (guardrail 1). A later, opt-in "travel pass" network, where gyms *choose* to accept visitors and earn from them, is a Phase 3 idea to validate with owners.
- **To validate (new hypotheses):** H7 — owners accept member-owned workout data if the guardrails are explained. H8 — members value keeping their history across gyms.

### Learning from Tolan (and other character apps)
Facts [V]:
- Tolan's makers chose an alien rather than a human or robot, partly so users would feel warmth without the creepiness of a too-human character, and to avoid romantic roleplay ([Tolan design blog](https://www.tolans.com/relay/designing-tolan-part-1-characters), [TechFlow](https://www.techflowpost.com/en-US/article/26276)).
- New users take a personality interview that matches them to a companion, and can customise its look ([G2](https://www.g2.com/products/portola/discuss)).
- Tolan is built around memory and consistent character; a model upgrade that cut memory-recall errors by 30% was reported to lift next-day retention by over 20% ([dig.watch](https://dig.watch/?p=239304)).
- Warnings: emotional-support AI carries real legal and safety risk ([TechCrunch](https://techcrunch.com/2026/10/19/tolan-snags-30m-for-its-ai-companion-that-helps-users-navigate-life)), and Character.ai went into Chapter 11 in October 2026 ([Magica](https://magica.com/news/tolan-raises-30m-ai-companion-free-access)) — characters alone aren't a business.

What we take [R]:
1. **Our character "Forge" is a brand, not a feature.** Design it now. It lives on the website and, later, the member app.
2. **Non-human, warm, a little goofy.** Not a muscle-bound trainer, not a human face.
3. **Memory over chat.** Forge is valuable because it remembers your last workout, your knee issue and your 3-day streak, not because it chats.
4. **Stay in our lane.** Forge is a fitness buddy, not a therapist. Firm boundaries and hand-off rules for anything outside fitness.
5. **The owner side stays calm and professional.** At most, a light touch of Forge in the WhatsApp brief's tone. Owners want numbers, not a mascot.

---

## 2. MVP feature list

**MVP exit test (unchanged from roadmap):** a real gym runs a full week on FitForge without paper or Excel.
Status: ✅ = market-validated (competitors sell it) · 🔶 = our bet, needs owner validation · 🧪 = new idea in this doc.

### A. Table stakes (GymForce parity, simplest version)
| # | Feature | Simplest version | Status | Spec |
|---|---|---|---|---|
| T1 | Owner sign-up & gym setup | Phone OTP, one setup screen, checklist home | ✅ | 001 |
| T2 | Staff, roles & capabilities | Default roles, multi-hat staff, audit log | ✅ | 001 |
| T3 | Members & plans | Plans with price/duration; add, renew and upgrade a member | ✅ | 002 |
| T4 | Enquiries (leads) | Name, phone, interest, follow-up date; convert to member in one tap | ✅ | 002 |
| T5 | Payments & receipts | Cash/UPI/card record; Razorpay UPI payment link; GST receipt on WhatsApp | ✅ | 003 |
| T6 | Dues & renewal reminders | Due list + click-to-send WhatsApp (API automation in Phase 2) | ✅ | 003/005 |
| T7 | Attendance | Member QR + manual check-in; front-desk mode | ✅ | 004 |
| T8 | Basic reports | Collections, renewals due, attendance; Excel export | ✅ | 005 |
| T9 | Personal training (PT) packages | Sell a PT package (e.g. 12 sessions), assign a trainer, trainer marks a session done, remaining count shown; commission % per trainer | ✅ GymForce module 6 | new |
| T10 | Class scheduling | Weekly timetable, capacity, member books from pass link, trainer marks attendance | ✅ GymForce module 8 | new |

### B. Reasons to switch (AI-first)
| # | Feature | Pain | Simplest version | AI does / human does | Status |
|---|---|---|---|---|---|
| S1 | **Snap-to-import** | Switching from a paper register or Excel is a big barrier (assumption, validate); GymForce offers Excel import, and lists migration planning under Enterprise | Photograph register pages or upload Excel → AI pulls out names, phones, plans, expiry dates → staff reviews a table and fixes anything flagged | AI reads and flags low-confidence rows / staff confirms | 🧪 |
| S2 | **Quick entry (type or speak)** | Front desk is busy; forms are slow | One box: "Ravi Kumar 9876… 3 month 4500 cash" (Hindi or English, typed or spoken) → pre-filled form → Confirm | AI fills the form / staff confirms | 🧪 |
| S3 | **Owner's Daily Brief on WhatsApp** | Owner doesn't open dashboards | 9 PM message: collections by staff, tomorrow's renewals, 5 missing members, one suggested action | AI writes the summary from real numbers / owner reads | 🔶 vision ★2 |
| S4 | **Missing Members radar + nudge** | Members quietly stop coming | Rule-based list ("usually 4×/week, not seen 10 days") + an AI-drafted personal WhatsApp in the member's language + a count of who came back | AI drafts / staff sends | 🔶 vision ★1 |
| S5 | **Cash shift close** | Cash leakage at the desk | End of shift: "I have ₹X" vs system total; mismatches go to the owner | No AI | 🔶 vision ★3, H6 |
| S6 | **Member pass** (B2B2C seed) | Members need check-in, receipts and dues without installing an app | See §2D | No AI | 🧪 proposed; roadmap had member PWA in Phase 2 |

### C. Not in MVP, on purpose (GymForce has these)
| Feature | Why later |
|---|---|
| Biometric / door access (eSSL, ZKTeco) | Hardware integration; QR covers MVP. Phase 2. |
| WhatsApp Business API automation & campaigns | Click-to-send first; API needs Meta approval and per-message cost. Phase 2. |
| UPI AutoPay | Phase 2 (vision #5). |
| Workout/diet plans, AI coach, Forge character | Member side, Phase 2–3 (D-006). Food logging moved into MVP (D-013). |
| Payroll, inventory/POS, loyalty, website builder, Meta lead sync, Zoom, multi-branch UI | Not needed to replace paper; adds clutter. |
| "Chat with your data" connector | GymForce has it; ours comes via the capability-checked API + MCP (D-008), Phase 2. |

### D. Member pass — what it is
A **member's membership card that lives on his phone**. After joining, the member gets a WhatsApp message with a link. Tapping it opens a simple web page (no app to install). He logs in once with an OTP and sees:
- his name, photo, plan and **days left**,
- **dues** with a Pay button (UPI),
- **check-in**,
- his visit streak, his PT sessions left, and class bookings.

Check-in options (pick one for MVP):
| Option | How it works | Pros | Cons |
|---|---|---|---|
| **A. Member scans the gym's QR poster** (recommended) | One printed QR at the entrance. The member scans it with his logged-in phone → checked in | No hardware, no staff needed, nothing to screenshot and share | Member needs his phone and data |
| B. Desk scans the member's QR | The member's pass shows a QR that refreshes every 30 seconds (like a boarding pass); front-desk phone scans it | Staff sees every entry | Needs staff at the desk at all times |

Fallback for both: front desk searches the name and taps Check in. Biometric/turnstile comes in Phase 2.

### E. Member food logging (D-013, proposed: MVP last stage)
The member logs food the way he'd tell a friend:
- 🎤 "I ate 2 rotis, dal and a bowl of rice" (Hindi, English or a mix)
- ⌨️ "12g protein shake"
- 📷 photo of the plate

The AI turns it into items + amounts + nutrition, shows a **card to confirm or tweak** ("2 roti ✓, dal 1 katori ✓, rice 1 bowl ~ 150 g ✏️"), then saves.

Design rules:
1. **Ranges, not fake precision.** Photo estimates show a range, e.g. "450–600 kcal". An NIH-led test found photo apps underestimate calories by about a third (see `01-research.md`).
2. **Sanity checks.** "2 lb chicken breast" is ~900 g (~200 g protein). The AI asks: "That's a lot. Did you mean 2 pieces?" Units (lb, g, katori, piece) are converted automatically.
3. **Direct macros are fine.** "12 g protein" logs just that, with no guessing.
4. **Indian food first.** Base data: ICMR-NIN *Indian Food Composition Tables 2017* (528 raw foods, free). It covers **raw** ingredients, so cooked dishes (dal, sabzi, biryani) need our own recipe table. That's real work and a moat.
5. **Member-owned data (D-011).** It follows the member across gyms. His trainer sees it only with his consent.

### F. What makes this simpler than GymForce (product-rule check)
- One home screen per role, showing only what that role can do (spec 001 rule 5).
- No tiers that hide the good stuff: S1–S6 come with every plan.
- Three ways to do anything: tap, type a sentence, or speak.
- Nothing requires training: every screen passes the test "a new front-desk hire uses it on day 1 without help".

---

## 3. How the AI works — one assistant, many tools (D-012, proposed)
We do **not** build a separate AI for each feature. We build:

1. **Tools**: small, reliable actions written once in code, e.g. `add_member`, `record_payment`, `check_in`, `log_food`, `find_missing_members`, `draft_whatsapp`. Each tool already checks capabilities (spec 001). Screens use the same tools.
2. **One assistant**: a single AI that gets the user's words, voice or photo, plus who they are (role, gym, language). It picks the right tool(s) and fills in the details.
3. **A safety label on every tool:**
   | Label | Meaning | Examples |
   |---|---|---|
   | **auto** | AI may run it straight away | search, reports, find missing members |
   | **confirm** | AI prepares it; a person taps Confirm | add member, record payment, log food, send WhatsApp |
   | **never by AI** | Only a person via the screen | refund, delete member, export data, change roles |
4. **MCP** is the same tools opened to outside AIs (Claude, ChatGPT) — D-008, Phase 2.

**So a new AI feature = a new tool + its label.** "Log my food", "add Ravi", "who hasn't paid?" all go through the same assistant.

Honest limits: tools are still real code (the AI can't record a payment that the system doesn't know how to record). Every AI call costs money, so we use a small, cheap model for simple parsing and a stronger one only for photos and complex requests. We keep a test set of real phrases ("Ravi 3 mahine 4500 cash") to catch mistakes before release.

## 4. Decisions
| # | Decision | Status |
|---|---|---|
| D-011 | One person across gyms; switch gyms; no gym search | ✅ Accepted |
| T9, T10 | PT packages and class scheduling in MVP | ✅ Accepted |
| S1, S2 | Snap-to-import and quick entry in MVP | ⬜ Pending |
| S6 | Member pass in MVP; check-in option A (scan gym poster) | ⬜ Pending |
| D-012 | One assistant, many tools | ⬜ Pending |
| D-013 | Member food logging in MVP (last stage) | ⬜ Pending |

### Build order (proposed)
1. Owner & staff basics: T1–T10 (exit test: a full week without paper)
2. AI owner tools: S1, S2, S3, S4, S5
3. Member pass S6
4. Member food logging (D-013)

## 5. Next step
**Deep dive into roles & capabilities (spec 001).** It's already drafted. We'll review it together and add:
- the **Member** as an actor (what a member can see and do in the pass link),
- the **AI** as an actor (which capabilities AI may use on its own, which need confirmation, and which are never allowed — GymForce, for example, excludes payments, refunds and data export from its connector).
