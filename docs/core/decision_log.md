# Decision Log (GenesisPrediction v2)

Status: REVISION CANDIDATE — NOT ADOPTED. Previously adopted decisions retain their existing status; only proposed changes await adoption. Existing authority and STOP/HOLD remain. Publication, readback, explicit adoption and applicable ACK are separate gates. Preparation approval: SET-GP-OPERATIONAL-RENEWAL-01.

Purpose: Authoritative operational decision record
Last Updated: 2026-12-25 (candidate; effective date pending)
Consolidation: authority/archive/vector hierarchy applied




---

# 0. Purpose

This document records current binding decisions for GenesisPrediction v2.

It is intentionally compact. Long-form rationale, operational narrative, and historical explanation are archived separately.

```text
decision_log.md = authoritative operational decision record
decision_index.md = navigation only
docs/archive/decision_rationale/ = historical rationale / explanation
VectorDB = reference memory only
```

Core principle:

```text
decision_log must remain readable enough to govern
```

---

# 1. Authority Hierarchy

```text
analysis/ = runtime truth
docs/core/decision_log.md = operational decision authority
docs/core/decision_index.md = navigation
docs/archive/decision_rationale/ = rationale archive
Qdrant / VectorDB = reference recall only
app/static/ = display only
LABOS = deploy snapshot
```

Rules:

- Archived rationale may explain a decision but must not override the compact decision record.
- Vector recall may assist work but must not become authority.
- UI must never become a decision, translation, fallback, or computation layer.
- Missing source files or insufficient input require STOP / ESCALATE, not guesswork.

---

# 2. Consolidation Decision

## 2026-05-09 | Decision Log Consolidation

Decision: Split authoritative decisions from historical rationale.

Rule:

```text
Current binding decisions stay in docs/core/decision_log.md.
Long-form reasoning moves to docs/archive/decision_rationale/.
decision_index.md remains navigation only.
VectorDB indexes source material as reference only.
```

Reason:

The previous decision_log grew into operational memory. That made it harder to read, govern, and use as an authority source. The archive preserves history while the decision_log stays compact.

Status: adopted

---

# 3. Decision Catalog


## Governance Integration — conditional effective rules



| ID | Decision | Conditional Binding Rule | Tags |
|---|---|---|---|
| GOV-001 | Human Authority Boundary | Execution, mutation, commit, push, adoption, freeze and release require explicit scoped Human approval; recovery grants no execution authority. | authority, approval |
| GOV-002 | Common Rule Applicability | Common rules apply only after explicit project adoption of an identified version; existing project rules and STOP/HOLD prevail on conflict. | common_rules, adoption |
| GOV-003 | Amendment and Version Control | Separate incident containment, amendment proposal, approved persistence, review, adoption and role acknowledgment; no automatic restart. | amendment, version |
| GOV-004 | Bounded Work Packages | Bounded Human-approved packages are the default upon renewal adoption; retain one objective and completion boundary per unit. No repeated approval within scope; stop on anomaly or scope change. | scope, continuity |
| GOV-005 | Source and Diff Verification | AI directly retrieves authoritative originals where available; verification diffs are audit evidence only, not partial patch delivery. Verify actual local target identity before replacement. | source, diff |
| GOV-006 | Artifact Persistence | Deliver complete files, verify bytes and SHA-256 where measurable, and verify remote commit, blob and changed paths; distinguish persistence from adoption. | artifact, verification |
| GOV-007 | Role Separation | Separate preparation, dispatch, receipt, independent review and acceptance; do not invent participation. | roles, audit |
| GOV-008 | Recovery and Handoff | Use role-first names and current verified routing sources; independently recover authority and restrictions before affected work. | bootstrap, recovery |
| GOV-009 | Concise Reporting | Report findings, gaps, conflicts and required Human action; reuse verified work and avoid redundant transfers or approvals. | reporting, reuse |

