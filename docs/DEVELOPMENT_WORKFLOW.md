# Development workflow

This feature workflow takes effect under [ADR-043](DECISIONS.md#adr-043--one-independent-review-per-feature). Until activation, follow the previous workflow with the owner’s explicit transition exception in ADR-043.

## Routine feature delivery

```mermaid
flowchart TD
    A["Build and check one feature"] --> B["Screen outgoing changes"]
    B --> C["Open or update the PR"]
    C --> D["Independent review"]
    C --> E["Required CI"]
    D --> F{"Both pass on current revision?"}
    E --> F
    F -->|Fix needed| A
    F -->|Evidence missing| G["Hold and verify"]
    G --> F
    F -->|Yes| H["Check approvals and merge"]
    H --> I["Verify merged contents"]
```

One feature means one independently testable outcome, including related tests and documentation. A bounded fix or governance proposal may also be an outcome. Work through internal steps without intermediate approvals. A new requirement or consequential choice stops implementation until the applicable decision is settled. Follow the [execution rules](AI_ENGINEERING_WORKFLOW.md) for exceptions, review, retries and escalation.

## GitHub publication threshold

Use one PR per feature. Include tests and necessary coordination. Push screened routine corrections to that PR. Every changed head needs fresh review and checks. No bookkeeping PRs or automatic deployment. State the change, evidence, relevant impact, risk and rollback in the PR. Reuse the result instead of writing another report.

## Branches, commits, and reviews

Work on a focused branch off the verified target. Preserve other work. Screen the complete outgoing change before pushing. Review routine work on the PR. Honor stricter pre-publication gates. A material change to scope requires a fresh eligibility check. A changed head requires fresh review.

## Definition of done

Local checks, independent PASS and integration are different states. A feature is integrated when the reviewed change passes required acceptance and protected CI, merges through the approved method and matches the verified result. Milestone completion, qualification, deployment and release remain separate decisions.

## Dependency admission record

Before adding a significant dependency, record its exact purpose and why platform/standard-library code is insufficient; license; release/maintenance health; known security posture; browser bundle or runtime cost; operational and monetary cost; supported runtimes; portability/lock-in; data/privacy impact; and removal/migration path. Pin through the selected package manager and commit its lockfile. Reject dependencies that add speculative microservices, queues, orchestration, vectors, or model infrastructure without an approved requirement.

The authoritative current register is [Dependencies](DEPENDENCIES.md). Dependency changes require `npm install` with the selected Node/npm versions, review of lockfile and install scripts, `npm ls`, `npm audit`, the full validation command, and an updated register in the same change. Clean reproducibility is verified with `npm ci`; do not hand-edit `package-lock.json`.

## Required task report

Use the [result template](templates/CODEX_RESULT.md) once per feature. Link existing checks and review evidence. Request human action only for a real decision, access problem or required observation.
