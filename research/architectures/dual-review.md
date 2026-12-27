# Three ways to combine debugging and design review

You have three jobs in every version. **Propose your own solution, review every option and decide what happens after the reviews.** The coordinator keeps those jobs separate so that the first recommendation you see cannot silently become the default.

| Draft | How the two reviews change the next step | Best fit | Main cost |
| --- | --- | --- | --- |
| [4 · Solo development with GitHub Issues](04-independent-review.md) | Compare designs, then record your choice and test results on one issue | Solo development | You must catch implementation mistakes through testing |
| [5 · Experiment-driven review](05-experiment-driven-review.md) | Turn a disputed prediction into a test | Reliability, timing or performance questions | Reproducing the right conditions takes time |
| [6 · Collaborative redesign](06-collaborative-redesign.md) | Combine compatible ideas and review the new design | Features spanning several components | Extra design work and another review |

## The shared workflow

```mermaid
flowchart TD
    A(["You define expected behavior and an edge case"]):::person
    A --> B["Explorer shows the path up to a branch"]
    B --> C(["You predict what happens and propose a check"]):::person
    C --> D["Coordinator collects evidence and uncertainty"]
    D --> E(["You write your solution before seeing alternatives"]):::person
    D --> F["Solution Architect independently develops viable alternatives"]
    E --> G["Coordinator collects all proposals without ranking"]
    F --> G
    G --> H(["You review every proposal including yours"]):::person
    G --> I["Solution Reviewer independently reviews every proposal"]
    H --> J["Coordinator compares the two completed reviews"]
    I --> J
    J --> K["4 · Discuss differences"]
    J --> L["5 · Test a prediction"]
    J --> M["6 · Compose and re-review"]
    K & L & M --> N(["You decide, revise or defer"]):::person
    classDef person fill:#dcfce7,stroke:#15803d,color:#14532d
```

## How to run the two reviews

1. **Establish the facts.** The [Explorer](../../agents/explorer.toml) supplies the full trace to the coordinator, who reveals it in stages. In draft 4 you test the prediction yourself. Drafts 5 and 6 can use the [Quality Engineer](../../agents/quality-engineer.toml) for evidence gathering. An unverified cause stays conditional. If the evidence disproves it, revisit the diagnosis.
2. **Collect proposals independently.** The coordinator gives the [Solution Architect](../../agents/solution-architect.toml) the finding and constraints without your answer. You can submit multiple ideas. Keep each under its own ID, even if another author suggests something similar. Show overlap and preserve meaningful differences. If only one approach is defensible, say so.
3. **Give both reviewers the same material.** Each option gets an ID, mechanism, affected components, assumptions and proposed test. Keep your wording available and flag any uncertain paraphrase. Withhold rankings, author labels and the Architect’s recommendation. You may recognize your own work.
4. **Review separately.** The read-only `solution-reviewer` receives the problem, evidence and all options in a fresh context. It authors no candidate, sees no human verdict and has no authority to select a winner. The coordinator withholds its review until you finish yours. Separate contexts can still share model blind spots.
5. **Compare only when both reviews cover every ID.** Allow “unknown” with the missing evidence. A missing row is unfinished work. Surface disagreements and shared assumptions before discussing preference. A materially changed option gets a new version and both reviewers check it again.

### Worksheet for each reviewer

Use one copy each. Add one row per proposal, including yours. Avoid a total score that hides a broken requirement.

| ID | What works? | What could fail? | Cost or complexity | Evidence or missing test | Keep, revise, reject or unknown |
| --- | --- | --- | --- | --- | --- |
| A | | | | | |
| B | | | | | |
| C | | | | | |

### Worked example for all three drafts

Suppose a checkout times out after the server creates an order. A retry should recover the original order. A deliberate second purchase should still succeed. These are illustrative reviews, not executed test results or your actual views.

| Candidate | Example human review | Example reviewer assessment |
| --- | --- | --- |
| A · Disable the checkout button while waiting | Cheap and easy to explain. Might prevent duplicate clicks. | Useful for clicks. A retry after a lost response bypasses the button. |
| B · Keep completed request IDs in server memory | Small change. Check whether it survives a retry. | A restart or a second server can lose the record. Simultaneous requests may both pass the check. |
| C · Store a unique operation ID with the order and retrieve it on retry | More work. How does the client identify a new purchase? | Check that one operation reuses one ID, a new purchase gets a fresh ID and concurrent writes resolve to the same order. |

The question that follows is “What makes two requests the same purchase?” Agreement between reviewers cannot define that product rule for you.

## Scope

Architecture 4.2 is configured in [AGENTS.md](../../AGENTS.md) and the [Solution Reviewer](../../agents/solution-reviewer.toml). Drafts 5 and 6 remain optional extensions. The existing Architect can still provide its recommendation privately to the coordinator. The current [review-github workflow](../../AGENTS.md) stays separate. Architecture 4 uses GitHub Issues for tracking and ends with your own verification. A design session alone does not activate the Issue Reporter, edit code or publish anything. You retain the regression test and core fix.
