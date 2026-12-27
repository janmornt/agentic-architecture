# 5 · Experiment-driven review

**Specialty — testing competing explanations.** Use this when two plausible designs predict different results under the same conditions.

```mermaid
flowchart TD
    A["Explorer trace, your prediction and Quality Engineer evidence"]
    A --> B(["Your proposed fixes"]):::person
    A --> C["Architect alternatives"]
    B & C --> D["Same unranked options and scenarios"]
    D --> E(["You review and predict outcomes for every ID"]):::person
    D --> F["Solution Reviewer reviews and predicts each outcome"]
    E & F --> G["Compare predictions and find a decisive test"]
    G --> H(["You define the test and expected result"]):::person
    H --> I["Quality Engineer checks observed output and limitations"]
    I --> J{"Result distinguishes the options?"}
    J -->|Yes| K["Both reviewers update affected assessments independently"]
    K --> L(["You decide and explain the evidence"]):::person
    J -->|No| M(["You refine the test or defer"]):::person
    M -->|Refine| H
    classDef person fill:#dcfce7,stroke:#15803d,color:#14532d
```

Follow the [shared review rules and worksheet](dual-review.md). Add a predicted outcome for each option. The coordinator picks out the cheapest observation that could change the decision. If predictions agree, look for a shared assumption worth checking.

**Checkout example.** Both reviewers think an in-memory request record handles a retry. You predict what happens after the first response is lost and the retry reaches a different server. Specify the same operation ID for the retry and a new ID for a legitimate second purchase. The expected result is one order for the first operation and a separate order for the second.

**Evidence boundary.** Use existing tests, a local simulation or results you provide. If a prototype needs to be written, that is a separate implementation step. An unbuilt proposal stays untested. A passing result for one implementation provides no observed result for another.

**Output.** Keep the prediction, observed result, environment, remaining unknowns and your decision in a small test record.

**Trade-off.** This gives you the most practice designing tests and recognizing weak evidence. It takes longer when the environment is difficult to reproduce. Stop when the next test would not affect your choice or when the required evidence is unavailable.

## Trial prompt

> Guide my diagnosis, collect my solutions and add independent alternatives. Have me and a separate Solution Reviewer assess every proposal and predict its behavior privately. Compare our predictions after I finish. Let me design the smallest test that could settle a disagreement. Separate measured results from predictions. Ask me to interpret the results before revealing recommendations. No edits or publication.
