# Spec 001 — Owner onboarding, staff, roles & capabilities

**Status:** Complete — all questions answered 30 Nov 2026. Formal approval before `plan.md` and code.
**Why first:** The first thing a gym owner does is set up his gym and his people. Every later feature
(payments, attendance, reports) asks "is this person allowed?" — so permissions must exist before anything else.

---

## 1. Concepts

| Term | Meaning |
|---|---|
| **Gym (tenant)** | One business account. All data belongs to exactly one gym. |
| **Branch** | A physical location. MVP has one per gym, but every record carries `branch_id` so multi-branch is a UI change later, not a migration. |
| **Staff member** | A person who works at the gym. May or may not have a login. |
| **Capability** | One atomic permission, e.g. `payments.record`. The *only* thing code checks. |
| **Role** | A named bundle of capabilities, e.g. "Front Desk". |
| **Default role** | A system-provided role. Owner can use as-is or clone & edit. |
| **Assignment** | Staff member + role + branch. A person can have **several** (multi-hat). |
| **Scope** | Some capabilities apply to "all members" or only "my assigned members" (trainers). |

**Rule:** code checks capabilities, never role names. `can(staff, "payments.refund", branch)`.

### Capability limits (optional rules on a capability)
Some capabilities can carry a limit instead of being simply on/off:

| Capability | Limit type | Example |
|---|---|---|
| `payments.refund` | max amount per refund | Manager may refund up to ₹2,000; above that → owner approval request |
| `memberships.discount` | max % | Front Desk may give up to 10% |
| `members.contact` | masked | Can WhatsApp the member, but phone number shown as 98xxxxxx21 |

No limit set = full capability. Over the limit = the action becomes an **approval request** to someone
who holds the capability without that limit (owner gets it on WhatsApp/app, taps Approve/Reject).
This is the same system as roles, not a separate feature.

## 2. Capabilities (MVP catalogue)

Grouped as the owner sees them in the UI. `(own)` = scope can be limited to assigned members.

| Group | Capability | Description |
|---|---|---|
| **Members** | `members.view` (own) | See member list and profiles |
| | `members.create` | Add new member / convert enquiry |
| | `members.edit` (own) | Edit details, notes, photo |
| | `members.delete` | Archive a member |
| | `members.export` | Download member data |
| | `members.contact` (own) | See phone number / send WhatsApp |
| **Enquiries** | `leads.manage` | Add and follow up enquiries |
| **Memberships** | `memberships.sell` | Assign/renew a plan at listed price |
| | `memberships.discount` | Change price / apply discount |
| | `memberships.freeze` | Freeze/extend a membership |
| | `plans.manage` | Create/edit membership plans and prices |
| **Payments** | `payments.record` | Record cash / UPI / card payment |
| | `payments.view_all` | See all payments (not just own) |
| | `payments.refund` | Refund or void a payment |
| | `shift.close_own` | Close own shift & declare cash |
| | `shift.review` | See all shift closes & mismatches |
| **Attendance** | `attendance.checkin` | Check members in/out |
| | `attendance.edit` | Correct past attendance |
| **Training** | `training.assign` (own) | Assign workout/diet plans *(Phase 2, reserved)* |
| **Reports** | `reports.operations` | Attendance, renewals due, missing members |
| | `reports.finance` | Revenue, collections by staff |
| **Staff** | `staff.view` | See staff list |
| | `staff.manage` | Invite, edit, deactivate staff (cannot touch Owner) |
| | `roles.manage` | Create/edit roles and capabilities |
| **Gym** | `settings.gym` | Gym profile, hours, branding |
| | `settings.billing` | FitForge subscription & billing |
| | `audit.view` | See the audit log |

## 3. Default roles

| Capability | Owner | Manager | Front Desk | Trainer | Accountant |
|---|:-:|:-:|:-:|:-:|:-:|
| members.view | ✅ | ✅ | ✅ | ✅ own | ✅ |
| members.create | ✅ | ✅ | ✅ | — | — |
| members.edit | ✅ | ✅ | ✅ | ✅ own | — |
| members.delete | ✅ | ✅ | — | — | — |
| members.export | ✅ | — | — | — | ✅ |
| members.contact | ✅ | ✅ | ✅ | ✅ own | — |
| leads.manage | ✅ | ✅ | ✅ | — | — |
| memberships.sell | ✅ | ✅ | ✅ | — | — |
| memberships.discount | ✅ | ✅ | — | — | — |
| memberships.freeze | ✅ | ✅ | — | — | — |
| plans.manage | ✅ | ✅ | — | — | — |
| payments.record | ✅ | ✅ | ✅ | — | — |
| payments.view_all | ✅ | ✅ | — | — | ✅ |
| payments.refund | ✅ | — | — | — | — |
| shift.close_own | ✅ | ✅ | ✅ | — | — |
| shift.review | ✅ | ✅ | — | — | ✅ |
| attendance.checkin | ✅ | ✅ | ✅ | ✅ | — |
| attendance.edit | ✅ | ✅ | — | — | — |
| reports.operations | ✅ | ✅ | ✅ | ✅ own | — |
| reports.finance | ✅ | ✅ | — | — | ✅ |
| staff.view | ✅ | ✅ | — | — | ✅ |
| staff.manage | ✅ | ✅ | — | — | — |
| roles.manage | ✅ | — | — | — | — |
| settings.gym | ✅ | ✅ | — | — | — |
| settings.billing | ✅ | — | — | — | — |
| audit.view | ✅ | — | — | — | ✅ |

