# Spec Delta

## MODIFIED Requirements

### Requirement: Umount method

The daemon SHALL accept the JSON-RPC method `umount` with the param `dst`. `dst` must be an absolute path. A successful `umount` SHALL return the result `null`. It SHALL not change `state.json` for a cattle `dst`. When the daemon does not serve `dst`, `umount` SHALL fail with the JSON-RPC error `-32000` and change nothing.

#### Scenario: Dst not served
- **GIVEN** the daemon serves no view at `/d`
- **WHEN** a client calls `umount` with `dst` `/d`
- **THEN** the response has the error code `-32000`

#### Scenario: Pet view
- **GIVEN** pet h1 is mounted at `/d`
- **WHEN** a client calls `umount` with `dst` `/d`
- **THEN** the result is `null`
- **AND** `/d` is not a mount point
- **AND** `state.json` holds no item for `/d`

#### Scenario: Relative dst
- **WHEN** a client calls `umount` with `dst` `d`
- **THEN** the response has the error code `-32602`

#### Scenario: State file stays
- **GIVEN** h1 is mounted at `/d`
- **WHEN** a client calls `umount` with `dst` `/d`
- **THEN** `state.json` is the same as before the call

## ADDED Requirements

### Requirement: Umount of a pet view

When `state.json` holds a pet item for `dst`, `umount` SHALL unmount the view and remove the item from `state.json`. Files that processes still hold open SHALL not block the call. After the call, `dst` SHALL be a plain directory, a later `mount` for `dst` SHALL mount a new view, and a daemon start SHALL not mount a view at `dst`.

#### Scenario: Open file during pet umount
- **GIVEN** pet h1 is mounted at `/d` and a process holds `/d/proj1/main.py` open
- **WHEN** a client calls `umount` with `dst` `/d`
- **THEN** the call succeeds and `/d` is not a mount point

#### Scenario: Unmounted pet in mounts
- **GIVEN** pet h1 is mounted at `/d`
- **WHEN** a client calls `umount` for `/d` and then calls `mounts`
- **THEN** the result has no item for `/d`

#### Scenario: Mount after pet umount
- **GIVEN** pet h1 was mounted at `/d`, and a client called `umount` for `/d`
- **WHEN** a client calls mount pet h2
- **THEN** `/d/proj1` shows `/w/h2/proj1`

#### Scenario: No pet after a restart
- **GIVEN** pet h1 was mounted at `/d`, and a client called `umount` for `/d`
- **WHEN** the daemon stops and starts again
- **THEN** `/d` is not a mount point
