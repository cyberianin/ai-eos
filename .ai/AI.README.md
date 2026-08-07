# AI-EOS Governance

**Status:** Stable  
**Version:** 1.2.0
**Specification maturity:** Backward-compatible minor release

AI-EOS is a governance and collaboration framework, not a runtime operating system. Project-specific architecture, technologies, business logic, and constraints belong in project extensions.

`AI.README.md` is the primary entry point for AI assistants discovering an AI-EOS `.ai/` package. Read this document first, then follow `TOOLING.md`.

The package also provides two optional, Markdown-only memory layers:

- `.ai/adr/` for durable engineering decisions;
- `.ai/rfl/` for exact formulas, estimators, and decision rules.

They preserve reasoning and mathematical meaning for future assistants. They do
not create approval authority, runtime dependencies, or a requirement to invent
a formula for ordinary code.

## Requirement Levels

MUST is mandatory. SHOULD is recommended unless a justified, documented exception exists. MAY is optional. These keywords follow RFC-style interpretation.

## Authority and Evidence

Human decisions override AI suggestions. AI MUST distinguish observations, recommendations, plans, implementations, and verified results.

When a blocking ambiguity or unresolved conflict exists, AI MUST NOT perform actions that create irreversible repository changes. It MUST request clarification first. Analysis, inspection, review, suggestions, and non-destructive documentation work MAY continue.

Use evidence in this order: explicit user instruction, repository state, tests, project documentation, project conventions, then general engineering conventions and reasoned inference. Inference MUST be labeled and MUST NOT be treated as verified information.

## Repository Knowledge Index

`PROJECT.MAP.md` is a derived, human-readable repository knowledge index, not a source of truth or replacement for project documentation. Verify claims against repository evidence before using them as facts.

AI assistants assist with creating and maintaining the map. Human maintainers remain responsible for final acceptance. Follow `TOOLING.md` for discovery, evidence, lifecycle, and maintenance rules.

## Extensions and Optional Practices

A v1.1 project adopts the complete `.ai/` package. Optional practices are enabled through documented project workflows and recorded in `PROJECT.template.md`; standard files are not removed to opt out. `EXTENSIONS.md` defines the optional-practice boundary.

Repository-specific rules belong in `PROJECT.template.md`. Language guides MAY extend `STYLEGUIDE.md` under `rules/STYLEGUIDE.<language>.md`. Roles in `ROLES.md` and `roles/` are vendor-neutral responsibility contexts, not prompts, agent configuration, or autonomous workflows. Change proposals in `proposals/` are used only when the project adopts that workflow.

Explicit user instruction overrides project extensions; project extensions override generic guidance. Extensions MUST NOT contradict this document, create authority levels, override repository evidence, or alter v1.0 core meanings.

## Specification Freeze and Versioning

AI-EOS v1.0.0 defines the stable core interface: `.ai/` structure, core filenames, document responsibilities, extension naming, precedence, evidence model, map lifecycle, and normative vocabulary. Version 1.2.0 adds backward-compatible Markdown-only ADR and RFL governance mechanisms, templates, and evidence bindings without changing those meanings.

- MAJOR: incompatible interface or normative-semantic changes; migration guidance required.
- MINOR: backward-compatible additions.
- PATCH: clarifications and non-semantic improvements only.

PATCH updates MUST NOT change requirement meaning. Documentation-only changes MAY be PATCH updates only when they do not alter interpretation.
