# REOBack

REOBack (pronounced "ray-o-back") is a backup program for Unix and Linux. It reads a list of paths, writes full and incremental `tar` archives compressed with `gzip`, and can keep those archives on the same machine or send them to another host with NFS or FTP.

**SourceForge is abandoned.** This repository is where REOBack is maintained: <https://github.com/randyoyarzabal/reoback>. The old project pages, <http://sourceforge.net/projects/reoback/> and <http://reoback.sourceforge.net>, are not updated.

This branch is **1.0 Release 3** (23 March 2002), the last published release, and it is the default branch. Development after that release is on `dev`. Version 1.1 was never published. The program on this branch still prints the old SourceForge address from `reoback.pl --help`. That string is part of the 1.0 Release 3 sources.

## License

REOBack is free software under the GNU General Public License, version 2, or (at your option) any later version. The license text shipped with the project is [`LICENSE`](LICENSE) and [`docs/LICENSE`](docs/LICENSE).

Copyright (c) 2001, 2002 Randy Oyarzabal. Other developers named on this release: Richard Griswold and Nate Steffenhagen.

## What a checkout contains

| Path | What it is |
| --- | --- |
| `reoback.pl` | The program. |
| `run_reoback.sh` | Wrapper intended for cron. |
| `conf/settings.conf` | Main settings. Paths in the sample are absolute (`/etc/reoback`, `/var/lib/reoback`). Change them before a real backup. |
| `conf/files.conf` | Which trees become which archives. |
| `docs/README` | The 2002 manual, with a note at the top that SourceForge is abandoned. |
| `docs/INSTALL` | Unpack, RPM, configuration, and how to run it. |
| `docs/CHANGES` | History through 1.0 Release 3. |
| `docs/TODO` | Work that was still open at that release. |
| `docs/BUGS` | The known-bugs note from the release. |
| `docs/MANUALS` | The Spanish manual Luis Miguel Cruz wrote, and where the English pages are. |
| `docs/man/reoback.1` | Man page. `reoback.pl.1` is the same page. The `.gz` files are that page, compressed. |
| `LICENSE` | GPL-2, the same text as `docs/LICENSE`. |

An RPM install of that era used `/usr/share/doc/reoback-1.0/` for the docs, `/etc/reoback-1.0/conf/` for the configuration, and `/usr/bin/` for the program.

## Requirements

Perl 5, `tar`, and `gzip`. An FTP backup also needs the Perl module `Net::FTP`. An NFS backup needs `mount` and an NFS server you control. Read the NFS documentation before you turn remote NFS backups on. REOBack mounts and unmounts the path you configure. If that path is already mounted, turn remote backup off and point the local backup directory at the mount.

## Run it

1. Edit `conf/settings.conf`. Each setting is described in that file.
2. Edit `conf/files.conf`. A line `File: Name` starts one archive. The paths under it go into that archive. A line `Skip: /some/dir` leaves that directory out. `#` starts a comment. `File:` and `Skip:` are not case-sensitive.
3. Run it:

```sh
perl reoback.pl conf/settings.conf
```

or:

```sh
./run_reoback.sh
```

`perl reoback.pl --version` prints the version. `perl reoback.pl --help` prints the usage. The manual page is `docs/man/reoback.1`.

The first run is always a full backup. REOBack records the run in the `datadir` from `settings.conf` (`status.dat` and `archives.dat`). Deleting the files in that directory makes the next run a full backup again, and it also throws away the record used to delete old archives.

## How many days it keeps

`backupdays` is the number of daily runs in one cycle. REOBack keeps two cycles, so it does not delete the previous full backup until the next full backup has been written.

With `backupdays = 7`:

| Day | Type | Day | Type |
| --- | --- | --- | --- |
| 1 | Full | 8 | Full |
| 2 | Incremental | 9 | Incremental |
| 3 | Incremental | 10 | Incremental |
| 4 | Incremental | 11 | Incremental |
| 5 | Incremental | 12 | Incremental |
| 6 | Incremental | 13 | Incremental |
| 7 | Incremental, then delete days 8–14 of the previous pair | 14 | Incremental, then delete days 1–7 |

An incremental archive contains files that changed after the last full backup. A file changed on day 2 is included again on each incremental until the next full backup.

## Archive names

`DARKSTAR-mysite-full-20010818-1148AM.1.tgz` breaks down as:

1. Host, the `host` setting.
2. Archive name, the `File:` name.
3. `full` or `incremental`.
4. Date, `YYYYMMDD`.
5. Time.
6. Day number in the cycle (`backupdays` through `backupdays` times 2).
7. The `.tgz` extension.

## Restore

REOBack does not restore for you. Pick the day you want, restore that cycle's full archive, then restore each incremental up to that day. For day 11 in the table above, restore days 8, 9, 10, and 11.

To pull one path out of an archive, omit the leading slash:

```sh
tar xpvfz DARKSTAR-myfiles-full-20010818-1148AM.1.tgz path/inside/the/archive
```

## Bugs, ideas, and the old mailing list

Report bugs and requests at <https://github.com/randyoyarzabal/reoback/issues>.

The SourceForge mailing list `reoback-discussion@lists.sourceforge.net` is not maintained. The address on the 2002 documents, `techno91@users.sourceforge.net`, was Randy Oyarzabal's SourceForge contact.

Two ideas were already written down for later: a web configuration screen, and mail when a run finishes.
