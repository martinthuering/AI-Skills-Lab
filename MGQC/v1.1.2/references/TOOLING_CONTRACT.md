# MGQC reusable deterministic tooling — proposed implementation contract (P03/P05/P06/P07/P08/P12)
Approved architecture and requirements 2026-12-20; these are names/interfaces, not implemented or installed commands. Build only justified minimal tools with separate version, tests and Martin-approved implementation work order; no new dependency/infrastructure by default. Prefer PowerShell + existing Python standard library and Git. GPT prepares engineering spec; Qwen implements unless Martin explicitly overrides.

## Proposed modules (MGQC_TOOLS, separate local repository/directory)
| Tool | Contract |
|---|---|
| Invoke-MGQC.ps1 | Validate work order and target repo/exe/config/model, run one approved OpenCode session, automatically create logs, securely prompt credential/clear in finally, check exit/denials, run postchecks and optionally package. Never auto-retry or commit. |
| Verify-Repository.ps1 | Read-only verify exact root/path/reparse state, expected branch/HEAD/main/tag, clean or explicitly pinned dirty candidate, staged/untracked/ignored inventory, no unapproved remotes, protected file hashes, allowed modification set and working/staged/committed bytes. Return structured pass/fail. |
| New-ReviewPackage.ps1 | ZIP only explicit allowlisted source inventory from reviewed candidate, outside repo, exclusive creation; reject missing/extras/links/traversal/duplicates; verify CRC and bytes/hash; no credential/config/data/results. Preserve previous artifact; publish only complete verified ZIP. |
| Finalize-Manifest.py | Deterministic SHA-256 over exact approved payload paths (exclude manifest itself), reject missing/unexpected/links; verify without rewriting by default; authorized finalization only, atomic output, recheck. Respect project schema. |
| Analyze-OpenCodeLog.py | Parse available event/audit log, tolerate mixed stderr safely, report malformed/unknown fields, steps/tool categories/denials, token/cache counts and elapsed from audit, no credential/raw source output. No cost/quota inference. |
| Promote-Release.ps1 | Explicit Martin acceptance of exact pin required; validate target manifest/source/receipt and baseline, authorize allowlist staging, exact blobs, commit, fast-forward only, accepted tag, verify clean tracked tree, local outputs and no unauthorized remotes. No automatic publish/deploy; stop partial state safely. |
| Templates/ | Compact work-order, Focused/Engineering prompt, Microfix authorization, review, acceptance and log summary templates. |

## Work-order contract
Inputs: work/package ID, scope approval ID, mode, absolute repo root, exact branch/HEAD/main/tag, expected working inventory/dirty hashes, read/edit/protected file sets, expected files/manifest/receipt pins where applicable, executable/config hash and model, run/log root outside repo, allowed commands/test plan, explicit stop conditions and permitted stage. Only explicitly authorized provider/model; no secret in work order. Canonicalize safely after inspecting ancestors for reparse links; fail closed if inspection unavailable. Explicit source-only inventory, no recursive wildcard packaging. Outputs: per-stage structured status, UTC/local start/end, duration, native exit code, actual tool/denial/error summary, verified identities/changes, paths and hashes. Preserve failure evidence, do not silently resume or undo consequential state. Report only sanitized artifacts.

## MVP sequence
1. Approve local tooling work order, start with shared identity/scope verification and run logging + source-only review package; reuse working pilot patterns. Avoid duplicating scripts if a small shared helper is sufficient.
2. Add deterministic manifest and performance analysis if saves human time; test synthetic fixtures. Keep local tools independent from plugin instructions.
3. Add controlled release promotion only after positive and negative dry-run tests; manual explicit acceptance remains mandatory. Until verified, use existing copy-ready gates.
4. Version, pin and document commands; verify on synthetic repos before relying on them on real project. No installation of Docker, Windows Sandbox, CI/CD, remotes, new accounts, production data or provider requests beyond approved LLM calls. No operation on protected production data.

## Tool acceptance tests
- Fresh synthetic repo + known clean and pinned dirty branch; verify allowlisted edits and byte-exact source/manifest/ZIP; confirm correct branch and no unexpected remotes.
- Negatives: wrong root/branch/head/tag, unexpected staged/ignored/untracked or protected change, missing/duplicate/extra manifest or ZIP entry, link/reparse ancestor or access/inspection failure, wrong executable/config, denied tool/nonzero exit, malformed/mixed log, existing output/collision, incomplete publication; stop before unsafe step. Verify no credential remains exposed; do not share raw logs.
- Credential test with synthetic key only; no real provider request for synthetic validation unless explicitly authorized. Verify logging on success/failure and cleanup, exact native status despite PowerShell stderr formatting; external logs not Git tracked.
- Verify accepted promotion cannot occur without exact explicit acceptance, failed gate or identity mismatch prevents promotion, divergent main rejected; positive synthetic fast-forward preserves baseline tag and local outputs. Test no automatic retry/rollback/deployment.
- Record actual tests, environment, version SHA and limitations; Martin accepts tooling separately. No claims based on design alone.
