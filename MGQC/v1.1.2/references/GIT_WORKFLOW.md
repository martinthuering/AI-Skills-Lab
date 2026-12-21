# Minimal local Git workflow
Git is an optional engineering tool, not a reason to complicate single-file projects. No mandatory migration, hosted Git, CI/CD, hooks, extra accounts, automatic push or deploy. Keep accepted versions reproducible and user workload small. Prefer Git for existing repo development; ZIP for portable delivery/accepted release or where simpler. Local-only pilot preference; future remote use requires conscious project decision.

## Establish baseline
Create a separate repository where appropriate, not over an active production directory. Verify location and absence of unexpected existing target; if already present inspect, never erase/reinitialize to recover. Before import, pin manifest hash and verify every allowlisted payload; copy exact bytes, not execution results, DBs or raw data. Verify original untouched, imported hashes and Git blobs via no-filter hash-object vs HEAD:path. Use local Git config (user.name Martin, user.email martin@local.invalid in pilot; core.autocrlf=false); preserve exact bytes. Additional attributes/filters may still alter content, so verify committed identity. Explicit allowlist stage, not git add . on uncontrolled trees. Keep secrets, venvs, caches, raw data, operational files, ZIPs and local result directories untracked by policy; project-specific ignore/allowlist. Ignore rules are not a security boundary; inspect tracked files and history.

Example checks (from correct repo root):
```powershell
git status --short --branch
git rev-parse --show-toplevel
git log -1 --oneline --decorate
git remote -v
git ls-files
git --no-pager diff --stat
git --no-pager diff
```
Use native exit code checks for each command and expected root/branch/HEAD/tag, clean status, no unexpected remotes. Do not treat output alone as a gate when command failed.

## Branch and change
Accepted main and accepted tags are stable. Before Qwen work: clean working tree, known main/tag/hash, create a named development branch (e.g. development/<work-id>); verify main unchanged and source hash. Keep unaccepted imports labeled unaccepted; don't mint accepted tags until Martin accepts. Ask Qwen to edit only allowed files, no commits/merge/config or Git metadata actions unless authorized. Inspect exact diff, status, staged/untracked files, test results, protected baseline, unexpected line-ending changes. Tests must not be altered to hide regression; changes to tests need scope justification. Never commit unintended files or credentials.

## Exact recovery and release
Git restore a known specific file from accepted tag only after verifying expected dirty state and approval when discarding work; avoid destructive reset/clean, rebase of accepted history, force/tag rewriting. Preserve experimental branch when switching if useful; a branch alone is not OS isolation. Test at exact code identity. After independent review, local acceptance and explicit Martin acceptance, stage approved allowlisted files, commit then fast-forward main where applicable (verify main was expected and merge --ff-only); create versioned accepted tag and verify identity/clean status. If divergent, stop for review instead of blind merge. Accepted release ZIP can be built from exact tagged source and pinned extras (manifest, tests/instructions), verified and delivered; no raw data. No automatic promotion or deployment.

## Evidence learned
Pilot Git source-only import demonstrated exact manifest+11 file payload equality, committed source identity and synthetic regression tests, no remotes. Synthetic defect detected, precise restoration verified via SHA-256, independent experimental branch preserved main. These are local pilot capabilities, not proof all future projects require Git. Keep code/spec/tests versioned together; centralize product authority in the project repo/skill rather than MGQC.

## Real-project refinement
Preserve exact unaccepted import under an explicitly unaccepted tag; a correction branch may be expected dirty across iterations, pinned to original baseline and previous reviewed candidate bytes. Verify exact working tree rather than demanding clean status where staged work is intentional; do not stage or commit during Qwen editing. Review archive contains explicit tracked inventory with full byte verification, no ignored local outputs/config/secrets or data. When Martin accepts exact candidate, verify archive, manifest, receipt, branch/main/tag/remote and full change inventory before staging; check blobs for all tracked files. Fast-forward main only after authorized commit and verify both identities and tag. Keep local results unchanged. Stop partial promotion rather than auto-rollback/retry.
