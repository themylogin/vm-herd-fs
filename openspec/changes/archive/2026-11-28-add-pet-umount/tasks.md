# Tasks

## 1. Registry

- [x] 1.1 In `Registry::umount` in `src/mounts.rs`, replace the `Pet` error with `self.store(dst, None)`, then fall through to the existing unmount code. Verify: `cargo build` passes, and `umount` no longer returns "is a pet view".
- [x] 1.2 Rewrite the `pet_view` test in `tests/umount.rs`: after `umount`, the result is `null`, `/d` is not a mount point, and `state.json` holds no item for `/d`. Verify: the test passes.
- [x] 1.3 Add tests to `tests/umount.rs` for "Open file during pet umount" and "Mount after pet umount" with pet h2. Verify: both tests pass.
- [x] 1.4 Add a test to `tests/mounts.rs` for "Unmounted pet in mounts": the `mounts` result has no item for `/d`. Verify: the test passes.
- [x] 1.5 Add a test to `tests/state.rs` for "No pet after a restart": mount pet h1, call `umount`, call `Daemon::restart`, and assert `/d` is not a mount point. Verify: the test passes.

## 2. Docs

- [x] 2.1 Update `README.md`: the `type` row says `umount` unmounts a pet and removes it from `state.json`; the `-32000` row drops the pet case; the umount section describes the pet branch and drops the two-step workaround; the restart section adds pet `umount` to the calls that write `state.json`. Verify: `grep -n "refuses" README.md` finds nothing about pets.

## 3. Integration

- [x] 3.1 Run `docker compose --profile check run --rm check` and `docker compose --profile test run --rm test`. Verify: both exit 0.
