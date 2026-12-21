# Native OpenCode workflow
Use on Martin's Windows PC in a dedicated local development directory. OpenCode is a repository-aware agent/CLI, not VS Code itself and not Qwen model hosting. VS Code/PowerShell is Martin's local interface; QDivZero hosts the hosted model. OpenCode sends relevant prompt/source/tool context to the selected provider. Confirm allowed data before transmission.

## Verified pilot setup (2026-12-20)
OpenCode v2.6.6, standalone executable under C:\Users\<WINDOWS_USER>\Documents\GIT_PILOT1\TOOLS\OpenCode\opencode.exe, SHA-256 0288C42BEDD7C7694E382157F9CBB1B1EA98881B90247BA6C993EED02539CB9B; not a requirement to retain forever. Verify installed version and config before applying a changed version's syntax. Provider API base https://api.qdiv0.com/v1, environment variable QDIV0_API_KEY, provider ID qdivzero and model qdivzero/unlimited:qwen/qwen4-35b-opencode. Exact returned model and structured tool call were verified by direct API tests. Use only intended allowed provider/model. No separately billed fallback without Martin's decision.

Pilot project config (OpenCode v2 syntax, not portable across arbitrary versions):
```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "qdivzero": {
      "name": "QDivZero Unlimited",
      "env": ["QDIV0_API_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {"baseURL": "https://api.qdiv0.com/v1"},
      "models": {"unlimited:qwen/qwen4-35b-opencode": {"name": "Qwen4 35B-A3B OpenCode"}}
    }
  },
  "model": "qdivzero/unlimited:qwen/qwen4-35b-opencode",
  "permissions": [
    {"action":"*","resource":"*","effect":"deny"},
    {"action":"read","resource":"*","effect":"allow"},
    {"action":"edit","resource":"*","effect":"allow"},
    {"action":"glob","resource":"*","effect":"allow"},
    {"action":"grep","resource":"*","effect":"allow"},
    {"action":"shell","resource":"python -B -m unittest *","effect":"allow"},
    {"action":"shell","resource":"git status *","effect":"allow"},
    {"action":"shell","resource":"git diff *","effect":"allow"},
    {"action":"external_directory","resource":"*","effect":"deny"}
  ],
  "policies": [
    {"action":"provider.use","resource":"*","effect":"deny"},
    {"action":"provider.use","resource":"qdivzero","effect":"allow"},
    {"action":"tool.use","resource":"external_directory:*","effect":"deny"},
    {"action":"tool.use","resource":"edit:opencode.json","effect":"deny"},
    {"action":"tool.use","resource":"edit:.git/*","effect":"deny"}
  ]
}
```
This is a record of the pilot configuration, not universal config generation or a security guarantee. Configuration discovery accepted it, read/write and permitted unittest succeeded, external-directory read and disallowed echo shell command returned actual denials. The config and Git-metadata edit-deny policies were not independently adversarially tested. Editing is not strictly file-allowlisted by the broad project permissions; prompt allowlist and post-run diff are essential. Tighten appropriately for a new project, inspect effective config, keep unrelated files away; do not expand capabilities silently. Python test commands can run arbitrary code as the Windows user. No OS-level sandbox. Run only known/trusted test modules after review; if newly generated risky code requires testing, use independent inspection and deliberate authorization. Avoid unrestricted --auto and shell/OS-wide access.

## Copy-ready invocation pattern
Adapt to actual repo, approved branch, known clean status and expected baseline. Review prompt and paths before launch; verify config/executable and no pre-existing credential variable. Do not store keys in repo, plugin, prompt, pasted logs or command history.
```powershell
& {
    $ErrorActionPreference = 'Stop'
    $exe = 'C:\Users\<WINDOWS_USER>\Documents\GIT_PILOT1\TOOLS\OpenCode\opencode.exe'
    $model = 'qdivzero/unlimited:qwen/qwen4-35b-opencode'
    # Set-Location to verified approved repository before this example.
    # Verify repo root, branch, HEAD, clean status and config first.
    if (Test-Path Env:QDIV0_API_KEY) { throw 'Credential already present; stop.' }
    $secret = Read-Host 'QDivZero API key' -AsSecureString
    $ptr = [IntPtr]::Zero
    try {
        $ptr = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($secret)
        $env:QDIV0_API_KEY = [Runtime.InteropServices.Marshal]::PtrToStringBSTR($ptr)
        $prompt = 'REPLACE WITH APPROVED BOUNDED PROMPT'
        if ($prompt -eq 'REPLACE WITH APPROVED BOUNDED PROMPT') { throw 'Missing prompt.' }
        & $exe run --standalone --model $model --format json --title 'WORK_PACKAGE_ID' $prompt
        if ($LASTEXITCODE -ne 0) { throw 'OpenCode run failed.' }
    } finally {
        Remove-Item Env:QDIV0_API_KEY -ErrorAction SilentlyContinue
        if ($ptr -ne [IntPtr]::Zero) {
            [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($ptr)
        }
        $secret.Dispose()
    }
}
```
This reduces credential persistence in the calling PowerShell process, not a guarantee of no memory/log exposure. Never ask Martin to paste the key into chat. Review JSON event stream for actual tool statuses, not only prose/final exit. Independently run allowed tests with credentials cleared, compare Git diff, HEAD, main/tag and protected paths. Do not automatically commit. On permission denial or failed check, stop and diagnose; never bypass. Prefer concise sanitized evidence.

## Why no Windows Sandbox
Windows Sandbox was enabled and opened, then intentionally disabled (InstallState 2 confirmed). Mapped directories, separate desktop, clipboard limitation, startup and manual handling were too cumbersome relative to intended benefit. Native OpenCode with scoped permissions, dedicated directories, local Git and independent checks is the agreed proportional solution. No Windows Sandbox reinstatement, Docker changes, or more infrastructure without new justified Martin approval. Do not confuse disposable folders named sandbox with the Windows virtualization feature.

## v1.1.0 automatic logging (mandatory)
Use a fresh run-specific log directory outside product repo, e.g. the existing GIT_PILOT1\LOGS (not a hard-coded universal location). Save approved prompt/work order, event/stdout/stderr log, audit (start/end elapsed monotonic time, exit code, model, mode, branch/identity, scope and protected-file checks, actual denials/errors, package path and hashes). Capture live progress while retaining complete output; terminal scrollback is not evidence storage. Capture exit code immediately, not the status of Tee or a later command; PowerShell native stderr may emit RemoteException formatting even on success, so inspect exit and actual results. Trap/finally clear credential, preserve logs and report failed gates; don't retry automatically. Redact keys and inspect for all credential-like values, restricted data and unauthorized paths before sharing; exact-value replacement is not comprehensive sanitization. Raw event logs may include source text and mixed stderr, not guaranteed JSONL. Keep logs locally; return concise safe summary and selected redacted evidence/artifact only. In real-project corrections shell was denied entirely; retain that tighter policy where required, run reviewed tests separately. `--auto` is not a replacement for deny policy and should not be required by default. No data provider requests implied by authorized Qwen LLM invocation.
