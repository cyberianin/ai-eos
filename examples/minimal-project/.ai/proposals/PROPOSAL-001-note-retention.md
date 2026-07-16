# Proposal: Add note-retention deletion

- **Status:** Draft
- **Impact:** HIGH
- **Owner:** Example maintainer
- **Date:** 2026-07-16

## Summary

Add deletion of notes older than a configured retention period.

## Context and Evidence

Repository evidence: `src/notes_api/repository.py`; `src/notes_api/routes.py`; `docs/storage.md`.

## Impact Assessment

- **Public APIs and compatibility:** A deletion endpoint or changed read behavior may affect clients.
- **Data and migrations:** Existing notes may be removed.
- **Security or permission boundaries:** Authorization for deletion requires review.
- **Deployment architecture:** A scheduled cleanup process may be needed.
- **Irreversible operations and rollback:** Deletion is irreversible unless backups are designed.

## Alternatives and Trade-offs

Keep notes indefinitely, soft-delete them, or delete after retention. The preferred approach requires human review because the operation is irreversible.

## Validation and Rollout

Define authorization tests, retention-boundary tests, a dry-run option, and recovery expectations before implementation.

## Decision

Pending human maintainer decision.
