# LearnMate Milestone 6 — Tutor API security gate

Status: implementation plan only. This document does not claim that authentication, persistence, or security controls have been implemented.

## Verified baseline

Reviewed against `main` at commit `4664e4f7b9fff7cf1dcca4e9cc1cf8e35fb61879` on 21 December 2026.

- `POST /api/tutor/chat` is mounted without an authentication middleware.
- The route accepts client-provided history, mistake counters, misconception arrays, recovery state, and student level. The server does authoritative answer evaluation, but these client-supplied context values can still influence evaluation/pedagogy and must not become trusted learner evidence.
- `POST /api/test/scenarios/run` is mounted without an environment or role guard.
- Rate limiting is process-local and IP-based.
- No authenticated household/learner identity or durable session ownership is established in this server file.

The reliability PR #1 is separate and remains unmerged. Its reported CI results do not verify these security requirements.

## Required implementation order

1. **Select the identity provider and consent flow.** Preferred direction: Firebase Authentication for guardians; student access must be linked to a guardian-managed learner profile. Do not invent a student identity from a browser-supplied ID. Document how guardian authority/consent and student-facing privacy notices are captured before storing identifiable learner data.
2. **Add a single server authentication boundary.** Verify signed identity tokens server-side. Resolve the household and learner from trusted records. Reject missing, expired, revoked, or incorrectly scoped identities.
3. **Enforce ownership.** Every session and evidence operation must derive household/learner ownership from the verified principal and compare it with the stored record. Never authorise by session UUID alone.
4. **Remove client authority over learning state.** The browser may send an answer and an opaque session/question reference. The server must load the current question and progression state. Ignore/reject client-supplied scores, correctness, mastery, counters, misconception history, recovery flags, or learner level.
5. **Close alternate routes.** Retire `/api/tutor/chat` if no longer required. If retained, make it use the same authenticated session engine; do not leave a parallel progression path. Restrict `/api/test/scenarios/run` to test environments or authenticated administrators.
6. **Persist only after ownership is defined.** Store sessions and learning evidence in a durable database with atomic state transitions, idempotency keys for answer submissions, and server-side timestamps. Avoid full transcript retention by default.
7. **Enforce usage server-side.** Track household usage and reserve quota atomically before paid AI calls. A process-local IP limiter is only a supplementary control, not a household quota.
8. **Add audit and deletion paths.** Log security events without logging student answers unnecessarily. Support guardian access/correction/deletion workflows and retain only records needed for the stated learning purpose.

## Acceptance tests

- Unauthenticated, expired-token, and invalid-token requests are rejected.
- Student A cannot read or mutate Student B's session, even with a guessed session ID.
- A guardian can access only learners linked to their household.
- Cross-household reads and writes are rejected.
- Forged learner/household IDs and client-supplied progression fields do not affect server state.
- Stale question IDs and duplicate answer submissions are rejected or safely idempotent.
- Legacy chat cannot bypass session ownership or progression rules.
- The scenario runner is unavailable to ordinary production users.
- Session and learning evidence survive a process restart.
- Concurrent requests cannot exceed the household quota.
- Parent reports are built only from persisted evidence for linked learners.
- Deletion/correction operations are authorised and leave an auditable outcome.

## Dependencies and release gates

- Confirmed Firebase project and server credentials, or an explicitly selected alternative.
- Agreed guardian consent, student notice, retention, correction, and deletion design.
- Database rules and server-side access tests.
- Updated CI tests, type-check, and production build.
- Independent review of the security-sensitive changes before merge.

## Out of scope for this gate

- Payment-provider integration.
- Full English/Science content expansion.
- New dashboard styling.
- Production deployment.

Preserve the existing Year 9 fractions teaching experience and server-authoritative mathematical answer validation while closing the alternate API paths.
