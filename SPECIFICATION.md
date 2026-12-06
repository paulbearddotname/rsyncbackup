# rsyncbackup Specification

This document specifies what `rsyncbackup` does, and the qualities its design relies on.
It describes behaviour, not how any particular version is written.

## Purpose

`rsyncbackup` creates point-in-time backups of one or more source trees into a destination directory.
Each backup is a complete, browsable mirror of the sources.
Files that have not changed since a recent backup take no extra space.
Older backups are thinned out on a fixed schedule.

## Terms

- **Source**: a path to a file or directory to back up, read relative to the filesystem root.
- **Destination**: the directory that holds all backups, `DEST`.
- **Backup**: a directory in the destination named after the local date and time its run started, `YYYY-MM-DD-HHMMSS`.
- **Comparison set**: the newest 20 complete backups in the destination, which the new backup is compared against.
- **Entry**: a regular file, directory or symbolic link found under a source.

## Invocation

| Option | Effect |
| --- | --- |
| `-h` | Print the usage text to standard error and exit successfully. |
| `SRC_FROM` | A file listing the sources. |
| `DEST` | The destination directory. |

Every run creates a backup and then prunes.
A `SRC_FROM` or `DEST` starting with `-` is treated as a relative path, not as an option.

## Inputs

### Source list, `SRC_FROM`

- A file with one source per line.
- Each source is read relative to the filesystem root, so `home/me` and `/home/me` mean the same.
- Blank lines, and lines starting with `#` or `;`, are ignored.
- A directory is backed up with everything beneath it.
- A source that does not exist is reported, and the backup continues without it.

### Destination, `DEST`

- Must be an existing directory.

## Validation

Validation happens before anything is written.
Each failure prints a message to standard error and exits with a non-zero status.

| Condition | Message |
| --- | --- |
| Unknown option, wrong number of arguments, or empty argument | the usage text |
| `SRC_FROM` missing | `SRC_FROM not found` |
| `DEST` missing or not a directory | `DEST is not a directory` |
| A backup with this run's name already exists | `Backup already exists` |

## Destination layout

| Path in `DEST` | Meaning |
| --- | --- |
| `YYYY-MM-DD-HHMMSS` | A complete backup. |
| `YYYY-MM-DD-HHMMSS.incomplete` | A backup in progress. |
| `YYYY-MM-DD-HHMMSS.deleting` | A backup being pruned. |
| `Latest` | A relative symbolic link to the newest complete backup. |

Inside a backup, each source appears at its own absolute path, so `/home/me` is backed up to `DEST/YYYY-MM-DD-HHMMSS/home/me`.

## Backup

### Start

1. The run's name is the current local time as `YYYY-MM-DD-HHMMSS`.
2. If a backup with that name exists, the run fails.
3. `Backup started` is reported.
4. The directory `NAME.incomplete` is created.
5. The comparison set is chosen: the directories directly in `DEST` whose names match `YYYY-MM-DD-HHMMSS` exactly, newest 20 by name.
   Incomplete and deleting backups are never in it.
   Latest is not consulted.

### Copying

Every entry under every source is copied into the incomplete backup at its absolute path.

- **Directories** are created with their permission bits, group, owner where permitted, and modification time.
  Parent directories of a source, above the source itself, are created with default attributes.
- **Symbolic links** are copied as links, not followed.
- **Regular files** are checked against the comparison set, oldest first.
  If a backup in the set holds a file at the same path with the same size, modification time, permission bits, owner and group, the new backup gets a hard link to it.
  Otherwise the file is copied in full, keeping its permission bits, group, owner where permitted, and modification time.
- Other types, such as named pipes, sockets and device files, are skipped.
- Hard links between source files, access control lists and extended attributes are not preserved.

Content is not read to decide whether a file is unchanged.

### Progress output

- The paths of files copied, and of symbolic links, are printed to standard output as they are processed, relative to the backup root.
- Directories are left out of that list.
- Unchanged files that were hard linked are not listed.
- A summary of the bytes transferred follows the list.
- Errors, such as an unreadable file or a missing source, are reported to standard error.

### Finish

1. If a backup with this run's name now exists, because another run started in the same second, the incomplete backup is removed and the run fails with `Backup already exists`.
2. `NAME.incomplete` is renamed to `NAME`, even if errors were reported while copying.
3. `Latest` is replaced with a link to `NAME`.
4. `Backup complete` is reported.

### Interruption

On a hang-up, interrupt or termination signal, `Backup interrupted` is reported, the incomplete backup is removed, and the run exits with a non-zero status.
Latest and existing backups are left untouched.

## Pruning

Pruning runs after every successful backup.

1. The candidates are the directories directly in `DEST` whose names match `YYYY-MM-DD-HHMMSS` exactly.
   Incomplete and deleting backups are never candidates.
2. Each candidate's name is read as a local time.
3. Candidates are grouped by ISO week and by calendar day, and ordered by time within each group.
4. With `DAY_AGO` as now minus one day, and `MONTH_AGO` as now minus one calendar month:

| Backup time | Kept |
| --- | --- |
| after `DAY_AGO` | all |
| after `MONTH_AGO`, up to `DAY_AGO` | the earliest of each calendar day |
| up to `MONTH_AGO` | the earliest of each ISO week |

5. Each backup to remove is reported as `Removing old backup: <name>`, renamed to `<name>.deleting`, then deleted.

The backup just made is always newer than a day, so it is never pruned.

## Non-functional requirements

### Comparison by lookup

- Each source file is compared with the file at the same path in each backup of the comparison set, until one matches.
  There is no separate listing or sort of previous backups.
- The cost per file grows with the size of the comparison set, up to 20 metadata lookups for a new or changed file.
- The comparison set is capped at 20 backups.
  A file unchanged since a backup older than that is copied again.

### Streaming

- Sources are walked and copied incrementally, so work starts before the whole source tree has been read.
- Progress output is filtered and printed as it is produced.

### Performance

- Unmodified files cost metadata lookups and a hard link, and no content reads.
- New and modified files are copied in full.
  No copy-on-write is used, and no content is shared between files at different paths.

### Storage efficiency

- Every backup is a full mirror, but a file unchanged across backups in the comparison set is stored once.
- Moved, renamed and duplicate files are stored again.

### Safety and consistency

- A backup is only given its final name once copying has finished, so a backup without a suffix is never one still being written.
- Latest is only changed once the new backup has its final name.
- A backup is renamed before deletion, so one that is partly deleted is never mistaken for a complete one.
- Existing backups are never modified.
  New backups only add hard links to their files.
- Files in different backups that share storage also share attributes.
  Changing the permissions or owner of a file in one backup changes it in every backup that links to it.

### Portability

- Runs on Linux and macOS, and other Unix-like systems with equivalent tools.
- The destination's filesystem must support hard links and symbolic links.

### Privileges

- Run as an ordinary user, files are owned by that user, and groups are kept only where the user belongs to them.
- Run with enough privilege, owners and groups are preserved.

## Limitations

- A backup is completed and becomes Latest even if errors were reported while copying, so it may be missing files.
- Only one backup can start in each second.
- Two runs against the same destination at once are not prevented, beyond refusing a duplicate name.
- Change detection relies on attributes.
  A file whose content changes while its size, modification time and other attributes stay the same is treated as unmodified.
- Unmodified files are only linked against the newest 20 backups.
- An incomplete backup left by a run that was killed without a signal it could catch, or a `.deleting` backup left by an interrupted prune, is not cleaned up.
- Pruning cannot be skipped or run on its own.
- A file linked from very many backups can reach the filesystem's limit on hard links, after which it is copied or reported.
