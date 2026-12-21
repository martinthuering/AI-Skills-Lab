# Dated environment inventory
Observed/confirmed 2026-12-20. Environment facts are changeable. Recheck if relevant to a new task, not every routine turn.

| Fact | Evidence / status |
|---|---|
| Windows 11 Pro x64 | Martin's CIM output; development PC |
| Git 2.56.1.windows.2 | git --version; C:\Program Files\Git\cmd\git.exe |
| PowerShell / VS Code workflow | Martin's terminal logs; code command not on PATH during initial inventory; IDE used by Martin |
| Python | 3.14.5 reported in active venv during inventory; use exact per-project interpreter, not assume all venvs are same |
| OpenCode v2.6.6 | verified standalone executable/version/help, config discovery, API and tool events |
| QDivZero | Martin reports flat-rate included models, not AI Credits balance; prior included list with up to two concurrent requests per account. Actual OpenCode example reported cost 0; no independent billing audit or general no-cost promise. |
| Direct API | https://api.qdiv0.com/v1/chat/completions, exact model returned and structured tool call tested; separate from Open WebUI |
| Local Git | no remotes in pilot repositories, exact source fingerprints verified; no migration mandate |
| Windows Sandbox | intentionally removed/disabled after trial, feature InstallState 2 confirmed |
| Open WebUI selected model | screenshot visibly selected unlimited:qwen/qwen4-35b (base Qwen4 35B-A3B) |
| Open WebUI model list | base, unlimited:qwen/qwen4-35b-pi, unlimited:qwen/qwen4-35b-hermes visible; fourth truncated, Martin confirms unlimited:qwen/qwen4-35b-opencode |
| OpenCode model | qdivzero/unlimited:qwen/qwen4-35b-opencode used in native CLI; provider model ID unlimited:qwen/qwen4-35b-opencode |
| Open WebUI workspace tools | screenshot Tools 0; Martin confirms no tools selectable in chat |
| Open WebUI skills | four experimental, inactive: qtcs-import-test, qtcs, es-historical-data, esoa. $ menu lists them; Martin deliberately disabled them. Do not assume active or executable. |
| Open WebUI workspace selection | screenshot and Martin report "AI Development Workspace". Actual type, external server endpoints, tool list and hosting not established by name alone. |
| Docker | Martin earlier reported Docker/tool infrastructure on PC. Read-only inventory returned DOCKER_NOT_AVAILABLE_ON_PATH; no container/image enumeration. Docker installation, runtime, backend location, tool availability and server connection remain unverified. Not proof of absent Docker. No Docker install/start/change authorized. |
| Standalone file work | prior Qwen deliveries included actual ZIPs and author-side test reports; verify availability/execution per task, not proof of specific Docker tools. |

## Model selection
Use base Qwen4 35B-A3B for appropriate Open WebUI standalone conversations; OpenCode adapter for repository agent work. Pi and Hermes appear in subscription/model list but are not verified or required for our workflow. No assume every client supports same tools, no extra subscriptions by default. Check actual endpoint/model and ability to execute before claiming.

## Record of no further infrastructure needed
The inventory is sufficient for v1.0.0 with unknowns explicitly marked. No need to install Docker CLI, activate experimental skills, change workspace, reinstate Windows Sandbox, install Node/npm, set up CI/CD or Git remote simply to fill an inventory field. If a future task requires a missing capability, use smallest read-only check first (e.g. Docker status/actual tools if available), obtain permission for changes. Never request secrets or inspect credential-bearing config wholesale.

## Subsequent real-project evidence
Native OpenCode v2.6.6 and local Git successfully used with same model/provider, shell denied for correction work, scoped edits and independent review. Automatic logs outside project under C:\Users\<WINDOWS_USER>\Documents\GIT_PILOT1\LOGS were used; no claim of OS isolation or audit trace. Real-project accepted promotion verified exact committed bytes, clean tracked main, baseline tag and no remotes. Reuse these verified patterns; recheck only relevant version/config/hash/branch/path state and changed assumptions. No new tooling installed by v1.1.0 plugin update.