| GOV-010 | GP Limited Alternative Evidence Recovery (candidate) | Only after explicit adoption, apply the scoped alternative Gate C and prospective re-acceptance conditions below. | bootstrap, evidence, adoption |

## Core Authority / Governance

| ID | Decision | Binding Rule | Tags |
|---|---|---|---|
| CORE-001 | Decision Log Role Is Authoritative Operational Record | decision_log.md records current binding decisions only; rationale and operational narratives live in docs/archive/decision_rationale/. | decision_log, authority, archive |
| CORE-002 | Decision Index Is Navigation Only | decision_index.md is a lightweight search aid; it is not authority. | decision_index, navigation |
| CORE-003 | Rationale Archive Is Historical, Not Authority | docs/archive/decision_rationale preserves long-form reasoning but does not override decision_log.md. | archive, rationale, authority |
| CORE-004 | Analysis Is Single Source of Truth | analysis/ is runtime truth; UI, vector memory, deploy snapshots, and archive must not override it. | analysis, ssot, architecture |
| CORE-005 | Docs Are Single Source of Design Intent | docs/ stores design intent; analysis/ remains runtime truth. | docs, design_intent, architecture |
| CORE-006 | UI Is Display Only | UI reads generated artifacts and displays them; it must not compute, decide, translate, generate fallback meaning, or redefine truth. | ui, display_only, architecture |
| CORE-007 | Full File Delivery Only | Partial patch delivery is prohibited; complete files are required. After formal adoption, AI verification diffs are permitted as audit evidence only. | generation, integrity, full_file |
| CORE-008 | Existing File Verification Required | Existing files must be inspected before generation; do not reconstruct from guesswork. | generation, verification, no_guessing |
| CORE-009 | Download/ZIP Workflow Required For Long Files | Long Markdown/code artifacts must be delivered as downloadable complete files or ZIP; browser manual copy-paste is prohibited. | markdown, zip, integrity |
| CORE-010 | Line Count Integrity Must Be Checked | Line counts must be checked before/after file replacement; large reductions require explicit rationale. | line_count, integrity |
| CORE-011 | Incomplete Input Guard | If required input is missing, stop or escalate rather than inventing a plausible file. | no_guessing, stop, escalate |
| CORE-012 | Archive Rationale Map Required | decision_log consolidation must include a map that explains where legacy rationale moved and how authority was preserved. | archive, consolidation, map |
| CORE-013 | Consolidation Report Required | decision_log consolidation must include a report documenting line counts, reduction rationale, archive coverage, and vector indexing intent. | archive, consolidation, report |
| CORE-014 | Legacy Decision Log Must Be Preserved | the pre-consolidation decision_log must be preserved in rationale archive before compact authority replacement is accepted. | archive, legacy, integrity |

---

## Architecture

| ID | Decision | Binding Rule | Tags |
|---|---|---|---|
| ARCH-001 | Pipeline Structure Is Fixed | GenesisPrediction follows Observation → Trend → Signal → Scenario → Prediction, with Explanation, Vector Memory, FX Decision, and History Snapshot as supporting layers. | pipeline, architecture |
| ARCH-002 | WorldDate Uses Local Date | WorldDate uses LOCAL DATE because raw news files are saved by local date. | worlddate, morning_ritual |
| ARCH-003 | Vector Memory Is Reference Only | Qdrant/vector memory is searchable reference memory; it must never overwrite analysis or become authority. | vector_memory, qdrant, reference |
| ARCH-004 | Memory Is Promoted, Not Raw | Only decisions, rules, and durable insights are promoted; raw conversations, trials, and temporary logs are not authoritative memory. | memory, promotion |
| ARCH-005 | Decision Log Is Primary Memory Source | decision_log.md is the primary source for decision memory indexing. | memory, decision_log |
| ARCH-006 | build_vector_memory.py Is Single Entrypoint | Vector memory rebuild uses build_vector_memory.py as the single rebuild entrypoint. | vector_memory, scripts |
| ARCH-007 | Reference Memory Is Compacted For UI | Reference memory passed to UI is compacted by analysis/scripts; UI must not compact raw memory. | reference_memory, ui |
| ARCH-008 | VectorDB Must Separate Authority And Rationale Memory | decision_log entries and archive rationale must be indexed as separate reference memory types and must not be treated as equal authority. | vector_memory, authority, rationale |
| ARCH-009 | Archive Recall Is Context Only | archive recall may explain history and rationale but must not override current decision_log authority. | vector_memory, archive, recall |
| ARCH-010 | Downstream Layers Must Not Feed Upstream | Later pipeline layers must not be read by earlier layers; Prediction must not feed Trend/Signal/Scenario or create feedback loops. | pipeline, dependency, feedback_loop |

