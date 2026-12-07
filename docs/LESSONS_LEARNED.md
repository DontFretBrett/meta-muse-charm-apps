# Lessons learned on a real Charm

The repo owner verified these findings on a retail Muse Charm on December 5, 2026.

## Apps work; access starts in chat

**What happened:** Muse-built web artifacts and Spaces rendered and ran on the retail Charm. The remaining navigation gap was the absence of an on-device app list or pinning.

**What to do instead:** Build the app with Muse and open it from its card in the chat. Document that entry point so users know where to return.

## A square viewport does not provide square usable space

**What happened:** The first version of the test app clipped at the edges. The ~466 CSS px square viewport had deep squircle curves and a top-center camera notch. Safe-area environment variables reported `0`.

**What to do instead:** Use explicit insets: top ~11vmin, bottom ~9.5vmin, and sides ~7.5vmin. Add extra horizontal inset to header and bottom-navigation rows. Keep critical content out of the corners and check the result on the device.

## The bottom line needs more room

**What happened:** The bottom curve could nibble the final line even inside the standard inset. Footer taglines at the very bottom were vulnerable.

**What to do instead:** End content above the bottom padding. Remove bottom-edge taglines and inspect the final visible line on the device.

## Fitting is not the same as working

**What happened:** The second test-app version fit on the display, but it was cramped and hard to tap. Fixing clipping had not fixed usability.

**What to do instead:** Give each screen one job. Use a home hub with large tiles, focused sub-screens, and a large Back button. Move detailed metrics to a results screen. Allow vertical scrolling before reducing type or control sizes.

The design-system rebuild was the version that worked on the Charm.

## Text entry belongs on the phone

**What happened:** The Charm had no keyboard and no paste. An on-device form could not support token entry or other text input.

**What to do instead:** Explain the phone setup step in large type on the Charm. Show a waiting state while the user opens the same app on the phone. Provide a large one-tap Paste button on the phone, save configuration server-side with owner scoping, and have the Charm poll every few seconds.

This worked end-to-end in a blinds-controller app. After the token was pasted on the phone, the Charm switched to controls automatically. Presets then drove a real motorized shade.

## Saving an untested credential creates a dead end

**What happened:** An app saved an untested token, described the service’s rejection as “unreachable,” and offered no way to replace the bad token.

**What to do instead:** Strip whitespace, explain malformed input plainly, and validate the credential against the service before saving. Refuse a rejected credential at entry with a clear message.

Also provide a permanent replace/update path. A saved credential can still need correction. Show a distinct “token rejected” state and make the phone-side update form available.

## Simple visual choices held up on the device

**What happened:** A dark background, one bright accent, and high-contrast text read well on the Charm, including in a dark room. The screen appeared as a glowing face.

**What to do instead:** Use that treatment as the starting point, with large values and clear controls. Judge readability and touch usability from the running device.

## Device feedback changed the layout

**What happened:** Successive versions revealed different problems: clipped edges first, then cramped controls. The successful change was a restructuring of the interface.

**What to do instead:** Use photos of the app on the Charm to guide revisions with Muse. Describe the specific clipped line, crowded row, or hard-to-tap control. Recheck the revised app on the device, and split screens when spacing changes alone are insufficient.

## Readable in a screenshot is not readable in the hand

**What happened:** A trip card with a correct layout and design-system type sizes was still hard to read at a comfortable holding distance on the device — small subtitles and a muted, low-contrast palette (December 6, 2026).

**What to do instead:** Judge readability at arm's length in a bright room. Data text goes at least 17–18px in near-white; muted accent colours are decoration, never data.

## Measured numbers beat approximations (community merge)

**What happened:** This repo's first geometry was estimated from device photos (~466px viewport, vmin insets). Joshua Timothy's [demo repo](https://github.com/jdtimothy/muse-charm-apps-demo) published exact measurements from his own device testing — 480×480 stage, 144px corner radius, 48px safe box, teardrop notch — plus three platform behaviours found nowhere in this repo's testing: the WebView auto-darkens pages that don't declare a `color-scheme`, sensors deliver nothing until the first touch, and no compass exists on the device.

**What to do instead:** Use the measured spec in [MEASURED_SPEC.md](MEASURED_SPEC.md). Where two careful testers disagree, prefer the one with the measurement — and merge openly, with credit.