Notes:
- **Owner** is locked: always all capabilities, cannot be edited or removed, at least one must exist.
  Ownership can be *transferred* (with OTP confirmation).
- **Refunds are owner-only by default** — the #1 place cash disappears.
- A **Manager cannot grant capabilities they don't have** and cannot edit Owner or roles.
- Multi-hat: Ravi = Trainer + Front Desk → union of both. No second account.
- **No-login staff** (cleaner, guard): exist for attendance/payroll later; no app access.

## 4. User stories

### Owner onboarding
- **US-1** As a new owner, I sign up with my **phone number + OTP** (email optional), so I don't need a password.
- **US-2** I enter gym name, city, address, opening hours, and approximate member count. ≤ 60 seconds.
- **US-3** I land on a **setup checklist** (not an empty dashboard): ① Add your staff ② Create plans
  ③ Add/import members ④ Record first payment.

### Staff
- **US-4** I add a staff member with name, phone, photo (optional), and one or more roles.
- **US-5** If they need app access, they get a **WhatsApp/SMS invite link**; they log in with OTP.
  Invite expires in 7 days and can be resent.
- **US-6** I can mark a staff member "no login".
- **US-7** I can deactivate a staff member; they're logged out everywhere **immediately**. Their history
  (payments collected, check-ins) stays.
- **US-8** I see each staff member's roles, last active time, and (later) collections.

