# Capability map proposal

Source [issue #35](https://github.com/agentic-delivery-lab/agentic-delivery-architecture/issues/35).
This is a proposal for owner review. It does not adopt requirements, decisions,
runtime orchestration, agent roles or a new release. The groupings below describe
outcomes to review. A person, team, tool or agent can contribute to each one.

## Strategic alignment

The [organizational strategy](../architecture/strategy/organizational-strategy.yml)
seeks explainable, trustworthy and continuously improvable software engineering.
Its mission connects authorized intent to working software and applies the same
discipline to factory improvement. The vision retains human direction and
authority while making changes traceable to intent and evidence.

- **Factory Evolution** uses evidence-backed work to improve the factory.
  The map covers its own intake, implementation, review and recovery.
- **Software Product Delivery** applies the same delivery chain to an
  independent product. The owner, user need and observed usefulness remain
  unproved. Factory source changes cannot establish that outcome.
- [AP-001](../architecture/principles/AP-001-one-authoritative-state.md)
  keeps durable facts with their owners. [AP-002](../architecture/principles/AP-002-deterministic-enforcement.md)
  separates proposals from authorization. [AP-003](../architecture/principles/AP-003-managed-workspace-lifecycle.md)
  requires evidence of workspace disposition. [AP-004](../architecture/principles/AP-004-projects-plan-issues-authorize.md)
  keeps portfolio planning separate from source-Issue authorization.

## Proposed groupings across the lifecycle

These groupings cut across the stages below. They are review aids for
investment and ownership decisions. They do not assign a new bounded context
or require a separate agent.

| Grouping | General delivery | Software specialization | Lifecycle and overlap |
| --- | --- | --- | --- |
| Understand and design | Establish needs, explore alternatives and validate the intended experience. | Evaluate architecture, interfaces and quality constraints. | Discover, design, verify. Shares evidence with prioritization. |
| Direct and authorize | Prioritize outcomes, assign accountability and bound work. | Trace approved issues to repository work and deterministic gates. | Prioritize, plan, accept. Planning does not grant execution rights. |
| Produce and integrate | Coordinate work and assemble the agreed result. | Implement, integrate and preserve change provenance. | Plan, realize, release. Uses verification evidence without owning acceptance. |
| Verify and accept | Assess results against agreed evidence and record the decision. | Check exact trees, contracts and pull requests. | Design, verify, accept, operate. The accountable owner or expressly delegated operator accepts. Independent review requires separate evidence. |
| Deliver and sustain | Make the result available, support it and retire it responsibly. | Pin and install releases, observe services and prove rollback. | Release, operate, retire. Distribution and runtime recovery have separate owners. |
| Learn and improve | Compare outcomes with intent and prioritize improvements. | Evaluate delivery changes against baselines and regressions. | All stages. Product feedback and factory evidence inform different decisions. |

## Proposed coverage

Read the rows across the product lifecycle. General outcomes apply to products
of different kinds. The software column shows the additional work needed when
the product is software. The evidence column identifies current source coverage
and limits what can be claimed about operation.

| Lifecycle | General outcome | Software-specific work | Current coverage and gaps |
| --- | --- | --- | --- |
| Discover | Identify users, their needs, constraints and evidence of value. | Examine system behavior, technical constraints and existing interfaces. | The [strategy](../architecture/strategy/organizational-strategy.yml) records audiences and unknowns. An independent product and owner are not demonstrated. |
| Prioritize | Compare opportunities, select an outcome and authorize work. | Trace the selected change to an issue and applicable requirements. | [Requirements scopes](https://github.com/agentic-delivery-lab/agentic-delivery-requirements/blob/c57b03549c169a83e630feb2140e97ed457648a7/requirements/scopes.yml) and [intake](https://github.com/agentic-delivery-lab/agentic-delivery/blob/bd03cbeecedbaa2ed379475faa3e0b1f237c7618/scripts/issue-intake.mjs) provide source contracts. Portfolio planning cannot authorize execution. |
| Design | Explore alternatives, design the product experience and test assumptions with users. | Design architecture, interfaces, data, security and quality behavior. | [Architecture description](../architecture/arc42/01-introduction-and-goals.md), [context map](../architecture/domain/context-map.yml) and [decisions](../decisions/) cover system architecture. Independent product design and user studies are not demonstrated. |
| Plan | Sequence work, identify dependencies and agree acceptance evidence. | Select repository scope, validation commands and rollback approach. | [Control Plane intake](https://github.com/agentic-delivery-lab/agentic-delivery/blob/bd03cbeecedbaa2ed379475faa3e0b1f237c7618/scripts/issue-intake.mjs) and [requirements](https://github.com/agentic-delivery-lab/agentic-delivery-requirements/tree/c57b03549c169a83e630feb2140e97ed457648a7/requirements) support structured source work. Live admission is separately gated. |
| Realize | Produce the agreed product change within the authorized scope. | Implement, integrate and record code and configuration changes. | [Controller source](https://github.com/agentic-delivery-lab/agentic-delivery/tree/bd03cbeecedbaa2ed379475faa3e0b1f237c7618/scripts) and [agent catalog](https://github.com/agentic-delivery-lab/agentic-delivery-agent-customizations/blob/6a0bf64b49b03be1b4cbfb053efe1b3dee2f557d/manifests/primitive-catalog.yml) support bounded work. Queued runtime qualification remains open in [#105](https://github.com/agentic-delivery-lab/agentic-delivery/issues/105). |
| Verify | Compare the result with acceptance criteria and record failures. | Run tests, conformance, security and compatibility checks on the exact change. | [Architecture checks](../tools/validate-architecture-contracts.mjs) and [Control Plane checks](https://github.com/agentic-delivery-lab/agentic-delivery/tree/bd03cbeecedbaa2ed379475faa3e0b1f237c7618/tests) provide source evidence. Passing checks alone do not prove usefulness. |
| Accept | Obtain attributable review and acceptance from the authorized owner. | Review the pull request, exact commit and validation evidence. | [Public governance](https://github.com/agentic-delivery-lab/.github/blob/aa38fe4a6afe6bb62a5d28325fc0fc1b7cda15a4/CONTRIBUTING.md) and [ADR-0018](../decisions/0018-organization-wide-agentic-delivery-control-plane-distribution-and-versioning.md) describe authority boundaries. Delegated acceptance must identify its actor. |
| Release and deploy | Make an accepted result available and retain a recovery path. | Pin artifacts, install compatible versions and verify rollback. | [Distribution bootstrap](https://github.com/agentic-delivery-lab/agentic-delivery-distribution/tree/c46ec0465bbd92f927b7a752a61c8129f9e45867/bootstrap) and [release manifest](../architecture/generated/architecture-release.json) describe source contracts. A draft pin does not establish a deployed product. |
| Operate and support | Observe service behavior, handle incidents and support users. | Monitor workflows and services, reconcile failed work and recover safely. | [Control Plane #59](https://github.com/agentic-delivery-lab/agentic-delivery/issues/59) records outstanding production reconciliation. Source checks cannot prove the live operating loop. |
| Learn and improve | Compare observed outcomes with the intended result and prioritize corrections. | Evaluate changes against baselines, regressions and cost. | [Factory Evolution and Software Product Delivery](../architecture/strategy/organizational-strategy.yml) describe the loops. [#30](https://github.com/agentic-delivery-lab/agentic-delivery-architecture/issues/30) retains the unproved improvement pilot. |
| Retire | Decide when to withdraw a product and preserve required records. | Remove access, retire deployments and retain traceable release evidence. | [Private publication source](https://github.com/agentic-delivery-lab/.github-private/tree/dbb20523d4ec1dbd6f594228e0ac8f4b0b1eb06c) covers publication provenance. No end-to-end product retirement is demonstrated. |

## Overlap and ownership

- Requirements Authority owns approved requirements. Architecture Authority
  owns architecture descriptions and decision text. Both inform verification
  without duplicating the authoritative records.
- Control Plane coordinates authorized work and evidence. Agent Customizations
  supplies reusable agents, skills and validators. A reusable capability does
  not imply a dedicated agent or permission to execute.
- Distribution packages pinned material for consumers. Public and private
  GitHub adapters publish their respective surfaces. [Private agent
  provenance](https://github.com/agentic-delivery-lab/.github-private/tree/dbb20523d4ec1dbd6f594228e0ac8f4b0b1eb06c/provenance)
  does not establish live adoption.
- Verification, security, traceability and resource limits apply throughout.
  Their evidence spans several owners. Keep decisions and runtime authority
  with their existing owners.

## Review and next evidence

The Architecture baseline is [073d64b2344ccb5acabf90f9d1f7c0c370ebbf7d](https://github.com/agentic-delivery-lab/agentic-delivery-architecture/tree/073d64b2344ccb5acabf90f9d1f7c0c370ebbf7d).
The other repositories are linked at immutable revisions above. The map
describes source coverage, not measured operating performance. The
factory can improve itself, while independent product delivery still needs a
real owner, user need and observed outcome.

Review the lifecycle coverage first, especially product experience design,
support and retirement. Then review whether the ownership split and gaps match
the intended operating model. Prioritize evidence from a bounded real
delivery before proposing new agents or repositories. Any new normative
requirement, decision or live activation follows its existing approval path.
