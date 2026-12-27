# Three ways to work with your agents

**Second round** · [Three hybrids combining guided debugging and design review](dual-review.md). You contribute a solution and review every proposal independently alongside a dedicated reviewer.

**Start with [guided debugging](01-guided-debugging.md).** It gives you practice tracing unfamiliar code and writing your own fixes with the four roles you already have. Use [design review](02-design-review.md) when the hard part is choosing a solution. Try [shared implementation](03-shared-implementation.md) once you can specify exactly what another developer could safely take over.

These are three alternative workflows. You can use one for a task without running the other two. Each draft includes a Mermaid flowchart, a practice case and a prompt.

| Question | Guided debugging | Design review | Shared implementation |
| --- | --- | --- | --- |
| What do you practice? | Predicting behavior and finding a cause | Weighing competing designs | Defining interfaces and integrating code |
| How do agents collaborate? | One step at a time, with pauses for you | Parallel analysis, then a challenge to your choice | Separate work areas, then independent review |
| What stays yours? | Diagnosis, regression test and fix | Constraints, initial proposal, final choice and rationale | Acceptance test, core logic, integration and acceptance |
| What can agents edit? | Nothing | Nothing | Only explicitly assigned supporting files |
| What changes in your setup? | The main agent delays hints | A new design brief for the Architect on new features, plus a challenger role | A new implementer role with a limited scope |
| What does it cost? | More of your time per bug | More model usage and time evaluating disagreements | More coordination and risk of integration mistakes |
| When should you skip it? | A familiar mechanical fix | Only one viable option exists | The work cannot be split cleanly |

## One problem, three ways to learn

Imagine a checkout request times out after the server saves an order. Retrying creates a second order. This is a hypothetical local exercise, not a finding about your code.

* **Guided debugging** ends when you can reproduce the duplicate, fix it and explain why the test catches it.
* **Design review** ends with your written decision on where to prevent a duplicate and how to handle a legitimate second order.
* **Shared implementation** ends with an integrated local change that you can explain, including the part the agent wrote.

## Shared boundaries

The main agent coordinates and passes the relevant evidence between specialists. It distinguishes observed results from assumptions and records missing checks. A human checkpoint asks for a prediction, choice or demonstration. Routine work such as locating files and grouping results can proceed without a pause.

These are proposals. They leave [the existing workflow](../../AGENTS.md) intact. The Issue Reporter stays out of all three. Only a separate, explicit `review-github` request on a confirmed target activates automatic issue publication. That workflow still ends after documentation. None of these drafts authorizes publishing, pushing, merging or deployment.

The three designs adapt [ChiefGyk3D’s public architecture](../chiefgyk3d-flowchart.md). The trade-offs are estimates. To compare them in practice, record your time, any rework and whether you can reproduce the key reasoning without the transcript the following day.
