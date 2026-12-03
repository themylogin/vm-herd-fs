# Tasks

## 1. View

- [x] 1.1 In `Config::project_stat` in `src/view.rs`, on the branch where `project_backing` returns a directory of `src`, call `mkdirat(overlay.src, name, 0o755)` through `ignore_exists` when `overlay` is set. Verify: `cargo build` passes, and after `stat /d/proj4` with `/w/h1/proj4` present, `/w/overlay/proj4` exists with mode `0755`.
- [x] 1.2 Change the test `new_project_has_no_overlay_directory` in `tests/view.rs`: after the listing of `d/proj4`, assert that `overlay/proj4` is an empty directory. Verify: the test passes.
- [x] 1.3 Add tests to `tests/view.rs` for "Lookup creates the record", "Root listing creates nothing" (read names with `fs::read_dir` only), "Existing record stays", "File at the root", "Pet view", and "View without overlay". Verify: all six tests pass.

## 2. Umount

- [x] 2.1 Add tests to `tests/umount.rs` for "NFS project survives umount" and "Project made through the view survives umount": after `umount`, `/d` lists the new project and it is empty. Verify: both tests pass.

## 3. Docs

- [x] 3.1 Update `README.md`: the `overlay.src` row says that an access of `dst/<project>` creates `overlay.src/<project>` when it is missing; the `umount` section and the restart section say that every project a user opened through the view stays listed. Verify: `grep -n "creates" README.md` shows the new `overlay.src` sentence.

## 4. Integration

- [x] 4.1 Run `docker compose --profile check run --rm check` and `docker compose --profile test run --rm test`. Verify: both exit 0.
