# REOBack

REOBack (pronounced "ray-o-back") is a backup program for Unix-like systems. It writes full and incremental tar archives from a list of files, and it can keep them locally or send them to another host with FTP, NFS, SMB, or SCP.

## Branches

`main` is REOBack 1.0 Release 3 (23 March 2002), the last published release. Clone that branch for the release.

`dev` is this branch: development after that release. It is the SourceForge CVS history through the unreleased Pre 1.1 tip (22 November 2007), three hotfixes from 2020, and the small fixes described in [docs/REVIVAL.md](docs/REVIVAL.md). The program still reports its version as Pre 1.1. Version 1.1 was never published.

`master` is the 2017 placeholder repository. It is not the program, and it was left as it was.

## Run from a checkout

Edit `conf/settings.conf` and the file list it points at, then:

```sh
./run_reoback.sh
```

The script locates `reoback.pl` and `conf/settings.conf` beside itself. The settings file still uses absolute paths (`/etc/reoback`, `/var/lib/reoback`) that you change before a real backup.

`perl reoback.pl --version` prints the version. `perl reoback.pl --help` prints the usage.

Original documentation is in `docs/README`, `docs/INSTALL`, and `docs/CHANGES`. Revival notes are in `docs/REVIVAL.md`.

The historical SourceForge project is http://reoback.sourceforge.net
