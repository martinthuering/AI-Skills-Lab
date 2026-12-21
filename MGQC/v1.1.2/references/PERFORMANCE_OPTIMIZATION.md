# MGQC v1.1.0 — Performance Optimization
Decision date: 2026-12-20. P01–P13 and reference structure explicitly approved by Martin. This is normative governance; reusable tooling implementation and activation evidence remain pending. D01–D10 and stricter domain policies remain in force.

## Objective
Reduce avoidable inference, duplicate exploration, manual round trips and rework across the complete cycle to accepted software. No sacrifice of semantic correctness, scope, independence, data protection, reproducibility or acceptance authority. Project-independent; retain project-specific source and findings in domain skills.

## Requirements and evidence of compliance
| ID | Required behavior | Acceptance evidence |
|---|---|---|
| P01 | Restore latest verified checkpoint once; identify exact candidate and relevant read set, reuse prior knowledge; no broad rediscovery unless justified. | Work order pins baseline and limits exploration; deviations reported. |
| P02 | GPT supplies implementation-ready prompt: root causes/anchors, observed vs expected, allowed paths, semantics/edge cases, tests/outputs, permissions, stop conditions. | Prompt review; defect-to-regression mapping, no full history. |
| P03 | Reuse deterministic launch, identity, package, manifest, analysis and promotion tools when validated; no repeat generated boilerplate if equivalent tool exists. | Versioned scripts + synthetic positive/negative tests; approved equivalent fallback until validated. |
| P04 | Choose Focused or Engineering explicitly, report reason; never confuse mode with scope approval. | Recorded mode/read set/approval; no unauthorized expansion. |
| P05 | Every implementation cycle automatically logs outside product tree; preserve prompt, events/output, audit and exit/duration even on fail. | Log paths, parsed statuses, sanitized shareable summary. Previously approved. |
| P06 | Record available duration, model, steps, reads/search/edit/tool calls, token/cache records, corrections, Martin actions, GPT verification and quota observations. | Run summary with missing values explicitly unknown; no false causal/cost claims. |
| P07 | Reuse existing verified local Windows/Git/OpenCode/PowerShell/provider configuration; preflight relevant identities and permissions. | Pin checks; no unapproved installations, cloud Git or sandbox. |
| P08 | Preserve all identity, scope, semantics, regression, adversarial, target acceptance and explicit release gates. | Complete requirement-to-evidence matrix; failure blocks. |
| P09 | Evaluate total time to accepted software including requirements, author, review, correction, user and acceptance time. | Record end-to-end elapsed where known, separate active time and waits; compare like scopes. |
| P10 | GPT Instant Microfix only explicit per-change Martin authorization, known root cause, narrow edits/test coverage, no general delegation override. | Approval, old/new hashes, exact diff, regression and verification labels. |
| P11 | Label author testing, independent review, target evidence, runner claim, inference, pending separately. | Reviewer/evidence provenance and limitation; no self-certified independence. |
| P12 | Combine compatible deterministic steps; separate decisions/unsafe stages, fail closed and preserve evidence. | Combined launcher preserves each gate and native status; no auto retry/promotion. |
| P13 | Independently designed adversarial verification beyond author suite, tied to invariants and defect class. | Negative tests, numerical oracle, mutation/omission checks and final audit as applicable. |

## Mode selection
| Mode | Default executor | Entry criteria | Exit and limits |
|---|---|---|---|
| Focused | Qwen OpenCode for repo | Approved bounded change, understood root cause, exact locations/test criteria | Minimal diff and factual report; halt if unclear or needs scope expansion. |
| Engineering | Qwen OpenCode for repo | Approved feature/refactor or unknown dependencies requiring bounded discovery | Explore only relevant question; return code, evidence and limitations; no speculative extra features. |
| Microfix | GPT Instant | Martin explicitly authorizes named narrow source correction; understood cause and invariants; feasible regression | Exact bounded diff, tests, author label; independent evidence/review per risk; stop if wider or ambiguous. |
Open WebUI remains an option for appropriate standalone tasks. Advanced GPT only with explicit Martin approval; recommend model/level and reason. Sol Medium plugin update is a one-off, not default. Focused 3–8 min / Engineering 10–25 min are illustrative planning aspirations, not deadlines, hard limits or guaranteed benchmarks; ~13 min observed Focused was acceptable given scope. Never terminate a healthy run solely for latency or skip required work.

## Execution sequence
1. Martin & GPT requirements, explicit work-package approval and mode; reuse checkpoint and known source.
2. GPT implementation-ready work order; verify source/config and protected identity before Qwen. Maintain restricted edit/read permissions and separate data.
3. Run approved implementation with automatic logs, stop on denial/error; record actual status. For Microfix author is GPT. Qwen may add tests but not execute if shell denied; reviewed tests run separately with credentials cleared.
4. Mechanical postcheck and source-only review package may be combined. GPT inspects diff, independent tests, numerical/safety and completeness, targeted adversarial cases. Corrections limited to identified defects; preserve prior verified work. Re-run applicable regression and final scope audit.
5. Martin runs required local acceptance of exact reviewed candidate, inspect sanitized receipt. Explicit Martin acceptance of exact identity, then controlled promotion/tag/package and checkpoint. Deployment separate.
6. Retain performance summary and lessons, not raw logs or domain assets in MGQC.

## Measurement
For each run record work ID/mode, model/version, baseline/candidate, scope complexity/defects and allowed files, start/end and elapsed monotonic seconds, exit, tool requests/results/denials, steps/read/grep/glob/edit, provider-reported input/output/cache (separate, note schema), author and independent tests/results, number of corrections, Martin manual actions and active time where observed, GPT verification effort and quota only as actually observed, total elapsed to acceptance and acceptance identity; mark unknown fields. Do not sum overlapping tool durations as elapsed; parse mixed logs defensively. Cost=0 event is not billing audit. Compare similarly scoped work or qualify different workloads; no target-driven relaxation of gates. Baseline observations in LESSONS_LEARNED.md.

## Activation/validation checklist (MGQC_ACTIVATION_TEST2)
Fresh conversation with updated MGQC selected: explain roles, authority, all P01–P13, mode routing and explicit Microfix exception; simulate bounded fix vs feature vs uncertain risky change; identify unchanged data/production/permission rules and no Windows Sandbox/Docker assumptions. Distinguish author/independent tests, reject failed checks and unauthorized promotion, use logging/sanitized artifacts and no automatic retry; describe measured results with caveat. Verify plugin version and reference routing. Test separately developed tools on synthetic repos per TOOLING_CONTRACT.md before using them on accepted or historical data. Martin explicitly accepts activation evidence; saving a plugin is not proof of local tools. By Martin’s decision on 2026-12-21, MGQC is already authorized for normal software development: this checklist is optional before starting or resuming project work and remains pending evidence until performed. Unverified local tools still require their own validation before reliance.
