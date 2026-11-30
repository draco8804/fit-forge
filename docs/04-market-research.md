# FitForge — Phase 1 Market Research

**Status:** In progress. This document covers the research plan, Section 1 (market context) and Section 2 (competitor landscape, first pass).
**Research date:** 30 November 2026
**Evidence labels used throughout:**
- **[V] Verified**: read in a source listed under Sources (with the caveats noted there).
- **[A] Assumption**: our inference, not yet tested.
- **[R] Recommendation**: what we propose to do about it.

**How this relates to the rest of the repo:** `docs/01-research.md` covers AI-era workflow, design principles and a short competitor note. This file is the deeper Phase 1 market study. It does **not** change any decision in `docs/decisions.md`. Where it bears on one, that is flagged in Part E.

---

## Part A — Research plan

### A1. What we are trying to learn
1. **Market:** How big is the Indian gym market, who are the gyms, and how digital are they today?
2. **Owner pain:** What actually costs Indian gym owners time and money each week?
3. **Member behaviour:** Why do members quit, and what (if anything) do they open on their phones about fitness?
4. **Competitors:** What do existing products do, what do they charge, and where do their customers complain?
5. **Gaps:** Which problems remain badly solved, and which of them we could solve better *and* simply?
6. **AI:** Where does AI save real time or produce real results, and where is it marketing?

### A2. Competitor set
| Group | Products | Why they matter |
|---|---|---|
| Indian gym management | GymForce, FitGymSoftware, Gymex, MyGymDesk, Okfit, GymBoss, Easy Gym Software, Gymowl, VIOFIT, GymPilot, Gymnex, Wellyx (sells heavily in India) | Our direct competition for Indian owners |
| International gym management | Mindbody, ABC Glofox, PushPress, Gymdesk, Zen Planner, Wodify, Virtuagym, TeamUp, GymMaster | Set the bar for product quality, pricing models and AI direction |
| Coaching platforms | ABC Trainerize, Hevy Coach, Everfit, FitBudd | Trainer–client workflows; possible substitutes for our member app |
| Consumer fitness apps | Hevy, Fitbod, MyFitnessPal, Strong | Where members already log workouts and food |
| Indian consumer fitness | cult.fit, HealthifyMe, FITTR, Fitelo | Indian member expectations, Indian food data, pricing tolerance |

### A3. Sources and how we use them
| Source | Used for | Known bias |
|---|---|---|
| Industry reports (Deloitte/HFA India Fitness Market Report 2025) | Market size, facility counts, penetration | Survey-based estimates |
| Vendor websites and pricing pages | Features, price | Marketing claims |
| Capterra / G2 / Software Advice / GetApp / Techjockey | Ratings, complaints | Vendors solicit reviews; Indian listings have very few reviews |
| Competitor-written comparison blogs (Gymdesk, PushPress, Glofox) | Pricing snapshots | Written by competitors; useful for prices, not verdicts |
| Reddit, app-store reviews, YouTube demos | Real complaints, real UX | Not yet done (see A5) |
| **Gym visits and interviews (Phase 3)** | The only source that can confirm Indian owner pain | Small sample |

### A4. Sections still to complete
1. ✅ Market context (this doc)
2. ✅ Competitor landscape, first pass (this doc)
3. ⬜ Deep review mining: app-store and Play Store reviews for member apps; G2/Capterra negatives; Reddit threads
4. ⬜ Hands-on product walkthroughs: free trials of 3–4 products and YouTube demos (with links and timestamps)
5. ⬜ India specifics: WhatsApp Business API costs, UPI AutoPay, GST invoicing, DPDP Act 2023 obligations, biometric/door access hardware, regional languages
6. ⬜ AI fitness apps: what LLM-based coaches actually do well and badly
7. ⬜ Gap analysis and hypotheses to validate in Phase 3

