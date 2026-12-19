---
date: 2026-12-19
source-issue: https://github.com/agentic-delivery-lab/agentic-delivery-architecture/issues/30
decision-makers: Owner decision pending on this pull request
consulted: Owner-approved W review and existing evaluation contracts
informed: Not recorded
domains:
  - agentic-delivery-governance
  - agentic-delivery-control-plane
  - agentic-primitives
  - developer-distribution
required-enforcement:
  - deterministic
  - semantic
---

# Use hybrid evaluation ownership

## Context and Problem Statement

[Issue #30](https://github.com/agentic-delivery-lab/agentic-delivery-architecture/issues/30)
requires evidence-driven improvement without letting the actor being evaluated
change its own criteria. The owner accepted W01–W29 review as the starting
condition and withdrew W25 because forking Codex was unintended. The existing
[report contract](../architecture/evaluation/README.md) and
[ownership map](../architecture/evaluation/owners.json) already separate
report semantics, offline evaluation and authorized execution. They do not
establish an independent empirical benchmark.

## Decision Drivers

- One authoritative definition for each contract and decision.
- Independent criteria and holdout access, with attributable evidence.
- Reuse existing repositories and GitHub Free capabilities where sufficient.
- Bound cost, retention and operational burden without granting evaluators
  execution or policy authority.

## Considered Options

- A. Distributed ownership in each capability repository, with shared contracts.
- B. A dedicated evaluation context and repository.
- C. Shared contracts and curated benchmark definitions with decentralized runners.

## Decision Outcome

Proposed choice **C**. Architecture owns report and ownership semantics.
Primitives owns reusable versioned datasets, graders and offline replay.
The Control Plane executes only separately authorized work and routes findings
for review. Product stewards own product-specific measures. Evidence stays
with its producer and is referenced by immutable source and digest.
Benchmark definitions and holdouts must be reviewed separately from the actor
under evaluation. No new repository, runtime admission or production rollout
is authorized by this decision. Adoption requires owner review of this PR.

### Consequences

- Good, because shared contracts remain consistent without centralizing execution.
- Bad, because cross-repository pins and access controls need maintenance.
- Neutral, because protected holdout storage remains a separate decision if
  repository access cannot provide the necessary separation.

### Confirmation

Validate contract and ownership pins, reject unknown ownership and synthetic
reports as actionable evidence, and require independent assessment for
comparative claims. Verify access separation before using holdouts. If
separation cannot be demonstrated, stop comparative claims and reconsider B.

## Pros and Cons of the Options

### A. Distributed

- Good, because owners can reuse existing checks.
- Bad, because inconsistent benchmark definitions may drift.

### B. Dedicated

- Good, because separate permissions and lifecycle can isolate evaluation.
- Bad, because another repository adds maintenance, permissions and potential
  GitHub plan costs before a distinct operational need is demonstrated.

### C. Hybrid

- Good, because shared definitions can be pinned while existing runners retain ownership.
- Bad, because a shared repository alone cannot protect secret holdouts.

## More Information

[Inventory and proposed pilot](../architecture/evaluation/issue-30-pilot.md)
records the observed limits and the decision gates. Revisit when access
separation, retention or independent lifecycle needs cannot be met by the
existing repositories. This proposal does not approve scoring changes,
evaluator implementation, model expenditure or live execution.
