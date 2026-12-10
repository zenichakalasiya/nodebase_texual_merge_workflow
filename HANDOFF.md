# Handoff — 2026-12-10 17:02

## Read first

In `CLAUDE.md`, under "Linear view", read these bullets:
- "Default record", "Execute app integration", "Step search", "One card style on the canvas" and "Create summary": the fixes from the UX Review.
- "Periodic triggers read RUNS for…": the cron part changed (the expression is a blank in the sentence now, and its popup was redone).
- The Detach section: there is a new "Detach 3 · No detach" option.

The builder changes are in `linear/index.html`. The Detach option is also in `workflow-chrome.js`.

## What we worked on this session

1. Fixed the findings the user picked from the "Workflow Builder UX Review" artifact, and updated the artifact.
2. Redid the cron trigger: removed the card under the sentence and cleaned up the popup.
3. Added a third Detach design option.

## Completed

**UX Review fixes** (artifact https://claude.ai/artifact/NwZcNGRTVmPxrM3JCttvxh now shows 15 resolved):
- Steps with no record picked default to the trigger's record (`defRec`).
- An IF that names its record reads "IF the Incident's field" (`condSubjShown`).
- Wording fixes:
  - Slack: "post a message about the Incident in Slack" (`INTEG_WORDS`, `noVerb`).
  - Approval: "ask for approval", now lowercase.
- Step search:
  - These words now find steps: if, IF / Else, else, condition, branch, merge, wait, loop.
  - IF / Else and Branching show up as their own results, and picking one opens its field list.
  - 1–2 letter words only match at the start of a word, so "if" no longer finds "notification".
- The Assign card on the canvas now looks like the step summary card: white, green border, no chevron.
- The Create summary reads "Create a Service Request from [a catalog item] with … as …".
- Removed from the artifact: "Slack step has no verb" and "Views hold separate workflows".

**Cron:**
- The sentence reads "for records on a custom schedule [a cron expression]". The white card under it is gone.
- Hovering over the filled blank shows the meaning in words.
- The popup is 400px wide and has:
  - one large fixed-width field;
  - one help line, which shows the meaning in words once you type and turns red if there aren't 5 parts;
  - an underlined link "Build an expression with Crontab Guru" with an external-link icon;
  - Apply. Apply and Enter only work with 5 parts.

**Spacing:**
- `Template` now keeps the space between two blanks. Before, every schedule sentence read "recordson".

**Detach 3 · No detach** (in the top bar's Detach switch):
- Hides the stack of detached cards.
- Shows no detach icons.
- The default is still Detach 2.

**Tested:** every item above was checked with Playwright, with no console errors.

## In progress

Nothing is half-done.

## Next steps

- Not checked yet:
  - a Create summary with extra fields filled in;
  - other sentences outside triggers that have two blanks next to each other (they should now get a space);
  - the cron popup in the dark theme.
- From the earlier handoff, still open:
  - The user may want a **Yearly** schedule. Ask first.
  - Split path, Merge, the Node view sidebars and the dark theme haven't been reviewed in depth.
  - 13 audit items weren't re-checked in the dev build.

## Decisions made

- The cron expression is a blank in the sentence, not a card. The user asked for this.
- The cron popup has no per-part boxes, only one help line. The user asked for this.
- "No detach" only hides the cards and keeps the sample pieces in the doc, so switching back shows them again.
- "Search can't find the step names" was fixed by filtering, not by ranking: short words must match the start of a word. Matches are not ranked "whole words first".

## Gotchas & notes

- Patch scripts run through bash can lose `\s` in regexes. Check after patching, or use the Edit tool.
- Standalone `linear/index.html?embed=1` shows a "Maybe later" modal. Playwright scripts must close it first.
- In the cron popup, a Playwright `keyboard.type` after clicking the blank didn't reach the field. Use `fill()`.
- Keep the internal demo server address out of the repo and the artifacts.
