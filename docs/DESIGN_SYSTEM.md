# Charm design system

This design system comes from apps tested on a retail Muse Charm on December 5, 2026. Use it as the layout and interaction brief for Muse-built Spaces and web artifacts.

## One job per screen

Each screen should have one clear purpose and an obvious next action.

Never shrink the interface to fit everything onto one screen. Split the work across screens or allow scrolling. Microscopic UI is always the wrong answer.

For example, a test screen can show one hero number and one action button. Its detailed measurements belong on a separate results screen.

## Display and safe frame

The Charm has a squircle display with a viewport of ~466 CSS px square, deep corner curves, and a camera notch at the top center.

`env(safe-area-inset-*)` reports `0` on the Charm. Never rely on it to protect content.

Use explicit viewport-relative insets:

| Edge | Starting inset |
| --- | --- |
| Top | ~11vmin |
| Bottom | ~9.5vmin |
| Left and right | ~7.5vmin |

These insets define the safe frame for content and controls. Verify their effect on the device.

Header and bottom-navigation rows need **extra horizontal inset** because the corner curve cuts furthest into those rows. Keep critical content out of the corners, including navigation controls, labels, and values.

Do not place footer taglines at the very bottom edge. The bottom curve can clip the last line even inside the standard inset. End content above the bottom padding.

## Navigation

Use hub-and-spoke navigation:

- The home screen contains large tiles in a 2×2 grid or full-width rows.
- Each home tile or row is at least 72px tall.
- Each tile opens a focused screen.
- Every sub-screen has a large Back button.

Avoid dense tab strips. If tabs are unavoidable, use no more than four, with each tab at least 56px tall and labels at least 15px.

Apply extra horizontal inset to navigation placed near the bottom curve.

## Typography

Use this scale at the ~466 CSS px viewport:

| Role | Size |
| --- | --- |
| Hero numeral | 64–88px |
| Primary value | 32–40px |
| Screen title | 22–26px |
| Body text and labels | At least 16px |
| Secondary text | At least 14px |
| Absolute minimum | 13px |

Nothing should fall below 13px. The minimum is a floor, not a target for normal text.

If a label or value does not fit, revise the layout, shorten the wording, or move information to another screen.

## Touch targets

| Element | Requirement |
| --- | --- |
| Primary button | Full-width within the safe frame; at least 60px tall |
| Primary button text | 18–20px |
| Secondary target | At least 52px |
| Gap between targets | At least 10px |

Make Back buttons and setup actions easy to tap. A control fitting on the screen does not establish that it is usable.

## Scrolling

Vertical scrolling is allowed and preferred over compression.

Scroll content inside the safe frame. Keep the primary action first in the content order or pinned within the safe zone. Do not let a pinned control drift into the curved edge.

## Actions and results

Separate the action from its detailed results.

The action screen shows:

- One hero number.
- Its one action button.

The results screen uses stacked, full-width rows. Each row pairs a small-caps label with a large value. Labels still follow the typography minimums.

This keeps the action screen focused while giving results enough room to read.

## Color and contrast

Use a dark background, one bright accent, and high-contrast text.

The Charm reads as a glowing face. This treatment held up well during testing in a dark room.

## Text entry and phone setup

The Charm has **no keyboard and no paste**. Tokens, credentials, names, and search terms cannot be entered on the device.

Any flow requiring text must hand setup to the phone:

1. On the Charm, explain in large type that setup happens once in the same app on the phone.
2. Show a clear waiting state.
3. On the phone, provide the setup form, including a large one-tap Paste button for credentials.
4. Validate the credential against the service before saving it.
5. Save configuration server-side, scoped to the owner.
6. Have the Charm poll every few seconds and switch to the working UI automatically once configuration is saved.

One phone entry then serves both the phone and the Charm. Device-local configuration alone does not implement this pattern.

### Credential states

Credential setup must support correction:

- Strip whitespace from the input.
- Explain malformed input in plain language.
- Test the credential against the service before saving.
- Refuse a rejected credential at entry with a clear message.
- Show a distinct “token rejected” state when the service rejects it.
- Always provide a replace/update path, with the update form on the phone.

Do not describe a service’s explicit credential rejection as “unreachable.”

## Device-tested example

[examples/charm-test.html](../examples/charm-test.html) is a self-contained app with a speed test, reaction-time touch test, screen color test, and save/results screen.

Its iteration history explains the system:

- **v1:** Content clipped at the edges.
- **v2:** Content fit, but the interface was cramped and hard to tap.
- **Design-system rebuild:** Hub-and-spoke navigation and one job per screen worked on the device.

Fitting inside the display is only the first requirement. The interface must also be readable and easy to operate.
