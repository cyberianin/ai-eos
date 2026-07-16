# AI Knowledge Change Record

This file records changes to AI-facing repository knowledge. It is not a product-release changelog and MUST NOT contain the release history of AI-EOS or this template repository; that history belongs in the repository-root `CHANGELOG.md`.

Use this record only when a change alters what an AI assistant needs to know about a repository, or changes the location or meaning of an AI-facing contract, example, or instruction. It complements `PROJECT.MAP.md`: the map describes the current repository, while this record explains why AI-facing knowledge was added, changed, or deprecated.

## When to Add an Entry

Add an entry when any of the following changes:

- a repository contract: public API, event, schema, configuration format, data format, or compatibility rule;
- repository structure, component responsibility, service boundary, ownership, data flow, or external integration;
- the authoritative location of a contract, example, test, or maintained documentation;
- an AI-facing instruction, template, or adopted practice that changes how work is performed.

Do not add an entry for a localized implementation change that does not change repository knowledge or an AI-facing contract. Do not use this file to duplicate a code diff, release note, or `PROJECT.MAP.md` entry.

## Entry Format

Add newest entries first. Replace the italic guidance with concise, evidence-backed information.

## YYYY-MM-DD - Short knowledge or contract change

| Field | Record |
| --- | --- |
| **Reason** | *Why the AI-facing knowledge changed.* |
| **Changed knowledge** | *What an assistant must now understand differently.* |
| **Update locations** | `PROJECT.MAP.md`; `path/to/authoritative-contract-or-example` |
| **Applies when** | *Circumstances in which this guidance or contract is relevant.* |
| **Evidence** | *Repository files, tests, maintained documentation, or explicit maintainer instruction.* |
| **State** | *Verified, Derived, Uncertain, or Deprecated.* |

`Update locations` MUST point to the source-of-truth contract, example, or instruction whenever one exists. If the source location is unknown, mark the entry `Uncertain` and identify the investigation needed; do not invent a path.

## Example Entry

## 2026-07-16 - Session configuration contract moved

| Field | Record |
| --- | --- |
| **Reason** | Configuration validation moved from an application module to a dedicated schema. |
| **Changed knowledge** | Session settings are defined by the schema; the old module is no longer authoritative. |
| **Update locations** | `PROJECT.MAP.md`; `config/session.schema.json`; `docs/configuration.md`; `tests/test_session_config.py` |
| **Applies when** | Adding or changing session configuration values. |
| **Evidence** | `config/session.schema.json`; `tests/test_session_config.py` |
| **State** | Verified |
