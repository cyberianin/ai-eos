# Project Map

A derived, human-readable repository knowledge index. It supports navigation and engineering context; it is not a source of truth and must be verified against current repository evidence before use as fact.

## Map Metadata

- Map Version: 1.1.1
- Knowledge Revision: 0
- Knowledge State: Uncertain
- Confidence: Unknown

## Evidence Model

| State | Meaning |
| --- | --- |
| Verified | Confirmed by repository files, tests, maintained documentation, or explicit maintainer instruction. |
| Derived | Reasoned from multiple signals but not directly confirmed. |
| Uncertain | Requires confirmation. |
| Deprecated | No longer represents current state. |

Confidence is High, Medium, Low, or Unknown. Evidence sources are repository evidence, documentation evidence, test evidence, user instruction, generated documentation, and inference. Inference MUST NOT be treated as verified evidence. Generated documentation MUST NOT independently increase confidence.

## Knowledge-Entry Format

Use one concise entry per useful domain. A domain heading, statement, knowledge state, confidence, evidence references, context, limitations, and last-reviewed date make the entry readable and reviewable. Evidence is a lightweight reference to repository artifacts, not a separate ledger, database, or graph model.

```markdown
## Domain: [domain name]

**Statement:** [concise claim about the repository]
**Knowledge state:** [Verified | Derived | Uncertain | Deprecated]
**Confidence:** [High | Medium | Low | Unknown]
**Evidence:** `[repository/path]`; `[other repository artifact]`
**Context:** [where or when this claim applies]
**Limitations:** [known gaps, exceptions, or scope limits]
**Last reviewed:** [YYYY-MM-DD]
```

Entries may have multiple evidence references. Repository paths named as evidence are pointers to the source of truth, not a substitute for inspecting it.

## Maintenance

1. Initialize unknown entries.
2. Discover through permitted evidence.
3. Verify before marking an entry Verified.
4. Maintain after structural or architectural change.
5. Deprecate outdated information rather than silently erasing it.

Architectural or structural changes SHOULD include a map diff in the same change context. Changes to service boundaries, ownership, responsibilities, data flow, or external integrations SHOULD update the map before completion, recording evidence references and reason.
