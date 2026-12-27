# 2 · Design review

**Specialty — system design and technical judgment.** Use this when several choices could work and changing direction later would be expensive.

This adapts ChiefGyk3D’s [separate roles and domain knowledge](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/main/docs/what-and-why.md) and [independent challenge](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/main/docs/roles.md). You own the design decision. Agents supply evidence and try to expose a weak assumption before you commit to it.

```mermaid
flowchart TD
    A(["You sketch a design and rank your constraints"]):::human
    A --> B["Main agent sends the requirements without your preferred answer"]
    B --> C["Explorer maps dependencies and current behavior"]
    B --> D["Quality Engineer identifies failure cases and missing checks"]
    C --> E["Main agent combines evidence and open questions"]
    D --> E
    E --> F["Solution Architect compares viable options"]
    F --> G(["You choose from unranked options and explain why"]):::human
    G --> H["Challenger tests the assumption behind your choice"]
    H --> I{"Does the evidence settle the decision?"}
    I -->|No| J(["You choose a small experiment or defer"]):::human
    J -->|New evidence| E
    J -->|Defer| K["Record the uncertainty and what would resolve it"]
    I -->|Yes| L["Main agent reveals the independent recommendation"]
    L --> M(["You record the choice, cost and reason to revisit it"]):::human
    classDef human fill:#dcfce7,stroke:#15803d,color:#14532d
```

## How the handoffs work

Your sketch stays with the main agent until independent options are ready. The Explorer and Quality Engineer receive the same requirements. Each returns its evidence independently. Choose a topic checklist only when it matters, such as data consistency, migration effort or operating cost.

Your [current Architect](../../agents/solution-architect.toml) expects a Quality Engineer finding. For a new feature, this draft proposes a separate design brief with the user need, constraints, current interfaces and unknowns. The main agent can handle that brief during a trial. Never manufacture a defect to invoke the Architect.

The proposed **Challenger** is read-only. It receives your chosen design and the original constraints. It returns one concrete counterexample or states that it found none. A second pass using the same model can share blind spots. Keep the supporting evidence visible and avoid treating agent agreement as proof.

## Practice case

A retry can duplicate an order. Compare disabling the checkout button, recognizing repeat requests on the server and enforcing a unique operation identifier in storage. Which options can be combined? Test your choice against two simultaneous retries and a deliberate second purchase with the same items.

**Trade-off.** Parallel analysis exposes competing constraints early. It uses more model calls, and debating a reversible detail can cost more than trying it. When one missing fact decides the issue, run a small experiment or defer the decision.

**Success check.** Write a short decision record in your own words covering the requirement, choice, strongest rejected option, evidence, remaining cost and what would change your mind. Implementation is a separate task.

## Trial prompt

> Help me choose a design privately. Ask for my sketch and the two constraints I value most. Keep my preferred solution out of the initial evidence gathering. Show viable options without a ranking. Wait for my choice, challenge it with a concrete example, then show your recommendation. Leave the decision record for me to write. No edits or publishing.
