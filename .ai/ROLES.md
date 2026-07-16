# Role System Guide

Roles are vendor-neutral responsibility contexts for collaboration. They are not prompts, agent configuration, autonomous workflows, or authority levels. Human maintainers retain final authority.

The generic role-definition template is `ROLES.role.template.md`. Concrete extensions live in the lowercase `roles/` directory.

## Using Roles

A project MAY adopt one or more roles through its completed `PROJECT.template.md` and workflow rules. Select a role to clarify responsibilities, boundaries, evidence needs, and collaboration expectations for a task. A person or assistant may contribute in more than one role, but role guidance does not override `AI.README.md`, repository evidence, or explicit user instruction.

## Core Role Files

- `roles/architect.md`
- `roles/developer.md`
- `roles/reviewer.md`
- `roles/researcher.md`
