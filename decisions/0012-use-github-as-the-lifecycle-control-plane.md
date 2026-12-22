---
date: 2026-09-10
source-issue: https://github.com/agentic-delivery-lab/agentic-delivery/issues/29
amendment-source: https://github.com/agentic-delivery-lab/agentic-delivery/issues/35
decision-makers: Sjef Jenniskens
consulted: None
informed: None
domains:
  - agentic-delivery-governance
  - agentic-delivery-control-plane
required-enforcement:
  - deterministic
supersedes:
  - ADR-0010
---

# Use GitHub as the lifecycle control plane

## Context and Problem Statement

The harness must accept an issue ranging from a complete request to a vague
word such as `boe`. The previous intake encoded lifecycle authority in
repository-local labels and assumed that most actionable work would enter the
Plan and Implement controller. That model makes durable classification,
lifecycle position, temporary readiness, governance controls, and runner
execution state too easy to confuse, and it cannot select a research,
requirements, architecture, validation, or coordination route independently.

## Decision Drivers

- Keep GitHub Issues, pull requests, issue types, pinned issue fields, and
  Actions authoritative for work intent, lifecycle position, and lineage.
- Use model reasoning to interpret the meaning and context of eligible issues
  and comments without keyword or regular-expression routing.
- Allow Codex to propose routing, field values, governance metadata, and
  refinement without allowing model output to mutate the control plane
  directly.
- Keep the native issue-type taxonomy, pinned field vocabulary, governance
  label catalog, orchestration policy, and transition table in versioned
  repository configuration.
- Do not require people to add labels or repeat continuation comments during
  normal delivery.
- Preserve the existing exact-session continuation and human merge authority.
- Keep conditional research, decision, specification, implementation, and
  validation work from becoming a fixed waterfall or fixed issue checklist.

## Considered Options

- A GitHub control plane with semantic routing and refinement, a deterministic
  issue-field and transition validator, versioned orchestration policy, and
  conditional child issues.
- Keep deterministic intake only and require humans to refine every vague issue.
- Let Codex own labels, transitions, and child-issue creation from free-form
  model output.

## Decision Outcome

Chosen option: **A GitHub control plane with semantic routing, deterministic
validation, and conditional refinement/decomposition**, because it combines
meaning-aware decisions and human-visible lineage with a testable safety
boundary.

GitHub is the control plane. Native organization Issue Types are the durable
work classification. The pinned `Lifecycle Stage` field is the lifecycle
authority and the orthogonal `Delivery State` field is currently exposed under
the legacy `Delivery Readiness` name. Governance labels remain cross-cutting
controls. Runner-local continuation and execution data is not GitHub lifecycle
metadata.

Codex returns a structured refinement, routing, or transition proposal. A
small deterministic validator checks the current type, fields, governance
gates, dependencies, authorization, orchestration policy, and configured
transition table before the controller changes an issue field, assigns a
native type, or creates child issues. Technical execution failures update
execution evidence only and do not advance lifecycle stage.

The persisted execution state records the failed operation, run identifier,
reason, and recoverability without changing the authoritative work state.

For every eligible issue or human comment, a read-only semantic router receives
the current issue, its conversation, the triggering event, and the approved
catalogs from the Delivery Control Plane's `config/issue-metadata.yml` and
`config/orchestration-policy.yml`. It returns one structured routing proposal
containing a route, issue type, lifecycle stage, readiness value, complete
governance-label set, and orchestration pattern. No title prefix, form heading,
keyword, phrase, or regular expression assigns intent.

The proposal is untrusted. Deterministic code checks repository and issue
identity, actor permission, schema, native type compatibility, current field
values, allowed transition, Delivery State (through the current readiness
compatibility key), governance, and exact membership in the configured
orchestration policy. Only then does the controller write approved issue
fields or invoke the selected profile. Unknown types, fields, stages,
profiles, capabilities, and MCP servers are rejected. Bot comments, pull
request comments, closed issues, stale events, and unauthorized actors are
rejected before model use.

People do not manage lifecycle fields during normal delivery. If model routing
or the GitHub field API is unavailable, the issue receives one short message
and no lifecycle mutation is attempted. A manual workflow dispatch is a
break-glass recovery only after an operator has confirmed the same field and
orchestration inputs. Historical `type:*` and `state:*` labels are read-only
migration evidence; the idempotent migration command assigns native types and
fields before removing those fallback labels. Governance labels such as
`adr:needed`, `adr:proposed`, and `adr:removal` remain cross-cutting gates, not
lifecycle states.

