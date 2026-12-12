# Handoff — 2026-12-12 14:12

## Read first

In `CLAUDE.md`, under "Linear view", read these two bullets. They describe everything built this session:
- "Final wording, round 2"
- "Record sources are numbered (Option A)"

## What we worked on this session

1. Applied the final condition wording to the Linear view builder. The wording was agreed by the user, Viram, Keya and the UX team.
2. Built Option A for naming record sources, from the "Which Request? Naming record sources" artifact.
3. Kept the comparison artifact in step with both:
   - "Condition fields: ours vs the 185 server" (public): https://claude.ai/artifact/Fudyrk4jTGoyq1bftCYrAZ
   - "Which Request? Naming record sources" (public, Option A marked final): https://claude.ai/artifact/WcWCPUXe86dB2NzFhrz3dJ

## Completed

- **Condition wording in the builder** (`FINAL_WORDS` + `applyFinal`, just before `conditionFieldsFor` in `linear/index.html`):
  - Durations put the unit in the value: "status has been Open for more than 4 hours", "incident took between 2 and 24 hours to resolve".
  - Dates read "is between next 4 to 5 days", "is between last …", "is exactly 7 days ahead / back".
  - Plural fields use "are": "watchers are empty".
  - Tags: includes any of / includes all of / are empty / are present.
  - Used by: includes / excludes.
  - Every Yes / No field reads "incident's spam is equal to Yes".
  - Multi-select dropdown values are joined with " / ".
  - The "is blank" wording can change for a field: "active support end date is blank".
- **Builder matches the artifact.** All 429 fields in 13 modules were compared at runtime: label, operators, unit, tail, slash, blank wording and flag. 0 differences, no console errors.
- **Option A, record sources:**
  - Gets are tagged GET 1, GET 2 on the canvas.
  - The "Which record?" popup reads "1. Incident (trigger)", "2. Incident (Get 1)", "4. Incident (Create)", with the helper line on top: "Pick the step this record comes from. Its number shows next to the record in the sentence."
  - The filled blank reads "the Service Request[3]" with a superscript number.
  - Hovering it shows "[3] Service Request · Get 2" plus the helper line.
  - With only one source there is no number.
- **Sentence check tab in the artifact:**
  - The user approved 4 sentences: tags includes any of / all of, "request's VIP request is equal to Yes", and "IF overdue".
  - 40 odd sentences remain.

## In progress

Nothing mid-flight.

## Next steps

- Ask the user whether "user's guest user" and "user's verified user" are fine, like VIP request. They are still in the odd list.
- Get better wording for the sentences still flagged odd:
  - "escalation level is not No escalation" (a double negative);
  - "… status is equal to Within SLA";
  - "due by";
  - "last geo location sync".
- Not clicked through yet:
  - the record blanks in Wait and Loop;
  - Get records with the new operators.
- The demo flow (`EMBED_DEMO_DOC`) has no Get steps, so the record numbers can't be seen there. Ask whether to add a Get to the demo.

## Decisions made

- The Yes / No operator is "is equal to". The user wrote "is equals to"; the grammatical form was used.
- Plural fields keep "includes", the same as tags.
- Used by "excludes all of" takes values. On the 185 server, "No Members Exist" took none.
- Record numbering only appears with 2 or more sources, so simple flows read as before.
- Every Get is always numbered by flow order, even with only one Get, so the canvas tag and the source list agree.

## Gotchas & notes

- Pipeline for the condition artifact (scratchpad, not in the repo):
  1. `cmp/finalize.js` generates `site/data.json` and `final_block.js`, which becomes `FINAL_WORDS` in the builder.
  2. Copy `site/` to `.audit-r7/cmp-site/`.
  3. Republish with `shared_live:"public"` plus the artifact's title.
- In the artifact's JUDGE / NOTE strings, a straight apostrophe inside a single-quoted string breaks the whole page. Use a typographic ’.
- The field menu lists the two "took" fields as "incident took … to resolve" and "… to close" so they can be told apart (`flowMenu`).
- Keep the internal demo server address out of the repo and the artifacts.
