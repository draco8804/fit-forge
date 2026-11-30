# Spec 001 — Owner onboarding, staff, roles & capabilities

**Status:** Draft — awaiting owner review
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

## 9. Open questions for owner (proposed defaults in bold)
- Q1: Front Desk `members.contact` → **masked** (can message, can't copy numbers)?
- Q2: Manager `payments.refund` → **up to ₹2,000, above that needs owner approval**?
- Q3: Front Desk `memberships.discount` → **up to 10%**?
- Q4: Keep "Accountant" default role in MVP → **yes, it costs nothing (it's just a bundle)**?
