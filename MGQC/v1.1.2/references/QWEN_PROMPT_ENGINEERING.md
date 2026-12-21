# Prompt engineering for Qwen

## Choose the interaction path
OpenCode: preferred for editing a specific existing local repository, reading exact source, running authorized tests and returning a diff. Start in correct repo/work branch, no remotes, no automatic commit by default.
Open WebUI: bounded standalone tasks, artifact/file/ZIP processing where supported, interactive Qwen questions. Verify available tools first; Workspace Tools currently zero; skills are not interchangeable with executable tools. Do not assert capabilities from UI names alone. If execution unavailable, report it and transfer execution to Martin or the authorized environment.

## Prompt design
Short, deterministic, complete for the approved task. Include only essential context and source references. GPT performs history reconstruction and scope analysis, so Qwen does not re-explore unrelated trees. Specify file allowlist, input identities and semantics, expected output, tests, prohibited operations, clear stop condition. Read source first if required, no guessing. Bound search to relevant files; no archive recursion or entire dependency tree by default. If conflict/missing dependency, stop and report rather than invent or widen permission. A latency target is a planning goal, not permission to skip tests.

### Repository implementation template
```text
WORK PACKAGE: <id> (approved scope only)
BASELINE: <commit/tag/hash>; branch <development branch>; expected clean status.
Objective: <observable behavior and value>.
Read only these sources/specs: <paths and exact identities if needed>.
Modify only: <allowlist>; do not modify tests unless specified. Preserve
<accepted files, configuration, Git metadata, protected systems/data>.
Requirements: <numbered exact semantics, edge cases, units, unavailable behavior>.
Tests: <commands, expected checks, regression cases>. Add tests only where
authorized; run actual tests if allowed. Do not bypass denied permissions.
No external directories, provider data calls, secrets, dependency installation,
commits, merges, pushes or deployments unless explicitly authorized.
Stop if baseline conflicts, requirements ambiguous, access denied or required
evidence missing. Report actual state; do not claim execution.
Deliver a concise implementation summary, changed files/diff, actual test
command/results/exit status, limitations, deviations and unresolved issues.
```

### Standalone package template
```text
WORK PACKAGE: <id/version>. Approved scope: <specific>.
Inputs: <exact file allowlist and SHA-256/manifest; source authority>.
Inspect only necessary files; do not unpack unrelated nested archives.
Produce actual versioned ZIP with one expected package root/manifest,
source, tests, instructions and author-side evidence as required.
Required behaviors: <enumerated>; tests: <specific normal/edge/negative cases>.
No raw restricted data or credentials in deliverables. No operational state
or unrelated changes. Verify ZIP CRC, manifest payload hashes, clean extraction,
tests after extraction, and source unchanged when required.
Stop on conflicts or missing inputs. No invented schemas or test claims.
Return archive, fingerprint, concise report, actual tests, limitations,
Windows acceptance command and expected markers where applicable.
```

### Targeted correction template
Specify existing unaccepted delivery identity, baseline and the exact defect IDs; observed versus required behavior; smallest affected file allowlist; regression tests and preserved semantics; reject unauthorized changes; revalidate original acceptance gates. Do not regenerate the entire product unnecessarily.

## Author report
Actual artifacts/diff; input verification; changes and decisions beyond requirements; commands, environment, test counts, exit codes and log; packing verification where applicable; limitations/pending local acceptance. A prose claim with no evidence is a claim. A successful tool exit for a conversation is not proof that all requested actions took place.

## Speed and cost
Compare wall clock, scope complexity, prompt inputs/context size, author/independent/acceptance results, rework, Martin manual steps and available usage/cost evidence. Do not equate different tasks or tool environments. Use focused tasks to reduce reasoning overhead, not rushed quality. If slow, investigate context/duplicate archives and ambiguous instructions before model escalation.

## v1.1.0 implementation-ready work order
MODE Focused/Engineering; scope approval ID; repository root and branch; baseline commit/tag, candidate identity and expected dirty state; read-set (specific files/functions/line anchors plus dependency identities); edit-set; protected paths and hashes; defect table (ID, observed behavior, expected behavior, exact root cause, invariant, targeted test); acceptance gates; permitted tools; output report; stop rules. Provide known implementation direction without guessing or hiding relevant dependencies. Focused: avoid broad grep/glob, repetitive rereads, unrelated docs and refactors; inspect only necessary code plus a dependency if essential and authorized. Engineering: allow bounded exploration with a defined question and deliverable. If evidence contradicts proposed root cause or expansion needed, report blocker rather than substitute behavior. Keep prompts compact, do not dump plugin or full conversation. For shell-denied editing mode ask for test additions and a test plan, explicitly mark tests NOT RUN; GPT/Martin runs reviewed tests later with credentials cleared. Author report distinguishes actual changes, actual commands/results, denials, and limitations. No latency cap enforcing incomplete delivery.
