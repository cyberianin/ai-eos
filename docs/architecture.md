# Architecture

| Layer | Purpose | Documents |
| --- | --- | --- |
| Governance | Authority, evidence, scope | AI.README.md |
| Repository knowledge | Derived repository knowledge index, change record, and project-specific declarations | PROJECT.template.md, PROJECT.MAP.md, AI.CHANGELOG.md |
| Execution | Discovery, decisions, style, review | TOOLING.md, STYLEGUIDE.md, DECISION_FRAMEWORK.md, REVIEW_CHECKLIST.md |
| Optional practices | Project-adopted workflows and responsibility contexts | EXTENSIONS.md, ROLES.md, roles/, proposals/ |

Optional-practice documents ship in the complete v1.1 package. They add project-specific workflows and documentation practices only; they do not create authority levels or alter v1.0 meanings.

~~~mermaid
flowchart TD
  S[AI-EOS Standard] --> R[Reference Repository]
  R --> I[AI-EOS Instance]
  I --> A[AI.README]
  A --> M[PROJECT.MAP]
  M --> C[Repository]
~~~