---

## Language / i18n

| ID | Decision | Binding Rule | Tags |
|---|---|---|---|
| I18N-001 | Global i18n Architecture Is Analysis-Side | Translation and *_i18n generation happen in scripts/analysis; UI only selects and displays. | i18n, analysis, ui |
| I18N-002 | Language State Is Centrally Managed | LANG state is centrally managed like theme; pages do not directly own language state. | lang, theme, central_state |
| I18N-003 | UI Must Not Generate Language | UI must not translate, supplement, fallback-generate, compress, or reinterpret language content. | ui, i18n, language |
| I18N-004 | Runtime Text Must Not Compete With Static i18n | A DOM node must have one text responsibility; static labels and runtime content must not overwrite each other. | i18n, runtime_text |
| I18N-005 | Static Labels May Use Central Dictionary | Static labels may use central dictionary; dynamic runtime text must come from analysis *_i18n fields. | i18n, labels |
| I18N-006 | Prediction Output Must Preserve Structure | Prediction output must not use partial word-level translation fallback; unknown phrases remain raw unless explicitly mapped. | prediction, i18n, structure |
| I18N-007 | Scenario Labels Must Not Use Generic Translation | Scenario labels must be explicit canonical labels, not generic translation artifacts. | scenario, i18n, labels |
| I18N-008 | EN Is Internal SSOT For Language Architecture | English is the primary internal basis for generated i18n/artifacts; Japanese and Thai are supplementary display layers. | i18n, en, ssot |

---

## Prediction / Scenario

| ID | Decision | Binding Rule | Tags |
|---|---|---|---|
| PRED-001 | Prediction Must Be Last Layer | Prediction is the final decision-grade summary; it must not replace Observation/Trend/Signal/Scenario. | prediction, architecture |
| PRED-002 | Scenario Engine Must Produce Causal Branches | Scenario output must be causal, branch-readable, and monitoring-linked, not template text. | scenario, causal, branch |
| PRED-003 | Scenario Drivers Must Be Cause-Oriented | Scenario key_drivers must contain causes, not outcomes, state labels, or scenario names. | scenario, drivers, cause |
| PRED-004 | Prediction Must Be Decision-Grade | Prediction must be a decision-grade conclusion, not a scenario restatement. | prediction, decision_grade |
| PRED-005 | Prediction Drivers Are Limited And Cause-Oriented | Prediction key_drivers should be short, limited, and cause-oriented. | prediction, drivers, cause |
| PRED-006 | Monitoring Priorities Follow Branch Logic | Monitoring priorities must preserve decision flow and branch logic, especially escalation and persistence before stabilization. | prediction, monitoring, branch_logic |
| PRED-007 | Scenario Driver Canonicalization Excludes Scenario Labels | Scenario labels such as base_case/best_case/worst_case must not enter driver canonicalization. | scenario, canonicalization |
| PRED-008 | Scenario Transmission Is Deterministic Per Branch | Scenario transmission chains must be deterministic and branch-specific. | scenario, transmission |
| PRED-009 | Scenario Narrative Uses Structured Drivers | Scenario narrative must be built from structured drivers, not raw tags. | scenario, narrative |
| PRED-010 | Scenario Narrative Outcomes Align With Branch Outcomes | Scenario narrative outcomes must align with branch expected outcomes. | scenario, outcomes |
| PRED-011 | Internal Scenario Tokens Are Snake Case | Internal scenario/transmission tokens must use snake_case. | scenario, tokens, snake_case |
| PRED-012 | Scenario Carries Invalidation Conditions | Scenario branches must carry invalidation conditions. | scenario, invalidation |
| PRED-013 | Scenario Engine Final Polish Is Baseline | The production-ready scenario baseline is causal branches + deterministic transmission + aligned narrative + snake_case tokens + invalidation. | scenario, milestone |

