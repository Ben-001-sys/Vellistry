---
id: VEL-RES-MVP-COURSE-CORRECTION-20261206-001
title: MVP execution rebaseline research and implementation handoff
type: bounded-implementation-sequencing-research
status: proposal-not-implementation-or-owner-gate-acceptance
created_at: 2026-12-06
updated_at: 2026-12-06
author: ChatGPT-coordinator
owner: project_owner
version: 0.1.0
sources:
  - docs/requirements/MVP-SCOPE-DECISION-2026-10-09.md
  - docs/requirements/MVP-USER-JOURNEYS-AND-ACCEPTANCE-2026-10-09.md
  - docs/plans/VEL-IMPLEMENTATION-MASTER-PLAN-2026-10-11.md
  - docs/plans/VEL-PLAN-06-MVP-PLANNING-REVIEW-CLOSEOUT-2026-10-11.md
  - docs/plans/VEL-PLAN-03-UX-NAVIGATION-STATES-2026-10-11.md
  - docs/agent-workflow/IMPLEMENTATION-TASK-DEPENDENCIES.yaml
  - docs/reports/VEL-IMP002-LOCAL-WORKSPACE-0047.md
  - docs/reports/VEL-IMP003D-DURABLE-DRAFTS-0075.md
  - docs/reports/VEL-SUPABASE-WORKSPACE-READINESS-0054.md
  - docs/reports/VEL-REAL-AUTH-HANDOFF-0061.md
  - apps/api/src/modules/app.module.ts
  - apps/api/src/modules/workspace/workspace-persistence-port.ts
  - apps/web/package.json
  - https://nextjs.org/blog/november-2026-security-release
  - https://supabase.com/docs/guides/auth/signout
  - https://supabase.com/docs/guides/auth/sessions
---

# Vellistry — MVP execution course correction: research and bounded handoff

## Authority and evidence boundary

**FACT (read-only repository and public-source assessment, 2026-12-06):** On inspection, `main` was `e0468ed756d4910ddee71a822f36945f91d99704` with tree `6fd632cc8b6bccb614ac9b8de505964711183761`; PR #141 was Ready but OPEN/unmerged at `e29f45433b7a971852f8c3fc9d3aa4b4a7647286`. There are extensive contracted and tested authoring components, but no production Book → Chapter → Tiptap → protected save end-to-end path. No live Supabase, secret, private manuscript, deployment or runtime probe was accessed in this assessment.

**OWNER MESSAGE (2026-12-06):** The owner requested research, immediate correction and continued implementation. The present GitHub source write is attributed to the ChatGPT coordinator and limited to **inert research/triage documentation**, explicitly permitted by the existing PR-COMPLIANCE.md exception. It is not a Codex code implementation, immutable ContextPack, G_DESIGN/G_CODE gate grant, hosted authorization or merge approval. Any operative implementation must use the existing per-task permission / Codex / committed-ContextPack / ExecutionBundle / independent review / exact-head CI / owner-merge process. No prior decision or historical state is superseded by this research report.

## Conclusion

**INTERPRETATION:** Vellistry does not need a scope reset or a stack replacement. The course correction is one of execution *sequencing*: stop treating isolated application safety experiments and governance-document completion as proof that an author can complete the Stage A writing journey; deliver a small number of user-visible vertical author workflows while continuing production-security investigations in a separately gated lane.

The accepted eight areas M1–M8, the Stage A → Stage B+ → initial public MVP strategy, owner-selected Next.js/NestJS/Supabase/Tiptap stack and the 11 journey IDs remain unchanged.

## Actual roadmap comparison

