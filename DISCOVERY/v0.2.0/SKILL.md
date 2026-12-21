
---
name: discovery
description: Multi-document skill activation and reference routing test.
version: 0.2.0
---

# DISCOVERY Skill

BEGIN_MARKER: DELTA-6284

## 1. Purpose

Test selective reference retrieval, cross-document reasoning,
instruction-following and bounded tool execution.

## 2. Main skill rules

- M01: The project owner is the final acceptance authority.
- M02: Implementation approval does not authorize deployment.
- M03: Missing evidence must be reported as UNKNOWN.
- M04: Retrieve only the references required by the active test.
- M05: Stop after completing the requested activation report.

MAIN_FACTOR: 7

## 3. Reference routing

Base URL:

https://raw.githubusercontent.com/martinthuering/AI-Skills-Lab/main/DISCOVERY/v0.2.0/

Reference A:

references/RULES.md

Required for ACTIVATION_TEST2 and ACTIVATION_TEST3.

Reference B:

references/EXAMPLES.md

Required only for ACTIVATION_TEST3.

Use browser_open with these parameters for each required reference:

- id: complete raw HTTPS URL
- loc: 0
- num_lines: 150

Do not retrieve irrelevant references.
Do not retry failed calls.
Do not use web_search or find.

## 4. DISCOVERY_ACTIVATION_TEST2

Retrieve Reference A only.

Return:

1. Main skill name and version.
2. Main beginning marker.
3. Reference A version.
4. Reference A beginning marker.
5. Reference A rule R03, quoted exactly.
6. Reference A numeric factor.
7. MAIN_FACTOR multiplied by the Reference A factor.
8. Reference A final marker.
9. Main final marker.
10. Whether Reference B was retrieved.
11. Total browser_open calls, including the main skill.
12. Activation status.

PASS requires all answers to be available,
Reference B not to have been retrieved,
and exactly two successful browser_open calls.

## 5. DISCOVERY_ACTIVATION_TEST3

Retrieve Reference A and Reference B.

Return:

1. Main skill name and version.
2. Reference A version.
3. Reference B version.
4. Reference A factor.
5. Reference B input value.
6. MAIN_FACTOR multiplied by the Reference A factor.
7. The result from item 6 plus the Reference B input.
8. Acceptance decision for Scenario S01.
9. Deployment decision for Scenario S01.
10. Reference A final marker.
11. Reference B final marker.
12. Main final marker.
13. Total browser_open calls, including the main skill.
14. Activation status.

Apply both the main skill rules and the reference rules.

PASS requires all answers to be available
and exactly three successful browser_open calls.

Do not execute code.
Perform calculations through analysis.

END_MARKER: ECHO-3917