---

## Explanation

| ID | Decision | Binding Rule | Tags |
|---|---|---|---|
| EXPL-001 | Explanation Is Mirror Of Prediction | Explanation mirrors prediction and must not reinterpret it or create new truth. | explanation, prediction, mirror |
| EXPL-002 | Watchpoints Must Not Mix Layers | Prediction monitoring_priorities take precedence; explanation must not mix scenario/signal watchpoints when prediction watchpoints exist. | watchpoints, explanation, prediction |
| EXPL-003 | Explanation Fields Mirror Prediction Fields | drivers, monitoring, implications, risks, and invalidation must mirror prediction fields directly. | explanation, mirror, structure |
| EXPL-004 | Explanation May Clarify Reading Only | Explanation may structure reading guidance and misread prevention, but must not add new causes, risks, or watchpoints. | explanation, no_new_truth |
| EXPL-005 | Explanation Drivers Are Pure Prediction Mirror | explanation.drivers mirror prediction.key_drivers / prediction.drivers without extra why/impact reconstruction. | explanation, drivers, mirror |
| EXPL-006 | Explanation Core Fields Are Pure Prediction Mirror | Explanation core fields mirror prediction directly without structured reinterpretation. | explanation, core_fields, mirror |

---

## Operations / Deploy

| ID | Decision | Binding Rule | Tags |
|---|---|---|---|
| OPS-001 | Deploy Target Is Snapshot | LABOS is a distribution snapshot; Git + analysis/data remain authoritative. | deploy, labos, snapshot |
| OPS-002 | Deploy Is Full Replacement | Deploy must fully replace target state and must not overlay stale files. | deploy, full_replacement |
| OPS-003 | Deploy Must Be Target-Isolated | Deploy must only operate inside the intended LABOS target and must not affect other hosted sites. | deploy, conoha, safety |
| OPS-004 | Deploy Payload Self-Deletion Guard | Cleanup logic must not delete the deploy payload before extraction. | deploy, payload, guard |
| OPS-005 | Deploy Verification Must Follow Deploy | Deploy success is not final; verify_deploy.py/local-vs-public comparison must pass. | deploy, verify |
| OPS-006 | Morning Ritual Chain Is Formal | Morning Ritual → post checks → deploy → verify is the formal end-to-end operational chain. | morning_ritual, deploy, verify |
| OPS-007 | Build And View Environments Are Separated | Home/build PC generates analysis/data; company/view PC consumes and verifies only. | environment, build, view |
| OPS-008 | Company PC Must Not Regenerate Analysis/Data | Company PC must not run Morning Ritual or regenerate analysis/data. | environment, no_build |
| OPS-009 | analysis/data USB Sync Is Valid Transport | Whole analysis/data sync from build environment to view environment is valid; do not regenerate on view side. | sync, transport |
| OPS-010 | Git Restore Is Destructive Rollback | git restore is destructive rollback and must only be used after explicit rollback decision. | git, restore, rollback |
| OPS-011 | Detached HEAD Work Is Not Trusted Final State | Detached HEAD work is not final until returned to main and committed/stashed intentionally. | git, detached_head |
| OPS-012 | Local Cache Failure Is Operational Incident | fastembed/local cache failures are operational incidents, not architecture failures. | cache, fastembed, incident |
| OPS-013 | Automation Must Expose Phase Status And Exit Code | Unattended automation must expose per-phase OK/FAIL/SKIP and unified final exit code. | automation, status, exit_code |
| OPS-014 | Vector Rebuild Self-Healing Is Valid | WARN → rebuild → re-check → OK for vector freshness is valid self-healing behavior. | vector_memory, self_healing |
| OPS-015 | Dirty Repo Guard Enforced | Run scripts must execute on a clean working tree. | git, dirty_guard |
| OPS-016 | Pre-Run Commit Required | Commit before run is mandatory to satisfy dirty guard and preserve reproducibility. | git, commit, operations |
| OPS-017 | PowerShell Switch Parameters Do Not Receive Boolean Values | PowerShell switch parameters are enabled by presence and must not receive explicit boolean values. | powershell, switch |
| OPS-018 | Cross-Platform PowerShell Prefers pwsh On Core | PowerShell Core environments must dynamically resolve pwsh instead of powershell. | powershell, github_actions |
| OPS-019 | NoLLM Morning Ritual GitHub Actions Trial Succeeded | NoLLM GitHub Actions workflow can support iPad-driven LABOS updates when SSH restrictions are resolved. | github_actions, nollm, labos |
| OPS-020 | Deploy Verify Is Technical, Not Semantic Truth | verify_deploy.py confirms deployed artifacts match local artifacts; it does not prove that generated meaning, dates, or pipeline logic are correct. | deploy, verify, semantic_integrity |

