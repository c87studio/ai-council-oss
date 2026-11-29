# Council operating procedure

## 1. Prepare the issue

Use one issue per decision. State the problem, options already considered, links to authorized evidence, non-goals, constraints, budget and measurable acceptance criteria. Assign a human owner and roles. Use a private council for confidential projects.

## 2. Proposal

The proposer provides up to three viable options, recommends one and explains tradeoffs, implementation effort, risks and open questions. Distinguish inspected evidence from assumptions. No implementation is authorized merely by posting a proposal.

## 3. Independent review

A second assistant (preferably from another provider) challenges the proposal. Review correctness, safety, maintainability, cost, accessibility and success criteria as applicable. Include counterexamples and suggested tests, not merely agreement. Model diversity is not a guarantee of correctness.

## 4. Synthesis

The coordinator produces a short decision memo with 2–3 choices when feasible, key evidence, dissent and unresolved questions. Number every proposal/review cycle in comments as `[Round N/3]` so progress is auditable. Run no more than three proposal/review cycles unless the maintainer explicitly extends the discussion. If agreement remains impossible, present the disagreement without hiding it. Lifecycle states may be tracked with the optional labels in [labels](labels.md).

## 5. Human decision

An authorized maintainer records one of:

- APPROVED: selected option and exact implementation scope.
- REVISE: requested changes or missing evidence.
- DEFERRED: reason and next review condition.
- REJECTED: reason.

Verify the author is authorized using the project's normal controls. A string in an issue alone does not grant permission. If approval or access is uncertain, do not make changes.

## 6. Implementation and verification

Use the [handoff template](../templates/task.md). Create a scoped branch and PR linking to the decision. Include changed files, test commands and results, known gaps, security/privacy considerations and rollback steps. Prefer separate reviewers for code that materially affects users.

The maintainer checks results and merges only after applicable approval and CI checks. Record actual status and follow-up actions in the [decision record](../templates/decision.md). Reopen the decision if new evidence invalidates it.

## Test evidence

Report every acceptance criterion with exactly one status:

- **PASS** — the criterion was checked and the observed result meets it. Include the command or inspection and the relevant output.
- **FAIL** — the criterion was checked and the observed result does not meet it. Include evidence and treat it as a blocker.
- **NOT TESTED** — the criterion was not verified. State why (missing access, environment, time). A claim without a status is treated as NOT TESTED.

Before merge, every NOT TESTED result on a required acceptance criterion must be either retested or explicitly risk-accepted in writing by the human maintainer. Mandatory project checks (CI, required reviews, security review) cannot be waived by an AI report.

Never report PASS without observed evidence. Do not run paid services or destructive commands without authorization.

## Operating modes

- Manual: a human supplies issue context to each assistant and posts the responses.
- Authorized connector: a participating assistant reads or comments through an explicitly granted GitHub connection, within the human's scope.
- Automation: a possible future extension. This project does not provide a bot or unattended orchestration.

Minimize context and permissions. A model's ability to access a repository is not permission to disclose it in a public council. Keep API keys out of prompts and git history.

## Suggested acceptance checklist

- One specific decision, explicit non-goals and owner.
- At least one independent challenge, or a documented reason why unavailable.
- Human approval with defined scope.
- Implementation traceable to the decision.
- Test results assign PASS, FAIL or NOT TESTED to each criterion, with evidence for PASS and FAIL.
- No secrets, sensitive data or confidential links disclosed.
