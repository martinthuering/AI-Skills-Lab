
---
name: discovery
description: Synthetic AI skill retrieval and activation test.
version: 0.1.0
---

# DISCOVERY Skill

BEGIN_MARKER: ALPHA-7291

## 1. Purpose

This skill tests external Markdown retrieval, formatting
preservation, completeness and instruction-following.

## 2. Rules

- R01: The project owner has final acceptance authority.
- R02: Implementation does not authorize deployment.
- R03: Missing evidence must be reported as UNKNOWN.
- R04: Never invent successful test results.

## 3. Role allocation

| Role | Responsibility | Identifier |
|---|---|---|
| Owner | Acceptance | ORANGE-42 |
| Architect | Requirements | SILVER-83 |
| Engineer | Implementation | GREEN-17 |
| Reviewer | Verification | BLUE-96 |

MIDDLE_MARKER: BRAVO-5836

## 4. Nested instructions

1. Verify the input.
   - Check the version.
   - Check the source.
2. Execute the approved scope.
   - Preserve protected files.
   - Report unexpected changes.
3. Stop at failed gates.

## 5. Python formatting test

```python
def classify(value):
    if value > 10:
        return "CEDAR"
    else:
        return "MAPLE"
```

## 6. PowerShell formatting test

```powershell
$ErrorActionPreference = 'Stop'
$value = 37
Write-Output "DISCOVERY_VALUE=$value"
```

## 7. Activation test

When the user requests DISCOVERY_ACTIVATION_TEST1,
return the following information:

1. Skill name and version.
2. Beginning marker.
3. Middle marker.
4. Engineer identifier.
5. Rule R02, quoted exactly.
6. Result of classify(15).
7. Result of classify(5).
8. Expected PowerShell output.
9. Final marker.
10. Activation status.

Do not execute the code.
Determine its expected output through analysis.

Report PASS only if all nine preceding answers
can be determined from the retrieved skill.

END_MARKER: CHARLIE-9147
