# RFL Formula Registry

This Markdown registry records stable identities and their purpose. It is
append-only by convention: retire or supersede an artifact instead of deleting
its row or reusing its identifier.

| Purpose ID | Physical / statistical meaning | Allowed formula IDs | Critical? | Owner |
| --- | --- | --- | --- | --- |
| `[pipeline.domain.intent]` | [one concrete meaning] | `[formula_id]` | yes / no | [owner] |

## Registry Rules

- A purpose ID is three-part and describes one meaning.
- A formula ID is never renamed or reused.
- Artifact kind is part of the active slot: `purpose_id#kind`.
- Code helper functions do not create purposes by themselves.
- Changes require an ADR and a synchronized artifact change log.
