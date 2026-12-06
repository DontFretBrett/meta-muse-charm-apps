---
name: charm-design-system
description: Design and build web apps (Muse artifacts / Spaces) that run well on the retail Muse Charm pendant — squircle safe-frame layout, type scale, touch targets, hub-and-spoke navigation, and the phone-handoff setup pattern for a device with no keyboard or paste. Use whenever building, restyling, or reviewing an app that will be opened on a Muse Charm.
---

# Charm Design System

Design rules for Muse-built web apps that run on the retail Muse Charm, distilled from on-device testing (December 2026). Muse-built web apps render and run on the Charm today — this skill keeps them usable once they get there.

## Hard-won device facts

- The display is a squircle, roughly 466 CSS px square, with deep corner curves and a camera notch at top center.
- `env(safe-area-inset-*)` reports **0** on the Charm — never rely on it. Use fixed viewport-relative insets instead: **top ~11vmin, bottom ~9.5vmin, sides ~7.5vmin**; header and bottom-nav rows get extra horizontal inset because the corner curve bites deepest there.
- Nothing critical may live in the corners, and no footer taglines at the very bottom edge — the bottom curve nibbles the last line even inside the standard inset. End content above the bottom pad.

## Input constraint (learned the hard way)

- **The Charm has no keyboard and no paste.** Any text entry — tokens, credentials, names, search — is impossible on the device. Never render a text field as the Charm's only path.
- **Setup is a phone handoff:** the Charm screen explains, in big type, that setup happens once in the same app on the phone; the Charm shows a waiting state and polls every few seconds, flipping to the real UI by itself once the phone saves. Config lives server-side (owner-scoped), so one phone entry serves both. The phone-side form should have a big one-tap Paste button.
- **Validate secrets before saving them.** Test a pasted credential against its service at entry time; a rejected value should be refused with a plain-language message and an easy replace path — never stored untested and later misreported as a connection failure.

## Principles

1. **One job per screen.** Never shrink UI to cram everything onto one screen. Split across screens, or scroll. Microscopic is always the wrong answer.
2. **Hub-and-spoke navigation.** Home screen = big tiles (2×2 grid or full-width rows, each ≥72px tall) that open focused screens; every sub-screen has a big Back button. Avoid dense tab strips; if tabs are unavoidable, max 4, each ≥56px tall with ≥15px labels.
3. **Type scale** (at the ~466px viewport): hero numeral 64–88px; primary value 32–40px; screen title 22–26px; body and labels ≥16px; secondary text ≥14px; **nothing below 13px, ever**.
4. **Touch targets:** primary buttons full-width, ≥60px tall, 18–20px text; secondary targets ≥52px; ≥10px gaps between targets.
5. **Scrolling is allowed and preferred** over compression — vertical scroll inside the safe frame; keep the primary action first or pinned in the safe zone.
6. **Results pattern:** the action screen shows one hero number plus its one action button; detail metrics go on a separate results screen as stacked full-width rows (small-caps label, big value).
7. **Look:** dark background, one bright accent, high-contrast text — the Charm reads as a glowing face, and this holds up well in a dark room.

## Worked example

The repo's `examples/charm-test.html` is the reference implementation: a device test app (speed test, reaction test, screen check) rebuilt to this system after two failed shrink-to-fit passes — v1 clipped at the edges, v2 fit but was cramped and hard to tap. A blinds-controller app built on the same rules, including the phone-handoff credential setup, is the second verified case. Background and failure stories: `docs/DESIGN_SYSTEM.md` and `docs/LESSONS_LEARNED.md` in this repo.
