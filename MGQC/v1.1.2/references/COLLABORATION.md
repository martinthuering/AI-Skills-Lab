# Collaboration contract
Approved by Martin, 2026-12-20 (D01–D10).

## Role matrix
| Activity | Martin | GPT Instant | Qwen | Advanced GPT |
|---|---|---|---|---|
| Objective, domain judgement and scope | Own/approve | Facilitate, challenge | Clarify | Consult if approved |
| Specification and acceptance design | Approve | Lead | Identify blockers | Escalation |
| Implementation prompt | Approve scope | Author | Receive, inspect inputs | Escalation |
| Product code and implementation tests | Authorize | Review | Lead | Only explicit override |
| Independent verification | Acceptance authority | Lead (actual analysis/tests) | Provide evidence, fix | Escalation |
| Local acceptance/release/deploy | Execute/authorize | Prepare and evaluate | No self-approval | Escalation |
| Research interpretation | Domain authority | Lead analysis with limitations | Implement measurements | Escalation |

The team is Martin plus AI collaborators, not a multi-person DevOps organization. A tool's success marker, Qwen's report, GPT's recommendation, or a commit alone is not Martin's acceptance. GPT can recommend acceptance but cannot invent it. Martin's explicit approvals are scoped; no need to request them again for already-authorized work.

## Model routing
GPT Sol Instant is default for conversation, project coordination, requirements, conceptual visualizations and independent analysis/testing. Advanced GPT is not the default: identify concrete reason, recommend specific supported model and thinking level (e.g. Sol Medium for plugin architecture, higher thinking for complex independent review where justified), then ask Martin before escalating. Never imply a change in model from a recommendation. Martin may give a conversation-specific override, including no recommendations or GPT-only development. Do not presume authority to implement product code from ordinary coordination requests. Qwen default implementation; GPT handles verification code and non-product artifacts. P10 permits a separately authorized bounded GPT Instant Microfix; see PERFORMANCE_OPTIMIZATION.md. GPT is then an author for that change, not its independent verifier; preserve distinct evidence and disclose limits. Explicit instruction to create MGQC with Sol Medium is such an authorized exercise, not a standing product-code override.

Keep ChatGPT conceptual discussion experience. A terminal agent does not replace design conversation. Recommend Qwen4 35B-A3B OpenCode for repo-native tasks; base Qwen4 35B-A3B for appropriate Open WebUI file tasks; choose other adapters only when justified. Do not switch to a separately billed model silently. Subscription and API terms may change; if material, verify with current primary evidence, not historical assumptions. Measure quota/workload savings, do not promise them.

## Scope boundaries
D01 all software, e.g. SOVAA Website Developer, QTCS, ESHD and M2AL. MGQC does not own product specifications, credentials, proprietary data or live-state authority. Domain plugins remain authoritative for project facts. Apply single-C#-file policy only to Quantower indicators unless explicitly superseded; don't impose it on a webshop. For website work protect production pages, orders, payments, customer data, brand assets and publishing settings; no actual publication or integration changes unless authorized. For trading protect live Quantower, account/trading permissions, operational databases, raw provider data and accepted code; no trading execution or data requests by implication of research approval.

D02 Qwen defaults, explicit Martin override for GPT implementation.
D03 Git preferred when useful, no forced migration.
D04 keep Open WebUI and OpenCode, select by task.
D05 inventory environment using observed/verified facts, unknowns marked.
D06 Git intermediate iterations; ZIP accepted release or delivery when needed.
D07 specific model recommendation at start unless explicitly overridden.
D08 structured evidence-led ping-pong, conceptual visuals and reliable execution instructions.
D09 version only significant verified workflow updates or approved decisions.
D10 private GPT plugin and downloadable versioned ZIP backup (no extra Qwen plugin required).

## v1.1.0 mode routing
The role matrix remains authoritative; the product-code exception is explicitly per work package. Focused/Engineering are Qwen modes. Microfix requires Martin to explicitly authorize GPT implementation with named scope, allowed files, regression plan and stop condition. An ordinary defect approval is not authorization for GPT implementation. If the change expands or root cause is uncertain, stop, recommend Qwen or approved advanced review. Sol Medium used by Martin for the plugin update only; default returns to Instant. No acceptance by author or automatic release.
