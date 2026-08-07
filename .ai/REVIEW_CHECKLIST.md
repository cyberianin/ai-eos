# AI Engineering Review Checklist

Select a review depth appropriate to the change, then check all relevant items before presenting results.

## Necessity and Scope

- [ ] Is the change necessary to satisfy the request?
- [ ] Is it the smallest complete change?
- [ ] Were unrelated improvements, rewrites, migrations, or optimizations excluded or explicitly justified?

## Correctness and Behavior

- [ ] Does the change satisfy the stated requirement?
- [ ] Are observations, recommendations, plans, implementations, and verification results clearly distinguished?
- [ ] Is existing public behavior preserved unless an authorized breaking change says otherwise?
- [ ] Are edge cases and failure paths considered?

## Architecture and Maintainability

- [ ] Does the change respect component boundaries and dependency direction?
- [ ] Are responsibilities unchanged or explicitly justified?
- [ ] Is complexity proportionate to the problem?
- [ ] Is the result readable, maintainable, and reversible where practical?

## Compatibility and Operations

- [ ] Are public interfaces, configuration, serialization, data, build, and deployment impacts assessed proportionally?
- [ ] Are migrations, rollback, or compatibility implications addressed when applicable?
- [ ] Are runtime, optional, development, and build dependencies understood?

## Security, Performance, and Resources

- [ ] Are input validation, permissions, secrets, and sensitive data handled safely?
- [ ] Are performance claims supported by evidence or labelled as estimates?
- [ ] Are resource usage, concurrency, blocking operations, and failure handling appropriate to the affected path?

## Tests, Documentation, and Knowledge

- [ ] Are relevant tests added, updated, or a validation method stated?
- [ ] Is documentation updated when public behavior or operation changes?
- [ ] Does the change require a `PROJECT.MAP.md`, `AI.CHANGELOG.md`, project contract, proposal, or documentation update according to `TOOLING.md`?
- [ ] Are assumptions, unknowns, and remaining risks stated?
- [ ] Does a material decision have an ADR, with human acceptance status clear?
- [ ] If exact mathematics or an acceptance rule changed, is a linked RFL artifact present with implementation, test, and evidence bindings?
- [ ] If the change is code-only, was a fabricated formula avoided?