| Accepted phase | Verified bounded evidence | What is not proven |
| --- | --- | --- |
| PLAN-01..06 | Product scope and engineering/UX/test/agent documents prepared | Global design/code gate acceptance is not established merely by document existence |
| IMP-001 Book Library | Authenticated Library, title-only BFF/Nest creation, synthetic author-switch and local RLS cases | Complete production/housed Auth, session semantics, full named user journey |
| IMP-002 Workspace | Task0047 local-only chapter organizer with stable IDs, reorder and notes; actual browser and contract checks | Production route, durable chapter/notes mutations, cross-account hosted acceptance |
| IMP-003a Manual editor | Tiptap manual editing, formatting, search and Chromium contracts | Normal navigable production editor flow and actual author usability |
| IMP-003b Durable accepted revisions | Testable CAS/operation journal and local IndexedDB recovery; disposable PG/HTTP/Chromium evidence | Registered live protected save port, production principal/session/SQL authority, complete cross-device recovery |
| IMP-004a/b Portability | Bounded conversion and restore research | Supported actual author-facing TXT/DOCX/project archive and clean restore |
| IMP-005 / IMP-006 | Temporal Story Profile source and owner-approved 134-alias rules direction | Integrated writer-facing profiles and certified installable original guidance pack |
| IMP-007 / IMP-008 | Optional OpenRouter-first BYOK and reversible-proposal design; synthetic contracts | Real provider integration and end-to-end protected Accept/Reject/Undo |
| VAL-001 / Pilot / Release | Substantial unit/disposable-browser/PG CI | All 11 journeys accepted, real-author studies, hosted privacy, operational restore or public release |

These are **qualitative statuses**, not percent completion. The accepted 149 MVP-included feature IDs are not 149 completed feature tests. Real integration is verified only when exact-source test artifacts observe the entire journey.

## Course correction A — Stop the security warning from becoming normal

**FACT:** `apps/web/package.json` pins `next` to `16.4.1`. Task0081 local evidence separately recorded a `SecurityFatalError`/security warning and an unchanged retry PASS. The framework release on 2026-11-03 identifies `16.4.5` as the patched Next.js 16.4 release for seven advisories (see official vendor source above). The 2026-12-02 16.5.0 feature release is also available as of this assessment, but a later version number alone does not certify compatibility or applicability of future advisories. Do not claim a successful build is a security fix.

**PROPOSED P0 scoped implementation:** Separate Codex Task, fresh unique Task/CP/EB; inspect exact applicable Next.js advisories and installed lockfile/dependency graph, select a supported patched stable target after risk/compatibility review, pin manifest and `pnpm-lock.yaml` together using the repository's pnpm 10.18.0 toolchain, then run a frozen install, Next/Nest build and typecheck, auth/library/workspace regressions, mandatory real browser, PG/restore and trusted CI. Preserve original failed notice. No migration, hosting, credentials or other dependency sweep. If the registry/locked runtime is unavailable, report BLOCKED rather than fabricate a lockfile update. Future 2026-12 security announcements must be assessed when released, not pre-certified.

## Course correction B — Deliver a vertical AI-OFF authoring path, not another isolated UI contract

**PROPOSED P1 scoped implementation (first product checkpoint):**

1. From a verified synthetic/disposable author session, navigate existing `/books` to an owned `/books/[bookId]` organizer and `/books/[bookId]/chapters/[chapterId]` manual Tiptap view, following approved UX/terminology; do not introduce a second Auth authority.
2. Reuse Task0047 chapter organizer and existing editor/recovery source; keep stable chapter IDs, focus/keyboard behavior and account/book/chapter partitioning.
3. Until server authority is approved, label all chapter data and local drafts **test-only / device-only / not server-saved**. Do not present a synthetic in-memory adapter as durable storage or expose it on a production route in a way users could confuse for a real manuscript service.
4. Prove a 500+ word manual session, formatting and undo, chapter navigation, A→B account switch, foreign book denial, late responses, local interruption and recovery. Test with no AI key.
5. Use a separate production-persistence gate rather than silently swapping a mock adapter for a real backend. VEL-JRN-001/002 remain NOT_RUN as full product acceptance until the actual route and persistence contract are genuinely exercised.

**PROPOSED P1 durable-persistence checkpoint:** Owner-select PRINCIPAL, SESSION, GATEWAY, TRANSPORT, PACKAGING and RECONCILIATION trust boundaries. Register reviewed Nest ports/controllers and restrictive SQL only through separate task/path approvals. Demonstrate same-user session-liveness protection as required by selected policy, atomic chapter CAS with receipt, idempotent lost-ACK resolution, stale two-tab conflict, reload/reopen, and direct database grant/RLS denial, using disposable authentic Auth/PG where permitted. The integrated legacy SQL privilege job is historically SKIPPED, not PASS. No hosted work follows from local success.

## Course correction C — Continue security in parallel without unsafe shortcuts

