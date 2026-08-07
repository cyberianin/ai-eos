# Research Formulas Layer (RFL)

RFL is a documentation-only layer for exact mathematics, estimators, explicit
algorithms, and acceptance or rejection rules. It preserves the relationship:

```text
implementation <-> formula or rule <-> experiment/evidence <-> ADR
```

RFL does not become a runtime dependency and does not replace the authoritative
implementation, API contract, schema, or test suite.

## What belongs in RFL

Create one Markdown artifact when a project has a reusable mathematical or
decision meaning that must remain exact and auditable. The supported kinds are:

- `formula` — a pure mathematical expression or function;
- `estimator` — a method for estimating a statistical parameter or evidence;
- `decision_rule` — explicit threshold, gate, acceptance, or rejection logic.

An algorithm can be represented as a `formula` only when its deterministic
definition is the subject of record. A code-only implementation detail does not
need an RFL artifact; its ADR should contain implementation and test references.
Never create a fake formula merely to satisfy the framework.

## Identity and lifecycle

Every artifact has an immutable `formula_id`, a three-part `purpose_id`, a
`kind`, and an `active_slot` equal to `purpose_id#kind`. The purpose describes
one physical, business, or statistical meaning; individual helper functions do
not create new purposes.

Use semantic versions. Do not silently edit the meaning of an active artifact:
create a new artifact, link `replaces` / `replaced_by`, explain the change, and
preserve the old document as `superseded` or `deprecated`. At most one artifact
may be active in an active slot. A project may list critical slots in its
Markdown registry and require exactly one active artifact for those slots.

## Required contract

Each artifact must contain:

- Meta: identity, purpose, kind, owner, status, version, risk, complexity,
  evidence status, implementation status, and provenance;
- Definition: exact LaTeX or deterministic algorithmic definition;
- Variables: symbols, dimensions, units, and meanings;
- Domain: valid and excluded inputs;
- Numerical Details: representation, precision, epsilon, log base, and guards;
- Constraints: mathematical, physical, or business invariants;
- Dependencies: formula and purpose identifiers;
- Validation: datasets, experiments, ADR, method, and thresholds;
- Implementation Bindings: stable paths and symbols for code and tests;
- Evolution: replacement links and reason;
- Regression Risk: why reverting a superseded artifact is unsafe or undesirable.

`evidence_status` must not overclaim: fixture evidence is not real-data evidence,
and publication evidence does not by itself establish project acceptance.
Acceptance-boundary artifacts should be `active` only after the project has the
evidence required by its own contract.

## Markdown registries

When a project adopts RFL, maintain these as Markdown files if machine-readable
registries are not desired:

- `FORMULA-REGISTRY.md` — one row per purpose and allowed artifact ID;
- `CRITICAL-SLOTS.md` — slots requiring exactly one active artifact;
- `FAILURE-MODES.md` — controlled failure-mode identifiers and definitions.

These registries are governance memory, not runtime configuration. Copy the
templates or use the examples in this directory. No validator is required by
this package yet; reviews must still check identity, links, status, and evidence
manually.

Copy `FORMULA.template.md` for each artifact. Link the artifact to the ADR that
introduced or materially changed it.
