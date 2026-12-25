# GP Thread Bootstrap Protocol — V1 candidate
Date: 2026-12-24 JST
Status: PERSISTED DRAFT BASELINE — CONDITIONAL ADOPTION CANDIDATE
Design approval: SET-GP-OPERATION-DESIGN-REVIEW-01 (preparation only).

Activation gate: this complete-file candidate grants no authority. It becomes effective only after separate Human approval of the exact package, authorized persistence, remote readback, and explicit adoption record. Until then the previous binding rules and all STOP/HOLD remain in force. Affected roles must verify the adopted version and acknowledge before new affected work.

Read-only recovery and routing only. Stable entry candidate: docs/core/GP_THREAD_BOOTSTRAP_PROTOCOL.md. Check actual current version and Git history.

Gate A origin: fetch Personal Index README and current published Master Index, project AI_START and governing documents, history and workstream evidence; verify actual identities, current authority, local-only gaps, prior STOP/HOLD, exact approval. If Index route missing, report gap and use explicitly Human-identified GP repository as qualified fallback.
Gate B origin: one recipient-specific plain-text block containing ID/date/origin/recipient, role, objective, environment, exact approval and prohibited actions, immutable references, completed/open states, operational rules version, next safe unit and return channel. Prefer direct authorized transfer; otherwise Human transfer. Do not invent dispatch or receipt.
Gate C recipient: independently retrieve current sources, compare pinned identities and changed HEAD, recover actual state and authority, report PASS / CONDITIONAL PASS / STOP_AND_INSPECT with gaps. No execution from recovery alone. Verify common rules applicability and report conflicts. Unadopted drafts are reference only.

## Reusable handoff fields
ID/date/origin/recipient; role-first name; objective; actual environment or UNCONFIRMED; approval ID and scope; current common/project rules and adoption state; commit/path/blob; verified/reported/missing evidence; completed/open work; STOP/HOLD; prohibited actions; next safe unit; return channel.

## Operational continuity
Apply approved current rules, not copied obsolete versions. Use one recipient-specific fenced plain-text transfer if direct route unavailable. No automatic dispatch, execution, mutation or resumption. Record PREPARED_NOT_SENT until evidence of dispatch.


## Gate C alternative — candidate
After explicit adoption only, apply GOV-010 AC01–AC10 when recipient direct retrieval is unavailable. Record alternative evidence separately; retain direct retrieval limitation. No automatic resumption.
