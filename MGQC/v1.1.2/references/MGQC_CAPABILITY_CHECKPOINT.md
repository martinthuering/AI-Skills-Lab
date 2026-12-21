# MGQC framework-owned capability checkpoint — 2026-12-21

MGQC_QWEN_CAPABILITY1A preliminary complete; B01 inventory and B02 discovery/API compatibility complete; B03 stages 1–3 schema discovery complete; B03_STAGE4 ongoing. B04 Open WebUI, B05 controlled Git performance, B06 synthesis pending. MGQC_ACTIVATION_TEST2 and reusable tooling validation remain pending evidence, but Martin authorized normal software development on 2026-12-21; this capability project does not block other project work. Its specific runner authorization and acceptance gates remain unchanged. P14–P20 remain proposals only; see the proposal register below. No proposal changes the approved P01–P13 or existing authority and safety rules.

IMPLEMENTATION1A and 1B frozen; PowerShell 1C rejected/superseded. Martin accepted REDESIGN1A exploratory Default experiment with missing native exit-code limitation. Actual Windows 34/34 frozen verifier tests; one Default request; response MGQC_MOCK_OK, step_start/text/step_finish reason stop, empty stderr, 979 ms, audit exit_code null. Cleanup port free, original PIDs absent, four frozen files and production config unchanged, both credential variables absent. No final B03_STAGE4 acceptance.

REDESIGN1B Python runner initial candidate rejected; FIX1 returned no usable source after 5 minutes. Do not install either. Proposed next gate IMPLEMENTATION1C_REDESIGN1B_GPT_OVERRIDE1 (NOT approved): GPT Sol High implements run_verification.py, test_runner.py, README.md only; author regression/adversarial tests, separate independent review, Martin Windows acceptance. If advanced allowance unavailable, pause or ask Martin to approve a smaller bounded alternative; no automatic GPT override or Qwen retry.

### Resume identities and requirements
Harness C:\Users\<WINDOWS_USER>\Documents\GIT_PILOT1\MGQC_QWEN_CAPABILITY1B\B03_STAGE4
Python C:\Users\<WINDOWS_USER>\Documents\ESStandaloneDev\.venv\Scripts\python.exe
OpenCode C:\Users\<WINDOWS_USER>\Documents\GIT_PILOT1\TOOLS\OpenCode\opencode.exe
OpenCode SHA256 0288C42BEDD7C7694E382157F9CBB1B1EA98881B90247BA6C993EED02539CB9B
Protected C:\Users\<WINDOWS_USER>\Documents\ESStandaloneDev\ESHD_ESOA6_ROTATION1_a01\opencode.json SHA256 B98C8305853B48687D232DFEB49C10FECD8DBC7463DF6F7DC4996068CBE78544
Frozen hashes:
- mock_api.py 32E80B54E64ED182CA3B75F7432AAA2EF68E110BD1337BA26F47AFA289930F17
- opencode.json C8F8E89A01C415626E738CE2A934FFD936FBE4473D4FD5416743E710DB3437E4
- test_verification.py 850E8AA3FBC1C7BC6B06D5693326220AEC48170C4362B6431CEBAD6C483F9765
- verify_requests.py 692CEBE7C916DFC3C29FEABC2C7A18675E8C678BB8D10FE1A3EB18CED664C217
Evidence evidence\REDESIGN1A_DEFAULT3 (audit/stdout/stderr/request). Frozen ZIP B03_STAGE4_FROZEN_HARNESS.zip; attach to next chat for actual source access, not embed in plugin.
Runner R01–R07: preflight identities/credentials/config/port; frozen 34-test regression; sequential fresh local mocks T01_DEFAULT/T02_HIGH/T03_XHIGH; exact model qdivzero/unlimited:qwen/qwen4-35b-opencode with suffixes none/#high/#xhigh; bounded Popen direct file redirection/native exit; semantic JSONL events; frozen verifier; postflight actual hashes, cleanup, final summary before success. Mock CLI python -B mock_api.py --log-file PATH --test-id TEST_ID; 127.0.0.1:18765/health returns {"status":"ok"}; only OpenCode child receives dummy MGQC_MOCK_API_KEY; no real credentials or network inference. Readiness 15s, OpenCode 120s, regression/verifier 60s. No recursive kill, no automatic retries, no production/global config changes. Unresolved venv launcher/listener attribution fails closed; no OS isolation claim. Full R01–R07, AC01–AC10 and F34–F43 in transcript; recover exact approved prompt before implementation. Final marker MGQC_B03_STAGE4_PASSED only after all gates; failure MGQC_B03_STAGE4_FAILED.
F34 incomplete delivery; F35 fake process lifecycle/PID; F36 context manager test; F37 version probe; F38 summary false success; F39 termination; F40 partial evidence; F41 cleanup exceptions; F42 readiness attribution limitation; F43 actual postflight hashes. Preserve all original gates.

## P14–P20 proposal register — NOT APPROVED
These are topics for future synthesis/decision, not binding requirements or permission to act.
| ID | Proposal topic |
|---|---|
| P14 | Variant routing |
| P15 | Reasoning-effort routing |
| P16 | Sequential execution |
| P17 | Included-model checks |
| P18 | Empirical capability checks |
| P19 | Performance measurement |
| P20 | Escalation |

No automatic policy activation. Review the remaining capability evidence and obtain Martin's explicit decision before adopting any of these proposals. Existing safety, P01–P13, and no-standing-override rules remain binding.