### A5. Limits of this first pass
- We have **not** watched YouTube demos, read app-store reviews directly, or used any product yet. Those come in Sections 3–4.
- Most Indian vendors have 0–30 public reviews, so there are very few independent complaints about them. Their claims (for example "1,200 gyms") are self-reported.
- Several pricing figures come from competitor-written comparison posts. They agree with one another, but should be rechecked on vendor pages before any pricing decision.

---

## Part B — Section 1: Market context (India)

| Finding | Label |
|---|---|
| The Deloitte/HFA report puts the Indian fitness market at about INR 16,200 crore (US$1.9B) in 2024, and projects INR 37,700 crore (US$4.5B) by 2030, about 15% CAGR. | [V] |
| The same report counts about **46,500 clubs** and **12.3 million members**, with penetration below 1% of the population. Major cities generate about 56% of revenue. | [V] |
| Ken Research estimates a larger count (~69,400 facilities). Facility estimates vary widely by source and definition. | [V] |
| Value facilities are the largest segment (Ken Research). | [V] |
| Facility growth is expected to be slower (~6%/yr) than revenue growth, so gyms grow mainly by adding members and revenue per member, not by multiplying. | [V] / [A] |
| Payments: cash at the front desk is still common; UPI is popular, but plain UPI transfers are not linked to the member record, so renewals are tracked manually. | [V] (source is a payments vendor, so treat as directional) |
| Many independent gyms still run on registers, Excel and WhatsApp groups. Nearly every Indian vendor uses "replace Excel/registers" as its headline pitch. | [V] (vendor positioning) / [A] (actual share unknown) |

**What this means [A]:** The addressable base is roughly 45–70k facilities, heavily skewed toward small value gyms in big cities. These owners are price-sensitive, which caps revenue per gym. A good business probably needs either many small gyms at a low price, or a second revenue stream (for example, payments or member subscriptions).

### Retention: the problem underneath everything
| Finding | Label |
|---|---|
| HFA 2025 Benchmarking (via Glofox): about 66.4% of members renew each year, so roughly 1 in 3 leave annually. | [V] |
| Wodify data (CrossFit gyms, pre-pandemic): 45% of new clients cancel within 90 days; of those who get past 90 days, 53% stay a year or more. | [V] |
| Gymdesk benchmark (4,594 gyms, mostly martial arts): after day 90, monthly churn is typically 2–3.5%. | [V] |
| Early visit frequency (week 1, first 30 days) is repeatedly cited as the strongest early predictor of staying. | [V] (vendor blogs, consistent across them) |
| No India-specific churn data found yet. | gap |

**What this means [A]:** The first 90 days decide most of the churn. A product that measurably increases visits in a new member's first month helps the owner (renewals) and the member (results) at the same time. This may be the link between the two halves of our vision.

---

## Part C — Section 2: Competitor landscape (first pass)

### C1. Indian gym management software
| Product | Pricing seen | Positioning | Notes |
|---|---|---|---|
| GymForce (gymforce.in) | From ~$29/mo listed on Capterra/SourceForge; free trial | Members, enquiries, attendance, renewals, staff, reports; branded member app with workout tracking and leaderboards | Founded 2020. No public reviews yet. |
| FitGymSoftware | From ₹4,999 + GST (Techjockey) | Owner + staff app, member app, biometric, granular staff permissions, daily email data backup | Founded 2018; claims 1,200+ gyms; Trustpilot 4.3 on 9 reviews |
| Gymex | Not public | Multi-franchise; Excel reports | Claims 320+ clients; Capterra 5.0 (31). One reviewer complained the owner can't edit bills without calling support. |
| MyGymDesk | Not public | "Most feature-rich" gym/studio software | Few reviews |
| Okfit | Not public | WhatsApp broadcasts, UPI payment links, GST invoices, renewal reminders | Strong India-specific feature list |
| GymBoss | ₹499/month, unlimited members | Razorpay, renewal reminders, analytics; "setup under 30 minutes" | Cheapest serious offer seen |
| Easy Gym Software | Not public | WhatsApp, UPI, GST, CRM, plus "Easy AI" for at-risk members and renewal prediction | Already markets AI churn prediction |
| VIOFIT | ₹1,499 per 150 days | Android app plus browser CRM | Founded 2026 |
| GymPilot, Gymnex | Free-forever tier (Gymnex) | "Replace Excel", WhatsApp reminders; GymPilot supports Hindi | New entrants |
| Wellyx | From $99/mo (Software Advice) | Gyms, studios, salons | Sells heavily in India |

