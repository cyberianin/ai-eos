# Project Map

This map is derived navigation guidance for a non-runnable reference project. Named paths below are repository evidence.

## Domain: HTTP API

**Statement:** The notes HTTP endpoints are represented by `src/notes_api/routes.py`.
**Knowledge state:** Verified
**Confidence:** High
**Evidence:** `src/notes_api/routes.py`; `tests/test_routes.py`
**Context:** Applies to the illustrative API boundary.
**Limitations:** The example omits a real server runtime.
**Last reviewed:** 2026-07-16

## Domain: Note storage

**Statement:** Notes are represented by an in-memory repository in `src/notes_api/repository.py`.
**Knowledge state:** Derived
**Confidence:** Medium
**Evidence:** `src/notes_api/repository.py`; `docs/storage.md`
**Context:** Intended as a small-project storage example.
**Limitations:** Persistence and concurrent writes are not modeled.
**Last reviewed:** 2026-07-16
