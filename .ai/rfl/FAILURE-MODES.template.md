# RFL Failure Modes Registry

Use controlled, lowercase identifiers. Add a new identifier only with an ADR.

| Identifier | Meaning | Typical mitigation |
| --- | --- | --- |
| `[failure_mode]` | [specific numerical, logical, or evidence failure] | [mitigation] |

Do not use vague labels such as `bad`, `bug`, or `unknown`. A failure mode must
describe a recognizable way the artifact can produce an invalid or misleading
result.
