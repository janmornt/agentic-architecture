# 6 · Collaborative redesign

**Specialty — designing systems across component boundaries.** Use this when proposals solve different parts of the same problem and none covers the whole requirement.

```mermaid
flowchart TD
    A["Explorer maps boundaries, you predict, Quality Engineer verifies"]
    A --> B(["Your design or designs"]):::person
    A --> C["Architect alternatives"]
    B & C --> D["All proposals and the same requirements"]
    D --> E(["You assess each option by requirement"]):::person
    D --> F["Solution Reviewer checks every option and its assumptions"]
    E & F --> G["Compare coverage, conflicts and missing ownership"]
    G --> H{"Would combining parts help?"}
    H -->|No| I(["You choose an existing option or defer"]):::person
    H -->|Yes| J(["You sketch the combined design and interfaces"]):::person
    J --> K["Explorer checks dependencies and Architect flags conflicts"]
    K --> L["Register the new design as a separate candidate"]
    L --> M(["You review the new design against the originals"]):::person
    L --> N["Solution Reviewer independently repeats the comparison"]
    M & N --> O(["You accept, simplify or defer"]):::person
    classDef person fill:#dcfce7,stroke:#15803d,color:#14532d
```

Follow the [shared review rules and worksheet](dual-review.md). Add the requirement each idea covers and the component responsible for enforcing it. The coordinator retains the original candidates. You decide which parts are compatible and draw the new sequence of events.

**Checkout example.** Combine immediate feedback in the client with durable duplicate prevention on the server. Specify when the client generates an operation ID, how retries reuse it and how the server returns the existing order. Compare the result with the server-only design. Remove the extra client behavior if it brings no meaningful benefit.

**Output.** Write a design decision with the original option IDs, the components you retained, responsibilities at each boundary, one rejected addition and an acceptance test. A combined design has to earn its place against the simplest viable original.

**Trade-off.** This gives you the most practice designing interfaces and integrating competing ideas. It can produce unnecessary complexity. For the first trial, allow one redesign round. If it still has an unresolved assumption, document it or use [draft 5](05-experiment-driven-review.md).

## Trial prompt

> Guide my diagnosis and collect my designs alongside independent alternatives. Let me and a separate Solution Reviewer evaluate every proposal privately against the same requirements. Compare the reviews after I finish. If ideas complement each other, let me sketch the combined design. Treat it as a new candidate. Both of us must compare it with the original options before I decide. No edits or publication.
