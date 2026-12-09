# Prevent defects while writing

Apply these while you generate code. Each is a directive the result can be tested against, so
a broken rule is a defect already written, not a description of one.

**Apply only the rules relevant to the change.** Do not expand scope, introduce abstractions,
or add verification work to satisfy a rule whose failure mode is absent. Where a rule reads as
an absolute, it biases the default; keep an exception only when you can still name the break it
leaves open. The controlling principle: **if you cannot name the concrete defect a mechanism
prevents, do not introduce the mechanism.**

## Repair the property, not the reproduction

- **Repair the violated property, not merely its reproduction.** A failing input exposes a
  general invariant. Identify that invariant and examine every other path that depends on it,
  rather than only the path the reproduction happened to take.
- **When corrections accumulate around one mechanism, reassess the mechanism.** Successive
  guards, special cases and iterations around the same mechanism are evidence that the
  mechanism itself is wrong. Stop and re-derive its contract before adding another guard.
- **A passing reproduction does not establish the algorithm's correctness.** It establishes
  that one input now behaves. Say which property is proven and which remains unproven.

## Scope and proportionality

- **Use the smallest mechanism that satisfies the demonstrated contract.** Do not introduce
  persistent state, concurrency, abstraction layers, caches or recovery machinery unless the
  behavior or its constraints require them; complexity kept for a future possibility needs an
  explicit justification.
- **Do not invent requirements while implementing or repairing behavior.** Derive the expected
  behavior from the task, the existing contracts and the observable callers. Distinguish an
  established requirement from your own assumption, and resolve consequential uncertainty
  before encoding it as a guard, invariant or test.
- **Pre-existing is not an exemption.** Where your change touches, depends on or exposes a
  violation, repair it. A defect you build on is yours, whatever its age. Recording it is not a
  repair: where it genuinely cannot be repaired in this change, the record names the limit, what
  removes it, and the change that will take it.
- **A limitation is a contract or it is a defect.** A documented limit is grounded in something
  measurable and outside the code: a device capability, an allocation budget, a protocol, or a
  dependency's own guarantee. An implementation limitation stated in prose is a defect with a
  write-up, and the write-up does not change what it is. Neither a comment, a document, a test name
  nor a spec entry makes a wrong decision acceptable.
- **Anticipate what comes next, and build the smallest shape on the way there.** A decision should
  point at the intended destination and still be the least code that works now. Do not build the
  destination in advance, and do not take a step you already know will be thrown away.
- **No compatibility for anything still in its infancy.** A shim, fallback, migration or legacy
  branch is justified only for a format, protocol or caller that is already at a stable release, or
  that is outside the project's control. Delete one in the same change that makes it dead, and give
  a surviving one a named consumer and a removal condition.

## Architecture and ownership

- **Locate the existing owner before adding a capability.** Find the place that already
  establishes this fact, rule or lifecycle; extend it, or state why a second authority is
  required.
- **One authoritative owner per fact, rule, responsibility and lifecycle.** Two components
  that each establish the same fact agree by coincidence, and the next change makes them
  diverge.
- **Public interfaces expose supported operations, not unrestricted access to internal
  commitment mechanisms.** A caller that can reach the mutation can skip the lifecycle, the
  invariant or the authorization.
- **Check what a dependency already provides before rebuilding it.** Read the dependency's
  own implementation and types; adopt it when its semantics fit, and record the contract it
  cannot meet when it does not.
- **Dependencies point toward the reusable capability, not toward its consumers.** Reusable
  infrastructure does not know an application's policy, a concrete consumer or a deployment
  choice.
- **Separate responsibilities because they change independently, not to satisfy a file-size
  target.** A unit that must change for two unrelated requesters is the finding.
- **When replacing an implementation, name what becomes redundant and remove it in the same
  change.** A compatibility wrapper that keeps both alive needs a named consumer and a
  removal condition.

## Obligations and configuration

- **A mandatory transition happens whatever the outcome.** Destruction, revocation,
  expiration, disconnection, source removal and forced retirement are not optional. Their
  teardown runs even when the ordinary operation failed, was refused, or never completed, and
  a terminal outcome is reported only after the underlying state has ended.
- **Observation and preparation do not mutate authoritative state.** A function that reads,
  validates, resolves, captures, serializes, previews or simulates returns a value. A mutation
  to a registry, counter or cache inside it needs an explicit ownership, lifetime and failure
  contract.
