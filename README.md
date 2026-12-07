# REOBack

REOBack (pronounced "ray-o-back") is a backup program for Unix and Linux. It reads a list of paths, writes full and incremental `tar` archives compressed with `gzip`, and can keep those archives on the same machine or send them with NFS, FTP, SMB, or SCP.

**SourceForge is abandoned.** This repository is where REOBack is maintained: <https://github.com/randyoyarzabal/reoback>. The old project pages, <http://sourceforge.net/projects/reoback/> and <http://reoback.sourceforge.net>, are not updated.

## Branches

`main` is REOBack 1.0 Release 3 (23 March 2002), the last published release, and it is the default branch. Clone `main` when you want that release.

`dev` is this branch. It is the SourceForge CVS history through the unreleased Pre 1.1 tip (22 November 2007), three hotfixes from 2020, and the small fixes in [docs/REVIVAL.md](docs/REVIVAL.md). `perl reoback.pl --version` still prints `Pre 1.1`. Version 1.1 was never published. The "Version 1.1 Release 1" heading in `docs/CHANGES` is those November 2007 notes, not a shipped release.

The 2017 placeholder branch `master` has been deleted.

## License

REOBack is free software under the GNU General Public License, version 2, or (at your option) any later version. The license text is [`LICENSE`](LICENSE) and [`docs/LICENSE`](docs/LICENSE).

Copyright (c) 2001, 2002 Randy Oyarzabal. The other developers, the 2020 hotfix authors, and the SourceForge patches, including the ones with no reply, are in [docs/CREDITS.md](docs/CREDITS.md).

## What a checkout contains

| Path | What it is |
| --- | --- |
| `reoback.pl` | The program. Version string `Pre 1.1`. |
| `run_reoback.sh` | Runs `reoback.pl` with `conf/settings.conf` beside the script. `REOBACK_CONFIG` overrides that path. |
| `conf/settings.conf` | Main settings, including `tarcommand`, NFS, SMB, and SCP. Sample paths are absolute. Change them before a real backup. |
| `conf/files.conf` | Which trees become which archives. |
| `conf/log4perl.conf` | Used only when `uselog4perl` is on. Log::Log4perl is optional. |
| `docs/README` | The manual carried forward from 1.0, with SMB and SCP, and a note that SourceForge is abandoned. |
| `docs/INSTALL` | Configuration and how to run it. |
| `docs/CHANGES` | History through the November 2007 Pre 1.1 notes. |
| `docs/REVIVAL.md` | What happened after SourceForge: the CVS tip, the 2020 hotfixes, and the later fixes. |
| `docs/SCP-INFO` | Passwordless SSH keys for SCP. |
| `docs/TODO` | Work that was still open on the CVS tip. |
| `docs/BUGS` | The short known-bugs note from CVS. |
| `docs/MANUALS` | The Spanish manual Luis Miguel Cruz wrote, and where the English pages are. |
| `docs/man/reoback.1` | Man page, including `--full` and `--reset`. `reoback.pl.1` is the same page. The `.gz` files are that page, compressed. |
| `dev/PACKAGING_CHECKLIST` | Notes toward a release that was never packaged. |
| `LICENSE` | GPL-2, the same text as `docs/LICENSE`. |

## Requirements

Perl 5, `tar`, and `gzip`. Set `tarcommand` in `settings.conf` if `tar` is not on the default path.

| Transport | Also needs |
| --- | --- |
| FTP | Perl `Net::FTP` |
| NFS | `mount`, and an NFS server you control |
| SMB | The `smbcommand` in `settings.conf` (the sample uses `smbmount`) |
| SCP | Perl `Net::SCP`, and SSH keys with an empty passphrase. See `docs/SCP-INFO`. SCP does not delete old archives. The Perl module cannot do that deletion. |

For NFS, REOBack mounts and unmounts the path you configure. If that path is already mounted, turn remote backup off and point the local backup directory at the mount. FTP is the slowest of the four. The sample FTP client uses passive mode.

## Run it

1. Edit `conf/settings.conf`.
2. Edit `conf/files.conf`. A line `File: Name` starts one archive. The paths under it go into that archive. A line `Skip: /some/dir` leaves that directory out. `#` starts a comment, except inside an FTP password. `File:` and `Skip:` are not case-sensitive.
3. From the checkout:

```sh
./run_reoback.sh
```

That is `perl reoback.pl conf/settings.conf`. Any other settings file:

```sh
perl reoback.pl /path/to/settings.conf
```

| Command | What it does |
| --- | --- |
| `perl reoback.pl --help` | Usage. |
| `perl reoback.pl --version` | Prints `Pre 1.1`. |
| `perl reoback.pl --full conf/settings.conf` | Full backup this run, without deleting the rotation record. |
| `perl reoback.pl --reset conf/settings.conf` | Deletes `status.dat` and `archives.dat` when those files exist, so the next run starts at day 1. |

The first run is a full backup. The record lives in the `datadir` from `settings.conf`. `--reset`, or deleting those files yourself, makes the next run a full backup and drops the list used to delete old archives.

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

An incremental archive contains files that changed after the last full backup. A file changed on day 2 is included again on each incremental until the next full backup. The change check uses `mtime`.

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

Report bugs and requests at <https://github.com/randyoyarzabal/reoback/issues>. Open SourceForge reports were copied there. [docs/REVIVAL.md](docs/REVIVAL.md) says which GitHub issue numbers those are.

The SourceForge mailing list `reoback-discussion@lists.sourceforge.net` is not maintained. The address on the old documents, `techno91@users.sourceforge.net`, was Randy Oyarzabal's SourceForge contact.

Two ideas were already written down for later: a web configuration screen, and mail when a run finishes. The rest of the open list is `docs/TODO`.
