# Project Extensions

## Purpose

This document defines the boundary for project-adopted optional practices in AI-EOS v1.1. The complete `.ai/` package ships together; a project records which practices it uses in `PROJECT.template.md` and in its workflow rules rather than deleting standard artifacts.

## Optional Practices

Projects MAY adopt role guidance, language rules, change proposals, ADRs, RFL, additional review practices, and other project-specific documentation workflows. Each adopted practice SHOULD identify its owner, lifecycle, and compatibility impact in the completed project extension.

ADR and RFL are portable documentation mechanisms. Their content is project-specific: do not copy domain rules, formulas, failure modes, or production constraints from another repository without verifying them locally.

- **Owner:** the human maintainer or team responsible for keeping the practice useful and current.
- **Lifecycle:** how the practice is introduced, reviewed, changed, and retired.
- **Compatibility impact:** whether it affects public interfaces, data, security boundaries, deployment, or other project commitments.

## Invariants

Extensions add project-specific workflows and documentation practices. They do not create authority levels, override human decisions or repository evidence, alter v1.0 core meanings, or turn AI-EOS into an autonomous workflow system.

When an extension conflicts with core governance, `AI.README.md` governs. Explicit user instruction remains highest precedence.
