# Changelog

All notable changes to this repository are documented here.

## [Unreleased]

### Changed

- Propose bounded recursive issue coordination and explicitly authorized cross-repository delegation in ADR-0012 and ADR-0018 (Architecture #41).
- Propose targeted macOS validation for ongoing pull requests while retaining
  the Linux and Windows checks and an on-demand full matrix.

- Generate the Primitive catalog and ADR index from accepted Primitive 0.2.0,
  including the shared issue-branch starter and its reviewed skill/validator
  revisions. Preserve all 24 decision records and their historical origins.
- Clarify the accepted canonical decision scope and release/adoption boundaries,
  with a dated source observation for the new resource-reader cohort.
- Prepare Architecture 0.1.2-draft.1 with the historical October review evidence,
  pinned to the exact prepared source commit and content digest.
- Record the 2026-10-12 read-only review and exact-head test results for Control
  Plane PRs #109/#110. The offline slices had no blocking correctness finding;
  the review did not supply human approval or live Project evidence. See
  architecture/references/system-evidence.yml#control-plane-pr109-pr110-read-only-review-20261012-1408.

### Security

- Update the locked Ajv URI parser, `fast-uri`, from 3.1.8 to the stock upstream
  3.1.9 release to address four URI-normalization advisories.
- Update Ajv from 8.17.1 to the stock upstream 8.18.0 release for
  GHSA-2g4f-4pwh-qvx6. Approved Architecture content and release pins are unchanged.

## [0.1.0] - 2026-11-03

### Added

- Record sjefsharp's strategy and 24-record scope acceptance, including five
  proposed-origin decisions, with explicit sole-owner review and separate AI/check
  evidence. Preserve historical origins, hosting protections and runtime exclusions.
  Bind the first Architecture release to its exact source and content digest.
  Consumer adoption and runtime activation remain separate decisions.

- Define an explicit, closed offline evaluation ownership map for the existing
  Customizations validation capability and Control Plane finding router.
  Bind exact layers, subjects and source paths to native repository identities;
  reject ambiguous ownership and execution fields. ADR-0023 W24 separates
  this map from semantic-review stewardship, Issue authority and live adoption.
  No product owner, observed outcome or runtime activation is declared.

- Add a versioned current Customizations catalog projection, bound to native
  repository identity and an immutable manifest commit, while preserving the
  historical schema-1 locator and unchanged schema-3 index contract. Emit the
  current locator and native IDs under explicit index contract 4.0.0. Check exact source
  rows and reproduce the pinned source digest; keep the original extraction
  checkout and draft/nonactivation boundaries. Refs Architecture #7.
  Declare and probe the required stock Git offline-read capabilities before
  inspecting source objects, with an actionable upgrade prerequisite.

- Replace marker-only C4 assurance with a pinned stock Structurizr parser,
  advisory inspections and checked JSON view exports in the existing validator.
  Explicit preparation downloads unchanged artifacts; Linux isolation denies
  credentials/network/write access and bounds requests. Invalid DSL and unsafe
  features fail without a fallback. The profile remains a source candidate
  until reviewed; no runtime or MCP activation follows from validation.
- Correct canonical DSL identifier assignments and container argument order,
  preserving model facts, and remove the external default-theme reference.


- Rechecked Architecture [Issue #12](https://github.com/agentic-delivery-lab/agentic-delivery-architecture/issues/12)'s Project existence and Issue associations at 2026-10-12 04:59 UTC. Organization, viewer, and all six repository Project v2 connections returned zero Projects; all 61 Issues had no Project items. Issue Fields, Issue Types, entitlements, and App grants remain separately timed evidence from 2026-10-11. No Project or live configuration was changed; Architecture #15 remains the human topology decision. See `architecture/references/system-evidence.yml#portfolio-project-issue-association-recheck-20261012-0459`.

- Refreshed Architecture [Issue #12](https://github.com/agentic-delivery-lab/agentic-delivery-architecture/issues/12)'s read-only inventory at 2026-10-11 22:57–23:02 UTC. The organization, viewer, and all six repository Project v2 inventories returned no Projects, and all 61 Issues had no Project item. The audit also records enabled GitHub Projects entitlements, current Issue Types/Fields, open Issue/PR and release state, and the limits of the observed access. No Project or live configuration was changed; Architecture #15 remains the human topology decision. See `architecture/references/system-evidence.yml#portfolio-issue-project-inventory-20261011-2257`.

- Refreshed Architecture [Issue #12](https://github.com/agentic-delivery-lab/agentic-delivery-architecture/issues/12)'s read-only GitHub Projects and Issue inventory at 2026-10-10 23:53 UTC, including current repository refs, open pull requests, release state, organization Issue Fields, and App permission limits. No Project or live configuration was changed.

- Proposed ADR-0022 to use Neon Postgres for durable webhook replay claims.
  The decision records the provider and replay-store constraints only; it does
  not provision a database or activate the webhook.
- Allowed each proposed inventory record to link its own Architecture tracking
  issue, separate from the issue that introduced the canonical inventory.
- Proposed per-family Architecture naming, template, and structured-data
  contracts with pinned schema validation.

- Added Architecture draft release `0.1.0-draft.8`, documenting the separate
  HMAC authentication boundary for the webhook-to-controller dispatch hop.

- Added Architecture draft release `0.1.0-draft.7`, rebinding the generated
  Primitive traceability projection to the filtered main-snapshot Primitive
  candidate and updating the reproducible Architecture content digest; draft6
  remains the explicit rollback release.

- Added Architecture draft release `0.1.0-draft.6` with a non-null,
  reproducible content digest, explicit ADR and bounded-context identifiers,
  and integrity pins for the conformance policy and tooling lock. Draft5
  remains the explicit rollback release.

- Added Architecture draft release `0.1.0-draft.4`, updating the generated
  Primitive traceability index to Primitive release `0.1.0-draft.4`.

- Added Architecture draft release `0.1.0-draft.3`, updating the generated
  Primitive traceability index to Primitive release `0.1.0-draft.3`.

- Added Architecture draft release `0.1.0-draft.2`, whose generated
  Primitive traceability index pins Primitive release `0.1.0-draft.2` and its
  canonical content digest.

- Added a deterministic SHA-256 Architecture content digest and made the
  conformance request require that digest for the pinned Architecture tree.

- Added the history-preserving Architecture Authority extraction, arc42
  chapter structure, principles, bounded-context model, contracts, diagrams,
  risks, and deterministic validation scaffold.

### Changed

- Align current building-block, decision and standalone planning views with the configured private portfolio. Keep dated empty inventories historical and App/runtime admission unproved.

- Withdraw the unsupported operation-wide native transport ceiling under the owner's stock-software keep/drop direction. Retain the eight-controller-attempt bound, saved consumption and all other retained admission gates.

- Reconcile the existing strategy/evidence proposal with accepted Requirements ownership and current authority contracts while retaining 50 dated branch-only observations.
- Record the owner-directed stock-Codex tool-limit withdrawal and the private two-view portfolio configuration. Keep source-Issue authorization, unproved runtime admission and unknown native tool consumption explicit.
- Retire unsupported independent-product delivery from this correction program and close completed offline planning scopes without claiming live App integration or milestone outcomes.

- Architecture #12 refreshes scoped Project evidence on 2026-10-20: zero Projects and Issue associations across seven visible repositories and all 64 Issues. Older metadata observations retain their dates; topology and runtime admission remain separate gates.

- W02/W07 clarifies the bounded interactive operator field-canary disposition
  in ADR-0012 and ADR-0018. Exact identities, reviewed source/private bindings,
  before/write/restore readbacks and evidence limits are required. Ordinary
  lifecycle transition gates, runner exclusions and separate active admission
  remain in force.

- Review corrections for W04 require Requirements reference `1.0.0` under
  Architecture release contract `5.0.0`, reject non-ancestral prepared release
  sources, honor explicit approved QR selections alongside proposed records,
  and recognize equivalent QR/quality-requirement authority wording. Regression
  tests cover each boundary; previous contract artifacts retain immutable
  historical schemas/readers rather than being silently reinterpreted.

- W04 adopts an immutable approved Requirements baseline for normative QR
  ownership. All original QR IDs, scenario text and historical status/evidence
  remain available through an exact checked projection; direct local edits,
  draft/withdrawn inputs, origin mismatch and digest tampering fail validation.
  Five inferred execution obligations remain proposed in Requirements; no
  strategy-goal adoption, live satisfaction or participant activation is claimed.

- Added ADR-0024 for W03's owner-selected public Requirements Authority.
  Approved requirements and their immutable applicability baselines have one
  owner; Architecture retains organizational decisions and models. W04 owns
  the separate QR cutover, with original IDs and evidence preserved and no
  automatic adoption of generated drafts or live-satisfaction claims.

- Reconciled W02 development authority in ADR-0009, ADR-0018 and strategy:
  `sjefsharp` and the owner-authorized interactive Codex CLI may exercise
  scoped development acceptance and administration; the self-hosted runner
  receives none of that delegation. Operator acceptance, independent review,
  separate validation, adoption and activation remain distinct evidence.
  ADR-0009 retains its immutable historical origin with an exact declared
  canonical amendment; undeclared additions fail inventory validation.

- Clarified Architecture #11 / W01: the factory is a product and acceptance
  subject. Proposed Milestone A requires useful governed self-development
  across seven target surfaces; Milestone B adds real independent-product
  ownership, reuse, and observed usefulness. Administrative bootstrap and
  successful checks alone cannot establish either milestone. Strategy and
  goals remain proposed, with active delivery gated on admitted safety and
  authority rather than prior independent-product delivery.

- Amended ADR-0004 and ADR-0007 with managed workspace ownership, safe exact-tip cleanup, sibling worktree topology and failure-safe artifact teardown; registered AP-003 and QR-012, with profile rollout retained as implementation debt (Architecture #7).

- Amended ADR-0022 with recovery for ambiguous Neon writes, a scheduled
  GitHub App failed-delivery reconciler, and durable controller idempotency.
  GitHub does not automatically redeliver failed webhook deliveries; the
  amendment keeps event bodies and credentials out of Neon.

- Renamed the twelve arc42 chapter files to the documented `NN-title.md`
  pattern and routed all Architecture decision families through the shared
  MADR base structure.

- Centralized all 19 active ADRs, ADP-0001, and ADD-0001 in Architecture
  Authority as the proposed canonical text set. Preserved
  bounded-context metadata, routed semantic review through evidence-backed
  context steward repositories, and recorded imported and differing historical
  source hashes without a second prose projection.
- Added issue-linked ADR scope review before each non-draft Architecture release
  and at least annually, with explicit triggers and evidence fields. Each formal
  ADR/ADP/ADD gets an organization-wide, cross-context, or context-specific
  proposed scope; local candidates are marked local-only or promoted, with
  consumer impact and steward review status recorded for human semantic review.
  Durable one-context architecture decisions may be promoted without claiming
  cross-context impact; routine or transient implementation details stay local.
- Bumped the Architecture release manifest to schemaVersion 2 and contract
  `4.0.0`; it pins the exact ADR/ADP/ADD decision ID set and the new artifact
  family contract while retaining the normalized sourceCommit/contentSha256
  digest algorithm. Consumers must dispatch by version and adopt it in their
  own gated phase.
- Added per-family Draft 2020-12 schemas for all authoritative and generated
  Architecture structured data, with pinned YAML, Ajv, and format packages.
- Bumped the generated ADR/Primitive index to v3. Every Primitive ADR
  reference must resolve to one local Architecture ADR; external text
  projections are forbidden.
- Updated ADR-0018 to select one organization App installation with
  `All repositories` access and an independent reviewed participant registry;
  recorded live-configuration and activation evidence gaps without changing
  App settings.
- Marked the history-preserving Architecture extraction as published after
  verifying its public `main`, merged import, and active branch ruleset.

### Removed

- Removed the copied Control Plane evidence schema and the unreferenced
  duplicate bounded-context UML model.

### Fixed

- Make release contract validation honor the existing draft, released and
  withdrawn lifecycle values. Real local Git fixtures verify source/digest binding
  in each state and reject unknown values and status-only promotion. These checks
  validate metadata; they do not supply human approval or admit a withdrawn source.

- Verified imported source bytes with `git show` at pinned source commits and
  recorded the two relative-link corrections required by relocating ADR-0008
  and ADR-0009 into the Architecture decision directory.
- Replaced the missing local architecture-decision skill link with the
  immutable canonical Primitive skill source.
