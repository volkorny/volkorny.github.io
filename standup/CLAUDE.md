# Standup planner — project notes

## Files
- `v1.html` … `v5.html`: versions of the daily activity planner (v5 is current).
- `index.html`: links to all versions.
- `interval10min.html`, `e1.mp3`: older/side files.
- `freeze-investigation-plan.md`: full investigation plan (copied from the planning session).

## Current investigation: v5.html freezes on Android tablet
- Symptom: on an Android 10 tablet (Chrome-based browser, charging), the page freezes for several seconds 3–4 times a day while idle, ignores touch, then recovers. Firefox is fine. Other apps are not reported as affected yet (not yet tested).
- Suspects in `v5.html`:
  1. Infinite `box-shadow` blink on `.segmented.now.blink` (CSS around line 195), active for the first minute of every 10-minute slot.
  2. `setInterval(highlightNow, 1000)` (around line 662) that re-toggles classes on ~100 cells every second.
  3. Font Awesome loaded from cdnjs (lines 7–10).
  4. Environment: Chrome tab discarding, memory pressure, outdated Chrome/WebView, Android battery settings.
- Status: investigation only, no code changed yet. Next steps are in `freeze-investigation-plan.md`. The first useful step is logging freeze clock times and testing whether the whole tablet or only Chrome freezes.
- Constraints: do not modify `v5.html` until a cause is confirmed; create test copies (e.g. `v5-noblink.html`) instead.

## Working rules
- Do not delete files without asking first (global rule).
- Do not commit or push unless asked.
