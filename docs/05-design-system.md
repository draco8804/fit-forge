# FitForge Design System — v0.1 (locked direction)

Decided: 30 November 2026 by the founder. Source design: **Website 1B ("soft")** on the design canvas.
Inspiration: Amplemarket's pastel tiles (founder's pick), plus dashboard patterns from Stripe, Mercury and Shopify (see `docs/04-design-research.md`).
Status: **Locked** for the website. To be extended to sign-up, the owner app and the member app. Accessibility checks for every pairing are still to do.

## Personality in one line

Calm, soft and friendly, with real depth: glass, light and shadow, never loud neon or heavy dark.

## Brand colour (D-013)

| Token | Hex | Use |
|---|---|---|
| `orange` | #E8501F | Brand colour: mascot, big fields, closing band |
| `orange-deep` | #C8410E | Text and buttons with white labels (contrast 4.98:1) |

Over the hero image (orange sky) primary buttons are white with orange text, so they do not disappear.

## Colour tokens

### Neutrals (most of every screen)

| Token | Hex | Use |
|---|---|---|
| `canvas` | #EFEFED | Page background |
| `canvas-glow` | #FFFFFF → #F4F4F2 → #EFEFED | Soft radial light at the top of pages |
| `surface` | #FFFFFF | Cards, panels, product frames |
| `surface-muted` | #E4E4E2 | Grey tiles, quote/explainer blocks |
| `border` | #E2E2DE | Outlines on light buttons and inputs |
| `divider` | #ECECE8 | Lines between rows |
| `ink` | #161616 | Main text, primary buttons |
| `ink-secondary` | #55554F | Supporting text |
| `ink-on-tile` | #2E2E2A | Small text on pastel tiles |

### Pastels (each has a fixed meaning; never decorative only)

| Token | Base | Glossy gradient (top → bottom) | Meaning in the product |
|---|---|---|---|
| `sage` | #B5D3A8 | #CDE3C3 → #B5D3A8 → #A4C896 | Money collected, paid, success |
| `mustard` | #E2D08F | #EEE1B0 → #E2D08F → #D7C47C | Due soon, needs attention |
| `lavender` | #CBC8E6 | #DEDCF0 → #CBC8E6 → #BDB9DE | Trials, new, in progress |
| `blush` | #E6C3DA | #F1D8E8 → #E6C3DA → #DCB2CE | Lapsed, at risk, win-back |

Small status tags use a lighter tint of the same colour: Paid #DCEBD5 · Due #F1E6BF · Trial #E3E1F3 · Lapsed #F3DFEA.

**Owner dashboard:** mostly neutrals; pastels only on headline tiles and tags.
**Member app:** the same four pastels, used larger and more often (founder decision: member app can be more colourful).

## Depth ("gloss") recipe

- **Glass navigation:** white at 72% opacity, 16px background blur, 1px white border, soft shadow.
- **Dark button:** gradient #2E2E2C → #121211, a 1px light line on the top edge, and a soft drop shadow.
- **Light button:** white → #F6F6F4 gradient, 1px border #E2E2DE, small shadow.
- **Tiles:** pastel gradient, a 1px light line on top, a hairline inner border, and a soft shadow underneath.
- **Product shots:** a frosted frame, a large soft shadow, a slight 3D tilt, and a blurred pastel aura behind.

## Type

- **Geist** for everything. Headlines are **regular weight (400)** with tight letter-spacing (−0.04em). Body text 15–18px.
- **Caveat** only for small handwritten notes (one per page at most).

## Shape and layout

- Corner radius: 8–9px buttons, 12px tiles, 14px nav, 18–20px large frames.
- Centred hero; generous space (about 120px) between sections.
- The primary button is always black; only one primary button per area.

## Still to decide

- ~~Brand colour~~ → forge orange (D-013).
- Dark mode values.
- **Contrast check** of every text/background pair against WCAG AA.
- Iconography, spacing scale and components (after the website is approved).
- Mascot (Forge): funny, no glow. Design parked until after the website.
