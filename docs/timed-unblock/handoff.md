# Timed unblock handoff

Let people unblock a website for 5 minutes, 15 minutes or 1 hour, after which it blocks itself again. Unblocking forever stays the default. It is implemented; the notes below are the original handoff, updated where the implementation decided otherwise.

![Final design](mockup.png)

Open [mockup.html](mockup.html) in a browser to click through it. The [explorations](explorations) folder holds the two earlier rounds and shows why they were dropped.

## The user's goal

The user wants to get into a site for a few minutes without having to remember to lock it again. So the copy talks only about time ("5 min", "4:59"). It never says "block again", which the product owner rejected.

## The journey

1. **Website screen.** The buttons are Edit and **Unblock**. Unblock replaces Delete and keeps the same captcha behind it.
2. **Captcha.** Unchanged, except the hint reads "Solve to unblock".
3. **Unblocked screen** (new). It shows a green check, the site name, "For how long?", and four buttons in a 2×2 grid: **Forever**, **5 min**, **15 min**, **1 hour**. Everything sits centered in the screen, and there is no bottom panel and no Done button. **One tap on a time goes straight to the main list.**
4. **Main list.** A site unblocked for a while stays in the list, in muted text, with a clock icon and a countdown on the right (`4:59`, or `59:59` for an hour).
5. **Extension icon.** A badge on the toolbar icon counts down while any site is unblocked for a while.
6. **Time's up.** The badge disappears instead of showing `0:00`. The site turns into a normal blocked row, and a tab that has the site open shows the blocked page.

**Forever is the default.** Solving the captcha unblocks the site for good, exactly as today. Closing the popup or pressing back on the Unblocked screen keeps that result. Tapping Forever does the same and goes to the list.

## Decisions already made

- After the captcha, not on it. Picking the time on the captcha screen and on the blocked page were both tried and rejected (see explorations).
- 5 min, 15 min and 1 hour are the only timed choices (15 min was added during implementation).
- A site unblocked for a while still counts toward the 3 free websites, because it is still on the list.
- Re-blocking must happen even when the popup is closed, so it needs the `alarms` permission. Chrome shows users no warning for it.

## Open questions for the implementation

- **The badge can't reliably tick every second.** Manifest V3 service workers stop after about 30 seconds idle, and alarms fire at most every 30 seconds. The mockup shows `5:00` on the badge. Showing whole minutes (`5m` down to `1m`) from a periodic alarm is likely the realistic version, with seconds only in the open popup. Decided: the badge shows whole minutes (`15m` down to `1m`, `1h` for an hour), updated by one alarm each time the minute changes; seconds show only in the open popup.
- **Open tabs.** Blocking rules only stop new navigations. When the time runs out, tabs already showing the site should be sent to the blocked page, the same way `checkAndBlock` in `background.ts` does it.
- **Several sites at once.** The badge should show the soonest expiry.
- **Edge cases:** the browser restarted mid-timer (expiry in the past means block now), the user re-blocks or deletes a timed site by hand, and the extension updates mid-timer.

## Where the code is

- `packages/extension/src/screens/website/website-screen.tsx`: Delete becomes Unblock
- `packages/extension/src/screens/captcha/`: the captcha screen and the store whose `submit()` removes the site
- `packages/extension/src/store/global-store.ts`: the blocked list and `syncBlockedWebsites`
- `packages/extension/src/store/screen-store.ts`: routes; the Unblocked screen needs one
- `packages/extension/src/lib/website-blocker/`: the Chrome blocker (declarativeNetRequest rules) and the localStorage mock used by `pnpm run dev`
- `packages/extension/src/background.ts`: the service worker, where alarms and the badge go
- `packages/extension/public/manifest.json`: add `alarms`
- `packages/extension/src/translations/`: 12 languages; every new string needs all of them, and UI copy never ends with a period

## New copy (English)

| Where | Text |
| --- | --- |
| Website screen button | Unblock |
| Captcha hint | Solve to unblock |
| New screen title | Unblocked |
| Question | For how long? |
| Choices | Forever, 5 min, 15 min, 1 hour |