The organization taxonomy covers Idea, Research, Feature / Outcome, Bug, Task,
Requirements, Architecture Decision, Implementation, and Validation. The
universal lifecycle vocabulary is Intake, Discovery, Definition, Decision,
Planning, Execution, Validation, Acceptance, Done, and Parked. Delivery State
values such as Needs information, Ready, Working, Waiting, Awaiting human, and
Blocked live in the separate field currently named Delivery Readiness. These
vocabularies describe distinct concepts and do not form a mandatory waterfall.

The versioned orchestration policy selects composable patterns from issue type,
lifecycle stage, trigger, governance, lineage, plan validity, saved session,
execution state, and explicitly observed capabilities. Research may use an
approved web capability; implementation profiles receive no MCP access. A
valid unchanged plan can invoke only the Luna Max implementer and resume the
exact saved session. Validation and coordination can complete without
implementation.

An atomic refined request selects a delivery-capable parent work type and
continues from its parent issue into planning. A refined request with multiple
actionable work items creates at most ten idempotent child issues per parent.
Each child enters the same validated intake and may be refined into further
children when the approved limits for the whole root operation permit it.
The original issue remains the lineage root. Each parent coordinates its
immediate children and requests acceptance only after their outcomes are
confirmed. Human users close source issues after review; rejected or abandoned
work uses GitHub's `not planned` close reason, and Codex never closes source
issues.

### Recursive issue coordination

