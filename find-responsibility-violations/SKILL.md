---
name: find-responsibility-violations
description: Find responsibilities that are misplaced, duplicated, fragmented, leaked or bypassed, independently of code size or functional correctness: a numeric subsystem executing periodic effects, a public transaction manipulating effects without lifecycle management, two components each establishing the same fact, a consumer depending on an internal storage record, reusable infrastructure depending on application policy, or a caller orchestrating details its component should own. Use when asked where a responsibility belongs, after moving a capability, or when a change needs knowledge of unrelated implementation. Reports the authoritative owner and the violation. Fixes the parts that are safely fixable.
license: MIT
---

# Find responsibility violations

A responsibility is the authority to establish one fact, own one resource, or enforce one
rule. A boundary is successful when its consumers need its contract, not its implementation.

Size and complexity are different audits. A 30-line function can own three responsibilities,
and a 1,000-line implementation can respect every boundary. Find the owner independently of
file size, class names and the current structure, then say who should own it.

## The failure that matters

A responsibility with no authoritative owner drifts: two components establish the same fact
and disagree, a public entry point reaches the internal commitment mechanism without the
component that owns its lifecycle, or a consumer must know a storage record to use an
interface. The code compiles and each piece looks correct, but a change must be made in
several unrelated places, and one of them is missed.

**Report the responsibility, its authoritative owner, the current violation, and a change
that would need the wrong knowledge.**

## Procedure

1. **Inventory responsibilities before judging structure.** For each publicly callable
   operation, lifecycle transition, and reader or writer of a fact, name the one thing it
   establishes. Do not take the file, class or module layout as the responsibility map.

2. **Trace every reader, writer, lifecycle operation and public entry point.** Follow each
   public path to the place the fact is committed, and each consumer back from the result it
   depends on. A responsibility is not owned until one place enforces it on every path. For
   each committed transition, also name its secondary obligations: notification, invalidation,
   cleanup and dependent-state maintenance. A transition that leaves one of them to a caller or
   to a second component is the finding.

3. **Test for bypass.** Can a caller reach the internal commitment mechanism without the
   component that owns the lifecycle, the invariant or the authorization? A public
   transaction that manipulates effects directly is the finding, even if it agrees today.

4. **Test for multiple authorities.** Do two components independently establish the same
   fact, rule or resource? Compare their definitions, not their outputs: agreement today is
   coincidence and a second authority is a future divergence.

5. **Test for fragmentation.** Is one operation's semantics distributed across unrelated
   components, so no single place describes what it promises? Name the operation and the
   components that each hold a part.

6. **Test for leakage and dependency direction.** Does a consumer depend on an internal
   storage record, an implementation detail, or the order of internal calls? Does reusable
   infrastructure depend on an application-specific policy, a concrete consumer, or a
   deployment choice? Dependencies point toward the reusable capability.

7. **Test for excessive orchestration.** Does a caller coordinate details the responsible
   component should own: ordering, compensation, retries, cache invalidation, event fanout?
   The caller is then carrying knowledge that belongs behind the interface.

8. **Name the owner and the smallest move.** Prefer moving the responsibility to its existing
   legitimate owner, narrowing an interface, removing a competing authority, or deleting an
   unnecessary dependency. Do not recommend a new abstraction merely to isolate code.

## Fixing

- **Local ownership mismatches: fix now** when one component clearly owns the fact and the
  move preserves behavior: route the bypassing path through the owner, delete the second
  authority, narrow the exposed record to the contract it promises.
- **Structural moves: confirm first.** Moving a responsibility across module, ownership or
  API lines changes call sites and review surface. Name the new owner, the consumers, and
  the behavior that must survive before splitting.
- **Do not add indirection without a named violation.** A boundary exists because a
  consumer's contract must be stable while the implementation changes, not because the file
  is large or the diagram looks uneven.

## Report

| responsibility | authoritative owner | where established today | violation | fix |
| --- | --- | --- | --- | --- |
| order lifecycle | `OrderService` | `OrderService` and `billing` both close orders | two authorities | route close through `OrderService` |
| frame extent | `units.cell_extent()` | numeric subsystem reads storage rows directly | leak and misplaced | expose extent on the contract |
| retry budget | `send()` | callers compute their own backoff | excessive orchestration | own the budget in the client |

Then per finding: the fact or rule, the paths that establish it, the bypass or competing
authority, the change that would require unrelated knowledge, and the smallest move.

Close with: **moved to its owner**, **authority narrowed**, **confirmed with the owner** for
structural changes, and **not a violation** where the current boundary is deliberate, with
the reason.

A responsibility boundary is judged by what a consumer must know, not by how the code is
filed.