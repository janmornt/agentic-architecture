# Implementation plan · From request to merge

The two teams exchange one of two reports. You choose when to take up a report. [AGENTS.md](AGENTS.md) gives the coordinator the instructions for each handoff. [README.md](README.md) lists the nine roles and sample requests.

## 1. Prepare a report

Follow [From request to report](docs/source/github-team.png). Select the path that matches your request.

### Suspected bug

| Step | Responsible | What advances the case |
| --- | --- | --- |
| Describe | You | Actual behaviour, expected behaviour and steps to reproduce. |
| Validate | GitHub QA Engineer | Recorded reproduction and comparison. An invalid report returns to you. Blocked checks stay visible. |
| Explain | GitHub Analyst | Supported cause, affected location and a common evidence brief for both authors. |
| Propose | You and GitHub Solution Architect | You attempt a user-facing solution first. The Architect receives the same evidence without your answer and proposes a technical solution independently. |
| Validate both | GitHub QA Engineer | Does the technical proposal address the cause? Does your proposal resolve the problem you reported? Return a failed proposal to its own author. |
| Report | Coordinator | When both current proposals pass, assemble the [issue report](docs/templates/issue-report.md) with the problem, location, root cause and two approved proposals. |

For example, if the technical proposal leaves the cause unresolved while your proposal meets the user need, the Architect revises its proposal. The valid human proposal stands while the evidence is unchanged. The report remains incomplete until the Architect's revision passes too.

### Feature or plan

You supply the change, expected behaviour, intended users and priority. The GitHub QA Engineer checks missing details and suggests a clarification for each gap. It identifies affected code and dependencies, edge cases, possible regressions, effort and reasons. The [implementation report](docs/templates/implementation-report.md) preserves all seven fields from the diagram. Technical tasks come later, after you choose a solution.

## 2. Review the selected report

Follow [From report to merge](docs/source/software-team.png) and use one [engineering record](docs/templates/engineering-record.md) for the report you choose.

1. The Software Reviewer clarifies the request with you, checks the supplied results with the Quality Engineer and investigates the cause with the Analyst. Each can return a question or new evidence.
2. An implementation request proceeds to design. For a suspected bug, you decide whether the behaviour was intentional. If intentional, record why. You can request a change or end the case with **Keep as designed**. Unintended behaviour proceeds to design.
3. Make your own attempt before requesting a proposed solution. The Software Solution Architect then revises the approach and offers a distinct alternative. Compare the two, decide and give the reason for your choice.
4. The Planner turns that decision into small tasks assigned to you. Each task identifies its dependencies, expected result and how to check it.

## 3. Implement, test and submit

You trace the relevant code, implement each task and test the change. Ask the Planner to clarify unclear tasks. Ask the Software Analyst to recheck a cause that no longer explains what you observe. If stuck, request one hint at a time, beginning with a question and moving toward a narrower explanation.

Submit the revision or diff and your test results. The QA Reviewer verifies the result and checks for regressions. The Reviewer then examines the submitted code, test evidence and new findings.

| Review outcome | Next step |
| --- | --- |
| The current change needs work | You revise and retest. QA Reviewer and Reviewer repeat their checks on the new submission. |
| A distinct problem appears | Draft a [new issue report](docs/templates/new-issue-report.md) for separate investigation and continue the current review. |
| The review is ready for your decision | Explain every change and why it belongs. Decide whether to withhold approval, approve a push or approve a merge for this revision. |

## 4. Check the workflow in a project

- [ ] An invalid bug report returns to its author before root-cause analysis.
- [ ] One failed proposal blocks the final issue report and returns only to its author.
- [ ] A feature yields the seven-field report without entering the bug investigation.
- [ ] You can keep intentional behaviour unchanged without receiving programming tasks.
- [ ] An Architect waits for your attempt and the Planner waits for your justified choice.
- [ ] Only you implement and test. A request for help produces progressively more detail.
- [ ] Evidence review at intake and regression review after programming use different agents.
- [ ] A separate finding gets its own draft. Fix requests return to you for another review cycle.
- [ ] An agent's positive review cannot substitute for your explanation and final decision.
