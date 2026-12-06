# Build your first Charm app

Muse-built Spaces and web artifacts run on the retail Muse Charm. The repo owner verified this on a real device on December 5, 2026.

## 1. Ask your Muse to build a web artifact

Start with a small app that has one clear job. Ask your Muse to build it as a web artifact or Space for the Charm.

Use a brief like this:

> Build a web artifact/Space for the retail Muse Charm. Follow the design system in this repo’s docs/DESIGN_SYSTEM.md.
>
> Design for a squircle viewport of ~466 CSS px square, with deep corner curves and a camera notch at the top center. Safe-area environment variables report zero. Use explicit insets: top ~11vmin, bottom ~9.5vmin, and sides ~7.5vmin, with extra horizontal inset for header and bottom-navigation rows.
>
> Give each screen one job. Use large home tiles and a large Back button on every sub-screen. Keep body text at least 16px, primary buttons full-width and at least 60px tall, and gaps between targets at least 10px. Split screens or scroll instead of shrinking the UI.
>
> Use a dark background, one bright accent, and high-contrast text. Keep critical content out of the corners and end content above the bottom padding.
>
> The Charm has no keyboard and no paste. If the app needs text entry, build the phone-handoff setup flow described in the design system.

Provide the [Design System](DESIGN_SYSTEM.md) alongside the brief so Muse has the complete requirements.

## 2. Open the app on the Charm

Open the artifact or Space on the Charm from its card in the chat.

There is no on-device app list or pinning. The chat card is the way to open the app.

Check the first screen on the device before adding more features. Confirm that the title, main value, and primary control fit and are easy to read and tap.

## 3. Use phone setup for anything requiring text

Do not build a Charm setup screen that expects typing or pasting. That includes credentials, tokens, names, and search terms.

For an app requiring configuration, ask Muse to implement this sequence:

1. **Charm:** Explain in large type that setup happens once in the same app on the phone, then show a waiting state.
2. **Phone:** Open the same app and complete its setup form. Include a large one-tap Paste button for credential entry.
3. **Validation:** Strip whitespace, explain malformed input, and test credentials against the service before saving. Keep rejected credentials out of saved configuration.
4. **Storage:** Save configuration server-side, scoped to the owner, so the phone and Charm use the same configuration.
5. **Charm:** Poll every few seconds and automatically switch from waiting to the working interface after setup is saved.

Always include a way to replace or update the credential on the phone. If a saved credential is rejected, show a distinct “token rejected” state and direct the user to that update path.

The repo owner verified this flow in a blinds-controller app: a token pasted on the phone enabled controls on the waiting Charm, and presets drove a real motorized shade.

## 4. Iterate with photos of the device

Photograph the app running on the Charm and share the photos with your Muse. Include a short description of what is difficult to read or tap.

Review these points on each pass:

- Do the top corners or camera notch interfere with the header?
- Are controls near the bottom curve fully visible?
- Does the final line end above the bottom padding?
- Are labels readable without shrinking them?
- Can each target be tapped comfortably?
- Would another screen or vertical scrolling make the layout clearer?

Make requests tied to the observed problem. For example:

> The bottom line is clipped on the device. Move the content end above the bottom padding.

> The controls fit, but they are hard to tap. Split this into focused screens with large controls and a Back button.

Check the result on the Charm again. The test app needed more than an edge-spacing fix: its second version fit but remained cramped. The rebuild using one job per screen was what worked.

See [Lessons Learned](LESSONS_LEARNED.md) for the failures that shaped these rules, and [charm-test.html](../examples/charm-test.html) for the device-tested example.
