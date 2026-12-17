# Map NNN: <Work item name>

Spec: `work/NNN-name/spec.md`

## Explored context
<What exists today and is relevant: files, functions, data, conventions. Knowledge gate result.>

## Change map
| File | Action (create / modify) | Functions and signatures | Scenarios |
|---|---|---|---|

## Slices
Each slice: small enough to test and check on its own (about 200 changed lines or less), in dependency order.
- [ ] **S1. <Description>.** Scenarios: <names>. Files: <files>.
  - Done when: <scenario tests green + any extra check>.
- [ ] **S2. <Description>.** Scenarios: <names>. Files: <files>.
  - Done when: <check>.

## Data
<Changes to the data model or storage and compatibility with existing data. "None" if none.>

## Decisions
Every design decision is the user's (artificer skill, Decisions belong to the human). One-way decisions are decided before this map is approved; reversible ones are added here as they appear while building. Binding: Build stops on a one-way decision not listed here.
| Decision point | Type (one-way / reversible) | Decided | Discarded alternatives | Reason (the user's words) | Decided by |
|---|---|---|---|---|---|

Existing decisions that apply (cite, do not ask again unless the work clashes with one): <principles, ADRs, earlier maps>.
Revisited: <old decision> → `superseded by` <new decision row>, with what it affects.

## Risks
<What can go wrong and how it is mitigated. These feed the dangerous zones of the verification (layer 3).>
