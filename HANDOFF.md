# Handoff — 2026-12-10 22:55

## Read first

In `CLAUDE.md`, under "Linear view", read the condition bullets: "Condition values in the sentence", "Value separator", and "Operators = the 185 server, per field". This session rebuilt every IF / Else condition field's operators to match the 185 server.

The per-field record is in `CONDITION-CHANGES-185.md`.

## What we worked on this session

Made every condition field in the Linear view match the 185 server's qualification export (`workflow-ifelse-fields-operators-by-module.md`, the user's file: 11 modules, 371 fields): operators, the words they read as, and the kind of value each takes. Built and kept up to date the "Condition fields: ours vs the 185 server" artifact (public): https://claude.ai/artifact/Fudyrk4jTGoyq1bftCYrAZ

## Completed

- **All 371 source fields now match: 0 different, 0 missing.** 226 were resolved today. 53 of our fields are not in the file ("only in ours").
- **Per-field operators.** `OPS185` / `ADD185`, generated, sit just above `conditionFieldsFor` in `linear/index.html`. `opsFor` reads `f.ops` first.
- **Operator words**:

  | Type | 185 operator | Ours now |
  |---|---|---|
  | List | In / Not In | is / is not |
  | List | Is Null | is blank |
  | Number / duration | Equal, Greater Than, Less Than | is, is greater than, is less than |
  | Date | Greater Than / Less Than | is later than / is earlier than (Before / After are kept separate) |
  | Date | Exactly Next / Last, Between Next / Last | is exactly [7] [days] from now / ago; is between [2] and [7] [days] from now / ago |
  | Multi-value | Any / All / None Member Exist | includes any of / all of / none of |
  | Yes / No | Equal | is (no "is not") |

- **Value shapes follow the operator** (`valKind`, `opClass`, `DATE_TAIL`, `opPatchClause`):
  - A range op gets a second blank (`value2`, filled by `pickClauseValue2` / `pickPathValue2`).
  - "is blank" has no value blank.
  - Separators: "any" / "none" ops join values with " / "; "all" ops join with ", ".
- **Flags.** Overdue is a flag (`flag:true`): "IF overdue", with no operator and no value.
- **List fields**:
  - 49 list fields added: Problem / Change / Release requester, template, approval…; Task type / stage; Asset Movement; User scope / time zone… Their values are sample data.
  - "requester" (Request) is now a people list.
  - manufacturer (Hardware / CMDB) is now a pick list.
- **Bugs fixed:**
  - `openClauseValue`'s `const op` had been swallowed by a comment.
  - "Asset Movement" was routed to `ASSET_COND`.
- **Artifact tabs:**
  - **Compare with 185.**
  - **Operator changes:** by data type, 185 operator → our words, and a field-by-field table of removed / added / now.
  - **Playground:** every field per module, grouped by the 185 data type, with a "Show each field's operators" toggle.
- **Tested with Playwright, no console errors:**
  - date ranges, relative dates and "is blank";
  - "hours to resolve is between 4 and 24";
  - "tags includes all of vip, major";
  - the overdue flag;
  - "requester is Priya Nair / Sara Khan";
  - "support level is blank";
  - sentiment;
  - every operator of every Problem field in the playground (148 combinations).

## In progress

Nothing is half-done.

## Next steps

- Not clicked in the builder yet:
  - IP address multi-value entry (`f.many`);
  - manufacturer and the new Task / User / Asset Movement lists;
  - the Get records / Wait / Loop pickers with the new operators.
- List values are placeholders. The 185 file has operators but no values, so ask the user for real value lists if needed.
- The 53 "only in ours" fields: ask the user whether to keep or drop them.

## Decisions made

- Dates keep all 14 operators, with "is later / earlier than" kept apart from "is before / after". This was the user's choice.
- Multi-value words are "includes any of / all of / none of". The user picked the recommended option.
- "requester" became a people list. VIP request (Yes / No) already covers the old "requester is a VIP".
- Request's "Created Date" and "Created Time" are one field in ours, "created date".

## Gotchas & notes

- The scratchpad generators (`gen185.js`, `compare2.js`, `mklog.js`) are not in the repo. `OPS185` / `ADD185` were pasted into `linear/index.html` from `block185.js`.
- To republish the artifact, pass `shared_live:"public"` and `artifact_title:"Condition fields: ours vs the 185 server"`.
- Bash `node -e` loses `\s` and `\'` in regexes and strings. Use the Edit tool or a script file instead.
- Standalone `linear/index.html?embed=1` shows a "Maybe later" modal. Close it first in Playwright.
- Keep the internal demo server address out of the repo and the artifacts.