---

## Data / Analysis

| ID | Decision | Binding Rule | Tags |
|---|---|---|---|
| DATA-001 | Sentiment Output Is Semantic | Sentiment output includes theme_tags, signal_tags, risk_drivers, and impact_tags for Prediction/Scenario use. | sentiment, semantic |
| DATA-002 | World View Summary Is Structured First | World view summary derives from structured summary, not malformed upstream free text. | world_view, summary |
| DATA-003 | Prediction Uses Semantic Analysis Fields | Prediction consumes semantic analysis fields, not score-only sentiment. | prediction, semantic |
| DATA-004 | Daily Summary Is Count-Based | daily_summary_latest summary must be derived from count-based structured fields and not contradict today.count. | summary, count |
| DATA-005 | Health Output Path Matches SSOT Path | build_data_health.py output must align with analysis/health_latest.json when guards verify that path. | health, ssot, path |
| DATA-006 | World Latest Pointer Must Sync During News Publish | Publishing daily world news must synchronize data/world_politics/analysis/latest.json with the dated raw source so downstream view/global status artifacts do not drift to stale as_of dates. | world_politics, latest_pointer, as_of, publish |
| DATA-007 | Dated Raw Source Is Authority Over latest.json | When a dated raw world news source exists for the requested/local date, pipeline truth selection must prefer the dated source over analysis/latest.json to prevent stale as_of drift. | world_politics, authority, latest_pointer, stale_prevention |

---

## UI / Public Release

