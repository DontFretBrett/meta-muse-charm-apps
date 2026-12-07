# meta-muse-charm-apps

Practical documentation for building web apps that run on the retail Muse Charm, a small wearable pendant with a squircle touchscreen.

The repo records what the repo owner learned by building Muse web artifacts, also called Spaces, and testing them on a real Charm. The findings here were verified on December 5, 2026.

## What was proved

**Muse-built web apps render and run on the retail Charm. Anyone’s Muse can build device apps today.** Ask your Muse to build a web artifact or Space, then open it on the Charm from its card in the chat.

The current navigation gap is discovery: there is no on-device app list or app pinning. Apps open from chat cards.

Device testing also established that:

- The viewport is **480×480 CSS px** (466×466 physical panel), with 144px-radius squircle corners and a camera notch at the top center.
- Safe-area environment variables report `0`. Layouts need explicit insets — all content inside a **48px safe box**.
- Large controls and focused screens work better than shrinking a desktop-style interface.
- The Charm has no keyboard and no paste. Text entry requires a phone handoff.
- Server-side, owner-scoped configuration can connect phone setup to the Charm automatically.
- The Charm has real sensors (accelerometer, gyroscope, battery) — but they deliver **nothing until the user's first touch**, and there is **no compass**. See the [measured spec](docs/MEASURED_SPEC.md).

## The 5 numbers

| | |
|---|---|
| **Viewport** | **480 × 480 CSS px** (panel is 466×466 physical, ~330 ppi) |
| **Corner radius** | **144px** — squircle. Don't round your stage; hardware clips it. |
| **Safe box** | **Inset 48px on every side** — x 48–432, y 48–432. All readable/tappable content lives here. |
| **Camera zone** | **x 176–304, y 0–64** keep-clear. The actual cutout is a narrow **teardrop**, not an oval that size. Never draw a fake lens. |
| **Tap targets / type** | Taps **≥48px**. Type minimums: labels 13px, body 17px, values 28px, hero 48px. |

Plus: declare your `color-scheme` (the Charm is locked to dark mode and auto-darkens undeclared pages), and preview with `#stage{clip-path:inset(0 round 144px)}` before shipping — anything clipped there is clipped on the device.

The phone-handoff pattern was verified end-to-end in a blinds-controller app. A token was pasted on the phone, the waiting Charm switched to blind controls, and presets drove a real motorized shade.

## Repo tour

| File | Contents |
| --- | --- |
| [README.md](README.md) | What the repo covers and what was verified. |
| [docs/DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md) | Layout, navigation, typography, touch targets, and setup patterns for the Charm. |
| [docs/MEASURED_SPEC.md](docs/MEASURED_SPEC.md) | The measured hardware spec: exact display geometry, safe zones, the notch teardrop path, the colour-scheme rule, and the full sensor guide (first-touch gate, Start Sensors pattern, pitch/roll derivation). |
| [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md) | How to ask Muse for an app, open it on the Charm, and iterate on the device. |
| [docs/LESSONS_LEARNED.md](docs/LESSONS_LEARNED.md) | What failed during testing and what worked instead. |
| [examples/charm-test.html](examples/charm-test.html) | A self-contained test app with a speed test, reaction-time touch test, screen color test, and save/results screen. Built to the design system and verified on a real Charm. |
| [examples/calculator.html](examples/calculator.html) | A clean calculator with safe-box layout and ≥48px keys — copy its structure for any app. From Joshua Timothy's demo repo (MIT). |
| [examples/sensor-demo.html](examples/sensor-demo.html) | Tilt, gyro/shake, touch, and battery pages demonstrating the Start Sensors pattern and freshness-based liveness. From Joshua Timothy's demo repo (MIT). |
| [examples/fidget.html](examples/fidget.html) | A shipped fidget app: vibration patterns and Web Audio done right (master GainNode, capped levels). From Joshua Timothy's demo repo (MIT). |
| [assets/safe-zones.svg](assets/safe-zones.svg) | The safe-zone diagram (with a rendered [PNG](assets/safe-zones.png)). From Joshua Timothy's demo repo (MIT). |
| [skills/charm-design-system/](skills/charm-design-system/) | The design system as an installable [Agent Skill](https://agentskills.io/home) — drop the folder into any skills-compatible agent and it will build Charm apps to these rules on its own. |

## Credits

The measured hardware spec, the sensor findings, the safe-zones diagram, and the calculator / sensor-demo / fidget examples come from **Joshua Timothy's** [muse-charm-apps-demo](https://github.com/jdtimothy/muse-charm-apps-demo), merged here on December 6, 2026 with his work referenced and credited. Those portions are © 2026 Joshua Timothy and licensed under MIT — see [licenses/joshua-timothy-MIT.txt](licenses/joshua-timothy-MIT.txt). The rest of this repo is the repo owner's own device testing from December 5–6, 2026. The two lines of work agree where they overlap (safe frame, big type, one job per screen); where they differed, the measured numbers won.

## Who this is for

This repo is for Muse users building their first Charm app and builders adapting web interfaces to the device.

Start with [Getting Started](docs/GETTING_STARTED.md). Give your Muse the [Design System](docs/DESIGN_SYSTEM.md) when requesting an app or revising an existing one.

These are practical findings from device testing, not a hardware specification or an API reference.
