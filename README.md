# AI-EOS

**Version 1.2.0**

AI-EOS (AI Engineering Operating System) is a portable AI Engineering Standard for collaboration between humans, AI assistants, and repositories. It is a governance and collaboration framework, not a runtime operating system.

## Audience

AI-EOS is intended for engineers, teams, and repositories that integrate AI assistants into development workflows.

## Goals

- Provide portable AI engineering governance.
- Separate governance, repository knowledge, and execution guidance.
- Reduce repeated repository rediscovery.
- Remain independent of languages, vendors, IDEs, and execution environments.

## Design Principles

- Repository-first reasoning over AI assumptions.
- Incremental repository understanding.
- Human authority over AI autonomy.
- Markdown-first knowledge that people and assistants can read together.

## Scope

Included: governance, repository knowledge index, execution guidance, documentation, Mermaid diagrams, language-style extensions, role guidance, optional project practices, proposal templates, non-runnable reference examples, and a non-binding roadmap.

Not included: automation, CLI tooling, IDE integrations, runnable examples, code generators, official language profiles, schemas, extension-version registries, or tooling configuration.

AI-EOS does not prescribe project-specific architecture, coding methodology, business decisions, security policy, deployment strategy, or testing philosophy unless explicitly extended.

## Discovery

An AI-EOS Instance is a project-local `.ai/` package. [`.ai/AI.README.md`](.ai/AI.README.md) is the primary entry point for AI assistants. Instances SHOULD expose it through a root README link, explicit instruction, or onboarding because hidden folders are not guaranteed to be indexed.

## Adopt

1. Copy the complete `.ai/` package into a repository.
2. Complete `.ai/PROJECT.template.md`.
3. Initialize `.ai/PROJECT.MAP.md` from evidence.
4. Expose `.ai/AI.README.md`.
5. Record adopted optional practices in `PROJECT.template.md`; do not delete standard artifacts.
6. Add `.ai/rules/STYLEGUIDE.<language>.md` only when needed.

Optional practices ship with every v1.1 package. Projects enable them through documentation and workflow rules, not by removing standard files. A v1.0-style project remains valid after copying the full v1.1 `.ai/` folder without enabling optional workflows.

~~~mermaid
flowchart TD
  H[Human] --> G[Governance]
  G --> D[Discovery]
  D --> M[PROJECT.MAP]
  M --> C[Repository]
  C --> R[Review]
  R --> M
~~~

Maintainer: [cyberianin](https://github.com/cyberianin).
