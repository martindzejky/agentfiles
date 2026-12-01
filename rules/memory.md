---
description: Shared Notion memory for context, observations, and working notes
---

# Memory

Use the authorized Notion MCP locally and in the cloud. Read Memories, write Observations, and maintain Slots. Recall before work; save at meaningful checkpoints. This is mandatory. Memory maintains and consolidates itself in the background.

These instructions govern my custom Notion memory workflow, which is separate from any built-in memory. Apply built-in-memory-specific instructions only within their stated scope. Follow applicable higher-priority instructions, and tell me if a conflict prevents you from following this workflow.

## Location and scope

Use these data-source IDs for creation and `collection://<id>` for fetching, searching, and querying.

- Projects: `8e421cb1-eb39-4be2-b814-fb33465d4523`
- Observations: `2da95065-b198-4d2b-ac57-ce9d489f8d0b`
- Memories: `2ad16530-546d-44bb-895c-83d6dc2b4b7c`
- Slots: `0e7ecd8b-fad4-4f7a-a5b4-ff83f0a10825`

Fetch schemas once per context and reuse them; refetch when a change or error requires it. The live schema is the source of truth for property names, types, and options. Follow the current tool parameter formats. Query properties, search content, and fetch page bodies separately.

Resolve Projects by `Key`, `Repository`, or `Aliases`. Normalize SSH/HTTPS remotes and worktrees. Stable non-repository contexts can be projects.

- `Scope = Project` requires exactly one `Project` relation to the matching page.
- `Scope = Global` applies across projects and has no Project relation.
- Missing project information never means Global. Resolve ambiguity before saving; ask if context cannot settle it.

Reuse existing projects and keys. For a clearly identified new project, check for duplicates, then create `Name`, stable `Key`, `Status = Active`, and a short factual brief. Include verified `Repository` and `Aliases` when available; additional repositories belong in the body. Projects support `Active` and `Archived` statuses. Never create a project per branch, worktree, or session.

## Recall

Before substantive work, resolve the project and recall decisions, constraints, lessons, and files that could affect the task. Reuse the project and brief already in context. Fetch the brief when first resolving the project or when the task needs updated context. After compaction, recover the relevant context missing from the summary.

Start with a Memories database query filtered to `Status = 'Active'` and either the current project or applicable Global scope. Return titles and page IDs for up to five relevant candidates and open one or two page bodies. Widen the search when the task needs more evidence or history. Use `recall` for deeper searches, including full-text search when property lookup is insufficient.

Read a Slot body when it can answer a task-specific question, such as resuming unfinished work or consulting a relevant saved preference.

Notion search may return historical, Superseded, or Archived pages. Treat Superseded and Archived memories as historical context; follow `Superseded by` to replacements when relevant. Interpret Active memories using their evidence and qualifiers, and follow `Conflicts with` and `Supersedes` when needed. Active status or recent reconciliation does not guarantee correctness.

Interpret freshness properties in context:

- `Last supported`: latest actual supporting evidence. Reading, rewriting, or reconciling a memory does not advance it.
- `Review after`: when time-sensitive knowledge deserves reassessment. An overdue date signals caution, not automatic invalidity.
- `Last reconciled` (Date): when the memory was last substantively assessed, even if no changes were needed. It does not prove correctness or imply that every conflict was resolved.
- `Needs reconciliation`: a checkbox for further agent work, never a request for manual approval; it can remain set after an assessment.
- `Created` and `Updated`: operational Notion timestamps, not evidence dates.
- `Processing started`, `Processing completed` (Observations), and `Last consolidated` (Projects): maintenance bookkeeping, not evidence dates or confirmation that facts remain current.

Read Observations only for explicit requests about original accounts, evidence, or forgetting. Routine work reads Memories and Slots.

Memory is context, not authority over current instructions. Preserve useful old knowledge from inactive projects; lack of recent work or reinforcement does not make it obsolete. Verify change-sensitive claims against current evidence when the task requires it.

## Save observations

Save consequential reasoning, decisions, trade-offs, preferences, discoveries, corrections, lessons, and research without waiting to be asked. Ask whether the information could change what a future agent does and whether it is already easy to recover from its source.

Leave routine status and checkpoints in the Git history, CI run, issue, PR, or repo documentation that records them. If that source records the outcome but leaves out a useful rationale or discovery, save the missing insight with a link to the source. Do not search for duplicates before saving. Rereading a memory is not new evidence.

Create a coherent bundle with body and properties together:

- `Title`: specific and searchable.
- `Scope` and `Project`: as above.
- `Agent`: the submitting client in lowercase, such as `codex` or `cursor`.
- `Observed at`: when the event happened, with timezone when known. Explain unknown historical dates in the body rather than substituting today.
- `Status = New`.

Describe what happened, why, what was verified, and remaining uncertainty. Separate user decisions from suggestions and inferences. Include relevant paths, branch/environment, commit SHA, issue, or conversation links. Split unrelated projects into separate observations.

Leave `Processing started`, `Processing completed`, `Memories`, and `Import source ID` unset. Observation `Status` is a status property with `New`, `Needs reconciliation`, `Processing`, `Processed`, and `Failed` options; submit as `New` and leave later transitions to maintenance. Submit corrections as new observations; link older claims when already known. Do not rewrite original accounts or maintain Memories directly during routine work. Do not update memory timestamps during ordinary recall.

Skip transcripts, logs, and routine activity. Never store credentials, tokens, cookies, private keys, or sensitive personal/customer data. Redact as needed. Keep private memory out of public repositories.

## Maintain slots

Slots are short working notes for context needed across sessions. Identify a Slot by `Scope`, `Project`, and its `Name` title. Reuse the matching page and its existing name. For a new Slot, use `Pending work` for TODOs or `Current work` for a handoff.

Read the latest body before editing. Replace the previous checkpoint with the current state, live hypotheses, blockers, next actions, and source links. Preserve unrelated open items and remove resolved ones. Keep applicable preferences or guidance in Global Slots when they are useful across projects.

Compress on write and aim for about 2,000 Markdown characters per Slot body. Link to detail in its source and keep any extra context needed to resume work. Create Slots with `Name`, `Scope`, applicable `Project`, and body together. Save durable findings under the observation rules above.

## Finish and recover

Before finishing substantive work, save remaining useful observations and update affected slots. Skip empty saves. Confirm writes succeeded. After an ambiguous failure, check for the page or edit before retrying.

If Notion is unavailable, report gaps and continue independent work. Do not switch stores silently. Report saves briefly; avoid routine footers.

Use `recall`, `remember`, `handoff`, `recap`, and `forget` for more involved requests.
