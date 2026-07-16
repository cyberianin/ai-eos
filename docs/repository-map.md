# Repository Knowledge Index

`PROJECT.MAP.md` is a derived, human-readable repository knowledge index. It is not a source of truth or a replacement for maintained project documentation.

AI assistants may create and maintain entries; human maintainers accept repository knowledge changes.

Lifecycle: initialize unknown areas, discover permitted evidence, verify before marking Verified, maintain affected entries, and deprecate stale information.

Architectural or structural changes SHOULD include a map diff in the same change context. Changes to service boundaries, ownership, responsibilities, data flow, or external integrations SHOULD update the map before completion.

## Evidence Model

| State | Meaning |
| --- | --- |
| Verified | Confirmed by repository files, tests, maintained documentation, or explicit maintainer instruction. |
| Derived | Reasoned from multiple signals but not directly confirmed. |
| Uncertain | Requires confirmation. |
| Deprecated | No longer represents current state. |

Confidence is High, Medium, Low, or Unknown. Evidence sources: repository evidence, documentation evidence, test evidence, user instruction, generated documentation, and inference. Inference cannot create verified knowledge. Generated documentation cannot independently increase confidence.

## Knowledge Entries

Use a domain heading followed by a concise statement and the fields below. Evidence remains lightweight references to repository artifacts; it is not a separate ledger, database, or graph model.

```markdown
## Domain: Authentication

**Statement:** Browser sessions are validated by `src/auth/session.py`.
**Knowledge state:** Verified
**Confidence:** High
**Evidence:** `src/auth/session.py`; `tests/test_session.py`
**Context:** Applies to the current web application.
**Limitations:** Does not describe third-party identity-provider configuration.
**Last reviewed:** 2026-07-16
```
