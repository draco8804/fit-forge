# 06 — GymForce feature inventory for M1 (MVP)

**Date read:** 30 Nov 2026 · **Method:** manual reading of 8 public pages on gymforce.in (homepage, sitemap, owner app, member app, staff & payroll, white-label, FAQ, robots.txt).
**Rules we follow:** GymForce's robots.txt allows reading for reference but forbids AI training and blocks bulk AI crawlers. So: no automated crawl, no copying of their text, screens or code. We record **which features exist**; how we build them is ours.
**Limits:** marketing pages only. Real screens and flows need hands-on use (14-day free trial, per their FAQ) — see §5.

Legend: **Copy** = match it · **Improve** = match and do better · **Skip (M1)** = later milestone or never.

---

## 1. Owner sign-up & onboarding
| GymForce (public pages) | Our call | FitForge M1 |
|---|---|---|
| Owner gets master credentials during onboarding; login with email or phone **+ password** | Improve | Phone **OTP**, no password (spec 001 US-1) |
| "Most gyms configured within 24 hours" with their team | Improve | Self-serve: sign-up → setup screen → checklist in **< 2 minutes** |
| Onboarding team migrates members, plans, payments and attendance from spreadsheets | Copy later | Excel import in M2; AI snap-to-import in M3 |
| FAQ: 14-day free trial, unlimited members, no per-member fees. About page: **Growth ₹9,998/yr (up to 600 members), Pro ₹14,998/yr (up to 2,000 members)**. Terms of Service (11 Sep 2026) mention only a 7-day promotional trial whose data is deleted at expiry — the pages disagree | Note | Price anchor for our pricing (Phase 2 strategy): roughly ₹830–1,250/month |

## 2. Staff, roles & permissions
| GymForce | Our call | FitForge M1 (spec 001) |
|---|---|---|
| Named roles: trainer, manager, receptionist; each restricted | Copy | Owner, Manager, Front Desk, Trainer, Accountant |
| Permissions "configurable"; lower tiers list "staff access management", while **custom roles & tailored permissions are listed under Enterprise** | Improve | Clone & edit roles on **every plan** |
| Staff logins created by owner | Copy | WhatsApp/SMS invite link + OTP |
| Owner approves discounts | Improve | General **capability limits + approval requests** (refund ≤ ₹2,000, discount ≤ 10%) |
| Staff activity visible per branch | Copy | Last active + **audit log** of every sensitive action |
| Audit log, 2FA, per-role permission detail: **not stated** | Improve | Audit log in M1; OTP login is a second factor by default |
| One person, several roles: **not stated** | Improve | **Multi-hat staff**: Ravi = Trainer + Front Desk, one account |
| AI connector excludes payments, refunds, member create/delete, export (homepage) | Improve | Same idea, built into roles: every tool labelled **auto / confirm / never by AI** |
| Shifts, payroll (PF/ESI/TDS), commissions, payslips | Skip (M1) | Commissions in M2 with PT; payroll later |

