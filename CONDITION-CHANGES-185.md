# Condition operators: changes to match the 185 server

User request 2026-12-10. Source of truth: `workflow-ifelse-fields-operators-by-module.md` (the 185 server's qualification supported-data API, May 2026). Built into `linear/index.html` as `OPS185` / `ADD185` (generated) — each field carries its own operator list in our words.

Single-select lists were not touched. Comparison + playground: the "Condition fields: ours vs the 185 server" claude.ai artifact.

## Operator words (185 → ours)

| Data type | 185 | Ours |
|---|---|---|
| List | In / Not In | is / is not (several picks join with " / ") |
| List | Equal / Not Equal (one-choice lists) | is / is not (exactly one value) |
| List | Is Null / Is Not Null | is blank / is not blank |
| Text | Equal / Equal (ignore case) / In | is |
| Text | Not Equal / Not In | is not |
| Text | Contains · Starts With · Ends With | contains · starts with · ends with |
| Text, Number, Date | Is Blank / Is Not Blank | is blank / is not blank |
| Number, Duration | Equal / Not Equal | is / is not |
| Number, Duration | Greater Than / Less Than | is greater than / is less than |
| Number, Duration | Between | is between [a] and [b] |
| Date | Equal | is on |
| Date | Greater Than / Less Than | is later than / is earlier than |
| Date | Before / After | is before / is after |
| Date | Between | is between [date] and [date] |
| Date | Within Next / Last | is within the next / last [7] [days] |
| Date | Exactly Next / Last | is exactly [7] [days] from now / ago |
| Date | Between Next / Last | is between [2] and [7] [days] from now / ago |
| Yes / No | Equal | is equal to (Yes / No); "is not" removed |
| Attachment | Is Empty / Is Not Empty | an attachment is missing / present |
| Flag (Overdue) | no operator | IF overdue (no operator, no value) |
| Multi-value | Any Member or All Members Exist | includes any of (values join with " / ") |
| Multi-value | All Members Exist | includes all of (values join with ", ") |
| Multi-value | Not Any Members Exist | includes none of (" / ") |
| Multi-value | No Members Exist / Is Empty · Is Not Empty | is empty · is not empty |

## List: 49 fields added, 6 changed

### Changed

| Module | Field (ours) | Removed | Added |
|---|---|---|---|
| Request | requester | — | — (value kind changed to the 185 list) |
| Request | support level | — | is blank, is not blank |
| Request | resolution escalation level | — | is blank, is not blank |
| Request | response escalation level | — | is blank, is not blank |
| Hardware Asset | manufacturer | contains, does not contain, must contain, starts with, ends with | — (value kind changed to the 185 list) |
| CMDB | manufacturer | contains, does not contain, must contain, starts with, ends with | — (value kind changed to the 185 list) |

### Added

| Module | Field (185) | Our field | Operators |
|---|---|---|---|
| Request | Sentiment | sentiment | is · is not |
| Problem | Business Service | business_service | is · is not |
| Problem | Requester | requester | is · is not |
| Problem | Template | template | is · is not |
| Problem | Created By | created_by | is · is not |
| Problem | Requester Department | requester_dept | is · is not |
| Problem | Requester Location | requester_location | is · is not |
| Problem | Requester Manager | requester_manager | is · is not |
| Problem | Approval Status | approval | is · is not |
| Problem | Resolution Escalation Level | resolution_escalation | is · is not · is blank · is not blank |
| Change | Change Reviewer | change_reviewer | is · is not |
| Change | Requester | requester | is · is not |
| Change | Template | template | is · is not |
| Change | Created By | created_by | is · is not |
| Change | Requester Department | requester_dept | is · is not |
| Change | Requester Location | requester_location | is · is not |
| Change | Requester Manager | requester_manager | is · is not |
| Change | Approval Status | approval | is · is not |
| Change | Resolution Escalation Level | resolution_escalation | is · is not · is blank · is not blank |
| Release | Release Engineer | release_engineer | is · is not |
| Release | Release Manager | release_manager | is · is not |
| Release | Release Reviewer | release_reviewer | is · is not |
| Release | QA Manager | qa_manager | is · is not |
| Release | Requester | requester | is · is not |
| Release | Template | template | is · is not |
| Release | Created By | created_by | is · is not |
| Release | Requester Department | requester_dept | is · is not |
| Release | Requester Location | requester_location | is · is not |
| Release | Requester Manager | requester_manager | is · is not |
| Release | Approval Status | approval | is · is not |
| Release | Resolution Escalation Level | resolution_escalation | is · is not · is blank · is not blank |
| Task | Task Type | task_type | is · is not |
| Task | Task Stage | task_stage | is · is not |
| Task | Task Created By | created_by | is · is not |
| Task | Parent Module | parent_module | is · is blank |
| Asset Movement | Requester ID | requester | is · is not |
| Asset Movement | Vendor | vendor | is · is not |
| Asset Movement | From Department | from_dept | is · is not |
| Asset Movement | To Department | to_dept | is · is not |
| Asset Movement | Created By | created_by | is · is not |
| Asset Movement | Movement Type | movement_type | is · is not |
| Asset Movement | Asset Type | mv_asset_type | is · is not |
| Asset Movement | Returnable/Transfer Type | return_type | is · is not |
| User | Availability Status | availability | is · is not |
| User | Manager | manager | is · is not |
| User | Time Zone | time_zone | is · is not |
| User | Scope | scope | is · is not |
| User | Asset Scope | asset_scope | is · is not |
| User | User Type | user_type | is |

## Text: 11 fields added, 21 changed

### Changed

| Module | Field (ours) | Removed | Added |
|---|---|---|---|
| Request | subject | does not contain, must contain | is blank, is not blank |
| Request | requester's email | does not contain, must contain | is blank, is not blank |
| Request | description | does not contain, must contain, is, is not, starts with, ends with | is blank, is not blank |
| Task | subject | does not contain, must contain | is blank, is not blank |
| Hardware Asset | name | does not contain, must contain | is blank, is not blank |
| Hardware Asset | MAC address | does not contain, must contain | is blank, is not blank |
| Hardware Asset | serial number | does not contain, must contain | is blank, is not blank |
| Hardware Asset | description | does not contain, must contain, is, is not, starts with, ends with | is blank, is not blank |
| Hardware Asset | IP address | contains, does not contain, must contain, starts with, ends with | is blank, is not blank |
| Hardware Asset | host name | does not contain, must contain, starts with, ends with | is blank, is not blank |
| Software Asset | name | does not contain, must contain | is blank, is not blank |
| Software Asset | description | does not contain, must contain, is, is not, starts with, ends with | is blank, is not blank |
| Non-IT Asset | name | does not contain, must contain | is blank, is not blank |
| Non-IT Asset | description | does not contain, must contain, is, is not, starts with, ends with | is blank, is not blank |
| CMDB | MAC address | does not contain, must contain | is blank, is not blank |
| CMDB | name | does not contain, must contain | is blank, is not blank |
| CMDB | serial number | does not contain, must contain | is blank, is not blank |
| CMDB | description | does not contain, must contain, is, is not, starts with, ends with | is blank, is not blank |
| CMDB | IP address | contains, does not contain, must contain, starts with, ends with | is blank, is not blank |
| CMDB | host name | does not contain, must contain, starts with, ends with | is blank, is not blank |
| User | email | does not contain, must contain | is blank, is not blank |

### Added

| Module | Field (185) | Our field | Operators |
|---|---|---|---|
| Problem | Subject | subject | is · is not · contains · starts with · ends with · is blank · is not blank |
| Problem | Requester Email | requester_email | is · is not · contains · starts with · ends with · is blank · is not blank |
| Problem | Description | description | contains · is blank · is not blank |
| Change | Subject | subject | is · is not · contains · starts with · ends with · is blank · is not blank |
| Change | Requester Email | requester_email | is · is not · contains · starts with · ends with · is blank · is not blank |
| Change | Description | description | contains · is blank · is not blank |
| Release | Subject | subject | is · is not · contains · starts with · ends with · is blank · is not blank |
| Release | Requester Email | requester_email | is · is not · contains · starts with · ends with · is blank · is not blank |
| Release | Description | description | contains · is blank · is not blank |
| Task | Description | description | contains · is blank · is not blank |
| User | Blocked Reason | blocked_reason | is · is not · contains · starts with · ends with |

## Number: 9 fields added, 4 changed

### Changed

| Module | Field (ours) | Removed | Added |
|---|---|---|---|
| Request | number of tasks | is not, is at least, is at most | — |
| Request | number of requester interactions | is not, is at least, is at most | — |
| Request | number of interactions | is not, is at least, is at most | — |
| Request | reopen count | is at least, is at most | — |

### Added

| Module | Field (185) | Our field | Operators |
|---|---|---|---|
| Request | Id | request_id | is |
| Request | Request Related To | related_request | is |
| Request | Request Merged To | merged_into | is |
| Problem | Reopen Count | reopen | is · is not · is greater than · is less than |
| Problem | Id | problem_id | is |
| Change | Reopen Count | reopen | is · is not · is greater than · is less than |
| Change | Id | change_id | is |
| Release | Reopen Count | reopen | is · is not · is greater than · is less than |
| Release | Id | release_id | is |

## Duration: 21 fields added, 23 changed

### Changed

| Module | Field (ours) | Removed | Added |
|---|---|---|---|
| Request | hours since the requester replied | is, is not, is at least, is at most | — |
| Request | hours since resolved | is, is not, is at least, is at most | — |
| Request | hours since opened | is, is not, is at least, is at most | — |
| Request | hours since closed | is, is not, is at least, is at most | — |
| Request | hours since the last interaction | is, is not, is at least, is at most | — |
| Request | hours the first response is overdue | is, is not, is at least, is at most | — |
| Request | hours until due | is, is not, is at least, is at most | — |
| Request | hours since overdue | is, is not, is at least, is at most | — |
| Request | hours since the first response went overdue | is, is not, is at least, is at most | — |
| Request | hours elapsed | is, is not, is at least, is at most | — |
| Request | hours to first response | is, is not, is at least, is at most | — |
| Request | hours until the first response is due | is, is not, is at least, is at most | — |
| Request | hours feedback has been pending | is, is not, is at least, is at most | — |
| Request | hours since created | is, is not, is at least, is at most | — |
| Request | hours approval has been pending | is, is not, is at least, is at most | — |
| Request | hours to resolve | is, is not, is at least, is at most | is between |
| Request | hours to close | is, is not, is at least, is at most | is between |
| Request | hours open | is, is not, is at least, is at most | is between |
| Hardware Asset | hours approval has been pending | is, is not, is at least, is at most | — |
| Software Asset | days of active support left | is, is not, is at least, is at most | is blank, is not blank |
| Software Asset | days of extended support left | is, is not, is at least, is at most | is blank, is not blank |
| Non-IT Asset | hours approval has been pending | is, is not, is at least, is at most | — |
| CMDB | hours approval has been pending | is, is not, is at least, is at most | — |

### Added

| Module | Field (185) | Our field | Operators |
|---|---|---|---|
| Problem | Since Status is Resolved | hrs_since_resolved | is greater than · is less than |
| Problem | Since Status is Open | hrs_since_opened | is greater than · is less than |
| Problem | Since Status is Closed | hrs_since_closed | is greater than · is less than |
| Problem | Since Ticket is Overdue | hrs_since_overdue | is greater than · is less than |
| Problem | Since Problem is Created | hrs_since_created | is greater than · is less than |
| Problem | Since Approval Status is Pending | hrs_approval_pending | is greater than · is less than |
| Problem | Resolution Time | hrs_to_resolve | is greater than · is less than · is between |
| Problem | Closed Time Duration | hrs_to_close | is greater than · is less than · is between |
| Problem | Problem Age | age | is greater than · is less than · is between |
| Change | Since Status is Closed | hrs_since_closed | is greater than · is less than |
| Change | Since Ticket is Overdue | hrs_since_overdue | is greater than · is less than |
| Change | Since Change is Created | hrs_since_created | is greater than · is less than |
| Change | Since Approval Status is Pending | hrs_approval_pending | is greater than · is less than |
| Change | Resolution Time | hrs_to_resolve | is greater than · is less than · is between |
| Change | Change Age | age | is greater than · is less than · is between |
| Release | Since Status is Closed | hrs_since_closed | is greater than · is less than |
| Release | Since Ticket is Overdue | hrs_since_overdue | is greater than · is less than |
| Release | Since Approval Status is Pending | hrs_approval_pending | is greater than · is less than |
| Release | Resolution Time | hrs_to_resolve | is greater than · is less than · is between |
| Task | Task Due Status In | hrs_until_due | is greater than · is less than |
| User | Since User inactive | hrs_inactive | is greater than · is less than · is between |

## Date: 14 fields added, 28 changed

### Changed

| Module | Field (ours) | Removed | Added |
|---|---|---|---|
| Request | created date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Request | resolved date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Request | closed date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Request | created date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Change | start date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Change | end date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Release | start date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Release | end date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Hardware Asset | warranty expiry date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Hardware Asset | last agent sync date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Hardware Asset | created date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Hardware Asset | last geo location sync | — | is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Hardware Asset | last barcode / QR scan date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is blank, is not blank |
| Hardware Asset | last warranty sync date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Software Asset | release date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Software Asset | end of active support date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Software Asset | end of life date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Software Asset | end of extended support date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Software Asset | long term support date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Software Asset | created date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Software Asset | last barcode / QR scan date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is blank, is not blank |
| Non-IT Asset | created date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Non-IT Asset | last barcode / QR scan date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is blank, is not blank |
| CMDB | warranty expiry date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| CMDB | last agent sync date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| CMDB | created date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| CMDB | last warranty sync date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |
| Asset Movement | movement date | — | is later than, is earlier than, is between, is exactly … from now, is exactly … ago, is between … from now, is between … ago, is blank, is not blank |

### Added

| Module | Field (185) | Our field | Operators |
|---|---|---|---|
| Problem | Created Date | created_date | is on · is later than · is earlier than · is between · is before · is after · is exactly … from now · is exactly … ago · is within the next · is within the last · is between … from now · is between … ago · is blank · is not blank |
| Problem | Resolved Date | resolved_date | is on · is later than · is earlier than · is between · is before · is after · is exactly … from now · is exactly … ago · is within the next · is within the last · is between … from now · is between … ago · is blank · is not blank |
| Problem | Closed Date | closed_date | is on · is later than · is earlier than · is between · is before · is after · is exactly … from now · is exactly … ago · is within the next · is within the last · is between … from now · is between … ago · is blank · is not blank |
| Change | Created Date | created_date | is on · is later than · is earlier than · is between · is before · is after · is exactly … from now · is exactly … ago · is within the next · is within the last · is between … from now · is between … ago · is blank · is not blank |
| Change | Closed Date | closed_date | is on · is later than · is earlier than · is between · is before · is after · is exactly … from now · is exactly … ago · is within the next · is within the last · is between … from now · is between … ago · is blank · is not blank |
| Change | Rollout Start Date | rollout_start | is on · is later than · is earlier than · is between · is before · is after · is exactly … from now · is exactly … ago · is within the next · is within the last · is between … from now · is between … ago · is blank · is not blank |
| Change | Rollout End Date | rollout_end | is on · is later than · is earlier than · is between · is before · is after · is exactly … from now · is exactly … ago · is within the next · is within the last · is between … from now · is between … ago · is blank · is not blank |
| Release | Created Date | created_date | is on · is later than · is earlier than · is between · is before · is after · is exactly … from now · is exactly … ago · is within the next · is within the last · is between … from now · is between … ago · is blank · is not blank |
| Release | Closed Date | closed_date | is on · is later than · is earlier than · is between · is before · is after · is exactly … from now · is exactly … ago · is within the next · is within the last · is between … from now · is between … ago · is blank · is not blank |
| Release | Rollout Start Date | rollout_start | is on · is later than · is earlier than · is between · is before · is after · is exactly … from now · is exactly … ago · is within the next · is within the last · is between … from now · is between … ago · is blank · is not blank |
| Release | Rollout End Date | rollout_end | is on · is later than · is earlier than · is between · is before · is after · is exactly … from now · is exactly … ago · is within the next · is within the last · is between … from now · is between … ago · is blank · is not blank |
| Task | Task Start Date | task_start | is on · is later than · is earlier than · is between · is before · is after · is exactly … from now · is exactly … ago · is within the next · is within the last · is between … from now · is between … ago · is blank · is not blank |
| Task | Task End Date | task_end | is on · is later than · is earlier than · is between · is before · is after · is exactly … from now · is exactly … ago · is within the next · is within the last · is between … from now · is between … ago · is blank · is not blank |
| Asset Movement | Expected Return Date | expected_return | is on · is later than · is earlier than · is between · is before · is after · is exactly … from now · is exactly … ago · is within the next · is within the last · is between … from now · is between … ago · is blank · is not blank |

## Yes / No & flags: 15 fields added, 15 changed

### Changed

| Module | Field (ours) | Removed | Added |
|---|---|---|---|
| Request | spam | is, is not | is equal to |
| Request | VIP request | is, is not | is equal to |
| Request | first response status | is, is not | is equal to |
| Request | resolution status | is, is not | is equal to |
| Request | first time contact resolution | is, is not | is equal to |
| Request | feedback received | is, is not | is equal to |
| Request | OLA violated | is, is not | is equal to |
| Request | an attachment | is not | — |
| Request | overdue | is, is not | — |
| Problem | known error | is, is not | is equal to |
| Hardware Asset | geo location tracking | is, is not | is equal to |
| Hardware Asset | an attachment | is not | — |
| Software Asset | an attachment | is not | — |
| Non-IT Asset | an attachment | is not | — |
| CMDB | an attachment | is not | — |

### Added

| Module | Field (185) | Our field | Operators |
|---|---|---|---|
| Request | Summary Generated | summary_generated | is equal to |
| Problem | Resolution Status | resolution_status | is equal to |
| Problem | Attachment | attachment | is |
| Problem | Overdue | overdue |  |
| Change | Resolution Status | resolution_status | is equal to |
| Change | Attachment | attachment | is |
| Change | Overdue | overdue |  |
| Release | Resolution Status | resolution_status | is equal to |
| Release | Attachment | attachment | is |
| Release | Overdue | overdue |  |
| Task | Attachment | attachment | is |
| Asset Movement | Attachment | attachment | is |
| User | Guest User | guest_user | is equal to |
| User | Verified User | verified_user | is equal to |
| User | Blocked | blocked | is equal to |

## Multi-value: 2 fields added, 13 changed

### Changed

| Module | Field (ours) | Removed | Added |
|---|---|---|---|
| Request | tags | contains, contains all of, contains none of | includes any of, includes all of |
| Problem | tags | contains, contains all of, contains none of | includes any of, includes all of |
| Change | tags | contains, contains all of, contains none of | includes any of, includes all of |
| Release | business services | is, is not | includes any of, includes all of |
| Release | tags | contains, contains all of, contains none of | includes any of, includes all of |
| Hardware Asset | used by | contains, contains all of, contains none of, is not empty | includes any of, includes all of, includes none of |
| Hardware Asset | tags | contains, contains all of, contains none of | includes any of, includes all of |
| Software Asset | tags | contains, contains all of, contains none of | includes any of, includes all of |
| Non-IT Asset | used by | contains, contains all of, contains none of, is not empty | includes any of, includes all of, includes none of |
| Non-IT Asset | tags | contains, contains all of, contains none of | includes any of, includes all of |
| CMDB | used by | contains, contains all of, contains none of, is not empty | includes any of, includes all of, includes none of |
| CMDB | tags | contains, contains all of, contains none of | includes any of, includes all of |
| User | roles | is, is not | includes any of, includes all of |

### Added

| Module | Field (185) | Our field | Operators |
|---|---|---|---|
| User | Custom Scope | custom_scope | includes any of · includes all of · includes none of |
| User | Asset Custom Scope | asset_custom_scope | includes any of · includes all of · includes none of |

## Flags

- Overdue (Request, Problem, Change, Release): 185 gives it no operator, so ours is a flag too — the sentence is just "IF overdue", with no operator or value blank (flag: true in the code).