**Pattern [V]:** The Indian market is crowded and fragmented. Dozens of vendors offer nearly the same bundle: member records, billing, GST invoices, UPI links, WhatsApp renewal reminders, biometric attendance, and a basic member app. Prices run from free to roughly ₹5,000 per period. Almost none have meaningful independent reviews.

**What this means [A]:** Gym *administration* is already a commodity in India. Being "a better admin tool" alone would be a hard sell to switch for and a race to the bottom on price. Admin is the table stakes we must get right, not the reason anyone switches.

### C2. International gym management software
| Product | Pricing (as reported) | Best known for | Main complaints |
|---|---|---|---|
| Mindbody | Starter from $79/mo; higher tiers by quote | Studios, multi-location, consumer marketplace for discovery | Capterra 4.0 (~3,000 reviews), G2 3.7: high and rising prices, glitches, complexity, slow support. One owner reported recurring-membership costs quadrupling over four years, and a fee to export stored card data on leaving. |
| ABC Glofox | Quote only (reported from ~$99/mo) | Boutique studios; pairs with ABC Trainerize | No public price; G2 reviewers found PushPress easier to set up |
| PushPress | Core free (4.99% + $0.30 card fee); Pro $159; Max $229 | Independent class-based gyms; "AI-first" since late 2025 | Capterra 4.7, G2 4.8–4.9. One G2 reviewer rated the Grow marketing add-on 5/10 at best. |
| Gymdesk | $75 (≤50 members) to $200 (≤250 members) with Gymdesk Payments | Martial arts; flat, transparent pricing | High ratings (4.8); smaller scale |
| Zen Planner | ~$99 up to $289/mo by members | Martial arts, CrossFit | Website and CRM moved into higher tiers in 2026 |
| Virtuagym | Coach $24, All-in-One $39 per location/month; setup fee | Gym + coaching in one; "Max AI Coach" | Reviewers cite unexpected charges and setup fees |
| Wodify | From ~$79/mo | CrossFit | — |

**Patterns [V]:**
- The best-rated products (PushPress, Gymdesk) win on **simplicity and transparent pricing**. The incumbent (Mindbody) is criticised mainly for **price creep, complexity and lock-in**.
- **Payments are the business model.** PushPress gives its core product away free and earns from card processing. Gymdesk is cheaper if you use its payments.
- **AI is moving into the owner side:** PushPress has an AI assistant, AI phone answering and AI marketing; Easy Gym Software in India markets churn prediction. User sentiment on these is mixed so far.

### C3. Coaching platforms and member apps
| Product | Pricing | Notes |
|---|---|---|
| ABC Trainerize | $10–$250/mo for trainers; free for 1 client | Capterra 4.6 (694). Learning curve; users want smoother mobile experience. |
| Hevy Coach | $25 (1–10 clients) to $160 (51–100) | Rated ~4.8. Trainers want the mobile app to match the web dashboard. |
| Hevy (consumer) | Capped free tier + Pro | Loved workout logger with social feed; added an algorithmic program generator ("Hevy Trainer") in 2026 |
| Fitbod | $15.99/mo or $95.99/yr (raised in 2026); no free tier | Excellent UX benchmark; complaints about billing and early generic plans; no conversational coaching |
| MyFitnessPal | Premium $19.99/mo or $79.99/yr; Premium+ $99.99/yr | Price has roughly doubled since 2020; barcode scanning moved behind the paywall; 2026 redesign criticised for adding taps to food logging |
| HealthifyMe (India) | Freemium | Strength is its Indian food database. Commonly cited at 30M+ registered users (unverified aggregator figure). |
| cult.fit (India) | Membership + app | Owns its gym chain plus a digital app; revenue reported above ₹1,000 crore |
| FITTR (India) | Coaching subscriptions | Community-led transformation coaching |

