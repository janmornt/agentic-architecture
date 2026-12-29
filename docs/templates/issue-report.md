# Issue report

GitHub Team · [Report ID or title] · [Revision or environment]

## Problem

- **Human report** — [What happened]
- **Expected behaviour** — [What the human expected]
- **Reproduction steps** — [Starting conditions, inputs and steps]
- **QA Engineer** — [Steps tried, actual result versus expected result, evidence and limitations]
- **Report valid?** — [Yes or no, with reason]

If the report is invalid, return it to the human for clarification. If reproduction is blocked, record the missing evidence and leave validation open.

## Location

[Analyst’s affected file, function or screen and supporting references]

## Root cause

[Analyst’s explanation of why this happens, with evidence and remaining uncertainty]

Give the same findings to both authors. Collect the human’s own attempt before requesting the Architect’s solution. Keep each proposal independent.

## Proposed fixes

### Solution Architect

- **Technical proposal** — [Mechanism and connection to the cause]
- **QA Engineer** — [Does it address the root cause? Evidence, limits and verdict]
- **If returned** — [Gap, Architect’s revision and QA recheck]

### Human

- **User’s perspective** — [Human’s own proposed fix and intended outcome]
- **QA Engineer** — [Does it resolve the reported problem? Evidence, limits and verdict]
- **If returned** — [Gap, human’s revision and QA recheck]

Return a failed proposal to its author. Finalise only when QA approves both current proposals. Proposal approval does not establish that a change has been implemented or tested. The human can then select this report for [engineering review](engineering-record.md).
