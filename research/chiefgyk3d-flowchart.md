# ChiefGyk3D’s software delivery architecture

This reconstruction follows the public SAFO playbook and DIA role definitions. The arrows show responsibility and information flow. A role can run on different models, and a project can use a subset of these tools.

```mermaid
flowchart TD
    H(["Human maintainer<br/>Direction, scope, spending and risk"]):::person
    H <-->|"Goals and decisions"| L["Lead session<br/>Plans, dispatches and checks evidence"]
    L --> B["SAFO · Track the work<br/>Issue or Jira key + board card"]
    B --> T["Lead writes brief<br/>Scope, checks, files, stop conditions"]
    D["DIA · Role library<br/>13 roles, 31 knowledge packs and policies"] -.-> T
    T --> R["SAFO recommends author and reviewer<br/>Task type, data restrictions and available capacity"]
    R --> G{"Dispatch allowed?"}
    G -->|"Missing scope or approval"| H
    G -->|"Allowed"| W["Lead assigns the task"]
    W -->|"Information"| P["Research, analysis or planning"]
    W -->|"Drafting"| O["Optional local model<br/>Summaries and triage"]
    P --> V["Verify claims and report evidence"]
    O --> V
    V -->|"More work needed"| L
    V -->|"Answer only"| A(["Human evaluates the result"]):::person
    W -->|"Code change"| I["Implementer or transcriber<br/>Isolated worktree and targeted tests"]
    I --> Q["Fresh reviewer<br/>Requirements and quality reviewed separately"]
    Q --> K{"Blocking findings?"}
    K -->|"Yes"| F["Lead scopes fixes<br/>Recheck the affected changes"]
    F -->|"Within limits"| I
    F -->|"Repeated failure or exception"| H
    K -->|"No"| S{"Security-sensitive?"}
    S -->|"Yes"| X["Independent adversarial review<br/>Codex in the documented example"]
    X -->|"Findings to fix"| F
    X -->|"Cleared"| E["Lead checks evidence and authorization"]
    S -->|"No"| E
    E -->|"Decision needed"| H
    E -->|"Authorized"| PR["Linked pull request<br/>Record reviewed commit"]
    PR --> C["GYST · Shared GitHub Actions<br/>Tests, build and applicable scans"]
    C --> M{"Same commit, CI green,<br/>reviews resolved and merge allowed?"}
    M -->|"Failed or changed"| F
    M -->|"Human decision required"| H
    M -->|"Yes"| Z["Authorized merge<br/>Verify result and reconcile board"]
    Z --> J["Record outcomes, lessons and remaining work"]
    J -.->|"Improve future briefs"| L
    FA["FAFO · Read-only observation<br/>Agent sessions and CI runners"]:::observer
    W -.->|"Activity"| FA
    C -.->|"Runner status"| FA
    FA -.->|"Visibility"| H
    classDef person fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef observer fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
```

## Roles available to the lead

The lead sits outside the role library. These groups organize the [13 published roles](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/main/docs/roles.md) by purpose for this diagram.

| Purpose | Roles |
| --- | --- |
| Make changes | Implementer, transcriber |
| Check work | Reviewer, adversarial reviewer |
| Investigate and plan | Researcher, analyst, assessor, planner |
| Advise on infrastructure | Cloud engineer, DevOps engineer, Linux sysadmin |
| Advise on controls | Cybersecurity blue team, governance, risk and compliance analyst |

The [routing table](https://github.com/ChiefGyk3D/scrum-around-and-find-out/blob/main/docs/routing.md) selects candidates by task. Examples include Claude, Codex, Copilot, Gemini and local models. SAFO recommends a route. The lead initiates the assignment.

## Where the loop stops

The [SAFO example](https://github.com/ChiefGyk3D/scrum-around-and-find-out/blob/main/docs/review-loop.md#the-cycle) caps fixes at five rounds and brings in a fresh implementer at round four. The [DIA lead template](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/main/templates/lead.md#the-loop) adds an earlier escalation when the same kind of problem survives two attempts on one model. A passing check alone grants no permission to publish or merge. [Approval policy](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/main/policies/human-approvals.md) · [Merge procedure](https://github.com/ChiefGyk3D/scrum-around-and-find-out/blob/main/docs/journey.md#6-check-ci-and-merge-the-reviewed-head)

## Separate starter workflow

[Strategic Herding of IT Tasks](https://github.com/ChiefGyk3D/Strategic-Herding-of-IT-Tasks/blob/main/docs/how-it-works.md) packages a smaller workflow that can run with a person doing all the work. Its records use self-declared actor names. It does not perform a repository merge.

```mermaid
flowchart LR
    A[Task] --> B[Human or assisted work] --> C[Evidence and report] --> D{Human review}
    D -->|Revise| B
    D -->|Pass| E[Record choice and rationale] --> F[Approve and close]
```

The other component boundaries come from [DIA’s integration guide](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/main/docs/relationship-to-safo-and-gyst.md), [SAFO’s task journey](https://github.com/ChiefGyk3D/scrum-around-and-find-out/blob/main/docs/journey.md) and [FAFO’s observer design](https://github.com/ChiefGyk3D/FAFO).
