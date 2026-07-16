# Large-Project Scenario

This non-normative scenario illustrates one way a multi-service repository can use AI-EOS v1.1. It does not create additional requirements.

A repository contains `services/catalog/`, `services/orders/`, and `platform/deployment/`. Its root `.ai/AI.README.md` remains the discovery entry point. `PROJECT.MAP.md` uses separate domain headings for each service and for cross-service contracts, each pointing to the relevant source, tests, API definitions, or deployment files as evidence.

The project records its adopted practices in `PROJECT.template.md`: maintainers use the architect role for service-boundary changes, require proposals for HIGH-impact changes, and update relevant map entries with review dates. Teams may keep service-local documentation, but it supplements rather than replaces the root package and repository evidence.

For a deployment-topology change, the proposal links to the affected manifests and service contracts. Reviewers verify those artifacts and record remaining uncertainty in the map. No special registry, database, or automation is required.
