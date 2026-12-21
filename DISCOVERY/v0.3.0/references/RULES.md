---
name: discovery-rules
version: 0.3.0
parent: discovery
---

# DISCOVERY Reference A — Rules

BEGIN_MARKER: FOXTROT-8426

## 1. Engineering rules

- R01: Preserve the accepted baseline.
- R02: Verify all required acceptance tests.
- R03: A successful implementation is not an accepted release.
- R04: Acceptance requires explicit project owner approval.
- R05: Deployment requires separate explicit authorization.

## 2. Numeric parameter

REFERENCE_A_FACTOR: 13

## 3. Decision logic

| Condition | Acceptance decision |
|---|---|
| Required tests failed | REJECTED |
| Tests passed, owner approval missing | PENDING |
| Tests passed, owner approval granted | ACCEPTED |

| Condition | Deployment decision |
|---|---|
| Acceptance missing | NOT_AUTHORIZED |
| Acceptance granted, deployment approval missing | NOT_AUTHORIZED |
| Acceptance and deployment approval granted | AUTHORIZED |

Never infer deployment approval from acceptance.

END_MARKER: GOLF-5193
