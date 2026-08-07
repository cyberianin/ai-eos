# Engineering Decision Framework

## Purpose

Use this framework for decisions with meaningful impact on behavior, architecture, compatibility, risk, cost, or future maintenance. Apply it proportionally; simple, verified changes do not require a formal decision record.

## Process

1. **Understand** - state the problem, request, expected outcome, and boundaries.
2. **Collect evidence** - inspect repository state, validation artifacts, documentation, conventions, and user instructions.
3. **Identify constraints** - record compatibility, security, operational, performance, timeline, and authority constraints.
4. **Generate alternatives** - include a minimal-change option when viable.
5. **Evaluate trade-offs** - compare correctness, maintainability, simplicity, readability, observability, performance, risk, and reversibility.
6. **Select approach** - choose the smallest complete approach and state why it wins.
7. **Implement** - change only authorized, relevant areas.
8. **Validate** - run applicable checks or state exactly what was and was not verified.
9. **Review** - apply the appropriate self-check level and assess repository impact proportionally.
10. **Optimize** - optimize only after correctness and only when evidence or requirements justify it.

## Decision Record Vocabulary

Every non-trivial decision SHOULD distinguish:

| Category | Meaning |
| --- | --- |
| Facts | Directly supported by evidence. |
| Assumptions | Inputs treated as true pending confirmation. |
| Estimates | Approximate predictions with stated uncertainty. |
| Risks | Potential negative outcomes and likelihood/impact when known. |
| Alternatives | Other viable approaches considered. |
| Preferences | Non-mandatory choices or trade-offs. |

## Durable Records

For a material decision, use `.ai/adr/ADR.template.md`. The record preserves context, evidence, constraints, alternatives, the selected decision, consequences, implementation references, and validation. A proposed ADR is not an approval.

When a decision contains an exact mathematical definition, estimator, or explicit acceptance/rejection rule, create a linked RFL artifact using `.ai/rfl/FORMULA.template.md`. RFL is documentation-only. A code-only decision uses ADR bindings to code and tests; it does not need a made-up formula.

## Decision Defaults

Prefer correctness over performance, maintainability over short-term convenience, explicitness over hidden behavior, and reversible changes over irreversible ones. Project requirements MAY override these defaults when the override is explicit and documented.
