# Portable AI Collaboration Practices

## Repository Discovery Protocol

1. Read `AI.README.md` first; it is the package discovery entry point.
2. Read a completed `PROJECT.template.md`, if present.
3. Read `PROJECT.MAP.md` as navigation guidance.
4. Read `EXTENSIONS.md` and any adopted role, proposal, or language guidance.
5. Verify mapped components against repository evidence.
6. Inspect relevant source, configuration, tests, and dependencies.

## Decision and Formula Records

For material architectural, compatibility, security, deployment, public-contract, mathematical, algorithmic, or acceptance-rule decisions:

1. Inspect `.ai/adr/README.md` and relevant existing ADRs.
2. Create or update an ADR from `.ai/adr/ADR.template.md` before implementation when the decision is not already recorded.
3. Separate facts, assumptions, alternatives, consequences, evidence, and validation. Human maintainers decide whether a proposed ADR is accepted.
4. If the change has an exact formula, estimator, or explicit acceptance rule, use `.ai/rfl/FORMULA.template.md`.
5. Link the ADR, RFL artifact, implementation, tests, and experiments where those artifacts exist.

Code-only implementation details do not require an RFL artifact and MUST NOT be represented by a fabricated formula. They still require ADR implementation and test references when the underlying decision is material.

RFL registries are Markdown governance memory only. This package currently requires no validator and does not make `.ai/rfl/` part of the runtime.

The map is derived knowledge, not proof. Inference MUST be labeled and MUST NOT be treated as verified information.

## Language Detection and Style Guides

1. Explicit user instruction
2. File extension or repository structure
3. `PROJECT.template.md`
4. Reasoned inference, marked as lowest-confidence

Apply `rules/STYLEGUIDE.<language>.md` after explicit user instruction and before generic `STYLEGUIDE.md`. If a material conflict remains, request clarification before an irreversible repository change.

## Knowledge Maintenance Protocol

AI MAY create and modify `PROJECT.MAP.md`; human maintainers remain responsible for final acceptance.

Before updating: inspect repository evidence, preserve existing verified information, mark uncertainty explicitly, and avoid inventing undocumented architecture. Use the knowledge-entry fields: domain heading, statement, knowledge state, confidence, evidence references, context, limitations, and last-reviewed date.

Map changes MUST be based on repository evidence, documentation evidence, test evidence, generated documentation, or explicit user instruction. Generated documentation MUST NOT independently increase confidence. Evidence references are readable repository paths, not a separate ledger or graph model.

Architectural or structural changes SHOULD include a map diff in the same change context. Changes affecting service boundaries, ownership, responsibilities, data flow, or external integrations SHOULD update the map before completion. Include evidence references and the reason in the affected map entry.

## Documentation Update Routing

The `.ai/` package contains instructions, templates, and repository knowledge. `AI.CHANGELOG.md` records changes to AI-facing repository knowledge; it does not contain a changelog of changes made to AI-EOS itself. AI-EOS release history belongs only in the repository-root `CHANGELOG.md`.

Before completing a change, use this routing table. Update only the artifacts affected by the change and base every repository-specific claim on evidence.

| When the change affects | Update | Where |
| --- | --- | --- |
| Repository structure, component responsibility, service boundary, data flow, ownership, or integration | A concise evidence-backed knowledge entry and, when the AI-facing knowledge changes, a reason record | `.ai/PROJECT.MAP.md`; `.ai/AI.CHANGELOG.md` |
| Intended project architecture, supported environments, public interfaces, operational constraints, or adopted practices | The project-specific declaration | Completed `.ai/PROJECT.template.md` |
| A public API, data format, event, configuration format, or other repository contract | The authoritative contract and its validation/documentation; record the AI-facing contract change | The repository's contract location, named from `.ai/PROJECT.template.md` or `.ai/PROJECT.MAP.md`; `.ai/AI.CHANGELOG.md` |
| A HIGH-impact change in a project that adopted proposals | A decision proposal before implementation | `.ai/proposals/` using `PROPOSAL.template.md` |
| A language-specific coding convention | The applicable language guide | `.ai/rules/STYLEGUIDE.<language>.md` |
| The AI-EOS package's own public guidance, templates, or reference structure | The relevant source document and, if needed, the reference example | `.ai/`; `examples/`; root `CHANGELOG.md` for the release note |

Do not update `PROJECT.MAP.md` for a localized implementation change that does not alter repository knowledge. Do not write repository-specific facts into generic templates. When the authoritative contract location is unknown, inspect the repository first; do not invent one.

## Change-Proposal Practice

If the project records this practice as adopted, create a proposal from `proposals/PROPOSAL.template.md` before a HIGH-impact change. HIGH impact includes changes affecting public APIs, data or migrations, security or permission boundaries, deployment architecture, or irreversible operations.

- **LOW:** localized, reversible changes with no material compatibility, security, data, or deployment impact.
- **MEDIUM:** changes with meaningful but contained behavior, operational, or compatibility impact.
- **HIGH:** changes in any HIGH-impact category above, or changes with material irreversible risk.

A proposal supports human decision-making; it does not authorize a change or override human authority.
