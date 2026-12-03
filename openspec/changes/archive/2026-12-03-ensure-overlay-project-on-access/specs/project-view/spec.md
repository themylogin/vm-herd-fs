# Spec Delta

## MODIFIED Requirements

### Requirement: Overlay directories

For each project `<p>` and each name `<n>` in `overlay.directories`, `dst/<p>/<n>` SHALL show `overlay.src/<p>/<n>`. Writes into it SHALL change `overlay.src/<p>/<n>`. When `overlay.src/<p>/<n>` does not exist, `dst/<p>/<n>` SHALL not exist. A create of `dst/<p>/<n>` SHALL create `overlay.src/<p>/<n>`, and `overlay.src/<p>` when it is missing. The daemon SHALL not create, read, or change `src/<p>/<n>`.

#### Scenario: Source has its own .idea
- **GIVEN** `/w/h1/proj1/.idea` holds other files
- **WHEN** a client calls mount h1 and a process lists `/d/proj1/.idea`
- **THEN** it sees the files of `/w/overlay/proj1/.idea` only

#### Scenario: Source has no .idea
- **GIVEN** `/w/h2/proj2` has no `.idea` directory
- **WHEN** a client mounts `/w/h2` at `/d` and a process lists `/d/proj2`
- **THEN** the list contains `.idea`
- **AND** `/w/h2/proj2/.idea` does not exist

#### Scenario: New project has no overlay directory
- **GIVEN** h1 is mounted at `/d`
- **WHEN** an NFS client creates `/w/h1/proj4`
- **AND** a process lists `/d/proj4`
- **THEN** the list is empty
- **AND** `/w/overlay/proj4` is an empty directory

#### Scenario: Source .idea without an overlay directory
- **GIVEN** h1 is mounted at `/d` and `/w/h1/proj4/.idea` exists
- **WHEN** a process lists `/d/proj4`
- **THEN** the list does not contain `.idea`

#### Scenario: IDE creates .idea
- **GIVEN** h1 is mounted at `/d` and `/w/h1/proj4` exists
- **WHEN** the IDE creates the directory `/d/proj4/.idea`
- **THEN** `/w/overlay/proj4/.idea` exists
- **AND** `/w/h1/proj4/.idea` does not exist

## ADDED Requirements

### Requirement: Overlay project record

When `overlay` is set and `src/<p>` is a directory, a lookup of `dst/<p>` and a create of the directory `dst/<p>` SHALL create `overlay.src/<p>` when it is missing, with mode `0755` and no entries. An existing `overlay.src/<p>` SHALL stay as it is. A root listing alone, a view without `overlay` or without `src`, and a pet view SHALL not create it. A create failure other than an existing entry SHALL fail the lookup with that error.

#### Scenario: NFS project survives umount
- **GIVEN** h1 is mounted at `/d` and an NFS client created `/w/h1/proj4` with the file `main.py`
- **WHEN** a process lists `/d/proj4` and a client calls `umount` with `dst` `/d`
- **THEN** `/d` lists `proj1`, `proj2`, `proj3`, and `proj4`
- **AND** `/d/proj4` is empty

#### Scenario: Project made through the view survives umount
- **GIVEN** h1 is mounted at `/d`
- **WHEN** a process creates the directory `/d/proj5` and a client calls `umount` with `dst` `/d`
- **THEN** `/w/overlay/proj5` is an empty directory
- **AND** `/d` lists `proj1`, `proj2`, `proj3`, and `proj5`

#### Scenario: Lookup creates the record
- **GIVEN** h1 is mounted at `/d` and an NFS client created `/w/h1/proj4`
- **WHEN** a process calls `stat` on `/d/proj4`
- **THEN** `/w/overlay/proj4` is a directory with mode `0755`
- **AND** `/w/h1/proj4` has no new entries

#### Scenario: Root listing creates nothing
- **GIVEN** h1 is mounted at `/d` and an NFS client created `/w/h1/proj4`
- **WHEN** a process lists `/d` without a `stat` of its entries
- **THEN** `/w/overlay/proj4` does not exist

#### Scenario: Existing record stays
- **GIVEN** h1 is mounted at `/d` and `/w/overlay/proj1/.idea/workspace.xml` exists
- **WHEN** a process calls `stat` on `/d/proj1`
- **THEN** `/w/overlay/proj1/.idea/workspace.xml` has the same content as before

#### Scenario: File at the root
- **GIVEN** h1 is mounted at `/d` and an NFS client created the file `/w/h1/notes.txt`
- **WHEN** a process calls `stat` on `/d/notes.txt`
- **THEN** `/w/overlay/notes.txt` does not exist

#### Scenario: Pet view
- **GIVEN** pet h1 is mounted at `/d` and an NFS client created `/w/h1/proj4`
- **WHEN** a process calls `stat` on `/d/proj4`
- **THEN** `/w/overlay/proj4` does not exist

#### Scenario: View without overlay
- **GIVEN** a client called `mount` with `src` `/w/h1`, `overlay` `null`, and `dst` `/d`, and an NFS client created `/w/h1/proj4`
- **WHEN** a process calls `stat` on `/d/proj4`
- **THEN** `/w/overlay/proj4` does not exist
