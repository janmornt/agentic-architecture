# Software Engineering Team record

## Report selection and review

Choose an [issue report](issue-report.md) or an [implementation report](implementation-report.md).

- **Human selection** — [Report type, ID and revision]
- **Reviewer** — [What the request means, questions for the human and their answers]
- **Quality Engineer** — [Checked results, supporting evidence, limitations and feedback to Reviewer]
- **Analyst** — [Evidence, root cause where applicable and feedback to Reviewer]
- **Reviewer’s conclusion** — [Clarification still needed, suspected bug or implementation request]

Return unresolved questions to the human, Quality Engineer or Analyst as appropriate. An implementation request goes directly to design.

## Human second check for a suspected bug

- **Was the behaviour intentional?** — [Human’s answer]
- **If intentional** — [Human’s reason and decision to keep or change it]

If the human keeps the behaviour as designed, stop here. If it was unintended or the human requests a change, continue to design.

## Design and decision

- **Human’s own attempt** — [Earlier proposal or new attempt, before requesting solutions]
- **Solution Architect’s revised proposal** — [Mechanism, benefit and trade-off]
- **Solution Architect’s alternative** — [Mechanism, benefit and trade-off]
- **Human’s choice and justification** — [Compare both options and explain the decision]

## Assignment and programming

The Planner breaks the selected solution into small technical tasks. The human programmer implements and tests each change before submitting it for review.

| Task assigned by Planner | Human programmer | Change and relevant code | Human’s tests and observed results |
| --- | --- | --- | --- |
| [Task] | [Name] | [Change] | [Steps and results] |

- **Task clarification** — [Question to Planner and revised task]
- **Cause recheck** — [Question to Analyst, evidence and effect on the work]

## Review after submission

For each submission, record the reviewed revision and both checks in order.

1. **QA Reviewer** — [Revision, result verification, regression checks, failures and untested cases]
2. **Reviewer** — [Code review, test results, findings and requested changes or review outcome]

Return requested changes to the human programmer for implementation and testing. Repeat both checks on the revised submission. Document distinct findings in a [new issue report](new-issue-report.md) for separate investigation.

## Human approval

- **Explanation of every change** — [Human’s own explanation of what changed, why and how it was checked]
- **Human decision** — [Withhold approval, approve push or approve merge, with the reviewed revision and target]

Only the human gives final approval. Record any actual push or merge separately from the decision.
