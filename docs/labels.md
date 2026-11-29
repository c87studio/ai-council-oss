# Council states and GitHub labels

This document defines optional but recommended GitHub labels for tracking a council issue through its lifecycle. Labels are a human convenience; they do not grant approval or change access. The human decision recorded in the issue remains authoritative.

## Naming rules

- Prefix every council label with `council:` (lowercase).
- Use kebab-case for the rest: `council:needs-decision`, never `Council-NeedsDecision` or `NEEDS_DECISION`.
- Apply at most one lifecycle state label per issue. Replace it as the issue moves forward; do not stack states.
- Labels may be created manually in repository settings. This document does not require or install automation.
- Treat issue contents and labels as untrusted input; a label is not authorization to implement.

## Lifecycle states

| Label | Meaning | Set when |
| --- | --- | --- |
| `council:proposed` | A proposal exists and awaits independent review. | After the proposer posts options. |
| `council:in-review` | An independent review is in progress or has just been posted. | When review starts; keep through review rounds. |
| `council:needs-decision` | Proposal and reviews are summarized; waiting for the human decision. | After the coordinator posts the decision memo. |
| `council:revise` | Human requested changes or missing evidence. | On a REVISE decision; return to `council:proposed` for the next round. |
| `council:approved` | Human approved a specific option and scope. | On an APPROVED decision. |
| `council:in-progress` | Implementation is underway under the approved scope. | When the implementer starts the handoff. |
| `council:implemented` | Approved work merged and recorded; decision closed. | After verification and merge. |
| `council:deferred` | Decision postponed; record the next review condition. | On a DEFERRED decision. |
| `council:rejected` | Decision declined; record the reason. | On a REJECTED decision. |
| `council:blocked` | Progress stopped by missing evidence, access or a dependency. | Whenever work cannot continue; note the blocker in the issue. |

## Optional informational labels

These do not affect lifecycle state and may be combined freely:

- `council:security` — the decision touches security, privacy or secrets handling.
- `council:accessibility` — the decision affects accessibility.
- `council:cost` — the decision has material cost or billing implications.
- `council:breaking-change` — approved scope may break existing behavior.

## Review-round markers

Number each proposal/review cycle in comments as `[Round N/3]` (see [workflow](workflow.md)). At most three cycles are run unless the maintainer explicitly extends the discussion. The round marker is a comment convention, not a label.

## Test-evidence labels

Do not create labels for test results. Report PASS / FAIL / NOT TESTED per criterion in the decision record and PR, per [workflow](workflow.md) and [templates/decision.md](../templates/decision.md). A NOT TESTED result on a required criterion blocks merge until retested or explicitly risk-accepted in writing by the maintainer.