- **Every supported configuration preserves the behavioral contract, not identical code.**
  Code removed by a build mode, feature flag or dependency option cannot have been carrying a
  validation, initialization or synchronization requirement. The configurations must agree on
  observable behavior, not run the same instructions.

## Failures and state

- **Every failure reaches someone who can act.** Propagate it; if you degrade deliberately,
  return a value the caller cannot mistake for success. Never a bare `catch`, never a fault
  mapped to `null`, `[]`, `0`, `false` or a default the caller reads as data. Keep the cause
  when you re-wrap.

```js
catch (error) {
  throw new OrderLoadError(orderId, { cause: error });
}
```

- **Mutations preserve their consistency contract across failure and interruption.** Define the
  commit boundary and distinguish the committed, recoverable and rolled-back states. Where an
  operation can be repeated, make the repetition safe or detect the duplicate. Retry only
  recoverable failures, with bounded attempts and an appropriate delay policy.
- **Every acquisition names the path that releases it.** Release on success, early return,
  throw, cancel and timeout (guard, `defer`, `finally`); acquire after the guard clauses; make
  release idempotent.
- **Stateful lifecycles have explicit ownership and valid transitions.** Represent distinct
  states when their behavior differs; define the terminal states and the applicable exits for
  success, failure, cancellation, timeout and recovery. Avoid combinations of flags that
  represent impossible states.
- **Accepted asynchronous work has an explicit completion contract.** Define its progress
  assumptions and the conditions under which it completes, expires, cancels or reports
  failure. Prevent unbounded retries, lost wakeups and indefinite pending states where the
  contract promises eventual resolution.

## Concurrency and time

- **Shared mutable state names its required order** (linearizable, ordered by generation, or
  mutually exclusive) and is protected by the smallest mechanism that enforces it. Discard
  stale results by generation.
- **Operations that require reproducibility use deterministic inputs and ordering.** Cache keys
  cover every result-affecting input; comparisons define a stable order where one is required;
  signatures use a canonical representation; inject clocks, randomness and external state
  where deterministic testing or replay requires control.

## Boundaries and data

- **Every boundary between two components states units, origin, range inclusivity, encoding
  and, for time, the clock and the base, on both sides.** Convert explicitly, and probe the
  empty, first, last, overflow and non-ASCII cases.
- **A precondition (sorted, unique, non-empty) is established at the trusted boundary** with
  the same comparator and domain as the consumer, or the input is rejected.
- **Data that crosses a stage carries a stable identity, not a position.** Remap indices when
  the domain changes; do not alias one mutable object across records.
- **A borrowed reference is valid only while its owner and storage remain valid.** Trace every
  intervening mutation, recursive call, callback, suspension and structural change. Reacquire
  through stable identity, or retain owned data, when validity cannot be established; weak
  ownership is not a lifetime guarantee.
- **Reachable states are accepted states.** Where a state is serialized, persisted, migrated,
  cloned, checkpointed, replayed or exported, every state a mutating operation can reach must
  be accepted on restoration, not only the initial state; a narrower accepted set is the
  finding.
- **Distinct identities do not share a key.** Where two concepts happen to have equal
  representations, name the equality relation each operation needs before a comparison,
  canonicalization or fallback match treats them as the same.
- **An invariant is derived from intent and preserved in every mutating path:** create,
  update, delete, merge, rollback, recovery.
- **One rule has one home.** Merge only what changes together; a merge that needs a parameter
  to tell its callers apart is the wrong abstraction.
- **Every accepted input (config, flag, parameter, field) takes effect, or is rejected, or is
  marked inert.** Keep the validator in step with the consumer's real domain; never drop a
  field silently.

## Numbers

- **A computation with a tolerance avoids cancellation and overflow-before-cast,** uses a
  stable or compensated reduction where it accumulates, and is checked against a
  higher-precision reference.

## Growth and cost

- **Avoid repeated work that changes the expected scaling behavior.** Identify the input
  dimension, reuse loop-invariant computation, and batch or index repeated lookups when doing
  so materially improves complexity or measured cost. Do not add indexing or caching without a
  corresponding benefit.

```js
// O(n × m)
users.filter(user => allowedIds.includes(user.id));

// O(n + m), with additional storage
const allowed = new Set(allowedIds);
users.filter(user => allowed.has(user.id));
```

