# Measured hardware spec

Exact measurements for the Muse Charm display, notch, and sensors — the numbers behind the [design system](DESIGN_SYSTEM.md).

> Source: measured on a real device by Joshua Timothy and published in [jdtimothy/muse-charm-apps-demo](https://github.com/jdtimothy/muse-charm-apps-demo) (MIT, © 2026 Joshua Timothy), merged here with permission to reference on December 6, 2026. His full guide lives in that repo; this page is the condensed version, cross-checked against this repo's own device testing.

## Display at a glance

| | |
|---|---|
| Panel | 2″ AMOLED, **466×466 physical px**, ~330 ppi |
| Viewport | **480×480 CSS px**, square (1 CSS px ≈ 0.97 device px) |
| Runtime | Android 16 WebView (UA contains `Muse Charm`) |
| Shape | Squircle — corners round off at a **144px radius**, hardware-clipped |
| Camera | Small circular lens, top-center. Keep-clear bounding box **x 176–304, y 0–64**; the actual cutout is a much narrower **teardrop** (below), not an oval that size |
| Colours | True black `#000` is free (AMOLED pixels off). The panel shifts warm browns pinker and greens more teal — final colours need an on-device check. Avoid large pure-white areas |
| Rating | IP54 splash-resistant — not waterproof |

**Do not confuse with the Muse Gadget:** that screen is 368×448. The Charm is 480×480.

This supersedes the earlier approximation in this repo (~466 CSS px viewport with vmin-based insets). The vmin insets landed close — 48px of 480 is 10% — but the fixed-stage approach below is exact and portable.

## Page setup — copy this exactly

```html
<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
<meta name="color-scheme" content="dark only">
<link rel="icon" href="data:,">
```

```css
html,body{margin:0;height:100%;background:#000;overflow:hidden;
  touch-action:manipulation;user-select:none;-webkit-user-select:none;
  -webkit-tap-highlight-color:transparent}
#stage{position:fixed;left:50%;top:50%;width:480px;height:480px;overflow:hidden}
```

```js
const stage = document.getElementById('stage');
function fit(){ const s = Math.min(innerWidth, innerHeight) / 480;
  stage.style.transform = `translate(-50%,-50%) scale(${s})`; }
addEventListener('resize', fit); fit();
document.addEventListener('contextmenu', e => e.preventDefault());
```

Why:

- `width=device-width` already resolves to 480 on the Charm. Don't hard-code `width=480`.
- A fixed, translate-centred stage is reliable in this WebView. Flex/grid centring is not.
- The `data:` favicon stops a failing favicon request on cellular.
- Don't round the stage's own corners — hardware clips them. Let backgrounds run edge-to-edge.

## Colour scheme — declare it, always

The Charm is **locked to dark mode system-wide** — there is no light or auto theme setting on the device — and its WebView applies forced auto-darkening to any page that doesn't declare a colour scheme. A light app will render dark/inverted on the device while looking fine on a phone.

Declare the scheme in every app, in the meta tag (above) **and** in CSS:

```css
:root{ color-scheme: dark only; }   /* or "light only" for a light design */
```

Never leave it undeclared — the WebView will recolour the page and the designed palette will not survive.

## Safe zones

**The principle: safe zone first, outside space for chrome — guided, not forbidden.** Main content — everything the user reads, and every primary action — lives in the safe box. The space outside it holds app *chrome* (status, page names, page-cycle bars, frames) so chrome never covers content. Interactive elements may live outside too, when placed carefully: full ≥48px tap target, clear of the corner curve with margin, and never the app's only way to do something critical.

![Muse Charm safe zones](../assets/safe-zones.png)

- **Readable / tappable content:** inside the **48px inset** — x 48–432, y 48–432.
- **Camera zone:** keep **x 176–304, y 0–64** clear of anything that matters.
- **Full-width elements:** only between **y 144–336**, where the sides are straight.
- **Exact corner inset** for a row `d` px from the top/bottom edge: `inset = 144 − √(144² − (144 − d)²)`

  | d | 20 | 40 | 60 | 80 | 100 | ≥144 |
  |---|---|---|---|---|---|---|
  | min side inset | 71 | 44 | 27 | 15 | 7 | 0 |

- Rounded cards near the top/bottom need ~54px side insets so their own corners clear the curve.
- **Test before shipping:** add `#stage{clip-path:inset(0 round 144px)}`, screenshot it. Anything cut there will be cut on the device.

### Frames shrink the safe area

If you draw a border/frame following the screen edge:

- Inner corner radius = `144 − frame width`.
- Content must clear the frame's *inner* curve, not the screen's.
- Check every corner element: `distance(element corner-centre, curve centre) + element radius ≤ inner radius − 8`. Curve centres: (144,144), (336,144), (144,336), (336,336).
- Worked example: 12px frame + 4px border → inner radius 128 → content fits at **x 66–414, y 52–428**.

### Chrome lives outside the safe box

- **Beside the notch** (y 0–64): the strips left and right of the camera zone are otherwise wasted. Put small chrome there — page/test name on the **left** of the notch, a live/status indicator on the **right**. Justify elements **to the notch**: anchor ~11px in from where the teardrop border runs at that height (edges ~x 185 / ~x 295 at y 22–38, so anchors ~x 174 / ~x 306), content extending outward. Anchoring at the keep-clear box edges sits visibly too far away.
- **Page-cycle bar:** multi-page apps get a thicker bottom frame band (roughly y 402–480) holding prev/next buttons and page dots — never over content. Inset round buttons toward the centre (~76px side padding) so the corner curve clears them.
- **No "Page 1 of 4" counters** when dots already show position.
- A framed app must contain **everything** inside the frame-adjusted safe area — the unframed 48px box is not enough once a frame exists.

## Camera notch — a teardrop, not an oval

The camera is a **small circular lens near the top centre**. **Never draw a fake lens or camera dot in an app.**

Two things are easy to confuse — keep them separate:

1. **Keep-clear bounding box: x 176–304, y 0–64.** Just the rectangle to keep content out of. It is **not** the size or shape of the cutout — do not draw an oval, pill, or rectangle of it.
2. **The actual frame dip: a teardrop (bell) shape.** If the app has a frame, the frame dips around the camera as one smooth teardrop:
   - Widest at the frame's inner line: **150px wide** (x 165–315 in the reference apps).
   - Tapers quickly, narrowing to a soft point **46px below the frame's inner line** (58px from the top edge in the 10–12px-frame reference apps), with only a little padding around the circular camera.
   - Fill with the frame's own texture (full-size 480×480 layer clipped with `clip-path: path()`); stroke any border along the same curve.

Exact path from the confirmed reference apps, for a 10px rim:

```
fill:   M165 0 L165 12 C198 12 194.7 58 240 58 C285.3 58 282 12 315 12 L315 0 Z
stroke: M145 12 L165 12 C198 12 194.7 58 240 58 C285.3 58 282 12 315 12 L335 12
```

General form, with `y = frame + 2`, `d = y + depth`, `a = 240 − width/2`, `b = 240 + width/2`, `k = width × 0.22`:

```
fill:   M a 0  L a y  C a+k y, a+.9k d, 240 d  C b−.9k d, b−k y, b y  L b 0 Z
stroke: M a−20 y  L a y  (same two curves)  L b+20 y
```

Without a frame, just keep the camera zone empty — no dip needed.

**What counts as a frame — the classification rule:** ANY border, rim, bevel, outline, or decorative band that **crosses the top centre** (x 176–304) counts as a frame for notch purposes, no matter what it's called or how thin it is. It must dip around the camera as the teardrop above, or stop short of the camera zone entirely. A straight border across the top centre **will** be cut off by the real camera lens. (This exact mistake shipped once in the reference projects: a top border treated as an "inset rim" ran straight across and the notch cut it off on device.)

**Confirmed reference implementations** (verified perfect on device, December 6, 2026): the Woodland Calculator (12px frame, notch generated with frame=12, width=150, depth=46; content pad x 66–414, y 52–428) and the Charm Speed Test (10px rim; notch path above verbatim; tiles x 66–414). The [calculator](../examples/calculator.html) and [sensor demo](../examples/sensor-demo.html) in this repo carry the same geometry.

## Touch and gestures

- Tap targets **≥48px** (this repo's design system asks for more on primary actions — see [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md)).
- Single tap, **double tap**, and long-press (~650ms) all work well — **provided the page uses the standard setup** (`user-scalable=no`, `touch-action: manipulation`). Double-tap only failed in early versions where the WebView read it as a page-zoom gesture.
- Use Pointer Events (`pointerdown/up/cancel`); block `contextmenu`.
- Hidden settings: single tap or double tap on the title, or long-press.
- Deliver as a full app/Space, not an in-chat widget — widget taps don't reliably register on the Charm.

## Sensors

| Sensor | API | What you get | Notes |
|---|---|---|---|
| Accelerometer | `new Accelerometer({frequency:60})` | x, y, z in m/s² incl. gravity | Primary tilt + shake source |
| Gyroscope | `new Gyroscope({frequency:60})` | x, y, z in rad/s → ×180/π for °/s | Spin / rotation |
| Orientation | `AbsoluteOrientationSensor` / `RelativeOrientationSensor` | quaternion | **Streams yaw only on the Charm** — derive pitch/roll from the accelerometer (below) |
| Battery | `navigator.getBattery()` | level, charging, chargingTime, dischargingTime | No start/permission needed; times may be `Infinity` |
| Touch | Pointer Events | multi-touch points | Also listen to raw Touch Events as fallback |
| Audio | `AudioContext` | oscillator / analyser | Must be created/resumed after a user gesture |

There is **no** ambient light or proximity sensor to depend on, and **no compass**: a compass app that worked on a phone delivered no magnetic heading on the Charm — Magnetometer, absolute orientation, and legacy compass events gave no north-referenced heading. The orientation yaw is not magnetic north. **Do not build compass apps for the Charm, and do not promise heading.**

### The #1 sensor lesson: nothing flows until the first touch

Confirmed on device: **the Charm WebView delivers zero sensor readings until the user touches the screen once.** This is a platform user-activation gate, not a bug in your code. Symptoms: all sensors report `waiting`, no error ever fires, starts appear to succeed — and the instant the user taps anywhere, readings flow at full rate. Every code-only workaround fails against this gate (early `<head>` listeners, restarts, focus requests, permissions-query-then-start, lifecycle kicks) — include them for robustness, but none removes the gate.

**Required pattern — the Start Sensors button:**

```html
<button id="startBtn">▶ Start Sensors <small>tap to wake</small></button>
```

```css
/* Big, at the top, inside the safe zone, ≥48px tall.
   Visible ONLY while readings aren't flowing. */
#startBtn{position:absolute;left:48px;right:48px;top:92px;height:52px;z-index:30;
  border-radius:16px;font-size:20px;font-weight:900}
#stage.sensors-live #startBtn{opacity:0;visibility:hidden;pointer-events:none}
#stage:not(.sensors-live) #pageTitle{opacity:0} /* title takes the same slot once live */
```

```js
startBtn.addEventListener('click', () => {
  // The tap itself IS the unlock. Also do a real re-kick:
  tryPermission();          // DeviceMotionEvent.requestPermission where gated
  stopSensors(); startSensors();
  ensureAudio();            // AudioContext unlocks on the same gesture
});
```

Rules: show it on **every page/view** while sensors aren't live, at the top in the safe zone; hide it the moment readings are **fresh** and reveal the real title in its place; never claim "sensors live" from a single reading. Full working code: [examples/sensor-demo.html](../examples/sensor-demo.html).

### Liveness is freshness, not a latch

A sensor set started before the WebView has focus may deliver one or two readings then stall. Latching `live = true` on the first reading leaves the UI saying "live" with frozen values — a real bug in the reference projects.

```js
const fresh = t => !!t && (performance.now() - t < 2000);
let accelT = 0;
function noteAccel(x,y,z){ accelT = performance.now(); /* ... */ }
const isLive = () => fresh(accelT); // check every frame
// Watchdog: if not fresh for >3.5s and page is visible, stop + restart with fresh objects.
// Drive the watchdog from requestAnimationFrame, not setInterval —
// timers are throttled in this WebView, rAF is not while the page paints.
```

Also retry on `pageshow`/`focus`/`visibilitychange`, and try a permissions-query-then-start sequence.

### Deriving pitch & roll (do this, not orientation beta/gamma)

```js
// From the accelerometer gravity vector — smooth in both axes:
pitch = Math.atan2(ay, Math.sqrt(ax*ax + az*az)) * 180/Math.PI;
roll  = Math.atan2(ax, Math.sqrt(ay*ay + az*az)) * 180/Math.PI;
```

**Never use `roll = atan2(ax, az)`** — it snaps between ±90° whenever `az` crosses zero, which is the normal upright case. Yaw-only orientation readings must not suppress derived tilt.

### Shake detection

```js
const mag = Math.sqrt(ax*ax + ay*ay + az*az); // ~9.8 at rest
if (mag > 26 && Date.now() - lastShake > 450) { /* a shake */ }
```

### Diagnostics worth shipping in dev builds

Show each sensor's state + abbreviated error **name** only (`accel: live / waiting / NotReadable`) in small fixed columns inside the safe zone. Full error messages wrap and clip. This is how the first-touch gate was identified: all three sensors said `waiting` with no error.

## Vibration & volume

**Vibration — `navigator.vibrate()` works well on the Charm.** No permission or first-touch unlock needed.

```js
var hapticOn = true;
function buzz(pattern){
  if(!hapticOn) return;
  if(navigator.vibrate){ try{ navigator.vibrate(pattern); }catch(e){} }
}
buzz(18);            // single short tap — button pop
buzz(8);             // tiny tick — knob detent / step
buzz([22,30,22]);    // pattern: vibrate 22ms, pause 30ms, vibrate 22ms — switch clack
navigator.vibrate(0); // cancel any running pattern
```

Guard it (support varies; failure must be silent) and keep pulses short — 8–30ms for UI feedback. Patterns are `[on, off, on, …]` in ms; give different controls distinct feels.

**Volume — Web Audio does NOT honour the Charm's system volume.** A Web Audio app plays at 100% regardless of the device volume setting, and a page cannot read or control the system volume. Instead:

- Route **every** sound through one master GainNode — never connect a source straight to `ac.destination`.
- Set the initial audio level to **40–50%** at startup (master gain 0.4–0.5). Full volume on a small speaker at close range is harsh.
- Per-sound gains are relative levels under the master — keep them modest.
- Create/resume the AudioContext inside a user gesture (the first-touch pattern again), or sounds will silently not play.

## Performance

- CSS transform/opacity animation at 30–60 fps; pause idle animation.
- SVG/CSS shapes stay sharp; bitmaps at 2×.
- Network never blocks UI — show progress + error with retry.
- `localStorage` in try/catch, small per-device settings only; defaults live in code. Wake lock only during long tasks.

## Pre-ship checklist

- [ ] 480×480 stage, fixed + translate-centred, `width=device-width`
- [ ] `color-scheme` declared (meta + CSS) matching the design
- [ ] All content inside the 48px safe box (or the frame-adjusted safe area)
- [ ] Camera zone x 176–304, y 0–64 clear; no fake lens drawn; any frame crossing the top centre dips as a teardrop
- [ ] Type floors met; tap targets ≥48px
- [ ] Corner-clipped preview (`clip-path:inset(0 round 144px)`) screenshotted and clean
- [ ] If sensors used: Start Sensors button on every view, freshness-based liveness, pitch/roll derived from the accelerometer
- [ ] Tested on the real device for colour shift and fit — a laptop preview is not proof
