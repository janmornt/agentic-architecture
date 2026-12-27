# 3 · Shared implementation

**Specialty — feature delivery and integration.** Use this when you want to practice core engineering while delegating a well-defined supporting task.

This adapts ChiefGyk3D’s [task briefs](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/main/templates/brief.md), [author and reviewer separation](https://github.com/ChiefGyk3D/scrum-around-and-find-out/blob/main/docs/review-loop.md#the-cycle) and [checks against the reviewed change](https://github.com/ChiefGyk3D/scrum-around-and-find-out/blob/main/docs/journey.md). You own the behavior that makes the feature correct.

```mermaid
flowchart TD
    A(["You define behavior and write an acceptance test"]):::human
    A --> B["Explorer maps files, dependencies and shared interfaces"]
    B --> C{"Can the work be split cleanly?"}
    C -->|No| D(["You implement it with read-only assistance"]):::human
    C -->|Yes| E(["You define the interface and authorize supporting files"]):::human
    E --> F(["You implement the core behavior"]):::human
    E --> G["Implementer writes only the agreed supporting code"]
    G -->|Scope conflict| E
    G -->|Diff and test results| H(["You inspect and integrate both parts"]):::human
    F --> H
    D --> I["Fresh Quality Engineer reviews the combined diff"]
    H --> I
    I --> J{"Acceptance and regression checks pass?"}
    J -->|No| K["Main agent routes each failure to its owner"]
    K -->|Core logic| D
    K -->|Supporting files| G
    J -->|Yes| L(["You run the user scenario and explain both parts"]):::human
    L --> M["Local handoff with evidence and remaining risks"]
    classDef human fill:#dcfce7,stroke:#15803d,color:#14532d
```

## How the handoffs work

The proposed **Implementer** is the only new role with write access. Its brief lists permitted files, interface examples, prohibited changes and the checks to run. Give it an isolated worktree when available. In a proposal-only trial it returns a suggested diff. Instructions alone cannot enforce file permissions.

The implementer stops if the interface changes, it needs a file you own or it would have to weaken your test. You decide how to revise the split. The [Quality Engineer](../../agents/quality-engineer.toml) reviews the combined change after integration. A new edit requires checking the affected behavior again. If two attempts repeat the same failure, pause to reconsider the interface together.

## Practice case

You write the test for a lost checkout response and implement how the server recognizes a repeated operation. An agent prepares a request fixture and example client using the interface you specified. Inspect the example yourself. Does it reuse the same operation identifier on retry and create a fresh one for a deliberate second purchase?

**Trade-off.** This can save time on repetitive supporting work while giving you integration practice. A poor split creates rework and can hide mistakes behind passing tests. If both authors need the same files or neither can describe the interface yet, keep the implementation with one author.

**Success check.** Demonstrate the user scenario, explain the supporting code and identify what still has not been tested. The workflow ends locally. Publishing or merging requires separate direction.

## Trial prompt

> Help me split this feature into core logic I will write and one supporting task. Start read-only. Ask me for the acceptance test and interface. Propose the file boundary and one reason the split might fail. Wait for explicit scope before writing anything. Have a fresh reviewer inspect the combined diff. Leave final integration and acceptance to me.