| ID | Decision | Binding Rule | Tags |
|---|---|---|---|
| UI-001 | UI Must Not Silently Mask Missing Data | Missing data must be visible as loading/missing/unavailable, not hidden as normal output. | ui, missing_data, silent_failure |
| UI-002 | Release Requires Analysis Completeness | Deploy/release requires necessary latest JSON and *_i18n keys; UI fixes must not cover incomplete analysis. | release, analysis, completeness |
| UI-003 | Digest Summary i18n Generated In Analysis | Digest summary_i18n is generated in analysis and displayed by UI only. | digest, i18n |
| UI-004 | Prediction History Syncs To Data Layer For UI | Prediction history must be synced to data layer paths needed by the UI distribution. | history, data_layer, ui |
| UI-005 | Local Server And Distribution Are Distinct | Local dev server structure and dist/deploy structure must not be confused. | distribution, local_server |
| UI-006 | UI 404 Debug Starts From Distribution Layer | UI 404 issues must be debugged from distribution/build output before page logic. | ui, debug, distribution |
| UI-007 | GUI Final Audit Completed | GUI final audit established the public UI baseline. | ui, audit |
| UI-008 | Pre-Deploy Payload Freshness Check Required | Deploy payload must be checked for freshness before deployment. | deploy, payload, freshness |
| UI-009 | Favicon And OGP Handling In Static Deployment | Static deploy must preserve favicon and OGP asset paths. | seo, ogp, favicon |
| UI-010 | Home Is Route-First Public Landing Page | Home must guide users to Digest, Overlay, and Prediction as route-first public landing page. | home, landing, public |
| UI-011 | Prediction Static Text Resolves Locally | Prediction page static labels resolve from page-local UI_TEXT when required, not conflicting shared runtime routing. | prediction, ui_text, i18n |

---

## Policy / Public Content

| ID | Decision | Binding Rule | Tags |
|---|---|---|---|
| POLICY-001 | News Content Must Not Be Reproduced In Full | GenesisPrediction summarizes and links news; it must never reproduce full articles or large source text. | news, copyright, policy |
| POLICY-002 | Formal Rule References and Decision Indexing (renewal candidate) | Record binding decisions and exact adopted external rule references in decision_log; index them without duplicating normative text. | policy, decision_log |

---

## Thread Governance

| ID | Decision | Binding Rule | Tags |
|---|---|---|---|
| THREAD-001 | Thread Objective Freeze And Completion Boundary | Each thread must freeze objective and completion boundary to avoid infinite expansion. | thread, scope, completion |

---

# 4. Archive Reference

Historical rationale archive:

```text
docs/archive/decision_rationale/legacy_decision_log_2026-05-09.md
docs/archive/decision_rationale/decision_log_consolidation_map.md
docs/archive/decision_rationale/decision_log_consolidation_report.md
docs/archive/decision_rationale/decision_log_rationale_archive_2026-05-09.md
```

Use archive only for:

- why a decision was made
- historical reconstruction
- audit trail
- context when updating a current decision

Do not use archive as:

- current authority
- UI source
- analysis truth
- replacement for current decision_log entries

---

# 5. Maintenance Rules

1. Add new decisions as compact rows in the relevant section.
2. Put long rationale in `docs/archive/decision_rationale/` when needed.
3. Update `decision_index.md` with one navigation entry per decision.
4. Rebuild VectorDB after decision_log/index/archive updates when the project workflow requires it.
5. Keep entries short enough for humans and AI to govern from them.
6. When an incident reveals a new architectural constraint, record the compact binding rule here and place long incident narrative in archive only if needed.

---

END OF DOCUMENT


## Governance conflict resolution — conditional effective text

1. GOV-004: use bounded Human-approved work packages as the default; retain one objective and completion boundary per unit, with stop on anomaly or scope change. No repeated approval within scope. The one-turn/one-task default is retired only upon adoption of this renewal.
2. GOV-005: complete-file delivery remains mandatory; AI comparison diffs are audit evidence only, never replacement patches.
3. GOV-005: direct retrieval may replace Human file supply only after adoption and verified repository, commit, path, blob and actual target identity; otherwise stop affected work.
4. GOV-001/003/008: recovery is read-only diagnosis and preparation; OPS-010, OPS-014 and OPS-016 remain unchanged. OPS-014 vector self-healing is technically valid but does not itself authorize rebuild, deletion or mutation; stop the affected operation if applicable authority is absent. Pre-run commit requirement grants no commit or execution authority. No automatic restoration or restart.
5. GOV-002/003: common rules require explicit adoption of identified version and scope in Decision Log; amendments require separate approval, persistence verification and adoption. Existing restrictions prevail.
6. GOV-007/008: each role records actual receipt, role, approval ID, source version and residual restrictions. Preparation is not dispatch, receipt, independent review or acceptance.