### 2a. Staff screen as seen in a GymForce review video
Source: screenshot shared by the owner from YouTube, "Best Gym Management Software… GymForce Review 2026" ([youtube.com/watch?v=DvSFVQVJBpo](https://www.youtube.com/watch?v=DvSFVQVJBpo)); I have not watched the video, only this one frame.
- **Sidebar:** Dashboard, Enquiry, Member, Membership (Memberships, Dues, Upcoming Expiry, Expired), Finance (Expenses, Attendance), Staff, Center Settings, Config. Branch switcher at the top ("GymForce Gym · Primary").
- **All Staff table:** S.No, Name (+ email), Contact, **Type** (Manager / Trainer / Receptionist), Active/Inactive badge, status filter, search, "Add Staff" button.
- **Per row:** a "+ Login" button gives a staff member app access ("Activated" once done); ID-card, edit and **delete (trash)** icons.
- **What it tells us:** one *Type* per person (no multi-role); login is a separate step from adding staff (good idea, we copy it as "Can log in" on/off); delete instead of deactivate risks losing who-collected-what history (we deactivate, spec 001 US-7); permissions are not visible on this screen.

## 3. Member login & member app
| GymForce | Our call | FitForge M1 |
|---|---|---|
| Login: mobile number registered with the gym + **4-digit OTP** via WhatsApp or SMS; no password | Copy, harden | Same flow, **6-digit OTP**, rate-limited |
| Works only if the member's gym uses GymForce; multi-branch pass within a chain | Improve | **One identity across gyms**, switch gyms (D-011) |
| Dynamic QR scanned at turnstiles | Copy | 30-second rotating QR at the front desk (D-014) — **built in M2** with attendance |
| Native iOS/Android apps | Different | Web pass via WhatsApp link, installable (PWA, D-007); no app-store wait |
| Sees workouts, diet, check-in history, streaks, renewals payment, GST receipts, class & PT bookings | Skip (M1) | M1 member home shows profile + gym switcher; the rest comes in M2/M4 |
| Plan details and dues: **not stated** on the page | Improve (M2) | Days left + dues on the first screen |

## 4. Branding & website
| GymForce | Our call | FitForge |
|---|---|---|
| White-label: logo, colours, theme across apps; own App Store/Play listings; custom domain & login page; **2–4 weeks** to launch | Improve later | Because our member side is web-based, gym logo + colours can apply **instantly**, with no app-store submission. Phase 3 |
| Website builder (Pro tier, homepage) | Skip | Not planned before Phase 3 |
| Marketing site: feature pages, 200+ blog posts, free tools (calculators, generators) | Note | Our M1 website is **one story page with two doors**, not a feature catalogue. Free tools are a good SEO idea for later |

## 5. What we still can't see (needs hands-on)
**Update 30 Nov:** GymForce offers no self-serve free trial; signing up leads to a sales demo (matches their Terms, which mention only a granted 7-day promotional trial).

### Demo checklist (M1 areas). Ask before recording the call.
**Onboarding:** How long from sign-up to first use? What does the owner fill in? Can I set it up myself or does your team do it? How is data imported?
**Staff & roles:** Show me adding a receptionist. What exactly can a receptionist see and do? Can I create my own role on the Growth plan? Can one person be both trainer and receptionist? Can a manager refund? Is there a log of who changed what? How do staff log in?
**Member login:** Show the member app sign-up. What happens if a member joins a second gym or branch? How does the QR change, and how is it scanned?
**AI:** What can GymForce AI do today? What is it not allowed to do?
**Money:** Exact price for ~200 members; what's in each plan; setup fees; WhatsApp message costs.
**Pain probe:** What do gym owners complain about most? Why do gyms leave GymForce?


Public pages don't show: exact permission toggles per role, the owner's first-run screens, how staff invites work, member-app screens, and error states. Options:
1. **Our gym-owner friend:** if his gym already uses GymForce (or another tool), a 30-minute screen-share is the best source.
2. **Free trial, run by a person:** sign up for the 14-day trial and screenshot the onboarding, roles screen and member app. (This should be done by you or your friend, under their terms, not by an automated tool.)
3. **YouTube demos:** GymForce or reseller walkthroughs. Record the link and timestamp for anything we use.

## 6. Bottom line for M1
- **Copy as-is:** role names, OTP member login, dynamic-QR idea, unlimited-member pricing shape.
- **Our edge in M1:** OTP for owners too, custom roles on every plan, multi-hat staff, capability limits with approvals, audit log, AI safety labels, one member identity across gyms, self-serve setup in minutes.
- **Not in M1:** biometrics, payroll, white-label apps, website builder, workouts/diet.

Sources: gymforce.in — [/](https://gymforce.in/), [/apps/owners/](https://gymforce.in/apps/owners/), [/apps/members/](https://gymforce.in/apps/members/), [/features/gym-staff-payroll/](https://gymforce.in/features/gym-staff-payroll/), [/features/white-label-gym-software/](https://gymforce.in/features/white-label-gym-software/), [/faq/](https://gymforce.in/faq/), [/sitemap.xml](https://gymforce.in/sitemap.xml), [/robots.txt](https://gymforce.in/robots.txt), [/about/](https://gymforce.in/about/), [/terms-of-service/](https://gymforce.in/terms-of-service/). Read 30 Nov 2026.
