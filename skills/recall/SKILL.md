---
name: recall
description: Find saved decisions, facts, or reasoning in Notion memory beyond routine recall.
argument-hint: '[topic, file, or decision]'
user-invocable: true
---

Use the data sources, scope rules, and freshness meanings in [the global memory rule](../../rules/memory.md).

1. Reuse context already in the session. Query Memories properties for `Status = 'Active'` and either the current project or applicable Global scope. Match titles using specific terms such as a feature, decision, file path, or commit SHA. Start with up to five candidates and fetch one or two relevant bodies. Expand when those do not answer the question.
2. Use full-text search scoped to Memories when property lookup misses relevant content. Full-text search can include historical records. Check the candidate IDs in one property query for status and scope before fetching their bodies. When tools can be composed, pass on only the filtered shortlist and relevant excerpts. Preserve qualifiers, evidence, and useful source links.
3. Inspect the selected records' applicability and relationships. Follow `Source observations` only for explicit requests for original accounts or evidence. For historical questions, include Superseded and Archived memories deliberately and explain their applicability. For code questions, verify the commit or file with Git before attributing saved reasoning to it.
4. Link supporting pages. Separate recorded facts, current verification, and inference. Report conflicts or gaps.

A missing search result does not prove something never happened. Try relevant alternate terms before reporting that no saved context was found.
