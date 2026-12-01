---
name: stage-reviewable-steps
description: Stage completed, unstaged Git changes one small batch at a time when the user asks for an interactive review. Iterate on each staged diff and commit it after approval before staging the next batch.
---

# Stage reviewable steps

Use this once implementation is complete and the changes are unstaged. Use [work-in-reviewable-steps](../work-in-reviewable-steps/SKILL.md) when implementation itself should pause for review between steps.

1. Inspect `git status --short`, `git diff`, and `git diff --cached`. Identify the changes in scope, including relevant untracked files. Preserve existing staged and unrelated work. If existing staged changes would mix with the review or commit, resolve that with the user first.
2. Outline a short sequence of commits, ordered by dependency. Group related behavior and its tests into the smallest batch that can be understood and validated on its own. Stage only that batch. Use selected hunks when a file contains changes for multiple steps. Leave later work unstaged.
3. Check `git diff --cached` and the remaining unstaged diff. Verify the staged batch on its own when later changes could mask a failure. Present only the current batch, explain what it changes and why, and report how it was verified. Pause for review.
4. Apply feedback to this batch and restage only the affected hunks. Check the refreshed staged diff and run the relevant checks. Show the updated batch and wait for approval again.
5. Commit only the approved batch, using the repo's commit conventions, when the user authorizes the commit. If the user commits it themselves, verify the commit. Once the batch is committed, stage the next one and pause for review again.

Finish when all in-scope batches are committed. Report the commits and any work still staged, unstaged, or untracked.
