# Architecture 4 · Solo issue templates

These are private drafts for [Architecture 4](04-independent-review.md). The checkout example is fictional. Replace placeholders with observed facts before posting. A problem-only issue is an optional intake path, separate from the full issue format used by `review-github`.

## 1. Tracking issue

**Title** · A checkout retry creates another order after the first response is lost

> **Finding** — CHECKOUT-01 · [verification status] · [severity]
>
> **Expected** — Retrying the same purchase returns its original order. An intentional second purchase creates a different order.
>
> **Observed** — [Actual result, environment, revision and reproduction steps]
>
> **Evidence** — [Source permalink or local-only reference, test output and unknowns]
>
> **Acceptance criteria**
> - [ ] A retry after the first save returns the original order.
> - [ ] Simultaneous retries leave one order for the operation.
> - [ ] A new purchase of the same items still succeeds.
>
> **Next decision** — How does the system distinguish a retry from a new purchase?

## 2. One decision comment after both reviews

The example assessments below illustrate the format. Use the human’s actual reasoning and keep unsubmitted rows blank.

| ID and proposal | Your assessment | Solution Reviewer assessment |
| --- | --- | --- |
| A · Disable the checkout button | Helps with double clicks | A network retry can bypass the button |
| B · Remember IDs in memory | Simple, but needs a restart test | Two servers might disagree |
| C · Persist an operation ID with the order | Requires a schema change | Verify concurrent writes and legitimate new purchases |

> **Disagreement** — [Which assumption changes the decision?]
>
> **Decision and rationale** — [Your choice, revision or deferral, in your words]
>
> **Decisive check** — [Test and expected outcome]
>
> **Revisit if** — [Condition that would invalidate the choice]

## 3. Commit and verification note

Example commit message for a fictional issue, using a plain reference so you can decide when to close it.

```text
Preserve the checkout operation ID across retries (#42)
```

Draft one completion comment after testing.

> **Change** — [Short explanation and commit reference. Mark local-only commits clearly.]
>
> **Before** — [Failing input, command or manual steps and observed result]
>
> **After** — [Repeat the same check and record the actual result]
>
> **Edge case** — [Result of a deliberate second purchase]
>
> **Still unchecked** — [Missing evidence, or none if verified]
>
> **Decision** — [Close or keep open, with your reason and any next step]

## 4. Private learning note

What did I initially expect? Which observation changed my mind? How would I spot the same failure in another project?

## Trial prompt

> Help me work through issue #42 as a solo developer. Show me the execution path up to the key decision and wait for my prediction. Collect my proposed fixes before showing alternatives. Give me and a separate Solution Reviewer all options without rankings. Wait for my assessment of every option before revealing the other assessment. Draft my decision summary. I will write the test and implement the fix. Use my observed results to draft a completion note. Keep everything private.
