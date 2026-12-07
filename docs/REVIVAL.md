# REOBack revival

GitHub (<https://github.com/randyoyarzabal/reoback>) is where REOBack is maintained. The SourceForge project is abandoned: <http://reoback.sourceforge.net> and <http://sourceforge.net/projects/reoback/>.

## Branches

`main` is REOBack 1.0 Release 3 (23 March 2002), the last published release, and it is the branch to clone for that release. The tree matches the published tarball `reoback-1.0_r3.tar.gz`. The CVS tag `ver-1-0_r3` is commit `1ef2db8` (23 March 2002 in the file dates; the reoback.pl commit is 24 March 2002 01:23 UTC, which is the `$Id` in that tarball). `README.md` on `main` is the manual for that release, and `LICENSE` is the GPL-2 text from `docs/LICENSE`. No Pre 1.1 code is on `main`. The program file on `main` is still the 1.0 Release 3 source, so `reoback.pl --help` on that branch still prints the old SourceForge address.

`dev` is the development line after that release:

- SourceForge CVS through the unreleased Pre 1.1 tip (22 November 2007). The program version string is still `Pre 1.1`.
- The three 2020 hotfixes from https://github.com/MacKP/reoback branch `hotfixes`, tip `4b2734e`. Names and the older contributors are in `docs/CREDITS.md`.
  - `7400d86`, Christian Schiffler, loads `IO::Socket::SSL` before `Net::FTP`.
  - `04d8742`, Christian Schiffler, passes tar `-X` before `-T`, so `--exclude-from` takes effect.
  - `4b2734e`, Marc Reimann (GitHub MacKP), makes `logDie` and `logWarn` call `die` and `warn` when Log::Log4perl is off.
- Fixes added on this branch after that tip:
  - SMB mounts read `remotepasswd` and `remotepath` from `settings.conf`. The command had been using `remotepassword` and `remothpath`.
  - `resetBackups` unlinks `status.dat` and `archives.dat` only when that file exists.
  - `run_reoback.sh` runs from a checkout. It finds `reoback.pl` and `conf/settings.conf` next to the script.

Version 1.1 was never published. The "Version 1.1 Release 1" section in `docs/CHANGES` is the November 2007 notes, not a shipped release.

The 2017 placeholder branch `master` was deleted on December 6, 2026. It was not part of the CVS history. The default branch is `main`.

Commits from April 2002 onward (mtime versus ctime, exclude file name, and everything through Pre 1.1) are after the 1.0 Release 3 tarball. They are on `dev`, not on `main`.

## How the release commit was chosen

The published tarball is https://downloads.sourceforge.net/project/reoback/reoback/1.0%20Release%203/reoback-1.0_r3.tar.gz

Its CVS entries record `reoback.pl` revision 1.17 (2002-03-24 01:23:14) and `docs/CHANGES` revision 1.5 (2002-03-23 14:47:45). That is tag `ver-1-0_r3`. File contents match that commit once CVS `$Id` and `$Log` keywords are expanded the way the tarball expanded them. `reoback.pl` says `1.0 Release 3`, and `docs/CHANGES` opens with "March 23 2002: Version 1.0 Release 3".

## Issues

Open SourceForge bugs and feature requests are GitHub issues. Each issue says the release line is `main` (1.0 Release 3) and ongoing work is `dev`. Items still listed in `docs/TODO` that were not already an open SourceForge ticket are backlog issues. Open SourceForge support requests are GitHub issues #50–#62. Support requests 4 and 5 are one issue (#50).

| GitHub | What it is |
| --- | --- |
| #3–#26 | The 24 SourceForge bugs that were still open. GitHub #20 is SourceForge bug 17, the same report as bug 18 (GitHub #19). |
| #27–#39 | The 13 SourceForge feature requests that were still open. |
| #40–#49 | Backlog from `docs/TODO` on `dev`. |
| #50–#62 | The open SourceForge support requests. #50 is support requests 4 and 5 together. |

These reports are already addressed on `dev`, and not on `main`:

- SourceForge bug 36 (GitHub #3) is the tar exclude order, commit `04d8742`. The same change is what GitHub issue #2 reported.
- SourceForge bugs 24 and 15 (GitHub #14 and #22) are the mtime check, commit `693cd15`.
- SourceForge bug 31 (GitHub #8) was withdrawn by the reporter.
- SourceForge bug 17 (GitHub #20) is the same report as bug 18 (GitHub #19).
- SourceForge feature request 4 (GitHub #39) is SMB backup, commit `e56552d`, with the `remotepasswd` / `remotepath` key fix in `6a10ea2`.

## Running

Edit `conf/settings.conf` (and the file list it names) before a backup. Then, from the checkout:

```sh
./run_reoback.sh
```