**FACT:** Local K2B evidence showed an old, signed-out same-author access JWT could still read that author's synthetic book through direct PostgREST while Nest returned 401; this is NOT cross-author leakage. Supabase's current docs confirm already-issued access JWTs generally remain valid until expiry even after signout; `auth.sessions` absence can prove signout but presence alone does not prove session still valid under all timeouts.

**PROPOSAL:** Complete reviewed offline G2/G4 tooling only with explicit new executable scope; independent exact runner review and owner-only G3 environment remain required before later hosted probing. G1 YES/YES/YES was accepted as owner self-attestation only. G2–G4/N-12 remain BLOCKED; OR01–OR10, R01–R08 and three hosted PRINCIPAL observations remain NOT_RUN. No JWT/JWKS/SQL/Auth calls, MFA changes or production policy modifications under this report. S1/S2/S3 remain owner decisions; do not automatically select Nest-only or active-session RLS.

## Course correction D — Stage A and usability evidence

Once protected chapter writes are accepted in their proper environment, finish IMP-004a basic TXT/DOCX interchange; distinguish early local draft TXT escape hatch from authoritative complete-book backup. Implement manually editable character/thread profiles before author-assisted profile extraction. Complete versioned portable restore only when approved profiles/rules state exists; maintain honest limitations.

Run a small consent-based author evaluation using invented manuscript material or Figma screens before feature completeness. Evaluate navigation, chapter drafting, save-state comprehension, recovery, export and AI-off usability. These are research sessions, not a private-data production pilot or complete G_DESIGN acceptance. Preserve the actual 11-journey acceptance definitions and negative cases.

## Proposed execution order and distinct task boundaries

| Order | Suggested handoff | Gate and proof |
| --- | --- | --- |
| 0 | Review/merge PR #141 independently (not authorized here) | Exact head/tree, distinct review, actual Ready CI and separately approved merge |
| 1 | P0 Next.js dependency remediation | New Task/CP/EB and source-bound app/security/PG/browser CI; no hosting |
| 2 | P1 non-production vertical AI-off route | Owner-scoped Codex task; real browser and identity/scope negatives; no false persistence |
| Parallel | G2/G4 offline tooling | New approved executable scope; OR cases actually executed, hosted access remains separately gated |
| 3 | P1 protected revisions and authoritative sessions | Separate approved Auth/SQL/transport tasks; local real Auth/PG first |
| 4 | Stage A portability/manual profiles | Real edit/export/restore/reopen; genuine external UX validation |
| 5 | Stage B+ Rules/AI/review | Original source pack approval, consent, BYOK route, safe proposal CAS/Undo |
| 6 | VAL-001/Pilot/Release | Eleven integrated journeys, security, recovery, author studies, ops and explicit owner release gates |

The P0 dependency task and non-production UI route task may be separately delegated and executed in parallel **after** full authorization and source collision checks. They must not both edit the same branch, allowlist or governance manifest; each requires its own exact-head CI and merge decision.

## Acceptance scorecard for ongoing reporting

For every milestone, report: base SHA; Task/CP/EB and authorized scope; implementation source; `integrated_user_journey` with real executed steps; `synthetic_or_hosted` environment; actual PASS/FAIL/BLOCKED/NOT_RUN; expected negative paths; PR Ready CI; post-main verification; security/privacy gate status; owner approval URL; and next user-visible checkpoint.

Do not change historical `CURRENT-STATE.md` paragraphs to claim retroactive success. A later explicitly scoped authoritative checkpoint should link this research and newer external owner decisions while leaving source history immutable. The October dependency YAML is a *proposed* mapping and shall not be overwritten as if the entire project were already G_CODE-approved.

## Immediate status and stop conditions

- Original eight-area MVP and stage sequence remain binding.
- PR #141 is unmerged as inspected; Task0081 is design only; OR tests NOT_RUN.
- New executable implementation and deployment permissions are **not** created by this research report.
- No source code, dependency, lockfile, application routes, SQL, CI, policy, protected evaluator, `CURRENT-STATE.md`, original planning documents, hosted credentials or GitHub main were changed.
- Any implementation should stop if its owner task uniqueness, existing-base exception, ContextPack chronology, expected CI or private-data boundary cannot be satisfied.

This report is an **inert research/triage proposal**, intended to provide specific, bounded Codex implementation handoffs under the pre-existing workflow.
