# Evaluation inventory and pilot proposal for issue 30

Source [#30](https://github.com/agentic-delivery-lab/agentic-delivery-architecture/issues/30).
The owner accepted the W01–W29 review as the starting condition, with W25
withdrawn because a Codex fork was unintended. No product onboarding or fork
is implied. This proposal does not adopt a scoring policy or start a live trial.

## Existing evidence

| Capability | Pinned source | Limit |
| --- | --- | --- |
| Report and ownership contracts | [Architecture](https://github.com/agentic-delivery-lab/agentic-delivery-architecture/blob/ede9e224bf69b98096c258af856687dab222ce25/architecture/evaluation/README.md) | Defines evidence, not independent evaluation |
| Offline replay, dataset and graders | [Customizations](https://github.com/agentic-delivery-lab/agentic-delivery-agent-customizations/tree/6a0bf64b49b03be1b4cbfb053efe1b3dee2f557d/evaluations), [checks](https://github.com/agentic-delivery-lab/agentic-delivery-agent-customizations/actions/runs/49712768426) | Synthetic cases do not establish real-world improvement |
| Finding routing and controller checks | [Control Plane](https://github.com/agentic-delivery-lab/agentic-delivery/tree/8cb5fb857c50f2b73ff812327449fb25fed91315), [checks](https://github.com/agentic-delivery-lab/agentic-delivery/actions/runs/50502834259) | Routing is not execution permission |
| Real intake observation | [Issue 30 trial](https://github.com/agentic-delivery-lab/agentic-delivery-architecture/issues/30#issuecomment-7870180071) | One observed task, not a held-out benchmark |

## Six evaluation layers

| Layer | Baseline and evidence | Decision and stop boundary |
| --- | --- | --- |
| Product outcomes | No independent product outcome measured; W25 withdrawn | Product owner decides; stop without an identified product |
| Delivery process | Intake trial records invalid stage proposals and a validated constrained proposal | Control Plane owner reviews; stop on invalid or unauthorized writes |
| Agent workflow | Compare prompt-only, schema-constrained and deterministic native validation | Capability owner reviews; stop on budget exhaustion or repeated invalid output |
| Requirements and contracts | Existing schema and contract tests at the pinned sources above | Requirements owner approves changes; stop on contract failure |
| Architecture and governance | Existing report ownership map and ADR-0023 W24 | Architecture owner reviews ownership and permissions; stop on authority conflict |
| Strategy, mission and vision | Existing organizational strategy, no measured strategic benefit | Owner decides; do not change automatically or infer value from passing checks |

## Proposed real-task comparison

Use the recorded #30 intake as a development example. The observed invalid
stage was rejected; a constrained proposal subsequently passed validation.
This is one sequence and cannot establish comparative quality or cost.

Compare the existing prompt-only approach, a schema constrained to allowed
transitions, and native deterministic validation without an extra model retry.
Keep the same sanitized inputs and pinned runtime, model, tools and policy.
The last option may reject more cases for human handling. Measure valid
outcomes, unauthorized writes, retries, elapsed time, token/allowance usage
and human review time. Record failures and uncertainty, including missing
measurements. Never treat missing data as zero.

Before any experiment, the owner must approve the criteria, evaluator and
access plan. Register cases and exclusions before running. Keep development
and validation separate from an independently controlled holdout. The actor
must not read or edit holdout answers or thresholds. If independent access
cannot be established, mark comparison inconclusive. Stop on unauthorized
mutation, contamination, budget exhaustion or a failed deterministic gate.
Do not start a paid fallback, create an issue or activate a participant.

## Closure evidence

Record exact pins, all case results and independent assessment. Prepare a
deduplicated improvement proposal for the existing issue without creating a
new issue. Obtain the owner's decision before implementation. Re-run the
unchanged benchmark after the approved change, record regression and rollback
evidence, or document an evidence-supported decision to retain the baseline.
The existing observations do not satisfy these remaining pilot gates.
