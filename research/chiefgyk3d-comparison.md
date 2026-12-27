# Where the human makes the call

**ChiefGyk3D and your Codex architecture · 26 December 2026**

The biggest difference is when an issue appears. ChiefGyk3D uses an issue to define work before a developer starts. Your `review-github` workflow creates an issue after agents investigate a problem and compare fixes. That gives you a natural place to learn. Pick one finding and form your own diagnosis before reading the recommendation.

This comparison covers the public playbooks and the five local configuration files. It describes the written workflows. It cannot tell how often either person intervenes in practice.

## Side by side

| Decision | ChiefGyk3D | Your current setup |
| --- | --- | --- |
| Who defines the work? | The maintainer sets direction. The lead links a task to a board card and gives the worker a brief with acceptance checks. [Roles](https://github.com/ChiefGyk3D/scrum-around-and-find-out/blob/8b464b8a263bedec31d530f75cfeff6ef61ed182/docs/roles.md#L3-L11) · [Brief](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/ed2fefa378bf8c10645387ae803a9c050e83310a/templates/lead.md#L19-L28) | You choose the scope and whether to publish. The main agent coordinates the review, groups findings by cause and resolves disputes. [AGENTS.md](../AGENTS.md#L1-L9) |
| How do agents specialize? | A role defines the job. A separate “pack” supplies topic-specific guidance when a task needs it. [Design rationale](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/ed2fefa378bf8c10645387ae803a9c050e83310a/docs/what-and-why.md#L3-L13) | Four TOML files combine the job, method and reporting rules. Three specialists participate in publication. The [Explorer](../agents/explorer.toml#L20-L47) can map actual calls and branches separately. |
| Who writes code? | The implementer writes tests and code. A separate reviewer checks the work. [Role definitions](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/ed2fefa378bf8c10645387ae803a9c050e83310a/docs/roles.md#L5-L11) | Your review ends at documentation. None of these four specialists implements the fix. You can reserve the regression test or the core change for yourself. [Stopping rule](../AGENTS.md#L7) |
| Who challenges the answer? | The reviewer separately assesses requirements and quality. Security-sensitive changes get an additional reviewer tasked with finding a counterexample. [Review loop](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/ed2fefa378bf8c10645387ae803a9c050e83310a/templates/lead.md#L52-L66) | The [Quality Engineer](../agents/quality-engineer.toml#L18-L34) checks the diff and tests. The [Solution Architect](../agents/solution-architect.toml#L10-L24) can reject a finding, request evidence or compare options. It evaluates the diagnosis before a fix exists. |
| What requires human judgment? | The owner controls direction, spending and rule changes. Tools can execute an authorized merge after checking the reviewed commit. [Ownership](https://github.com/ChiefGyk3D/scrum-around-and-find-out/blob/8b464b8a263bedec31d530f75cfeff6ef61ed182/docs/design-principles.md#L35-L39) · [Merge checks](https://github.com/ChiefGyk3D/scrum-around-and-find-out/blob/8b464b8a263bedec31d530f75cfeff6ef61ed182/docs/journey.md#L59-L75) | An explicit `review-github` request authorizes eligible issues without per-issue approval. Ordinary review stays private. No step asks you to select a solution before it is recommended. [Publication rules](../AGENTS.md#L1-L7) |
| What survives the session? | His starter kit checks for a passing human review, unchanged evidence and an accepted human decision. The actor name is self-declared. [Closure code](https://github.com/ChiefGyk3D/Strategic-Herding-of-IT-Tasks/blob/e89bf142b136a7fdabbb96477013688d9326a48e/shit/store_tasks.py#L731-L775) · [Limits](https://github.com/ChiefGyk3D/Strategic-Herding-of-IT-Tasks/blob/e89bf142b136a7fdabbb96477013688d9326a48e/docs/how-it-works.md#L41-L56) | The [issue template](../agents/issue-reporter.toml#L19-L39) captures the evidence, alternatives and architect’s recommendation. Your own reasoning is optional. |

## The first change I would try

Keep the existing four agents. Try a **guided review** on one ordinary, unpublished task. The following is a prompt you can use today. It leaves `review-github` unchanged.

> Help me investigate one finding. No edits or publishing. Ask me what I expect to happen and wait. Show the relevant code up to the deciding branch, then let me predict the result and propose a test. Compare my prediction with the evidence. If there are viable alternatives, show the trade-offs without ranking them. Wait for my choice and reasoning before revealing the architect’s recommendation. Finish by asking what would change my mind.

For a hands-on follow-up, write the smallest regression test yourself. Check whether it fails for the expected reason on the old behavior and passes after the fix. Keep one sentence in your own words about why you chose that fix and what would make you reconsider.

**Why start here?** His [starter pilot](https://github.com/ChiefGyk3D/Strategic-Herding-of-IT-Tasks/blob/e89bf142b136a7fdabbb96477013688d9326a48e/docs/team-testing.md#L11-L21) puts a human-only task before optional AI assistance. His [separate 12-task pilot](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/ed2fefa378bf8c10645387ae803a9c050e83310a/evals/pilot-2026-10.md#L7-L11) measured agent outcomes. It did not measure developer learning. For your next three reviews, check whether you can explain the cause, reproduce the failure and defend your choice the next day without reopening the agent report.

## A decision already in your files

For a verified, high-severity finding, [the workflow](../AGENTS.md#L6) authorizes creating only verification labels. [The reporter](../agents/issue-reporter.toml#L41-L65) also claims permission to create severity labels. Under your current authorization, the reporter can apply `verified` and record **High** in the issue body. A future edit should align the reporter with that rule. Expanding label permissions is a separate decision for you.
