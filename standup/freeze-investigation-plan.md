# Investigate v5.html periodic freezes on Android 10 tablet (Chrome)

## Context
`standup/v5.html` freezes 3–4×/day for several seconds on an Android 10 tablet (plugged in, Chrome-based browser), ignoring touches while idle, then recovers. Firefox is fine. The page is tiny (~100 DOM groups, one 1 s `setInterval`, Font Awesome CSS from cdnjs), so the cause is probably rendering load on a weak device or Android/Chrome power/memory behaviour, not a logic bug. Being plugged in rules out battery saver as the main cause.

## Prime suspects in the code
1. **Infinite `box-shadow` blink** (v5.html:195-202): runs for the first minute of every 10-minute slot (6×/hour). Animating `box-shadow` repaints on the main thread/raster every frame; on a low-end tablet GPU this can saturate the renderer and make touch unresponsive. It stops after 1 minute -> "freeze for several seconds" would be the worst moments.
2. **`setInterval(highlightNow, 1000)`** (v5.html:662): 2× `querySelectorAll` + ~100 `classList.toggle` every second forever; toggling `blink`/`now` classes restarts style recalc. Cheap on desktop, noticeable on slow CPUs, and combined with #1 each tick can invalidate the animation.
3. **Font Awesome from CDN** (v5.html:7-10): webfont decode/re-fetch after the tab was idle or the screen turned off.
4. Environment: Android Doze / screen-off / low RAM -> Chrome discards or freezes the renderer and reloads it; outdated Android System WebView/Chrome on Android 10; tablet RAM pressure from other apps.

## What to test (one change at a time, ~2–3 days each)
1. **Note the clock time of each freeze.** If it's at `:x0`–`:x1` (slot start) -> blink (#1). If random -> environment.
2. **Disable blink** in a copy `v5-noblink.html` (remove the `blink` toggle in `highlightNow`) and use that copy on the tablet. Cheapest, most likely to settle it.
3. **Only update DOM when the slot changes** (skip `highlightNow` work if `hour/slot` same as last tick) in the copy.
4. **Remove Font Awesome** (or self-host) in a copy.
5. **Keep-awake / screen-off check**: does the freeze happen right after the screen was dimmed/off or the tab was in background? Try disabling adaptive battery, "Doze"/battery optimisation for Chrome (Settings → Apps → Chrome → Battery → Unrestricted), and screen timeout = never.
6. **Try another Chromium browser** (Edge, Brave, Samsung Internet) and update Chrome + Android System WebView (Play Store); compare.
7. **Remote-debug the tablet**: USB debugging on, desktop Chrome → `chrome://inspect` → Inspect the page → Performance panel recording, or console watchdog:
   ```js
   let last = performance.now();
   setInterval(() => { const n = performance.now(), d = n - last; if (d > 2500) console.warn(new Date().toLocaleTimeString(), 'stall', Math.round(d), 'ms', document.visibilityState); last = n; }, 500);
   ```
   (Output goes to inspected console; or store stalls in `localStorage` and read later.) A stall with `visible` = main thread blocked; gaps with `hidden` = throttling/freezing.
8. `chrome://discards` / `chrome://gpu` on the tablet to see frozen/discarded status and GPU raster mode.

## Likely fix (after evidence)
- Replace blink with a finite animation (e.g. 3–5 iterations) using `opacity`/`transform` on a pseudo-element (compositor-only), or drop it.
- Align the timer to minute boundaries and refresh on `visibilitychange`.
- Self-host/subset icons.

## Files
`/Users/volodia.k/repos/personal-projects/volkorny.github.io/standup/v5.html` (create experimental copies, do not change v5 until confirmed).

## Verification
Run the noblink copy and the original side by side over several days (log stalls with the watchdog); compare freeze counts.
