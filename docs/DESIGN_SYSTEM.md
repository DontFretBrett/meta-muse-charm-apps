# Charm design system

This design system comes from apps tested on a retail Muse Charm on December 5, 2026. Use it as the layout and interaction brief for Muse-built Spaces and web artifacts.

## One job per screen

Each screen should have one clear purpose and an obvious next action.

Never shrink the interface to fit everything onto one screen. Split the work across screens or allow scrolling. Microscopic UI is always the wrong answer.

For example, a test screen can show one hero number and one action button. Its detailed measurements belong on a separate results screen.

## Display and safe frame

The Charm has a squircle display — **480×480 CSS px** viewport on a 466×466 physical panel, corners rounding off at a **144px radius**, and a camera notch at the top center. Build on a fixed 480×480 stage, centred and scaled to fit; the full measured spec (page setup, corner-inset formula, notch teardrop path, frame rules) is in [MEASURED_SPEC.md](MEASURED_SPEC.md).

`env(safe-area-inset-*)` reports `0` on the Charm. Never rely on it to protect content.

All readable and tappable content lives inside the **48px safe box** (x 48–432, y 48–432). Keep the camera zone (x 176–304, y 0–64) clear, and use full-width elements only between y 144–336, where the sides are straight. App chrome (status, page names, page-cycle bars) belongs in the space *outside* the safe box, per the measured spec — it should never cover content.

Header and bottom-navigation rows need **extra horizontal inset** because the corner curve cuts furthest into those rows. Keep critical content out of the corners, including navigation controls, labels, and values.

Do not place footer taglines at the very bottom edge. The bottom curve can clip the last line even inside the standard inset. End content above the bottom padding.

Declare the app's colour scheme (`<meta name="color-scheme">` plus the CSS `color-scheme` property). The Charm is locked to dark mode and its WebView auto-darkens undeclared pages — an undeclared palette will not survive on the device.

## Navigation

Use hub-and-spoke navigation:

- The home screen contains large tiles in a 2×2 grid or full-width rows.
- Each home tile or row is at least 72px tall.
- Each tile opens a focused screen.
- Every sub-screen has a large Back button.

Avoid dense tab strips. If tabs are unavoidable, use no more than four, with each tab at least 56px tall and labels at least 15px.

Apply extra horizontal inset to navigation placed near the bottom curve.

## Typography

Use this scale at the 480 CSS px viewport:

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

**The holding-distance rule:** CSS size is not readability — the Charm is read at 12–18 inches, often in daylight. Data text (times, names, confirmation numbers) must be at least 17–18px in near-white, high contrast. Muted accent colours (dim gold, ember, gray) are decoration only, never data. If a tile needs a small subtitle to make sense, the tile is carrying too much — split it or cut the subtitle to one essential line. Judge every screen by "readable in one glance at arm's length in a bright room," not by how it looks in a dark room or a desktop capture. (Learned December 6, 2026, from the Austin trip card: correct layout, too-small subtitles, low-contrast palette — hard to read at a comfortable holding distance.)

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

## Sensors, vibration, and sound

The Charm exposes an accelerometer, gyroscope, orientation (yaw only), and battery through the Generic Sensor API, plus `navigator.vibrate()` and Web Audio. Two platform behaviours shape every sensor app:

- **Nothing flows until the first touch.** The WebView delivers zero sensor readings until the user taps once — no error, just `waiting`. Every sensor app needs a big **Start Sensors** button that *is* that deliberate first touch, shown on every view until readings are fresh (arrived within ~2 seconds — liveness is freshness, never a latch on the first reading).
- **There is no compass.** No magnetic heading exists on the device; derive pitch/roll from the accelerometer, never from orientation beta/gamma.

Web Audio ignores the device volume — route all sound through one master GainNode starting at 40–50%. Full patterns and code: [MEASURED_SPEC.md](MEASURED_SPEC.md#sensors) and [examples/sensor-demo.html](../examples/sensor-demo.html).

## Device-tested example

[examples/charm-test.html](../examples/charm-test.html) is a self-contained app with a speed test, reaction-time touch test, screen color test, and save/results screen.

Its iteration history explains the system:

- **v1:** Content clipped at the edges.
- **v2:** Content fit, but the interface was cramped and hard to tap.
- **Design-system rebuild:** Hub-and-spoke navigation and one job per screen worked on the device.

Fitting inside the display is only the first requirement. The interface must also be readable and easy to operate.
