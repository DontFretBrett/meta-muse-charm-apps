---
name: charm-design-system
description: Design and build web apps (Muse artifacts / Spaces) that run well on the retail Muse Charm pendant — squircle safe-frame layout, type scale, touch targets, hub-and-spoke navigation, and the phone-handoff setup pattern for a device with no keyboard or paste. Use whenever building, restyling, or reviewing an app that will be opened on a Muse Charm.
---

# Charm Design System

Design rules for Muse-built web apps that run on the retail Muse Charm, distilled from on-device testing (December 2026). Muse-built web apps render and run on the Charm today — this skill keeps them usable once they get there.

## Hard-won device facts

- The display is a squircle: **480×480 CSS px** viewport (466×466 physical panel, ~330 ppi), corners rounding off at a **144px radius**, camera notch at top center. Build on a fixed 480×480 stage (`position:fixed; left:50%; top:50%`, scaled by `translate(-50%,-50%) scale(min(innerWidth, innerHeight)/480)`); don't round the stage — hardware clips it.
- `env(safe-area-inset-*)` reports **0** on the Charm — never rely on it. All readable/tappable content lives inside the **48px safe box** (x 48–432, y 48–432); keep the camera zone (**x 176–304, y 0–64**) clear; full-width elements only between **y 144–336**. Corner inset for a row `d` px from the top/bottom edge: `144 − √(144² − (144 − d)²)`. Header and bottom rows get extra horizontal inset because the corner curve bites deepest there.
- Nothing critical may live in the corners, and no footer taglines at the very bottom edge — the bottom curve nibbles the last line even inside the standard inset. End content above the bottom pad.
- **The notch is a teardrop, not an oval** — the keep-clear box is only a bounding box. Never draw a fake lens. Any border/rim/band crossing the top centre counts as a frame and must dip around the camera as a teardrop (150px wide at the frame's inner line, point 46px below it) or stop short of the camera zone. Framed apps shrink the safe area: inner radius = 144 − frame width (12px frame + 4px border → content at x 66–414, y 52–428). App chrome (status, page names, page-cycle dots) belongs *outside* the safe box, justified to the notch, so it never covers content.
- **Declare the colour scheme** (`<meta name="color-scheme" content="dark only">` or `light only`, plus the CSS `color-scheme` property). The Charm is locked to dark mode and its WebView auto-darkens undeclared pages — an undeclared palette will not survive on device.
- **Pre-ship check:** preview with `#stage{clip-path:inset(0 round 144px)}` and screenshot — anything clipped there is clipped on the device.
- Measured spec, notch path, and sensor code: `docs/MEASURED_SPEC.md` in this repo (measured by Joshua Timothy, [jdtimothy/muse-charm-apps-demo](https://github.com/jdtimothy/muse-charm-apps-demo), MIT).

## Input constraint (learned the hard way)

- **The Charm has no keyboard and no paste.** Any text entry — tokens, credentials, names, search — is impossible on the device. Never render a text field as the Charm's only path.
- **Setup is a phone handoff:** the Charm screen explains, in big type, that setup happens once in the same app on the phone; the Charm shows a waiting state and polls every few seconds, flipping to the real UI by itself once the phone saves. Config lives server-side (owner-scoped), so one phone entry serves both. The phone-side form should have a big one-tap Paste button.
- **Validate secrets before saving them.** Test a pasted credential against its service at entry time; a rejected value should be refused with a plain-language message and an easy replace path — never stored untested and later misreported as a connection failure.

## Principles

1. **One job per screen.** Never shrink UI to cram everything onto one screen. Split across screens, or scroll. Microscopic is always the wrong answer.
2. **Hub-and-spoke navigation.** Home screen = big tiles (2×2 grid or full-width rows, each ≥72px tall) that open focused screens; every sub-screen has a big Back button. Avoid dense tab strips; if tabs are unavoidable, max 4, each ≥56px tall with ≥15px labels.
3. **Type scale** (at the 480px viewport): hero numeral 64–88px; primary value 32–40px; screen title 22–26px; body and labels ≥16px; secondary text ≥14px; **nothing below 13px, ever**.
   - **Holding-distance rule:** CSS size is not readability — the Charm is read at 12–18 inches, often in daylight. Data text (times, names, confirmation numbers) must be ≥17–18px in near-white, high contrast. Muted accent colours are decoration only, never data. If a tile needs a small subtitle to make sense, the tile is carrying too much — split it or cut the subtitle to one essential line. Judge every screen by "readable in one glance at arm's length in a bright room."
4. **Touch targets:** primary buttons full-width, ≥60px tall, 18–20px text; secondary targets ≥52px; ≥10px gaps between targets.
5. **Scrolling is allowed and preferred** over compression — vertical scroll inside the safe frame; keep the primary action first or pinned in the safe zone.
6. **Results pattern:** the action screen shows one hero number plus its one action button; detail metrics go on a separate results screen as stacked full-width rows (small-caps label, big value).
7. **Look:** dark background, one bright accent, high-contrast text — the Charm reads as a glowing face, and this holds up well in a dark room.

## Sensors, vibration, and sound

- Available: `Accelerometer`, `Gyroscope`, orientation (Generic Sensor API, `{frequency:60}`), `navigator.getBattery()`, multi-touch Pointer Events, `AudioContext`, `navigator.vibrate()`.
- **First-touch gate (critical):** the WebView delivers **zero sensor readings until the user's first touch** — no error, sensors just report `waiting`. Ship a **Start Sensors button**: ≥52px tall, at the top inside the safe zone, shown on every view while readings aren't flowing; its tap re-kicks the sensor start and unlocks audio. Hide it when readings are **fresh** (arrived within ~2s) and show the real title in its place. Liveness = freshness, never a latch on the first reading; drive the restart watchdog from `requestAnimationFrame` (timers are throttled), and retry on `pageshow`/`focus`/`visibilitychange`.
- **Orientation streams yaw only.** Derive pitch/roll from the accelerometer: `pitch = atan2(ay, √(ax²+az²))`, `roll = atan2(ax, √(ay²+az²))` (degrees). **Never `atan2(ax, az)`** — it snaps edge-to-edge when upright. Gyroscope values are rad/s — multiply by 180/π. Shake: accel magnitude > ~26 m/s², debounced ~450ms.
- **No compass exists** — no magnetic heading from any API. Do not build compass apps or promise heading.
- **Vibration works** with no unlock: guard with `if(navigator.vibrate)` + try/catch; short pulses (8–30ms); patterns are `[on, off, on, …]` ms arrays.
- **Web Audio ignores the device system volume** and a page cannot read it: route every sound through one master GainNode, initial level 40–50% at startup; create/resume the AudioContext inside a user gesture.
- Working reference: `examples/sensor-demo.html` and `examples/fidget.html` in this repo.

## Worked example

The repo's `examples/charm-test.html` is the reference implementation: a device test app (speed test, reaction test, screen check) rebuilt to this system after two failed shrink-to-fit passes — v1 clipped at the edges, v2 fit but was cramped and hard to tap. A blinds-controller app built on the same rules, including the phone-handoff credential setup, is the second verified case. For measured geometry and sensor patterns, see `examples/calculator.html` and `examples/sensor-demo.html` (from Joshua Timothy's demo repo, MIT). Background and failure stories: `docs/DESIGN_SYSTEM.md` and `docs/LESSONS_LEARNED.md` in this repo.
