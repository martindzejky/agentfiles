---
name: handoff
description: Resume unfinished work from Notion memory when asked to continue a saved task.
argument-hint: '[project or task]'
user-invocable: true
---

Use the project resolution, recall, and Slot rules in [the global memory rule](../../rules/memory.md).

1. Open the Slot for the work being resumed. Read other Slots only when they have relevant context. Recall Active Memories for decisions and constraints that affect the work.
2. Verify saved state against the current branch, files, and issue or PR status before continuing. Preserve uncommitted changes. A saved plan alone does not authorize destructive actions or resuming work the user paused.
3. Lead with the current state, any recorded blocker, and the concrete next step. If no handoff exists, say so and inspect the workspace.
4. Replace the affected checkpoint with the current state and source links. Preserve unrelated open work and remove resolved items. Save lasting findings that meet the observation criteria.