## GOV-010 — GP limited alternative evidence recovery (candidate)
Direct retrieval remains the default. Only after separate Human approval, verified publication and explicit adoption of this exact GP amendment may an affected recipient unable to retrieve GitHub use the following alternative Gate C. This is a GP-only scoped exception to recipient direct retrieval under C03, C06, common amendment/adoption item 6, GOV-005–008 and the GP transition clauses; it does not change the common rules themselves or waive remote readback.

AC01 Record the unavailable direct route and affected scope. AC02 Coordinator directly verifies current repository/branch, HEAD, commit/parent, paths/blobs, changed paths and relevant history. AC03 Bind complete originals, bytes, SHA-256, Git blobs, acquisition identity/time, scope, adoption and remote evidence in a manifest; distinguish measured, reported and missing evidence. AC04 Recipient independently checks fixed originals and identifiers. AC05 Independent audit checks identity with reviewed originals or limited differences and evidence consistency. AC06 Verify adoption and effective-time evidence. AC07 Recipient confirms applicable rules, authority and restrictions. AC08 Coordinator integrates evidence and records limited acceptance. AC09 Record actual recipient ACK — ALTERNATIVE EVIDENCE VERIFIED only after all applicable gates and adoption; never label it direct retrieval. AC10 New affected work requires applicable Human approval and all start conditions.

Coordinator checks current HEAD at acceptance and before new affected work; changed HEAD, rules, scope, authority, STOP/HOLD or stale evidence require impact review, not automatic full re-review. Missing mandatory evidence, mismatch or conflict stops affected work. One remote acquisition source is a concentration risk; audit checks consistency, CPS manages originals, RCS tracks gates. No claim of multiple independent remote acquisitions. No inference of ACK, no automatic execution, release or cross-project application.

Historical activation timestamp exception candidate: preserve the original adoption record and mark unrecoverable exact time UNCONFIRMED. Never substitute commit, notification, ACK or current time for that historical time. Sequence: (1) Human approves the exact amendment; (2) authorized publication and Coordinator remote verification of the amendment; (3) separate explicit Human adoption, verified adoption record and confirmation of the amendment’s own prospective effective conditions, without requiring recipient AC06 or the future re-acceptance evidence; (4) under separate Human approval, Coordinator performs fresh remote acceptance and captures actual JST time and its source; (5) record that already captured time in successor evidence, separately recording its persistence and remote verification completion time, and verify the saved evidence remotely; (6) evaluate AC06 and all applicable recipient gates, obtain actual ACK and assess new-work eligibility only after all required gates and applicable Human approval. Fresh acceptance is prospective only; historical uncertainty remains. No retroactive authorization. This candidate does not itself close LR-F02/LR-F03 or grant authority.


## GOV-010 — time evidence supplement (candidate)
Only after separate explicit adoption, the following narrow exception applies to the already persisted GP_PROSPECTIVE_REACCEPTANCE_EVIDENCE_V1.md (blob c6e85187dee75b1ce9fe8c5e92c3bf81864baf15). Its historical Human save and remote response completion times remain UNMEASURED; the historical activation time remains UNCONFIRMED. No inferred or substituted timestamps. For this record only, AC06 may be satisfied prospectively if the coordinator verifies current HEAD, exact record and adoption blobs, authorized sole-path addition and ancestry, recorded fresh acceptance time/source, independent fixed-original checks and audit consistency, and records a new timed remote readback with explicit observation semantics. The coordinator must record the missing times, evidence limitations and reason for acceptance; this is not a finding that missing timestamps were recovered. Any mismatch or missing other mandatory evidence stops affected work.
For subsequent saves, record the actual persistence observation and remote verification completion observation separately, with clock source and precision; distinguish actual event times from observation times. Capture observations contemporaneously and preserve them in the next applicable evidence record, without requiring an infinite chain of self-timestamping records. Missing required observations in future operations stop affected acceptance; this one-record exception does not extend to them. AC08–AC10, actual recipient ACK, separate Human work approval, all STOP/HOLD and technical rules remain mandatory. No automatic closure or retroactive authority.

