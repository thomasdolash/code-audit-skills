---
name: find-verification-integrity
description: Find test and build results that are not evidence of the code under test: a suite run against a stale artifact, requested tests silently excluded, a zero-test run reported green, errors or unexpected warnings accepted as success, parallel runs overwriting shared outputs, results attributed to another revision, or a previous run's report mistaken for current. Use when a green result gates a change, when build and test are separate steps, or when the evidence must name its revision and configuration. Fixes the parts that are safely fixable.
license: MIT
---

# Find verification integrity gaps

A green result is evidence only when the artifact executed, the tests selected, the verdict
rule and the report all describe the code under test. Each link can agree on the word
"passed" while describing a different thing.

`find-verification-adequacy` asks whether a check can fail. This audit asks whether the
reported result is a valid observation at all.

## The failure that matters

The suite runs an old binary, the selector silently excludes the changed test, the runner
exits zero with no tests executed, or a warning the code introduced is accepted as success. A
result was produced and reported, so nobody looks again, and the change lands on evidence
that describes something else, or nothing.

**Report the evidence claim, what was actually built, selected and executed, and the link
that does not bind.**

## Procedure

1. **Name the evidence claim.** Which revision, which build command, which test command,
   which target configuration, and which report does the result come from?

2. **Trace the build to the artifact executed.** Is the binary, package, bundle or container
   the one built from this revision? Look for a stale cache, an incremental step that skips,
   a path or configuration that loads a different artifact, and a build and run that use
   different configurations.

3. **Trace selection.** Which tests were requested, which were selected, and which were
   excluded without a line in the report: a glob that misses, a tag or suite filter, a
   conditional skip, a platform guard. Count discovered against selected.

4. **Trace execution completeness.** Zero tests executed is not a pass. A run whose report
   is empty, truncated, quarantined, timed out or interrupted is not green. State how many
   tests passed, failed, skipped and did not run.

5. **Trace the verdict rule.** What does the runner accept as success: the exit code, an
   error or warning string in the output, a fallback `|| true`, a tail that hides the first
   failure, a retry that swallows the last attempt. A success reported after the failure is
   not that failure's verdict.

6. **Check isolation and attribution.** Parallel runs sharing a report, cache or temp path;
   a report written by an older run; a run whose environment differs from the claimed target;
   results attached to a revision the artifact was not built from. Bind the report to the
   revision and configuration it observed.

7. **Construct the witness.** Name a change to the code, the selection or the environment
   that would still produce the same green report. That gap is the finding.

## Fixing

- **Local provenance and verdict repairs: fix now.** Pin the artifact by revision or hash,
  make an empty selection a failure, reject a zero-test run, fail on output the code cannot
  explain, write the report with its revision and configuration, and isolate parallel run
  directories.
- **Pipeline and report-schema changes: confirm first.** Changing the build layout, the
  report format or the CI pipeline touches every consumer of the result. Show the broken link
  and the intended binding first.
- **Do not accept a green that names nothing.** A result without its revision, selection and
  configuration is a claim, not evidence.

## Report

| evidence claim | artifact actually executed | selection | verdict rule | report names | gap |
| --- | --- | --- | --- | --- | --- |
| `test` on `main` | a binary from the previous build | the changed test filtered by tag | exit code only | no revision | stale artifact |
| `ci` job green | correct build | 0 of 12 selected | `0 tests` exits 0 | no count | empty run reported |
| `bench` result | correct build | all selected | warnings ignored | previous report reused | stale report |

Then per finding: the claim, the link that fails, the change that would still report green,
and whether the gap was observed or reasoned.

Close with: **bound to its revision**, **made to fail on an empty selection**, **confirmed
with the owner** for pipeline changes, and **not a gap** where the runner already binds all
four links.

Ask of every green result what it would have said if the change had been absent.