**Patterns [V]/[A]:**
- Members' fitness apps are **disconnected from their gym**. Hevy, Fitbod and MyFitnessPal know nothing about the member's gym, equipment, trainer or membership. Gym-branded apps usually do only booking and payments. [V for features; A that this matters to members]
- Western consumer apps are priced for Western wallets (Fitbod ≈ $96/yr; MFP ≈ $80/yr). The Indian fitness-app market is described as intensely price-sensitive, with most users on free tiers. [V]
- Food logging still takes too many taps, and Indian food is poorly covered by Western apps. That is why HealthifyMe exists, and it supports the idea of voice/photo logging in Indian languages as a real opportunity. [V for complaints; A for the opportunity]

---

## Part D — Early observations (to be tested, not conclusions)

1. **[A] Admin is a commodity; retention isn't.** Every Indian vendor sells the same admin bundle. Few can show that they keep members longer or recover renewals.
2. **[A] Our wedge may be "the first 90 days".** A simple, connected loop could be the differentiator: the gym enrols a member → the member gets a plan matched to that gym's equipment → week-1 visits are nudged → the owner sees who is slipping and gets a one-tap WhatsApp follow-up.
3. **[A] The member app must earn its install.** Gym-branded apps that only do booking get ignored. The member app has to be better than WhatsApp + Hevy for the member's *own* goals, or members won't open it.
4. **[A] Pricing pressure is real.** Indian anchors run from ₹499/month to about ₹5,000 for a plan. Payments (UPI AutoPay, payment links) may be a fairer revenue source than a high subscription fee, as PushPress shows internationally.
5. **[A] Trust and data ownership are selling points.** Mindbody's lock-in complaints suggest that free, easy export of a gym's own data is a credible promise.

### Hypotheses for Phase 3 (customer validation)
| # | Hypothesis | How to test |
|---|---|---|
| H1 | Chasing renewals and collecting payments is the owner's #1 weekly time sink. | Interview 10–15 owners; ask them to walk through last week |
| H2 | Owners will pay for software that visibly recovers lapsed renewals, at ₹500–₹2,000/month. | Price-sensitivity questions; a pilot with a renewal-recovery report |
| H3 | Most members don't use their gym's app; they use WhatsApp, plus possibly Hevy or HealthifyMe. | Short member survey at 3–5 gyms |
| H4 | New members who visit 3+ times in week 1 renew at much higher rates in Indian gyms too. | Ask pilot gyms for anonymised attendance + renewal history |
| H5 | Hindi/regional-language support and smooth performance on budget Android phones are deciding factors for staff and members. | Observe front-desk staff using current tools |

---

## Part E — What this means for existing repo decisions
| Existing item | What the research says | Suggested action |
|---|---|---|
| Vision: "Missing Members radar" as a core differentiator | Supported. Early-attendance drop is the most consistent churn signal across sources. But Easy Gym Software (India) already markets AI at-risk prediction, so the radar alone isn't unique. The edge has to be in **what happens next** (one-tap nudge, follow-through, results the owner can see). | Keep. Measure "members recovered", not "members flagged". |
| D-002: MVP starts with staff & roles | Reasonable as an engineering foundation, but no owner has yet confirmed that staff control or cash leakage are top pains. | Keep, but validate the pains (H1, H6) before building the cash-accountability spec (003). |
| Vision: cash accountability / shift close | Plausible for Indian gyms that take cash, but no evidence was found either way. | Add as hypothesis H6. |
| Roadmap: member app deferred to Phase 2–3 | Consistent: the member app only works if it beats WhatsApp + Hevy. | No change. |

**H6 (new):** Owners of gyms with front-desk staff believe they lose cash at the counter, and would use a shift-close step every day. *Test:* ask owners how they reconcile cash today and how often totals don't match.

---

