# meta-muse-charm-apps

Practical documentation for building web apps that run on the retail Muse Charm, a small wearable pendant with a squircle touchscreen.

The repo records what the repo owner learned by building Muse web artifacts, also called Spaces, and testing them on a real Charm. The findings here were verified on December 5, 2026.

## What was proved

**Muse-built web apps render and run on the retail Charm. Anyone’s Muse can build device apps today.** Ask your Muse to build a web artifact or Space, then open it on the Charm from its card in the chat.

The current navigation gap is discovery: there is no on-device app list or app pinning. Apps open from chat cards.

Device testing also established that:

- The viewport is ~466 CSS px square, with deep squircle corners and a camera notch at the top center.
- Safe-area environment variables report `0`. Layouts need explicit insets.
- Large controls and focused screens work better than shrinking a desktop-style interface.
- The Charm has no keyboard and no paste. Text entry requires a phone handoff.
- Server-side, owner-scoped configuration can connect phone setup to the Charm automatically.

The phone-handoff pattern was verified end-to-end in a blinds-controller app. A token was pasted on the phone, the waiting Charm switched to blind controls, and presets drove a real motorized shade.

## Repo tour

| File | Contents |
| --- | --- |
| [README.md](README.md) | What the repo covers and what was verified. |
| [docs/DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md) | Layout, navigation, typography, touch targets, and setup patterns for the Charm. |
| [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md) | How to ask Muse for an app, open it on the Charm, and iterate on the device. |
| [docs/LESSONS_LEARNED.md](docs/LESSONS_LEARNED.md) | What failed during testing and what worked instead. |
| [examples/charm-test.html](examples/charm-test.html) | A self-contained test app with a speed test, reaction-time touch test, screen color test, and save/results screen. Built to the design system and verified on a real Charm. |
| [skills/charm-design-system/](skills/charm-design-system/) | The design system as an installable [Agent Skill](https://agentskills.io/home) — drop the folder into any skills-compatible agent and it will build Charm apps to these rules on its own. |

## Who this is for

This repo is for Muse users building their first Charm app and builders adapting web interfaces to the device.

Start with [Getting Started](docs/GETTING_STARTED.md). Give your Muse the [Design System](docs/DESIGN_SYSTEM.md) when requesting an app or revising an existing one.

These are practical findings from device testing, not a hardware specification or an API reference.