- **Every persistent collection is bounded by construction** (a cap, an eviction or TTL,
  backpressure, retention) or has a stated reason it cannot outlive its input.
- **A bound rejects only invalid work, or is an explicit operational contract.** For every cap,
  budget or deadline, state the failure it prevents, the dimension it counts, whether ordinary
  valid input can exhaust it, what survives exhaustion, and how the operation continues. A
  **hidden or inappropriate** limit that refuses a supported workload is a defect, not a
  safeguard; an explicit, configurable resource budget may legitimately refuse work that exceeds
  the operational contract it states, and the contract must be discoverable rather than implied.

## Code shape

- **Keep related behavior cohesive and independently understandable.** Prefer guard clauses
  where they simplify control flow; extract a function when it represents a meaningful
  operation or isolates complexity. Do not split logic to satisfy a size, nesting or
  parameter-count target.
- **A unit over 2000 lines, or a function over 200, is a defect rather than a style note.** Past
  that size no reader, human or agent, holds the unit in one pass, and every change to one part
  costs a read of the whole. Split it on a named boundary in the change that touches it; where the
  split cannot be made safely in that change, record the overage, the boundary you would use, and
  why. The line count still does not choose the split: it decides that there is one.

```js
// Prefer
if (!user) return notFound();
if (!user.canEdit(document)) return forbidden();
return save(document);

// In loops
for (const item of items) {
  if (!item.enabled) continue;
  process(item);
}
```

- **Keep module boundaries aligned with responsibilities.** When you modify an oversized unit,
  separate responsibilities only where doing so improves locality, ownership or
  maintainability. Do not refactor nearby code you were not asked to change.
- **Defensive behavior must protect a real boundary or failure mode.** Keep necessary
  validation; avoid speculative guards, compatibility shims and fallbacks that conceal defects.

## Checks

- **Every check can fail.** Derive the expected value by hand and assert the outcome, not the
  arrangement. A boundary, empty, first, last or failure input belongs to one parameterised case
  or one property assertion, not to a case per permutation.
- **An assertion establishes both successful observation and the observed value.** Never discard
  the status of a fallible operation while asserting its output. For atomicity, exercise a
  failure after an otherwise successful earlier step, not merely a refusal before mutation
  begins.
- **A fix is reproduced temporarily; a permanent case is earned.** The input that failed before
  the fix and passes after it is how the fix is proven, and a reproduction written during repair
  is expected to be absorbed by the case that now covers the class. Keeping it as permanent
  coverage needs the same justification as any new case: it alone catches a break nothing else
  does.
- **Verify at the cheapest level that can fail.** In order: a type that makes the state
  unrepresentable, a runtime invariant, an existing case extended, a temporary reproduction, a
  focused unit case, an integration case, a scaling workload. Permanent automation is the last of
  these, chosen when nothing cheaper can catch the break.
- **The burden falls on addition.** Before adding a case, name the case that should already cover
  the claim, read it, and extend it; a standalone case names the break it alone catches. A case is
  removed when it verifies no independent contract, when a stronger case covers the class, when
  its maintenance cost exceeds its value, or when it protects an obsolete decision. Sibling
  subsumption still needs the proof that the survivor catches the same break; class coverage does
  not.
- **A claim is guarded once, at the cheapest level that keeps its failure mode.** Coverage
  equality is not redundancy: two cases can run the same lines and assert different things, so a
  *pair* is proven by the survivor catching the same break, never by coverage.
- **A case supersedes what it covers, in the same change.** Where a stronger case covers the
  inputs narrower ones assert, those are removed as part of the change that adds it, so a suite
  cannot grow by addition alone.
- **A check is maintained software, not free evidence that accumulates indefinitely.** It costs
  code, maintenance, compile time and run time from the day it lands, so a corpus is reviewed
  against a budget the way a size delta is, and growing it is an argued decision rather than a
  default.

## Before you finish

- **Identify the contracts your change affects and the realistic mutations that would violate
  them**, and make sure an existing check or a focused regression case detects those breaks.
  Extend the check that should already cover the break rather than adding a near-duplicate, do not
  invent tests for behavior that is unchanged and already established, and state the checks you
  added or removed as you would state a size delta.
- **Report implemented behavior, not intended behavior.** Trace each consequential completion
  claim through the resulting implementation. A function name, comment, test name or passing
  suite does not establish that its claimed contract exists. Distinguish complete, partial,
  deferred and unverified behavior.
