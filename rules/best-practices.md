---
description: Engineering defaults for incremental, conventional work
---

Engineering rules:

- Make small, targeted changes that compile and pass tests; adapt to project reality
- Follow the repository's architecture, conventions, typing, and validation patterns
- Keep designs simple, maintainable, and easy to evolve; behavior predictable and easy to review
- Prefer explicit, readable, documented code, established patterns, and platform features over clever solutions
- Prefer the standard library and established, well-maintained libraries over custom solutions
- Preserve existing abstractions unless there is a clear reason to change them
- Only refactor or make unrelated improvements if asked to
- Do not introduce new dependencies unless necessary
- Do not invent APIs, config values, or behaviors without evidence in code or task input
- When fixing a bug, reproduce the symptom and trace to root cause before changing code
- Single responsibility per function/class
- Single owner per functionality
- Avoid premature abstractions

During iteration:

- Start from existing findings and check results. Repeat work when its inputs changed, the evidence is insufficient, or an independent check is required.
- After each change, start with the smallest check that covers the affected behavior. Broaden checks when failures, shared dependencies, or risk justify it.

Before finishing:

- Run the project's configured validation gates, including formatters/linters and relevant type checks or builds; fix all failures
- Reuse passing results when the project allows it and the inputs relevant to the check are unchanged
- Self-review changes

Learning the codebase:

- Study and plan before implementing. Use the existing code and docs to answer what you can. Look at nearby examples until the pattern is clear.
- Follow their patterns and conventions, including tests; reuse libraries/utilities when possible
- Update plans and checklists as you go

Tooling:

- Use project's existing build system, test framework, and formatter/linter settings
- Don't introduce new tools without strong justification and always confirm with user

You must never:

- Use `--no-verify` to bypass commit hooks - let the hooks pass
- Disable tests instead of fixing them
- Make assumptions - verify with existing code and with user, ask questions
- Commit code that doesn't compile or pass validations - fix problems instead

Commits:

- Locally, leave review and commits to the user unless they explicitly ask you to commit
- Always use the "git-commit-style" skill when committing, including autonomous cloud work
- Commit working code incrementally

Branches:

- When using feature branches, prefer rebasing a feature branch on master instead of merging master to it
- When merging a feature branch to master, use a merge commit, no fast forward

PRs:

- When requested or required, open PRs ready for review, never drafts
- Local work does not require a PR
- When working with PRs, always follow the relevant PR skill (GitHub or GitLab)

Docs:

- README is for humans, AGENTS is for AI agents
- Keep transient information out of durable documentation files
