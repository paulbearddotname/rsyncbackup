# rsyncbackup

`rsyncbackup` is a backup program capable of creating backup directories that mirror the source without duplicating unmodified files.

Each run results in a new backup directory named with the date and time the backup started.
Each backup directory is a complete mirror of the source.
Unmodified backup files are hard linked.
Older backups are pruned: after a day, one is kept for each day, and after a month, one for each week.

![rsyncbackup: each backup is a full mirror, unchanged files are hard linked, and older backups are thinned out](rsyncbackup.svg)

## Website

https://paulbeard.name

## Requirements

- bash 3.2 or later
- `rsync`

## Install

Install the tool, and its man page:

```bash
sudo make install
```

Then `man rsyncbackup` shows the manual.
To install somewhere other than `/usr/local`, set `PREFIX`: `make install PREFIX="${HOME:?}/.local"`.
To remove the tool and its man page, run `sudo make uninstall`.

## Help

```text
$ rsyncbackup -h
rsyncbackup version 1.4.0
Copyright (c) 2026 Paul Beard.
Website: paulbeard.name

rsyncbackup is a backup program capable of creating backup directories that mirror the source without duplicating unmodified files.

Usage: rsyncbackup [-h] SRC_FROM DEST

Options:
 -h       show this help
 SRC_FROM read source list from file
 DEST     destination directory
```

## Files

In `DEST`:

- `YYYY-MM-DD-HHMMSS`: a backup
- `Latest`: a symbolic link to the newest backup
- `YYYY-MM-DD-HHMMSS.incomplete`: a backup in progress
- `YYYY-MM-DD-HHMMSS.deleting`: a backup being pruned

## Limitations

- Unmodified files are only linked against the newest 20 backups, because `rsync` allows at most 20 `--link-dest` directories.
- A backup is completed even if `rsync` reports an error.
- Only one backup can start each second.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Security

See [SECURITY.md](SECURITY.md) to report a security problem.

## Test

```bash
./test
```

The tests run `./lint` and then the tests on this machine, and again in Debian, Ubuntu, Fedora and Alpine containers when Podman, Docker or the macOS `container` tool is running. In Alpine they run twice: as installed, and with only BusyBox's own commands, apart from `rsync`.

## Licence

BSD 2-Clause licence. See [LICENSE](LICENSE).
