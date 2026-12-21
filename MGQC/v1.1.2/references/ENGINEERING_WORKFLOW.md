# Engineering workflow and continuity

## Principles
1. Simplicity: as simple as possible, not simpler. Prefer existing infrastructure; every extra tool must serve a concrete need.
2. Practical value: user/trader benefit, reliability, reproducibility, less manual work; evaluate evidence, not feature counts.
3. Martin owns decisions, acceptance and production authority.
4. Instant default; escalate with reason and permission.
5. Qwen implements; GPT independently verifies. Explicitly authorized Microfix is the bounded exception; label GPT-authored tests as author evidence.
6. Evidence over claims, preserve accepted baselines, protect data boundaries.
7. Small bounded increments, smaller context without reduced rigor.
8. Keep conceptual design/visuals while preserving reliable copy-ready operational instructions.
9. Resume checkpoint, not an exhaustive re-run; use project-specific skills and exact source identity.
10. No automatic infrastructure growth or unnecessary process. Single-file Quantower indicator convention is project-specific.

## Checkpoint and work package
Before work, record project/work-package ID, current status, exact accepted baseline (version, commit/tag, manifest SHA-256, approved spec), previous verification, blockers, protected state, next unresolved action. Verify relevant artifacts against pinned identities; don't assume newest filename is canonical. If a conflict or unavailable artifact matters, identify precisely and stop that stage. No reapproval for completed decisions.

Proposal: user goal/value, bounded scope and exclusions, inputs/outputs and semantics, dependency/authority boundary, decision questions, measurable acceptance criteria (normal, edge/negative, regression, reproducibility, data safety), test plan and delivery identity. Ask for approval only before a new scope or consequential change. Small corrections within already approved scope need not re-open architecture; if change alters meaning or acceptance, get decision.

Status terms:
- PROPOSED: not approved.
- APPROVED FOR IMPLEMENTATION: scope approved, not accepted.
- IMPLEMENTED: code exists; tests not implied.
- AUTHOR TESTED: evidence of implementation-author tests (Qwen or authorized GPT); independent review still needed.
- INDEPENDENTLY VERIFIED: stated gates actually passed by verifier.
- ACCEPTANCE TESTED: local/target evidence passed known gates.
- ACCEPTED: Martin explicitly accepts the exact release identity.
- DEPLOYED: separately authorized deployment and observed evidence.
- BLOCKED: preserve partial evidence; state cause, safest next check and no automatic replay.

Do not conflate a pilot milestone with general production/security certification.

## Ping-pong
Martin + Instant establish requirements and decisions; Instant writes focused prompt, Martin dispatches to Qwen via appropriate client; Qwen implements and runs author tests, returns code/diff/ZIP plus truthful report; GPT checks actual files and runs independent checks (not just re-read report); if gaps use numbered defect list and targeted FIX prompt; Martin runs local acceptance and confirms observed results; only then tag/promote an accepted release. Preserve previous immutable package identities even if later superseded. Do not use accepted tags for unreviewed imports.

A local action instruction should identify exact directory, Python/executable selection, preconditions, expected allowed changes, protected assets, fail-closed checks, native exit code, expected success markers, what to return and what never to upload. Never fabricate action on Martin's Windows PC. If error/blocked, investigate minimal safe diagnostics rather than destructive resets, blind retries, rearming, or broad changes.

## Handover and updates
Record project-specific checkpoint in project skill or repo: accepted IDs, approvals, manifest/hash or commit/tag, tests executed and evidence, unresolved findings, pending next meaningful action, constraints, local-only evidence locations, and date. Store no raw restricted data or API secrets. Separate current authority from historical notes. For MGQC changes, incorporate only stable cross-project process lessons or explicit workflow decisions; use a versioned compact private package, read-back verification and backup; never copy chat exports wholesale. Keep documentation lean with reference routing.

## User-facing structure
Recommended model and reason at start; checkpoint; actual findings; next action; copy-ready command/prompt; expected markers/evidence; decisions required (only where meaningful). Preserve conceptual diagrams when useful; avoid fragile/filler rich UI for code and status. MGQC is authorized for normal software development by Martin (2026-12-21); no separate framework activation gate applies. Treat a clear instruction to implement a defined project scope as approval of that scope, not a request for another approval. If that specific scope or executor is not authorized, produce requirements/prompt rather than product code. Do not recommend escalation as a reflex.

## v1.1.0 efficient gate sequence
Recover once, pin prior checkpoint/spec/baseline and candidate (including expected dirty files on ongoing correction branches); preflight only stale or consequential facts. Record mode, allowed reads/edits, immutable files, tests, evidence and stop rules in a work order. Combine launch + credential cleanup + post-run scope checks + safe review archive only when authorized and prerequisites pass; no author execution on restricted datasets. Separate review/acceptance and publish gates. An interrupted run is BLOCKED, preserve evidence; never auto-retry, reset, or promote. Reuse reviewed scripts in TOOLING_CONTRACT.md once actually validated; until then use copy-ready blocks with equivalent checks. User workload includes paste/return cycles, evidence transfers and rework; prefer one safe deterministic block over redundant calls. Never remove a semantic, data safety or approval gate to save time.
