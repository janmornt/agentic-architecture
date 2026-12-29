# Two teams for solo software engineering

This Codex package implements [I Designed an Agentic Architecture to Simulate Real-World Software Engineering Workflows](https://janmornt.github.io/blog/i-designed-an-agentic-architecture-to-simulate-real-world-software-engineering-workflows/). It includes the [article and both original diagrams](docs/source/article.md) for offline comparison.

**You are the programmer.** The GitHub Team prepares a report. You choose a report, justify the design, implement and test the changes, and explain them before giving final approval. The Software Engineering Team helps you investigate, plan and review.

## All nine agents

Each name opens its TOML in [`.codex/agents/`](.codex/agents/). Roles shared across the two teams have separate instructions. The same Software Reviewer handles intake and final code review.

| GitHub Team | Responsibility |
| --- | --- |
| [QA Engineer](.codex/agents/github-qa-engineer.toml) | Reproduce a reported issue, validate each proposal separately, or analyse feature requirements. |
| [Analyst](.codex/agents/github-analyst.toml) | Trace the root cause and send the same evidence to both authors. |
| [Solution Architect](.codex/agents/github-solution-architect.toml) | Propose a technical fix independently of your proposed fix. |

| Software Engineering Team | Responsibility |
| --- | --- |
| [Quality Engineer](.codex/agents/software-quality-engineer.toml) | Check the evidence and test results supplied with the selected report. |
| [Reviewer](.codex/agents/software-reviewer.toml) | Clarify the request at intake and inspect your code, tests and new findings after QA review. |
| [Analyst](.codex/agents/software-analyst.toml) | Investigate evidence and recheck the cause when you encounter a contradiction. |
| [Solution Architect](.codex/agents/software-solution-architect.toml) | Offer a revised proposal and an alternative for you to compare. |
| [Planner](.codex/agents/software-planner.toml) | Break your chosen solution into technical tasks, assign them to you and clarify them. |
| [QA Reviewer](.codex/agents/software-qa-reviewer.toml) | Verify the results of your submitted changes and check for regressions. |

## Set up a project

1. Extract the ZIP into a separate folder. Open the folder to see [AGENTS.md](AGENTS.md), the [implementation plan](IMPLEMENTATION_PLAN.md) and the nine agent files inside `.codex/agents/`.
2. To use it in a project, place the nine TOMLs in the project's `.codex/agents/`. Include the `docs/` directory for the forms and source article. Merge the workflow from `AGENTS.md` with any existing project rules. Preserve unrelated instructions and avoid overwriting your project's README.
3. Open a fresh Codex session in the project. Check the available role names against the table above. These roles inherit the session's model and run read-only. The main session coordinates the handoffs. The files do not start background processes, install global agents or publish issues.

## Start a conversation

**Investigate a bug**

> GitHub Team, investigate this issue. I expected [behaviour]. I observed [result]. I can reproduce it by [steps]. After the Analyst shares the evidence, wait for my own solution.

**Prepare a feature report**

> GitHub Team, prepare an implementation report for [feature]. [Users] should be able to [expected behaviour]. My priority is [priority]. Tell me which cases I missed.

**Work on a report**

> Software Engineering Team, I choose [report]. Have the Reviewer check it with the Quality Engineer and Analyst. Stop for my decisions. I’ll write the code and tests.

**Submit your changes**

> I’ve implemented [tasks] at [revision]. Here’s the diff and what I tested [results]. Send it to the QA Reviewer, then the Reviewer. Return any changes to me. Wait for me to explain the changes and approve the next action.

For an unaided practice session, ask the coordinator to pause assistance and leave the problem with you.
