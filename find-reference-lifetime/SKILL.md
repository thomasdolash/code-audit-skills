---
name: find-reference-lifetime
description: Find references that outlive the storage or identity they point to: a container reference invalidated by insertion, removal or reallocation, an iterator invalidated by indirect mutation, a borrowed pointer surviving a structural move, a closure capturing a destroyed object, a weak reference assumed alive, a handle resolving to a recycled identity, or a reentrant operation invalidating state validated earlier. Use when auditing iteration, callbacks, async closures, recursion, cursor or handle lifetime, native interop, or after a structural change moves storage. Fixes the parts that are safely fixable.
license: MIT
---

# Find reference lifetime defects

A reference is valid only while its owner and storage remain valid. The defect is not that
the pointer was wrong when taken; it is that something between acquisition and use
invalidated it.

`find-resource-lifecycle` owns acquiring and releasing a resource. This audit owns whether a
reference to a live resource still resolves to the same object after a mutation.

## The failure that matters

An insert reallocates a collection and every iterator, view or borrowed element dangles. A
callback captures the object its caller destroyed. A recursive call mutates the container a
caller is iterating. A handle number is reused for a new object and the stale handle silently
addresses the wrong one. The use site looks correct, which is why the defect survives.

**Report the reference, the owner it borrows, the operation that invalidates it, and a use
after that operation.**

## Procedure

1. **Name the reference, its owner and its storage.** For each reference, handle, iterator,
   pointer, view, closure or borrow: what does it address, who owns that, and where does the
   storage's lifetime begin and end? Do not treat a value copy and a borrow as the same.

2. **List the operations that invalidate it.** Insertion, removal, clear, reallocation,
   relocation, sort, resize, replacement of the backing storage, and release of the owner.
   For a handle, the recycling of its identity. For a weak reference, the death of its
   target.

3. **Trace every point where control leaves and returns.** Synchronous callbacks, event
   handlers, overwritten methods, recursive calls, suspension and resumption, await points,
   signal handlers, and reentrant entry. A mutation in the callback invalidates a reference
   held before it.

4. **Check position against identity.** Does the reference depend on an index, a slot or an
   address that a mutation moves? Where identity is stable (an id, a key, a generation
   number), reacquire through it rather than keeping the position.

5. **Check weak and borrowed ownership.** A weak reference, a borrow, a cache entry or a
   handle is not a lifetime guarantee. Confirm the owner is alive at every use, or retain the
   owned data.

6. **Construct the interleaving.** Show acquisition, the invalidating operation, and the use
   of the stale reference in an order the real code allows. If no such order exists under the
   actual discipline, say so and stop.

## Fixing

- **Local lifetime repairs: fix now** when the owner and the invalidation boundary are
  clear: reacquire by stable identity after the mutation, take an owned copy before the
  callback, hold the owner alive for the borrow's scope, or bump a generation and reject a
  stale reference.
- **Structural changes: confirm first.** Changing ownership, storage stability, iteration
  protocol or handle recycling changes observable behavior and call sites. Show the
  interleaving and the intended lifetime contract first.
- **Do not lengthen a lifetime to hide the defect.** Retaining everything alive trades a
  dangling reference for a leak; name which of the two the fix chooses.

## Report

| reference | owner and storage | invalidating operation | use after invalidation | fix |
| --- | --- | --- | --- | --- |
| iterator in `merge()` | `items` vector | `push_back()` reallocates | next increment reads freed memory | reacquire from id, or reserve first |
| closure in `onSave` | `Editor` instance | editor destroyed on tab close | callback fires on the next save | weak reference with a live check |
| handle from `open()` | table entry | entry freed and slot reused | stale handle addresses a new object | generation in the handle |

Then per finding: the acquisition, the mutation, the interleaving that reaches the use, and
whether that interleaving was observed or reasoned.

Close with: **repaired**, **retained owned data**, **confirmed with the owner** for a lifetime
contract change, and **not a defect** where the discipline provably prevents the interleaving.

Ask of every reference what mutation can run before its next use.