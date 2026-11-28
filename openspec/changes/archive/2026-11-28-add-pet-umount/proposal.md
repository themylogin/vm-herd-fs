# Proposal

## Why

A pet view has no direct way out. `umount` refuses a pet `dst`, so a client must first mount a
cattle view without `overlay` at `dst` and then call `umount`. One call must remove a pet.

## What Changes

- `umount` for a pet `dst` unmounts the view. Open files do not block the call. After the call,
  `dst` is a plain directory.
- The same call removes the pet item from `state.json`, so the pet does not come back after a
  daemon start.
- `umount` for a cattle `dst` stays as it is, and it still does not change `state.json`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `project-view`: `umount` no longer fails for a pet `dst`. A new requirement defines the pet
  unmount and its effect on `state.json`.

## Impact

- `src/mounts.rs`: the pet branch of `Registry::umount`.
- `tests/umount.rs`: the `pet_view` test changes, and new tests cover the state file and a
  restart.
- `README.md`: the `type` param row, the error table, the umount section, and the restart
  section.
