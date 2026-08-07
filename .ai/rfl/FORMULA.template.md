# [Formula or Rule Title]

## Meta

- formula_id: [immutable.project.meaning]
- purpose_id: [pipeline.domain.intent]
- kind: formula | estimator | decision_rule
- active_slot: [pipeline.domain.intent#kind]
- owner: [component or team]
- numerical_risk: low | medium | high
- failure_modes:
  - [identifier from FAILURE-MODES.md]
- stability_scope: local | global
- complexity_class: O([expression])
- complexity_notes: [define every variable in the expression]
- acceptance_boundary: true | false
- status: experimental | active | deprecated | superseded
- version: 1.0.0
- last_updated: YYYY-MM-DD
- introduced_ref: [commit, tag, or documented provenance]
- introduced_adr: ADR-[ID]
- implementation_status: planned | implemented
- evidence_status: fixture | real_data | publication | diagnostic

## Definition

Give the exact LaTeX definition or deterministic algorithm. Include ordering,
tie-breaking, thresholds, and units where they affect the result.

## Variables

| Symbol or input | Meaning | Dimension / type | Unit | Constraints |
| --- | --- | --- | --- | --- |
| [x] | [meaning] | [type] | [unit] | [constraint] |

## Domain

### Valid Inputs

[Inputs for which the artifact is defined.]

### Excluded Inputs

[Inputs that must be rejected or handled outside this artifact.]

## Numerical Details

- Representation and precision: [details]
- Epsilon or tolerances: [exact values or none]
- Log base / rounding: [details or not applicable]
- Guards for overflow, underflow, empty support, ties, or invalid values: [details]

## Constraints

- [Invariant that must hold]

## Dependencies

- Formula references: [formula_id or none]
- Purpose references: [purpose_id or none]

## Validation

### Evidence

- Datasets: [IDs or none]
- Experiments: [IDs or none]
- ADR: ADR-[ID]
- Evidence status: [must match Meta]

### Statistical or Behavioral Check

- Method: [method]
- Thresholds: [exact values, diagnostic-only, or not applicable]
- Result: [pass, fail, pending, or not run]

## Implementation Bindings

- Implementation references:
  - path: [repository-relative path]
    symbol: [stable symbol, heading, or entry point]
- Test references:
  - path: [repository-relative test path]
    symbol: [stable test symbol, heading, or scenario]

For a planned artifact, state `none` explicitly. `active` and `implemented`
artifacts require both implementation and test references unless the project
contract documents a justified exception.

## Evolution

- replaces: [formula_id or none]
- replaced_by: [formula_id or none]
- reason: [why the artifact changed or was retired]

## Regression Risk

- risk_level: low | medium | high | not applicable
- why_not_revert: [specific degradation, compatibility issue, or not applicable]

## Change Log

- YYYY-MM-DD — [change and reason]
