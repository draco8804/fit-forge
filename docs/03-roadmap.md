# 03 — Roadmap

_Updated 30 Nov 2026 for D-015 (MVP = foundation only). Visual version: [`docs/index.html`](index.html) (GitHub Pages). Dependencies between milestones are described in the tables below._

Status: 🟢 doing now · ⚪ next · ⚫ later

```mermaid
flowchart TB
  subgraph M1["M1 · MVP — Foundation"]
    direction LR
    DS["Design system & Forge brand"]:::now
    WEB["Website: story, owner & member doors"]:::now
    OWN["Owner sign-up & gym setup"]:::now
    ROLES["Staff, roles & capabilities<br/>spec 001"]:::now
    API["Tools API + permission check<br/>D-008, D-012"]:::now
    MEM["Member login<br/>phone OTP, one identity, switch gyms"]:::now
  end
  subgraph M2["M2 — Run the front desk"]
    direction LR
    PLANS["Members, plans & enquiries"]:::next
    PAY["Payments, receipts, shift close"]:::next
    CHECK["Attendance + 30-second QR pass<br/>D-014"]:::next
    PT["PT packages"]:::next
    CLS["Class scheduling"]:::next
    HOME["Owner home & reports"]:::next
  end
  subgraph M3["M3 — AI & retention"]
    direction LR
    MCP["MCP server: bring your own AI<br/>D-016"]:::later
    AIIN["In-app AI: snap-to-import, quick entry"]:::later
    BRIEF["WhatsApp Daily Brief"]:::later
    RADAR["Missing Members radar + nudge"]:::later
    AUTO["UPI AutoPay, WhatsApp API"]:::later
  end
  subgraph M4["M4 — Members love it"]
    direction LR
    FOOD["Food logging: voice, text, photo"]:::later
    FORGE["Forge AI buddy, workouts, streaks"]:::later
    TRAVEL["Travel pass network<br/>validate first"]:::later
  end

  M1 --> M2 --> M3 --> M4
  DS --> WEB
  DS --> ROLES
  OWN --> ROLES --> API --> MEM
  PLANS --> PAY --> HOME
  PLANS --> CHECK --> HOME
  PLANS --> PT
  PLANS --> CLS
  MCP ~~~ AIIN
  BRIEF ~~~ RADAR ~~~ AUTO
  FOOD --> FORGE
  FOOD ~~~ TRAVEL

  classDef now fill:#E1F5EE,stroke:#0F6E56,color:#085041
  classDef next fill:#EEEDFE,stroke:#534AB7,color:#3C3489
  classDef later fill:#F1EFE8,stroke:#888780,color:#444441
```

## M1 · MVP — Foundation (D-015)
| # | Feature | What "done" looks like | Spec |
|---|---|---|---|
| 1 | Design system & brand | Colours, type, spacing, core components, Forge character sketch; every screen works at 360 px | 006 (to write) |
| 2 | Website | Story-led page with two doors ("I run a gym" / "I train at a gym"); owner door primary; future gym branding in mind | 007 (to write) |
| 3 | Owner sign-up & gym setup | Phone OTP → one setup screen → checklist home | 001 |
| 4 | Staff, roles & capabilities | Default roles, multi-hat staff, capability limits, audit log, Member and AI as actors | 001 |
| 5 | Tools API + permission check | Every action is a tool with a capability and a safety label (auto / confirm / never by AI); permission-matrix test in CI | 001 + plan |
| 6 | Member login | Phone OTP; one person across gyms (D-011); switch gyms; empty member home ready for M2 | 008 (to write) |

**M1 exit test:** the owner signs up, sets up roles, invites staff who see only what they're allowed to see, a member logs in, and the website tells the story — all on a phone.

## M2 — Run the front desk
Members & plans, enquiries, payments + GST receipts + shift close, attendance with the 30-second QR pass (D-014), PT packages, class scheduling, owner home & reports.
**Exit test:** a real gym runs a full week on FitForge without paper or Excel.

## M3 — AI & retention
MCP server (bring your own AI, D-016), in-app snap-to-import and quick entry, WhatsApp Daily Brief, Missing Members radar, UPI AutoPay, WhatsApp Business API.

## M4 — Members love it
In-app food logging (voice, text, photo), Forge AI buddy, workouts, streaks, travel-pass network (validate with owners first).
