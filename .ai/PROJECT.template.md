# Project Extension Template

> Complete this document for a specific repository. Replace bracketed placeholders with verified information. Do not place universal governance rules here.

## Project Identity

- **Project name:** [name]
- **Purpose:** [what problem this repository solves]
- **Primary users or consumers:** [audience]
- **Current lifecycle state:** [active, maintenance, experimental, etc.]

## System Overview

Describe the major capabilities, system boundaries, external actors, and high-level data or control flow.

## Architecture

Describe the intended architecture, component responsibilities, dependency direction, integration boundaries, and prohibited coupling. Link to architecture decision records when present.

## Repository Structure

List stable top-level directories and their purposes. Keep this section high-level; use `PROJECT.MAP.md` for living navigation knowledge.

## Technology and Environments

- **Technology stack:** [languages, runtime, frameworks]
- **Supported environments:** [development, test, deployment targets]
- **Build and validation entry points:** [commands or links]
- **External dependencies and services:** [dependencies, ownership, contracts]

## Interfaces and Operations

- **Public interfaces:** [APIs, CLIs, events, schemas]
- **Deployment model:** [how the system is packaged and deployed]
- **Configuration model:** [sources, validation, precedence]
- **Data and migration constraints:** [compatibility and retention expectations]

## Quality and Security Requirements

- **Security requirements:** [authentication, authorization, privacy, regulatory needs]
- **Performance and reliability requirements:** [measurable expectations]
- **Observability requirements:** [logs, metrics, traces, alerts]
- **Testing requirements:** [required suites, environments, acceptance checks]

## Adopted Optional Practices

Record use of optional practices that ship in the complete v1.1 package. Do not delete standard artifacts to opt out.

| Practice | Adopted? | Owner | Lifecycle | Compatibility impact |
| --- | --- | --- | --- | --- |
| Role guidance (`ROLES.md`, `roles/`) | [yes/no] | [owner] | [review/change/retire] | [impact] |
| Change proposals (`proposals/`) | [yes/no] | [owner] | [review/change/retire] | [impact] |
| Architecture decisions (`adr/`) | [yes/no] | [owner] | [review/change/retire] | [impact] |
| Research Formulas Layer (`rfl/`) | [yes/no] | [owner] | [review/change/retire] | [impact] |
| Language rules (`rules/`) | [yes/no] | [owner] | [review/change/retire] | [impact] |
| Other project practice | [yes/no] | [owner] | [review/change/retire] | [impact] |

## Local Rules and Known Limitations

Record verified project-specific conventions, compatibility commitments, operational constraints, known limitations, and explicitly accepted trade-offs.

## Maintenance

Project owners SHOULD keep this document aligned with intended project direction. AI assistants MUST distinguish its declared intent from current repository reality and verified behavior.
