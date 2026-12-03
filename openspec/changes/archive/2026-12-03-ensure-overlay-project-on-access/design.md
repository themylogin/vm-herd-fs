# Design

## Context

`View::lookup` in `src/view.rs` handles a name under `Node::Root` with `Config::is_project`. For
a project, it calls `View::project_attr`, which calls `Config::project_stat`. `project_stat`
opens `src/<p>` through `Config::project_backing`, and falls back to `overlay.src/<p>` when
`src` lacks it. `View::created_entry` calls the same `project_attr` after `mkdir dst/<p>`.
`Config::overlay_parent` already creates `overlay.src/<p>` with `mkdirat` and `ignore_exists`
before a create of an overlay name. `View::root_entries` lists the root from `getdents` of
`src` and `overlay.src` and does no lookup. The spec delta defines the new behavior.

## Goals / Non-Goals

**Goals:**
- One code path creates `overlay.src/<p>` for a lookup and for a `mkdir` of a project.
- A root listing stays read-only on `overlay.src`.

**Non-Goals:**
- A create of `overlay.src/<p>` for every entry of `src` at `mount` time or on a root listing.
- A removal of `overlay.src/<p>` when `src/<p>` goes away.
- A change to the restored view, to `umount`, or to `state.json`.

## Decisions

### Create in `project_stat`, on the `src` branch

`Config::project_stat` gets the create: when `project_backing` returns a directory of `src` and
`overlay` is set, it calls `mkdirat(overlay.src, name, 0o755)` and ignores `EEXIST`. Both
callers, `lookup` and `created_entry`, pass through `project_attr` and `project_stat`, so one
line covers the lookup and the `mkdir`. The overlay branch of `project_stat` runs only when `src`
lacks the project, so a restored view and an overlay-only project create nothing. A pet view and
a view without `overlay` have `overlay` `None`, so the branch does nothing.

Alternatives: a create in `is_project` runs for every root lookup, also for files, and needs a
second `stat`. A create in `root_entries` writes one directory per `src` entry on each `ls`, which
the proposal rules out.

### Fail the lookup when the create fails

An error other than `EEXIST`, for example `EACCES` or `EROFS` on the overlay store, fails the
lookup. The caller sees the same error. A silent skip hides the loss that this change removes.
`overlay_parent` already behaves this way for a create of an overlay name.

### Owner and mode

The directory gets mode `0755` and the owner of the daemon, the same as `overlay_parent` makes
today. `give_to_caller` does not run for it, because the directory is a store record, not an
entry that the caller created.

## Risks / Trade-offs

- [Each lookup of a project adds one `mkdirat` on the overlay store] → The kernel caches
  each lookup for `TTL` (1 second), so the daemon sees at most one lookup per project per
  second. That lookup already does three `src` syscalls; `mkdirat` on an existing directory is
  one more call of the same class. No RAM cache: it would hide a record removed by hand.
- [A project that the NFS client later removes stays in `overlay.src` and shows as an empty
  read-only project after `umount`] → This matches the behavior of a project with a `.idea`
  today. A user removes the record from `overlay.src` by hand.
- [The test for "Root listing creates nothing" depends on `ls` doing no `stat`] → The test
  uses `std::fs::read_dir` and reads only names, which sends `getdents` only.
