# Example: Prevent duplicate expense records

This is a fictional demonstration, not a report of production usage or tests.

## Issue

A small expense tracker accepts repeated submissions when a user double-clicks Save. Goal: one intentional submission creates at most one record. Constraint: do not change unrelated screens.

## Proposer (illustrative)

Option A: disable Save while the request is pending. Low effort but cannot prevent retry duplication after a timeout.
Option B: use an idempotency key per intentional submission and enforce uniqueness at the persistence layer. More work, handles repeated requests.
Recommend B with a pending state for feedback.

## Independent review (illustrative)

A client-only guard does not address concurrent requests or app restarts. The key must remain stable across retries, but change for a deliberately new expense. Test two concurrent submissions, timeout/retry and two distinct expenses of equal amount.

## Coordinator summary (illustrative)

Recommend option B. Scope: submit handler and persistence uniqueness only. No changes to other UI or expense categories. Risk: migration and retry behavior. Human must decide whether schema migration is acceptable.

## Human decision (fictional)

APPROVED: option B with an explicit migration and rollback plan. Scope as stated above.

## Implementation handoff

- Two concurrent requests with the same key persist one record.
- Retrying after a timeout with the same key persists one record.
- Two intentional submissions with different keys persist two records.
- Document migration and rollback.
- Link the PR to the issue.

## Verification

No code was executed for this example. All test results are **not run**. A real implementation must supply evidence before claiming success.
