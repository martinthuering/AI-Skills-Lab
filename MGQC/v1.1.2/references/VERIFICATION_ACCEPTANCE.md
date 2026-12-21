# Verification and acceptance

## Evidence taxonomy
- Observed fact: direct inspected source/output or actual tool execution, with identity and scope.
- Author claim: Qwen's description, not independently established.
- Assumption: explicitly identified when evidence absent; not a verified dependency.
- Pending: test requires local environment or input missing; never imply passed.
- Inference: reasoned interpretation from stated evidence, with limitations.

GPT must actually inspect deliverables and verify wherever technically possible; use Python for independent synthetic/adversarial or arithmetic checks, not replacing Qwen's product implementation. If a capability is absent, state it and request only necessary safe output from Martin. A shell exit 0 only says that command succeeded; tool event may contain denied/unattempted operations. Verify actual statuses, output files, expected counts and hashes. A denied tool absent from session is not a demonstrated permission rejection. Distinguish advertised tool access from actual executed tool.

## Typical gates (adapt to approved requirements)
1. Identity: package root, name/version, source baseline hash/commit/tag and authority; no ambiguous latest-file assumption.
2. Manifest: exact allowlisted payloads, SHA-256, no missing/unexpected entries; manifest self excluded. For ZIP: no path traversal, duplicate entries or links, CRC pass, extract clean, recheck hashes and run tests where safe. Never execute unreviewed scripts against operational data.
3. Code: source inspection against requirements, numerical/algorithmic semantics, units, missing/error cases, reproducibility, no future leakage for research, no unauthorized changes or hidden dependencies. Compare against frozen oracle when applicable. Verify test expectations independently, include boundary cases and failures.
4. Tests: distinguish author and independent execution; command, environment, count, pass/fail, exit code and relevant evidence. Verify no unintended changes (source, manifests, protected data or branches).
5. Data and permission boundary: use isolated read-only snapshots/approved synthetic fixtures where applicable, no raw restricted data uploaded, no unapproved provider calls, operational state, market execution, website publication, credential access or production writes. Do not infer safety beyond test scope.
6. Local/target acceptance: exact copy-ready command and expected markers, fail-closed handling, safe result export. Martin executes when target PC/production-like data only exists locally. Actual acceptance output must match relevant gates; analyze result ZIP when needed and safe. Preserve partial evidence on failure, no blind retries.
7. Release: only exact accepted source identity after explicit Martin approval; versioned ZIP/manifest or Git tag per project. No automatic deployment.

## Defect report
For each issue: ID, evidence/path, observed vs expected, impact, severity, proposed narrow fix, tests and scope. Block release for integrity/security/semantic failures; distinguish optional refinements from blockers. Avoid changing approved research thresholds because a test outcome is surprising; consult Martin. Retain valid prior work. For complex unresolved issues explain why Instant cannot establish validity and recommend specific escalation; await approval before switching.

## Safe evidence
Use sanitized summaries/counts/hashes/results, synthetic data, allowed code and test logs. Do not request API keys, tokens, raw restricted market data, personal/customer/payment data or private screenshots unless necessary and authorized; redact secrets. Project-specific authority rules may be stricter. Do not manufacture artifacts or claim a download/installation exists without verification. A generated package is not automatically installed, and an installed skill is not automatically proven behaviorally correct.

## v1.1.0 adversarial review and Microfix
A passing author suite is necessary where applicable, never sufficient. Build a requirements-to-evidence matrix with each requirement ID, source anchor, independent test/oracle and result. Independently design tests not derived only from author assertions: missing/duplicate keys, omitted companion files, unexpected extras, zero denominator and boundary ties, frozen state vs future mutation, path/permission failure including symlink/reparse ancestors and inspection errors, partial publication/atomicity, malformed manifests, sanitization and source immutability as relevant. Independently compare numerical values and count identities, not just run a suite. For GPT Microfix, GPT is author; targeted regression execution and separate oracle/checks remain author-side unless a genuinely independent reviewer executes them. Obtain separate evidence (e.g. target-host regression and previously frozen independent oracle); clearly distinguish independent evidence from independent code authorship; escalate truly independent review if risk or project gate requires it, with Martin approval. Final all-requirements audit plus local target acceptance must precede explicit Martin acceptance. Never claim OS-level access trace from counters or code controls alone.
