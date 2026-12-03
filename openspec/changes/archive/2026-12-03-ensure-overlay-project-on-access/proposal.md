# Proposal

## Why

A project that an NFS client creates in `src` shows in `dst`, but `umount` and a daemon start
list only the directories of `overlay.src`. The project vanishes from `dst` until the next
`mount`, and so does its place in the IDE. Today only a create of an overlay name, for example
`dst/<p>/.idea`, puts `<p>` into `overlay.src`. A project that a user only browses never gets
there, no matter who created it.

## What Changes

- A lookup of `dst/<p>` where `src/<p>` is a directory creates `overlay.src/<p>` when it is
  missing. The same holds for `mkdir dst/<p>`. The new directory has mode `0755`, is owned by
  the daemon, and is empty.
- A plain listing of the root of `dst` creates nothing. Only an access of the project itself
  does.
- A view without `overlay`, a pet view, and a restored view without `src` create nothing.
- After `umount` or a daemon start, such a project shows as a read-only project with its
  overlay directories and the fallback entries, like every other project of `overlay.src`.
- The scenario "New project has no overlay directory" changes: after a listing of `dst/<p>`, the
  list is still empty, but `overlay.src/<p>` now exists.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `project-view`: the requirement "Overlay directories" gets the new scenario outcome. A new
  requirement "Overlay project record" defines when the daemon creates `overlay.src/<p>` and
  when it does not.

## Impact

- `src/view.rs`: the project lookup path (`Config::project_stat` or `View::project_attr`).
- `tests/view.rs`: the test `new_project_has_no_overlay_directory` changes, and new tests cover
  the create on lookup, the plain root listing, and the pet view.
- `tests/umount.rs`: a new test shows that a project from `src` survives `umount`.
- `README.md`: the `overlay.src` row, the `umount` section, and the restart section.