### Roles
- **US-9** I see default roles with a **plain-language summary** ("Front Desk can add members, sell plans at
  listed price, take payments. Cannot give discounts or refunds.").
- **US-10** I can clone a default role and toggle capabilities, grouped as in §2.
- **US-11** Changing a role shows impact: "This affects 3 staff: Ravi, Priya, Amit." and takes effect on
  their next action (no logout needed).
- **US-12** Sensitive capabilities (`payments.refund`, `members.export`, `roles.manage`, `settings.billing`)
  show a warning when granted.

### Audit
- **US-13** Every staff/role/permission change and every sensitive action is logged: who, what, when,
  before → after. Logs cannot be edited or deleted.

## 5. Business rules
1. Exactly one gym per account in MVP; a phone number can be staff at multiple gyms (switch gym).
2. A gym must always have ≥ 1 active Owner.
3. Nobody can grant a capability they don't hold. Nobody can edit their own roles.
4. Permission checks happen server-side **and** in database row-level policies.
5. UI hides actions the user can't do (not just disables) — calm UI.
6. Trainer "own" scope = members where `assigned_trainer_id` = this staff member.
7. Deactivation revokes sessions within 60 seconds.

## 6. Acceptance criteria
- [ ] Owner signs up via OTP and reaches the setup checklist in < 2 minutes.
- [ ] Owner invites a staff member; staff accepts via link + OTP and sees only allowed screens.
- [ ] Front Desk user calling the refund API directly gets `403`, and the attempt is logged.
- [ ] Trainer sees only assigned members in list, search, and API.
- [ ] Staff with Trainer + Front Desk gets the union of capabilities.
- [ ] Manager cannot grant `payments.refund` (doesn't hold it) or edit the Owner.
- [ ] Deactivated staff is logged out within 60s; their past records remain attributed to them.
- [ ] Every capability check in §3 is covered by an automated test (permission matrix test).
- [ ] All screens usable at 360px width.

## 7. Screens (MVP)
1. Sign up / OTP
2. Gym setup (1 screen)
3. Home with setup checklist
4. Staff list
5. Add/edit staff (name, phone, roles chips, login on/off)
6. Roles list (with plain-language summaries)
7. Role editor (grouped toggles + impact preview)
8. Audit log (owner)
9. Staff invite accept / OTP

## 8. Out of scope (later specs)
Payroll, shift scheduling, commissions, staff attendance via biometric, multi-branch UI, custom
capability creation.

## 9. Default settings (answered by owner, 30 Nov 2026 — all defaults accepted)
These are only the starting values for the **default roles**. Owners can change every one of them in the role editor (§11).
- ✅ Q1: Front Desk `members.contact` → **masked** (can message, can't copy numbers)?
- ✅ Q2: Manager `payments.refund` → **up to ₹2,000, above that needs owner approval**?
- ✅ Q3: Front Desk `memberships.discount` → **up to 10%**?
- ✅ Q4: Keep "Accountant" default role in MVP → **yes, it costs nothing (it's just a bundle)**?

---

## 10. Onboarding flows (what each screen does — visual design comes after the brand step)

### Owner (target: under 2 minutes, US-1–US-3)
| Step | Screen | What happens | Simplicity rule |
|---|---|---|---|
| 1 | Phone | Enter mobile number → 6-digit OTP (WhatsApp, SMS fallback) | No password, no email required |
| 2 | Your gym | Search "Find your gym on Google" → name, address and hours fill in. Manual entry if not found. Add approximate member count | One screen; everything optional except name and city |
| 3 | Your team | "Who works with you?" Pick: *Just me* · *Me + front desk* · *Me + manager + trainers* → the matching default roles are switched on | One tap; can change later |
| 4 | Home + checklist | ① Add your staff ② Customise roles (optional) ③ Invite members — later milestones add plans, members, first payment | Never an empty dashboard |

### Staff (invited)
1. WhatsApp/SMS invite: "Anita added you to Iron Paradise Gym as Front Desk" → link.
2. OTP on the same phone number → "Welcome, Ravi. You're Trainer + Front Desk." (lists what they can do in plain words).
3. Lands on their role's home. Screens they can't use are hidden, not greyed out.

### Member
1. Link from the gym on WhatsApp → phone → OTP.
2. If the number already belongs to a FitForge member (D-011), the new gym is added to their account; otherwise a new profile is created (name, optional photo, optional goal).
3. Member home: gym switcher (if more than one gym) + profile. Pass, dues and check-in arrive in M2.

## 11. Custom roles — how owners make their own

**Principle:** owners never start from a blank list of 26 switches. M1 = simple tick-boxes (D-017). Ways in:

| Way | How it works |
|---|---|
| **Start from a default** | Tap a default role → "Make a copy" → rename → adjust switches |
| ~~Describe it (AI)~~ **Later (M3, D-017)** | Type or say "Night manager: check-ins and cash, no refunds" → AI ticks the boxes → owner confirms. M1 is checkboxes only |
| **Edit a person directly** | On a staff member: "Ravi also needs to give discounts up to 5%" → creates a personal variant of the role. Shows: "Make this a new role for others too?" |

**Role editor screen:**
- At the top, a **live plain-language summary** that rewrites itself as switches change: "Front Desk – Evening can add members, sell plans at listed price, take payments. Cannot refund or see finance reports."
- Switches grouped as in §2 (Members, Payments, Attendance…), each with a one-line explanation.
- **Limits inline** where a capability supports them: "Refund up to ₹ [2,000]", "Discount up to [10] %", "Phone numbers: [masked]".
- Sensitive switches show a warning (US-12).
- **Impact preview** before saving: "Affects 3 staff: Ravi, Priya, Amit" (US-11).

**Rules:**
1. Owners combine existing capabilities; they cannot invent new ones. The code only knows the capabilities in §2, so a made-up one would do nothing.
2. Default roles can't be deleted. If edited, "Reset to default" restores them.
3. The Owner role is locked (§3 notes).
4. Nobody can create or edit a role with more power than they hold (rule 3, §5).

## 12. Two more actors: Member and AI

### Member capabilities (fixed, not editable by the gym)
| Capability | Meaning |
|---|---|
| `self.profile` | View and edit own profile |
| `self.gyms` | See own gyms and switch between them |
| `self.membership.view` | See own plan, days left, dues (M2) |
| `self.pay` | Pay own dues (M2) |
| `self.pass` | Show own rotating check-in QR (M2, D-014) |
| `self.data` | Own workouts, food, body data — member-owned (D-011); trainer sees them only with consent |

### AI
- **AI never has more power than the person it is helping.** When the assistant acts for Ravi (Trainer + Front Desk), it can use only Ravi's capabilities.
- Every tool also carries a safety label (D-012):
  | Label | Rule | Examples |
  |---|---|---|
  | auto | Runs straight away | search, reports, member lookup |
  | confirm | AI prepares, person taps Confirm | add member, record payment, create role, send WhatsApp |
  | never by AI | Screen only | refund, delete member, export data, change Owner, `roles.manage` edits to the Owner role |
- Every AI action is written to the audit log as "Ravi (via AI)".
- Outside AIs via MCP (M3) follow the same rules, signed in as the person.
