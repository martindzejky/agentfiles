---
name: verification-before-completion
description: Use during iteration or before a completion claim to choose checks, reuse evidence that still applies, and verify actual results.
---

# Verification Before Completion

## Overview

Do not claim work is complete without verification.

**Core principle:** Evidence before claims.

## The Rule

Make completion claims only when the evidence covers the current result.

Use commands for tests and builds, and direct inspection or browser interaction for behavior that requires it.

## During iteration

- Check the changed behavior first. Broaden the check when a failure, a shared dependency, or the impact of a regression warrants it.
- Reuse a prior result when you can inspect it, it covers the same claim, and the inputs relevant to the check are unchanged. Consider the files, fixtures, configuration, dependencies, and environment the check relies on.
- If a relevant input changed, or you cannot tell whether the result still applies, rerun the affected check. Follow the project's required gates and any explicit rerun or independent verification requirements.

## Required Sequence

Before making a completion or success claim:

1. Identify the check that supports the claim.
2. Find an applicable result or run the relevant check.
3. Inspect the actual result; for commands, read the output and check the exit code.
4. Confirm the evidence supports the scope of the claim.
5. Only then state the result.

If verification fails, report the real status with evidence.

## What Counts

| Claim              | Required evidence                          | Not enough                        |
| ------------------ | ------------------------------------------ | --------------------------------- |
| Tests pass         | Applicable test run with 0 failures        | "Should pass now"                 |
| Linter clean       | Applicable lint output with 0 errors       | Partial check                     |
| Build succeeds     | Applicable build result with exit code 0   | Passing lint                      |
| Bug fixed          | Reproduced symptom no longer occurs        | Code changed                      |
| Regression covered | Verified red-green-pass cycle              | Test written once                 |
| Task completed     | Verified requirements and current diff     | Assuming implementation is enough |
| UI behavior works  | Exercise the affected user flow and states | A screenshot alone                |

## Red Flags

Stop if you are about to:

- say "done", "fixed", "working", or similar without evidence that still applies
- rely on confidence instead of observed results
- trust a partial verification for a broader claim
- move to commit, PR, or handoff without verifying
- use "should", "probably", or "seems" to imply success without verification

## Verification Patterns

**Tests**

Use the real test command and check that its result applies.
Read the full result.
Then say: "Tests pass" only if they actually pass.

**Build**

Use the real build command and check that its result applies.
Check exit code and errors.
Then say: "Build passes" only if it exits successfully.

**Bug fixes**

Reproduce the original issue.
Apply the fix.
Run the check that proves the symptom is gone.
Only then say the bug is fixed.

**Requirements**

Re-read the requested scope.
Check each requirement against the current implementation.
Report what is complete and what is still missing.

## Tooling Guidance

Use the available project and IDE tooling to verify claims:

- run the project's configured verification gates and relevant checks
- inspect command output directly rather than inferring
- inspect delegated or generated work and its actual verification results. Check gaps and validate behavior affected by integration.
- prefer complete checks over partial evidence when making broad claims

## Verification limits

A passing check supports only what it covers. If tooling, credentials, or the environment blocks verification, report what was checked, what remains unverified, and why. Do not substitute confidence for missing evidence.

## Bottom Line

Inspect the evidence. Run any missing checks. State what the results establish.

No evidence, no completion claim.