[Architecture #41](https://github.com/agentic-delivery-lab/agentic-delivery-architecture/issues/41)
tracks the decision to support native GitHub parent-child links across
explicitly admitted repositories. Keep the root, immediate parent and child
identified by repository and native issue identity. A text reference or
matching issue number is insufficient. Verify the native link and type after
each write before routing the child. Preserve the source issue's conversation
and scope when resuming an interrupted operation.

The approved orchestration policy must bound depth, total work items and
per-parent fan-out for the root operation. Its limits must fit GitHub's
supported hierarchy, currently eight nested levels and 100 children per
parent. Reject cycles, conflicting parents,
duplicate identities and exhausted limits. Each child may follow the route
appropriate to its type, including research, requirements, architecture or
implementation. Do not prescribe a fixed sequence or create work that has no
accepted purpose.

Record stable creation and link identities before writes. On retry, read back
the native issue and relationship before creating or changing anything.
Preserve partial results and hold ambiguous writes for reconciliation. Reserve
root-wide work allowance atomically before creating a child, so concurrent
siblings cannot consume the same remaining slot. A confirmed creation consumes
the allowance for the root operation. An uncertain write retains its reservation
until readback resolves it. Release an unused reservation only after confirming
no child was created. Retries reuse the same reservation and identity.
Reserve the immediate parent's fan-out slot in the same atomic operation as
the root allowance. Both limits include outstanding reservations and uncertain
writes. A retry must reuse both reservations without consuming another slot.
Atomically claim the creation attempt for the correlation identity before
submitting it. Only the claim holder may submit. If an attempt is interrupted
or its outcome is uncertain, reconcile native state before any new attempt.
An inconclusive read cannot prove that a previous request will not complete.
Hold for owner reconciliation when the outcome cannot be established.

A completed child must have a completed GitHub disposition and a verified Done
stage. A reopened child may return an open, previously awaiting-acceptance
parent to coordination only after verifying current authorization and native
lineage. Propagate that check through each open ancestor. Never reopen or
mutate a human-closed parent automatically. Hold for owner reconciliation when
a parent is closed, authorization is revoked, or the relationship cannot be
verified. Rejected or not-planned children do not count as completed work.
A parent awaiting acceptance remains open until a human accepts and closes it.
This decision does not authorize a live trial or change organization fields.

### Operator-controlled field verification

Amendment source: [Architecture #11](https://github.com/agentic-delivery-lab/agentic-delivery-architecture/issues/11),
[Control Plane #60](https://github.com/agentic-delivery-lab/agentic-delivery/issues/60),
and W02/W07 of the owner-selected 2026-10-12 correction plan.

Native API write/readback/restoration must be demonstrated before active field
mutation is admitted. Read-only inventories and shadow runs cannot prove it.
For this administrative verification, the owner or owner-authorized interactive
operator may execute a separately reviewed deterministic canary command against
the two dedicated W07 Issues: Control Plane #62 and public adapter #11. Its
controller-owned manifest must bind exact native repository and Issue identities
and approved low-risk options. This is a bounded verification operation, not
semantic routing, a lifecycle transition for ordinary delivery, or a runner
capability. The existing normal-delivery transition validator remains mandatory.

The command must require explicit apply, the authenticated named operator, a
reviewed clean source commit and reviewed private native bindings. Each selected
field must differ from its test option. Save the complete original field vector
before writing; independently read the test result, restore exact prior options
or original absence, and independently compare the full restored vector. A
preview must remain non-mutating. Invalid identity/bindings or changed pre-write
state must prevent mutation. Observed third-party changes must be preserved;
uncertain writes/restores require readback rather than a repeated mutation.
Private native bindings and snapshots are operational evidence, not public
configuration. Checked reads do not provide an atomic concurrency guarantee.

This exception does not grant model/runner tools owner credentials, broaden App
permissions, change field definitions or types, create child work, publish
software, or activate a participant. It cannot bypass an ordinary delivery gate
or establish that software was delivered. New targets, capabilities or activation
require their own reviewed scope and acceptance. Record the source authorization,
actor, exact executed commit, operation, before/write/restore readbacks and
evidence limits under ADR-0018's interactive delegation. Existing-option tests,
absence tests, operator writes and App-scoped writes remain distinct claims.

### Consequences

- Good, because a vague issue can be refined through its existing conversation.
- Good, because arbitrary human wording is interpreted in context instead of
  being reduced to a keyword match.
- Good, because the model can propose fields and policy patterns but cannot
  invent or directly apply them.
- Good, because lifecycle fields, readiness, governance, and execution state
  remain separately observable.
- Good, because invalid model transitions cannot mutate GitHub state.
- Good, because parent/child lineage and conditional work remain visible.
- Bad, because refinement, dependency coordination, and idempotency need more
  state and tests.
- Neutral, because legacy labels remain readable during the migration window
  but are never written as lifecycle authority.

### Confirmation

Contract tests cover blank intake, paraphrase-independent comment routing,
closed proposal schemas, unknown metadata and capability rejection, legal and
illegal field transitions, policy selection, isolated model execution,
iterative repository-writer continuation, structured outcomes, duplicate
events, decomposition dependencies, idempotent legacy migration, and
execution failures that preserve lifecycle stage. Confirm recursive coordination with multiple
repositories and levels, duplicate events, partial writes, denied targets,
cycles, limits, reopened descendants, and human acceptance. A live trial
requires separate authorization. An end-to-end run with a
minimal issue is required after the organization fields, credentials, and
operator bindings are installed.

## Pros and Cons of the Options

### GitHub control plane with validated refinement and decomposition

- Good, because fields, type, governance, and lineage remain observable and
  deterministic.
- Good, because model assistance is useful without becoming authority.
- Bad, because it adds a refinement outcome, child coordination contract,
  organization configuration, and a capability-aware policy.

### Deterministic intake only

- Good, because it is small and predictable.
- Bad, because vague issues cannot be refined autonomously and every question
  becomes a manual handoff.

### Model-owned lifecycle state

- Good, because it has the smallest apparent orchestration layer.
- Bad, because invalid or stale output could advance work, duplicate children,
  or bypass governance gates.

## More Information

- Supersedes ADR-0010, the removed deterministic-only intake record. Its
  history remains in Git, while this record is the active replacement.
- Refines [ADR-0009](https://github.com/agentic-delivery-lab/agentic-delivery/blob/c6c891fa937b7db06e3925c3e83ea83656b3d617/docs/decisions/0009-run-codex-from-source-issues-with-a-budget-boundary.md).
- The base record is present on Architecture `main` and is official; no
  verifiable Architecture review PR for its historical addition was found,
  so review provenance is unknown. Proposed amendments on issue #3 remain
  provisional until its issue-linked review PR is merged. Earlier source
  issues remain historical context and do not authorize live operations.
- Amendment source: [issue #32](https://github.com/agentic-delivery-lab/agentic-delivery/issues/32)
  and [issue #35](https://github.com/agentic-delivery-lab/agentic-delivery/issues/35).
- The active metadata contract is `config/issue-metadata.yml` in the Delivery
  Control Plane; the active orchestration contract is
  `config/orchestration-policy.yml`. The former
  repository-local lifecycle file is migration history and is not loaded.
- Conversation-driven activation is refined by
  [ADR-0017](https://github.com/agentic-delivery-lab/agentic-delivery/blob/c6c891fa937b7db06e3925c3e83ea83656b3d617/docs/decisions/0017-use-an-explicit-agent-invocation-boundary.md); the mention is
  an invocation boundary, not a lifecycle or route authority.
