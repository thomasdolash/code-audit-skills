---
name: find-reinvented-capabilities
description: Find capabilities the project rebuilds although a dependency, framework, runtime, standard library or upstream reference already provides them: a hand-rolled retry, parser, scheduler, cache, serialization, math routine or lifecycle that the platform guarantees. Use when a local implementation looks larger than its job, when a dependency is present but unused, or before adopting an upstream mechanism. Inspects the actual available implementation, compares semantics and integration cost, and prefers deletion over a wrapper. Fixes the parts that are safely fixable.
license: MIT
---

# Find reinvented capabilities

A capability already provided by the project's dependencies, framework, runtime, standard
library or upstream reference is often rebuilt locally. The local version costs maintenance,
drifts from semantics the platform guarantees, and misses the fixes the platform ships.

This is not duplication inside the codebase. `find-duplicate-code` owns two local copies of
one rule. This audit owns a local copy of a capability that already exists outside it.

## The failure that matters

The project writes its own parser, retry loop, scheduler, cache, padding arithmetic or
serialization step while a dependency it already ships provides the same capability. The
custom version passes the tests it was written for, then diverges at the edge the platform
solved years ago: an encoding, a clock, a cancellation path, an overflow.

**Report the capability, the local implementation, the available implementation, and
whether adaptation costs less than the custom code.**

## Procedure

1. **Name the capability, not the code shape.** "Parse the binary header", "retry a
   transient request with backoff", "serialize a message to the wire format". Two
   implementations of the same capability are one finding; two that merely look alike are
   not.

2. **Find what already provides it.** Check the project's dependencies first, then its
   framework and runtime, then the standard library, then the upstream reference the project
   already tracks. A dependency that is imported but unused here is a strong signal.

3. **Inspect the actual implementation, not the documentation claim.** Read the dependency's
   own source and types for the semantics that matter: lifecycle, ownership, ordering, units,
   error behavior, limits, cancellation, threading and persistence assumptions.

4. **Compare the contract, not the convenience.** Does the available implementation satisfy
   the claim the local code makes? Where does it differ: valid inputs, output meaning,
   ordering, duplicates, side effects, atomicity, error paths, version boundaries? A native
   capability that misses the contract is not a replacement.

5. **Price the adaptation.** Count the glue, the configuration, the behavior that must be
   preserved, and the consumers that must move. Compare that against the lines, tests and
   drift the custom implementation carries.

6. **Classify the finding:**
   - **unnecessary reinvention**: the platform satisfies the contract and adaptation is
     smaller;
   - **justified specialization**: the local version exists for a contract the platform
     cannot meet, and that reason is named;
   - **intentional replacement**: the project deliberately supersedes the platform's
     ownership or lifecycle, as an architecture decision with a stated reason;
   - **missing integration**: the capability exists but the project has not wired it, and
     the local code fills the gap.

7. **Do not assume native is preferable because it exists.** A framework's capability that
   changes observable behavior, ownership or dependency direction is a redesign, not a
   cleanup.

## Fixing

- **Unnecessary reinvention: delete the local implementation** when the platform capability
  satisfies the same contract and the call sites move without behavior change. Prefer
  deletion over a compatibility wrapper that keeps both alive.
- **Justified specialization: keep it, and record the contract the platform cannot meet** so
  the next reader does not re-open the question.
- **Intentional replacement: keep the project's version as an architecture decision.** Name
  what it replaces and why the platform's ownership or lifecycle does not fit.
- **Structural swaps: confirm first.** Replacing a local mechanism with a dependency's
  changes memory, ordering, error paths and ownership. Show the semantic comparison and the
  consumers before rewriting.

## Report

| capability | local implementation | available implementation | contract comparison | verdict | action |
| --- | --- | --- | --- | --- | --- |
| retry with backoff | `retry.ts` | `HttpClient` retry policy | local adds jitter the client lacks | justified specialization | keep, name the gap |
| binary header parse | `read_header()` | `codec.decode_header()` | same units, same bounds check | unnecessary reinvention | delete, call the codec |
| job scheduling | `scheduler/` | runtime `setInterval` | runtime cannot persist across restart | intentional replacement | keep, record the reason |

Then per finding: the capability as one sentence, the local lines and tests it costs, the
semantics the available implementation guarantees or lacks, and the adaptation price.

Close with: **deleted**, **kept as specialization**, **kept as intentional replacement**,
and **not a capability** where the local code adds something the platform does not provide.

Ask of every custom implementation: would the project still need this if the dependency
were used as intended?