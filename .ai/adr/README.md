# Architecture Decision Records

ADR is the durable record of a non-trivial engineering decision. It preserves
the problem, evidence, alternatives, selected decision, consequences, and
validation so that a later assistant or maintainer does not have to reconstruct
the reasoning from a code diff.

## When an ADR is required

Create an ADR before implementation when a decision affects one or more of:

- architecture, component responsibility, dependency direction, or data flow;
- a public API, schema, configuration, compatibility commitment, or migration;
- security, permissions, privacy, deployment, reliability, or resource limits;
- a mathematical or algorithmic acceptance rule;
- an irreversible or expensive-to-reverse operation.

Small local implementation choices do not need an ADR unless they establish a
new project convention or resolve a material trade-off.

## Lifecycle

Use one of these statuses:

- `Proposed` — prepared for human review;
- `Accepted` — approved and applicable;
- `Rejected` — considered and intentionally not adopted;
- `Superseded` — replaced by another ADR;
- `Deprecated` — no longer applicable, with no direct replacement;
- `Implemented` — accepted and implemented, when the project wants to track
  implementation separately.

An ADR records a decision; it does not grant an assistant authority to approve
one. Human maintainers retain final acceptance.

## Evidence and links

Use repository-relative paths and stable symbols or headings where possible.
Distinguish facts, assumptions, estimates, risks, and recommendations. Link
implementation and test evidence. Do not use an ADR as a substitute for the
authoritative API, schema, formula, or operational document.

For a code-only decision, an ADR is sufficient: do not invent a formula. If the
code implements a mathematical or explicit acceptance rule, record that rule
in RFL and link the RFL artifact from the ADR.

Copy `ADR.template.md` for each decision. Use a stable identifier such as
`ADR-001` or `ADR-AUTH-001`; never reuse an identifier.
