# Changelog

All notable changes to rsyncbackup are listed here, newest first.

## Unreleased

## 1.4.0 - 2026-12-07

### Changed

- Pruning works with BusyBox `date`, so `rsyncbackup` runs on Alpine with only `rsync` added. There, a month before is 31 days before, so pruning never removes a backup that GNU or BSD `date` would keep.

### Fixed

- BusyBox `date` is no longer mistaken for GNU `date`. Pruning used to fail after the backup with `date: invalid date '-1day'`.
- Without a supported `date`, pruning stops with `No supported date found`.

## 1.3.0 - 2026-12-07

### Added

- `make install` installs the tool and its man page, and `make uninstall` removes them. Set `PREFIX` to install somewhere other than `/usr/local`.

### Fixed

- A failing `rsync` now fails the backup with `Backup failed`, and removes the incomplete backup. It used to say `Backup complete` and make the incomplete backup `Latest`. `rsync` statuses 23 and 24, where only some files were not transferred, still complete the backup.

## 1.2.2 - 2026-12-02

### Added

- A `rsyncbackup.1` man page.

### Changed

- The usage text shows the script's name, not its full path.
- `DEST` must be a directory, `DEST is not a directory`.
- A `SRC_FROM` or `DEST` that starts with `-` is accepted.

## 1.2.1 - 2026-11-12

### Fixed

- A missing `SRC_FROM` is now an error, `SRC_FROM not found`.

## 1.2.0 - 2025-03-16

### Changed

- An old backup is renamed with `.deleting` before it is removed, so a partly removed backup is never mistaken for a complete one.

## 1.1.0 - 2022-12-19

### Fixed

- Empty arguments are now rejected.

## 1.0.1 - 2017-11-06

### Fixed

- A backup that already exists is never overwritten, including one that started in the same second.

## 1 - 2017-10-14

### Added

- First release.