## GOV-011 — Project source transition (renewal candidate)
Upon explicit adoption, permanent Project-source memory management is retired as an authority model. Existing registrations remain temporarily available until dependency clearance and separate removal approval. GitHub remains authority. Project sources are proposed temporary shared staging, subject to bounded trial and recipient verification. Registration is not receipt or ACK. Preserve GOV-010 and all technical rules. Proposed transition gates are specified in docs/core/GP_TEMPORARY_SHARING_DESIGN_V1.md (new draft target; not adopted).

## GOV-012 — Temporary Workspace Lifecycle (candidate, NOT ADOPTED)
Upon separate valid adoption, apply TWL01–10 in docs/core/GP_TEMPORARY_SHARING_DESIGN_V1.md. Supersede GOV-011 routine separate removal mechanics only for designated staging with current READY and standing scoped Human approval. Legacy migration requires separate batch approval. Preserve GOV-010, exact evidence, Human Authority Boundary and all STOP/HOLD.

## GOV-013 — Emergency thread recovery supplement (candidate; NOT ADOPTED)
Only upon separate Human approval, verified persistence of the exact adoption record and references, and explicit prospective coordinator activation, adopt GP_EMERGENCY_THREAD_RECOVERY_TEMPLATE_V2.md (blob b8b9574970a01ead6e433d7f8fdbb43061982e65; publication commit 68ca4ec95c113ff4fb9952a41492d656e9674c88) solely as a GenesisPrediction emergency recovery supplement. Ordinary Bootstrap V2 and existing adopted rules prevail. No new authority, technical qualification, research restart or protection release. Applicable role ACK is required before operational use. See GP_EMERGENCY_THREAD_RECOVERY_ADOPTION_RECORD_V1.md.


## GOV-014 — Human-root Emergency Authority Charter (HEAC) V1 candidate; NOT ADOPTED
This proposed GP-only foundational governance choice is not an existing coordinator-authorized recovery or a claim that GOV-013/AC06 is satisfied. It becomes operational only after explicit separate Human constituent choice and exact publication, independent review, separate adoption, verified prospective effect event and required actual ACK/evidence gates in HEAC03/09. Until then retain existing rules and R7. Exact normative candidate: docs/core/GP_HUMAN_ROOT_EMERGENCY_AUTHORITY_CHARTER_V1.md; Bytes 17466; SHA-256 b49f77f38e507f7807942fd8ca4da80bfe0b3703352261f04eaefceb131f9e65; Git Blob 4d1e573ab5dcd0616aa771e235f274f9b5d8955e. Record forms (not evidence): docs/core/GP_HUMAN_ROOT_EMERGENCY_AUTHORITY_CHARTER_RECORD_FORMS_V1.md; Bytes 5702; SHA-256 34e2ec03b9f090729c9f0fce8e50d191817d2d31c4152581c74616268ef6a1c2; Git Blob 83335bc4397bb615bc39a69c8a60dfb0e6c73206. Only HEAC06 specifies limited prospective priority for the charter's own enactment and declared new emergency authority-only incident; existing GOV-001/003, GOV-010 ordinary use/time exception, GOV-011/012, GOV-013 ordinary supplement and technical protections otherwise preserved. Old ER08 STOP_AND_INSPECT and old AC06 MATERIAL RESIDUAL OPEN remain; no automatic Gate A/C, transfer, research, mutation, cleanup or release. See actual separate adoption and operational eligibility evidence before use. No authority from publication or this reference alone.
