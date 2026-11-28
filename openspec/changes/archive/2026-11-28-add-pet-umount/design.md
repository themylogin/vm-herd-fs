# Design

## Context

`Registry::umount` in `src/mounts.rs` looks up the stored item for `dst`. A `Pet` item returns
`Failed("dst <path> is a pet view")`. A `Cattle` item replaces the view in place. No item
detaches the mount, removes it from `self.mounts`, and drops it on a thread. The spec delta
defines the new behavior.

## Goals / Non-Goals

**Goals:**
- A pet `umount` uses the same unmount path as a cattle `dst` without a stored item.

**Non-Goals:**
- A change to `umount` for a cattle `dst`.
- A new JSON-RPC method.

## Decisions

### Remove the item first, then unmount

The `Pet` branch calls `self.store(dst, None)` and then falls through to the existing unmount
code. When the state write fails, the call returns `-32000` and the view stays served and
stored as before.

The other order is worse. When the unmount succeeds and the write then fails, the view is gone,
but `state.json` still holds the pet. A second `umount` fails with "not served", and the pet
comes back at the next start. With the chosen order, a failed unmount leaves the view served
without an item. A second `umount` then goes down the no-item path and unmounts it.

## Risks / Trade-offs

- [The `mounts` result shows `type` `pet` for a view whose item is gone, after a failed
  unmount] → The unmount uses `DETACH` and fails only for a broken mount table. A second
  `umount` clears it.
