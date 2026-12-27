# Architecture 4 · Solo development with GitHub Issues

**Solo workflow.** One issue carries the problem, your design decision and evidence that the fix works. You write the test, implement the change and decide when to close the issue. The independent reviewer evaluates proposed solutions only.

This adapts ChiefGyk3D’s [issue tracking](https://github.com/ChiefGyk3D/scrum-around-and-find-out/blob/main/docs/why.md) and [division of responsibilities](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/main/docs/roles.md) for one developer. Use a local draft until an issue exists or you authorize creating one.

## 1. From a problem to a decision

```mermaid
flowchart TD
    A["Start with a symptom, idea or issue"] --> B["Coordinator searches open and closed issues"]
    B --> C{"Tracking issue exists?"}
    C -->|Yes| D["Use its number and acceptance criteria"]
    C -->|No| E["Prepare a problem-only issue draft"]
    E -->|If separately authorized| F["Create one tracking issue and verify its URL"]
    E -->|Private session| G["Keep a local finding ID"]
    D & F & G --> H["Explorer traces the path to the key decision"]
    H --> I(["You predict the failure and propose a check"]):::person
    I --> J["Coordinator collects test results and unknowns"]
    J --> K(["You propose one or more solutions"]):::person
    J --> L["Architect develops alternatives"]
    K & L --> M["Coordinator shares the same unranked options"]
    M --> N(["You review every option including yours"]):::person
    M --> O["Solution Reviewer independently assesses every option"]
    N & O --> P["Compare both reviews by option ID"]
    P --> Q(["You decide what happens next"]):::person
    Q -->|Revise| M
    Q -->|Test or defer| R["Record the unanswered question and next check"]
    Q -->|Choose| S["Prepare one decision summary for the issue"]
    classDef person fill:#dcfce7,stroke:#15803d,color:#14532d
```

**Why keep the first pass private?** Posting an agent recommendation on the issue first would give you its answer before you had formed yours. Give the Architect only the evidence and constraints. Give the proposed read-only Solution Reviewer the evidence and options without author names, rankings or either reviewer’s verdict. You may recognize your own work. If an existing issue already reveals a preference, acknowledge that limitation.

Use the [two-copy review worksheet](dual-review.md#worksheet-for-each-reviewer). If either review misses an option, complete that row before comparing. Recheck every materially changed option with both reviewers. For a disputed fact, move to [experiment-driven review](05-experiment-driven-review.md). You can reject all options.

Once you decide, the coordinator drafts **one issue comment** with each option, both assessments, the most important disagreement, your stated rationale and checkable acceptance criteria. Preserve dissent and missing evidence. Publish only the shareable summary within authorized scope. Keep private notes and sensitive findings out of public GitHub content.

## 2. From a decision to a working fix

```mermaid
flowchart TD
    A(["You turn one acceptance criterion into a test"]):::person
    A --> B{"Does it reproduce the original problem?"}
    B -->|No| C["Explorer helps locate the missing condition"]
    C --> A
    B -->|Yes| D(["You implement the fix and run the checks"]):::person
    D --> E{"Do the test and original user scenario pass?"}
    E -->|No| F(["You reconsider the cause or adjust the fix"]):::person
    F -->|Same design| D
    F -->|Design changed| G["Return to both solution assessments"]
    G -->|New decision| A
    E -->|Yes| H(["You commit with a reference to the issue"]):::person
    H --> I["Coordinator drafts a short verification note"]
    I --> J(["You decide whether to close the issue or keep it open"]):::person
    classDef person fill:#dcfce7,stroke:#15803d,color:#14532d
```

For a new feature, start with an example of missing behavior. For a defect, capture the failure before fixing it. If a check cannot be automated, use repeatable manual steps. Record any checks you could not run.

For the checkout example, simulate losing the first response after saving the order. Retrying the same purchase should leave one order. Starting a genuinely new purchase should create a second. You decide what distinguishes the two operations and demonstrate both cases.

## 3. Keep GitHub useful for one person

| Moment | What goes on the issue | What stays in your workspace |
| --- | --- | --- |
| Start | Expected behavior, current behavior, reproduction and acceptance checklist | Raw logs and exploratory notes |
| Decide | One summary of options, disagreement and your choice | Both independent assessments until complete |
| Build | A commit reference such as `Preserve checkout ID on retry (#42)` | Intermediate edits and debugging attempts |
| Finish | Before and after results, outstanding checks and your decision to close or continue | A short explanation of what you learned |

The issue checklist is enough for a single active task. If you juggle several, an optional Projects board can show **Backlog → Investigating → Deciding → Building → Testing → Done**. Mark an item done only when you have verified the intended outcome. Keep the next unresolved question on the issue so you can resume later.

**Avoid duplicate work.** Search open and closed issues before drafting a new one. Reuse the original issue for the same cause. Flag a recurrence for your decision. Keep unrelated findings separate. Do not publish sensitive material. If a write outcome is uncertain, check GitHub before retrying.

## 4. Who does what

* **You** predict, propose, assess every design, decide, write code and tests, commit, push when ready and close the issue.
* **Main agent** coordinates issue context, records observed test results and prepares two concise updates. It passes a feature brief or defect evidence to the Architect without sharing your proposed solution.
* **Explorer** traces the relevant execution path and reveals clues in stages.
* **Solution Architect** proposes viable alternatives for a supported finding. It keeps its recommendation with the coordinator until both assessments are complete.
* **Solution Reviewer** is a read-only role. It evaluates all options independently before implementation. Its responsibility ends at the design decision.

The Quality Engineer can help with a dedicated investigation or test analysis. The Issue Reporter stays outside the solo loop. The [existing publication workflow](../../AGENTS.md) remains separate. When explicitly requested on a confirmed repository, it files eligible findings with one verification label and stops after documentation. That authorization does not extend to issue comments, board changes, code pushes or closing issues. The coordinator returns drafts unless the relevant write is authorized.

**Trade-off.** This keeps administrative work small. You lose a second check on implementation mistakes, so use a test that reproduces the failure and repeat the original user scenario yourself. If an old issue already contains a recommendation, acknowledge that it may influence your judgment.

[Issue templates and trial prompt](04-github-templates.md)
