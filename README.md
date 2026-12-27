# Agentic Architecture

Architecture 4.2 is a Codex workflow for solo developers who want help working through software problems while building their own engineering judgment. The developer makes the diagnosis and design decision, writes the code and tests, and verifies the result. Specialized agents trace execution, check evidence, propose alternatives and assess designs.

## How it works

1. **Investigate.** The Explorer traces the code to a key decision. You predict what happens and propose a check before seeing the complete trace. Bring in the Quality Engineer when a finding needs stronger evidence.
2. **Propose.** Write your own solution first. The Solution Architect develops viable alternatives from the same requirements and evidence. The coordinator presents every option without a ranking.
3. **Evaluate.** You and a separate Solution Reviewer assess every option, including yours, using the same criteria. The coordinator compares the two assessments after both are complete.
4. **Decide and build.** You choose, revise, combine, test or defer. When you proceed, you write the regression test and fix, then verify the original scenario and an edge case.
5. **Record what happened.** The coordinator drafts a decision note and a verification note. Use one GitHub issue or a local record to track the problem, choice, test results and commit. You decide when the issue is complete.

## Agent roles

| Role | Responsibility |
| --- | --- |
| Main Codex agent | Coordinates the work, preserves independent assessments and pauses for your decisions |
| [Explorer](agents/explorer.toml) | Traces code and reveals the evidence in stages |
| [Quality Engineer](agents/quality-engineer.toml) | Investigates defects and distinguishes observed results from hypotheses |
| [Solution Architect](agents/solution-architect.toml) | Develops viable design alternatives |
| [Solution Reviewer](agents/solution-reviewer.toml) | Evaluates every proposal against the same requirements |
| [Issue Reporter](agents/issue-reporter.toml) | Deduplicates and publishes eligible findings through the explicit `review-github` workflow |

Guided work stays private by default. An explicit `review-github` request on a confirmed repository runs a separate workflow for publishing findings. It ends with issue documentation.

## Try it in Codex

Open this repository as a Codex workspace. The workflow lives in [AGENTS.md](AGENTS.md). The `.codex/agents` link points to the role files in [agents/](agents/).

> Walk me through a bug or feature using Architecture 4.2. Show me the relevant execution path and pause for my prediction. Let me propose a solution and assess every option before revealing the Solution Reviewer’s assessment.

To use the workflow in another project, merge the relevant instructions into its `AGENTS.md` and put the role files in its `.codex/agents/` directory.

## Design notes

- [Solo workflow and flowcharts](research/architectures/04-independent-review.md)
- [Independent assessment worksheet](research/architectures/dual-review.md)
- [GitHub issue and verification templates](research/architectures/04-github-templates.md)
- [Comparison with ChiefGyk3D’s architecture](research/chiefgyk3d-comparison.md)

The role separation and issue tracking draw on [ChiefGyk3D’s agent roles](https://github.com/ChiefGyk3D/department-of-internal-arguments) and [SAFO playbook](https://github.com/ChiefGyk3D/scrum-around-and-find-out).