## Sources (accessed 30 Nov 2026)
**Market**
- Deloitte India press release — https://www.deloitte.com/in/en/about/press-room/indias-fitness-market-to-double-by-2030-per-a-deloitte-and-hfa-report.html
- Spa Business summary of HFA/Deloitte report — https://www.spabusiness.com/spa-business-magazine/Statistics-India-rising/38088
- Ken Research India Fitness Market — https://www.kenresearch.com/industry-reports/india-fitness-market.md
- IMARC India Fitness App Market — https://www.imarcgroup.com/india-fitness-app-market
- Innoviti (payments vendor) on gym payments — https://innoviti.com/blogs/how-gyms-and-fitness-studios-can-reduce-payment-failures-and-revenue-leakage/

**Retention**
- Glofox on HFA 2025 retention benchmark — https://www.glofox.com/blog/gym-member-retention-strategies/
- BarBend on Wodify 90-day data — https://barbend.com/wodify-blog-series-reveals-45-of-members-quit-after-90-days
- Gymdesk retention benchmarks — https://gymdesk.com/blog/gym-retention-rate-benchmarks

**Indian vendors**
- GymForce (Capterra) — https://www.capterra.in/software/1104436/Gymforce ; (SourceForge) https://sourceforge.net/software/product/GymForce/
- FitGymSoftware (Techjockey) — https://www.techjockey.com/detail/fitgymsoftware ; (Trustpilot) https://www.trustpilot.com/review/fitgymsoftware.com
- Gymex (Capterra) — https://www.capterra.in/software/168179/gymex-club-management-software
- GymBoss (Capterra) — https://www.capterra.com/p/10048972/GymBoss/
- Okfit — https://okfit.in/blog/okfit-vs-gymforce-facts
- Easy Gym Software pricing guide — https://easygymsoftware.com/blog/gym-software-pricing-in-india
- VIOFIT (SourceForge) — https://sourceforge.net/software/product/VIOFIT/
- GymPilot (Capterra) — https://www.capterra.in/software/1094875/GymPilot
- Gymnex (Product Hunt) — https://www.producthunt.com/products/gymnex/makers
- Wellyx (Software Advice) — https://www.softwareadvice.com/club-management/wellyx-profile/

**International vendors**
- Mindbody (Capterra) — https://www.capterra.com/p/40229/Mindbody/ ; (G2) https://g2.com/products/mindbody/reviews?page=10 ; owner review on price increases — https://www.capterra.com/p/40229/MINDBODY/reviews/?page=24
- Gymdesk pricing comparison (competitor-written) — https://gymdesk.com/blog/gym-management-software-cost
- PushPress — https://pushpress.com ; AI assistant — https://www.pushpress.com/features/ai-assistant-for-gym-management ; G2 reviews — https://www.g2.com/products/PushPress/reviews
- Glofox vs PushPress (G2) — https://www.g2.com/compare/abc-glofox-vs-pushpress
- Dupple comparison (prices as of June 2026) — https://dupple.com/learn/best-gym-management-software.md
- Virtuagym pricing — https://business.virtuagym.com/our-prices ; GetApp reviews — https://www.getapp.com/collaboration-software/a/virtuagym

**Coaching and consumer apps**
- ABC Trainerize (Software Advice) — https://www.softwareadvice.com/fitness/trainerize-profile/ ; (GetApp) https://www.getapp.com/customer-management-software/a/trainerize/
- Hevy Coach pricing (GetApp) — https://www.getapp.com/all-software/a/hevy-coach/
- Hevy review — https://iconpolls.com/blogs/hevy-review-2026-app-profile-login-coach-free-cost-pro-user-experience-frequently-asked-questions
- Fitbod pricing — https://www.sensai.fit/blog/fitbod-review-2026
- MyFitnessPal pricing — https://frontdeskreview.com/software/fitness-apps/myfitnesspal/ ; review analysis — https://unstar.app/blog/is-myfitnesspal-premium-worth-it-paywall-app-reviews-2026
- India fitness apps — https://startuptalky.com/top-fitness-diet-apps-india-listicle ; https://www.inventiva.co.in/?p=312093
