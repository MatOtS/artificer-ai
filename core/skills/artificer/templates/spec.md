# NNN: <Work item name>

Status: draft | approved | done
Size: trivial | small | feature

Aim: close this in about 25 minutes. Intent, rules and the main examples are enough to start; everything else is parked below and answered when building.

## Intent
<2-3 lines: the problem and who it is for. No stack, no file names.>

## Rules
<The 3 to 6 business rules, one line each. Examples below prove them.>

## Examples
```gherkin
Scenario: <behavior in plain words>
  Given <initial context>
  When <action or event>
  Then <expected outcome>
  And <another observable outcome>
```
<Cover the main path and the key error paths. Boundaries and rarer cases can be parked. One behavior per scenario.>

## Non-functional
<Only what applies and is measurable: performance, security, accessibility, platforms, language.>

## Manual checks
<Scenarios that cannot be automated (visual, devices). They appear in the QA guide of the verification.>

## Out of scope
<What this work item explicitly does NOT do.>

## Parked questions
Everything not needed to start. Mark each `reversible` (decided while building, in one line) or `one-way` (decided before the map is approved).
- [reversible] <question>
- [one-way] <question>

Only a question that stops the main path from being written blocks the approval: mark it `[NEEDS CLARIFICATION]`.
More than about 7 parked questions or 8 examples: the work item is too big, split it.
