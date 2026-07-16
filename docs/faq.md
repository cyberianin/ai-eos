# FAQ

## What is an AI-EOS Instance?

A project-local `.ai/` package. The AI-EOS Standard is the versioned specification; the Reference Repository is its canonical publication and distribution.

## How does an assistant find `.ai/`?

Start with `.ai/AI.README.md`, exposed from the root README, assistant-specific configuration, explicit instruction, or onboarding. Hidden folders are not guaranteed to be indexed.

## Is `PROJECT.MAP.md` a source of truth?

No. Verify map claims against current repository evidence before using them as facts.

## Can we add language rules?

Yes. Add `.ai/rules/STYLEGUIDE.<language>.md` using `.ai/STYLEGUIDE.language.template.md`.

## Must a project use every optional practice?

No. The complete v1.1 `.ai/` package ships with every project, but roles, proposals, and other optional practices are recorded and enabled through project documentation and workflow rules. Do not delete standard artifacts to opt out.

## Are knowledge-entry evidence references a new source of truth?

No. They are readable pointers to repository artifacts. The repository remains the source of truth.
