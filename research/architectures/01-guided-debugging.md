# 1 · Guided debugging

**Specialty — code comprehension and debugging.** Use this when you want to understand an unfamiliar failure well enough to fix it yourself.

This adapts ChiefGyk3D’s [human-first testing pilot](https://github.com/ChiefGyk3D/Strategic-Herding-of-IT-Tasks/blob/main/docs/team-testing.md#test-plan) and [independent review](https://github.com/ChiefGyk3D/scrum-around-and-find-out/blob/main/docs/review-loop.md#the-cycle). You take the implementer role. The main agent controls when to reveal evidence and recommendations.

```mermaid
flowchart TD
    A(["You describe expected behavior and one failing input"]):::human
    A --> B["Explorer traces the relevant methods"]
    B --> C["Main agent reveals the path up to the deciding branch"]
    C --> D(["You predict the next call and propose a check"]):::human
    D --> E["Quality Engineer compares the prediction with evidence"]
    E --> F{"Cause established?"}
    F -->|No| G["Reveal one more clue or identify missing evidence"]
    G --> D
    G -->|Cannot reproduce| H["Stop with the unanswered question"]
    F -->|Yes| I(["You write a failing test and propose a fix"]):::human
    I --> J["Solution Architect critiques the proposal"]
    J --> K(["You implement the change and run the test"]):::human
    K --> L["Quality Engineer reviews the diff and observed results"]
    L -->|Regression| I
    L -->|Checks pass| M(["You explain why the change works"]):::human
    classDef human fill:#dcfce7,stroke:#15803d,color:#14532d
```

## How the handoffs work

The [Explorer](../../agents/explorer.toml) returns the complete trace to the main agent. The main agent shows you the entry point and the first relevant decision. You can ask for another hint or the full trace at any point. The [Quality Engineer](../../agents/quality-engineer.toml) checks the code and available test output. If a proposed check has never run, it remains a proposal.

Once a finding has evidence, the [Solution Architect](../../agents/solution-architect.toml) evaluates your proposed fix and any viable alternatives. You write the changes. The reviewer compares your diff with the original requirement.

## Practice case

A checkout retry creates two orders. The first clue is a trace ending immediately before the response times out. Predict whether the first order already exists. Choose an observation that distinguishes a failed save from a lost response. Then write a regression test that simulates the failure at the point you identified.

**Trade-off.** This gives you the most hands-on debugging practice and requires no new specialist. Frequent pauses slow routine work. If you are stuck, request one concrete counterexample. If the evidence is unavailable, record the missing observation and stop guessing.

**Success check.** Tomorrow, reproduce the failure and explain why moving the timeout to a different point changes the result without rereading the agent transcript.

## Trial prompt

> Run a private guided debugging session on one failure. Keep agents read-only. Show me the relevant entry point and pause before the deciding branch. Let me predict the result and choose a check. Reveal the observed evidence, then let me propose the fix before showing recommendations. I will write the test and fix. Review my diff when I provide it.
