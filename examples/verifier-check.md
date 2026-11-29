# Example: Verifier checks an implementation

This is a fictional demonstration, not a report of production usage or tests. It continues the expense-tracker decision from [meeting.md](meeting.md): option B (idempotency key) was approved with a scoped migration.

## Approved scope (fictional)

- Submit handler generates one idempotency key per intentional submission and retries reuse it.
- Persistence layer enforces uniqueness on `(user_id, idempotency_key)`.
- No changes to other screens or expense categories.

## What the verifier does

1. Reads the approved decision and the handoff acceptance criteria.
2. Reads the full diff content (`git diff main...feature/idempotency-key`), not just file statistics, to check for changes outside scope.
3. Runs only authorized, non-destructive tests in the project's existing test setup.
4. Reports each criterion as PASS, FAIL or NOT TESTED with observed evidence.
5. Lists blockers separately from suggestions; does not merge.

## Verifier report (fictional)

| Criterion | Status | Command / inspection | Observed result |
| --- | --- | --- | --- |
| Two concurrent requests with the same key persist one record | PASS | `pytest tests/test_expenses.py -k concurrent` | `1 passed`; both requests returned the same record id |
| Retrying after a timeout with the same key persists one record | PASS | `pytest tests/test_expenses.py -k retry` | `1 passed`; second attempt returned existing record |
| Two intentional submissions with different keys persist two records | NOT TESTED | — | Implementer added no test; manual check not authorized in this environment |
| No changes to unrelated screens/categories | PASS | Read full diff `git diff main...HEAD` | Only the submit handler and repo uniqueness constraint changed; no UI or category code appears in the diff content |
| Migration documented with rollback | FAIL | Read `docs/migration.md` in PR | Rollback section missing; blocker until added |

## Outcome

- The FAIL on rollback documentation is a **blocker**: the PR returns to the implementer with `council:revise`-style feedback on the PR (scope unchanged).
- The NOT TESTED criterion **blocks merge** until it is retested or the human maintainer explicitly accepts the risk in writing. Mandatory project checks (CI, required reviews) cannot be waived by an AI report.
- The verifier explicitly states which commands it ran and which it could not run (e.g., device/emulator tests, paid services).

## Anti-patterns this example rejects

- Claiming "all tests pass" because the implementer's PR description says so — only observed results count.
- Marking a criterion PASS after reading the code without running or inspecting the behavior.
- Silently expanding scope (e.g., "while I was there I also refactored the category picker") — out-of-scope changes are reported as findings.
