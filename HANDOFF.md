# Handoff — 2026-12-08 15:14

## Read first

In `CLAUDE.md`, read these parts under "Linear view":
- **"Periodic triggers read RUNS for…"**: the time and date are separate blanks again, "once" is now a clickable schedule blank, and switching a trigger asks first when steps would be removed.
- **"List popup spacing / tint"**: the shared popup spacing changed for every list popup.

All builder changes are in `linear/index.html`.

## What we worked on this session

1. Re-checked the developer build against the old audit and marked every item's status in the audit artifact.
2. Brought the "Periodic Trigger Sentences" artifact's wording into our Linear view.
3. Added a switch-trigger confirm, and cleaned up the spacing and tint of the list popups.

## Completed

**Audit artifact "Workflow Builder UI Audit"** (https://claude.ai/artifact/HSkqy31aYnNBTx52EKF2CE):
- Each of the 84 items now has a status: 8 fixed, 22 partly fixed, 38 still open, 3 changed in our design, 13 not re-checked.
- Added a status filter, a "Re-checked 7 Dec" summary and 9 new dev-build issues, with 31 screenshots.

**Periodic sentences** (matching https://claude.ai/artifact/Nq5n3xFomZRB6wzAJnqhXT):
- `triggerView()`: Once = "for [records] [once] on [a date] at [a time]".
- Daily / Weekly / Monthly = "… at [a time] starting from [a date]".
- Interval = "… starting from [a date] at [a time]".
- The day-of-month blank reads "which day".
- "once" is the schedule blank (`SCHED_ALL`). Picking from it switches the trigger between Once and Every time period, and records / time / date stay filled in (`updateTrigger`).

**Switch confirm** (`commitTrigger`):
- Changing a record event to a schedule (or a schedule to a record event) asks first when steps follow the trigger.
- Wording: "Switch to a schedule?" (or "Switch to a record event?"), "N steps after the trigger will be removed.", buttons Remove steps / Keep trigger.
- One Undo restores the trigger and its steps. Undo and Redo also end the guided chain; before that, Undo could add a stray "choose an action" step.

**Popups:**
- The first group label sits right under the title.
- Smaller gap between a group label and its rows.
- Lighter selected tint.

**Trigger help:**
- "Archived" no longer says "soft-deleted".

**UX Review artifact** (https://claude.ai/artifact/NwZcNGRTVmPxrM3JCttvxh):
- Removed "Switch warning is vague" and "Two black buttons of equal weight".
- Updated the resolved note for the trigger switch.

**Tested:** with Playwright, with no console errors.

## In progress

Nothing mid-flight.

## Next steps

- The user may want a **Yearly** schedule ("every year on … at … starting from …"). It is not in the artifact or the build; ask first.
- Not yet reviewed in depth, in both builds: Split path, Merge, the Node view sidebars, dark theme, and our own build node by node.
- 13 audit items were not re-checked in the dev build: Version history, Publish, Wait until, the Dynamic tab, the And / Or menu, the created / archived trigger, and the SMS / WhatsApp / Teams / Webhook / Archive / Signature / Approval sidebars.

## Decisions made

- The periodic sentences follow the artifact exactly. Time and date are separate blanks again, replacing the single `start` blank.
- Switching between a record event and a schedule now removes the steps after confirming, as the dev build does but with clearer wording. The user asked for this.
- The popup spacing and tint changes apply to every list popup, not only Wait, so all popups stay consistent.

## Gotchas & notes

- Standalone `linear/index.html?embed=1` shows a "Maybe later" welcome modal. Playwright scripts must close it first.
- `.audit-r7/` holds the dev-build screenshots and is now in `.gitignore`.
- The demo server and its address must never go into the repo or the public artifacts.
- On the dev server, work only in an unsaved draft and always end with Cancel.
