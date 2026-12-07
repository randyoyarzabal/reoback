# Credits

REOBack is copyright (c) 2001, 2002 Randy Oyarzabal. It is free software under the GNU General Public License, version 2 or, at your option, any later version (`LICENSE`).

This file is the contributor list for the `dev` branch. It is taken from the CVS history, the headers in the source, the SourceForge trackers, and the 2020 hotfix commits. Bug reports that did not change the code are the GitHub issues, not entries here.

## Author

Randy Oyarzabal, SourceForge `techno91`. He wrote REOBack, starting from the backup tool he had built for a hosting company in 2001, and he maintained the SourceForge CVS tree through the unreleased Pre 1.1 tip on 22 November 2007.

## Developers

Nate Steffenhagen, SourceForge `frankspikoli`. In August 2001 he wrote the first `docs/README`, `docs/INSTALL`, and `conf/files.conf`, and he put the license text in place for the 1.0 release.

Richard Griswold, SourceForge `griswold`. For 1.0 Release 3 and the commits just after it, he made `Net::FTP` load only for an FTP backup (SourceForge bug 463642), fixed the exclude-file name when a single file is excluded, and switched the change check from `ctime` to `mtime`. He also wrote the patch for SourceForge bug 1, Skip rules ignored when the backup path is `/`. Steve McAllister, SourceForge `mclstr`, reported that bug. The patch was SourceForge patch 1.

Andy Swanner, SourceForge `andys6276`. In November 2006 he added `--full`, the tar check for Linux, Darwin, OpenBSD, and FreeBSD, and the SCP code. In November 2007 he added the configuration checks, optional Log4perl, and `docs/SCP-INFO`.

Anthony L. Awtrey. The source headers credit him for the SCP patch. His name is not on a CVS commit. Andy Swanner committed the SCP code that is in this tree.

## 2020 hotfixes

These three commits are the `hotfixes` branch from <https://github.com/MacKP/reoback>, and they are in `dev`.

Christian Schiffler, `c.schiffler@cyberspectrum.de`, on 19 August 2020.

- `7400d86` loads `IO::Socket::SSL` before `Net::FTP`, which avoids `Too late to run INIT block` in `IO::Socket::SSL`.
- `04d8742` passes tar `-X` before `-T`, so `--exclude-from` works on current GNU tar.

Marc Reimann, GitHub [MacKP](https://github.com/MacKP), `reimann@mediendepot-ruhr.de`, on 28 October 2020.

- `4b2734e` makes `logDie` and `logWarn` call `die` and `warn` when Log4perl is off, instead of calling themselves.
- He also converted the SourceForge CVS history to git and kept that tree at `MacKP/reoback` until it could be brought back here. The CVS commits in this repository still carry their original authors.

## Suggestions that shipped

SourceForge user `canadian_guy` reported that AIX tar treats `tar cpfz` differently from `tar -cpzf`. 1.0 Release 3 uses `-cpzf`. That report is SourceForge feature request 5. Randy closed it.

SourceForge user `nek` showed that `rename` fails when the temporary directory and the data directory are on different filesystems, and pointed at `File::Copy`'s `move`. That change is in 1.0 Release 3. The report is SourceForge bug 4. Randy replied and said it would be in the next release.

`weinreich_de` wrote the one-line change `Passive => 1` on the `Net::FTP->new` call (SourceForge feature request 15, 11 August 2006). Andy Swanner committed that in `2d5822e` (15 November 2006) and later told a support thread that passive mode was in the CVS pre-release. Randy did not post on the request. It is on `dev`, not on `main`.

`thamvmk` reported that on Cygwin the modify time is `lstat` field 9, not field 10 (SourceForge bug 24, 30 September 2004). Richard Griswold had already switched the check to field 9 in `693cd15` (2 April 2002) for SMB mounts. That commit is on `dev`. The published 1.0 Release 3 on `main` still uses field 10. Randy did not post on the bug. Andy assigned it to himself in 2006 and did not add another commit.

`hatto60` reported that 1.0 Release 3 calls `addToExclude` with `$fileName.incl` where the list should be `$fileName.excl` (SourceForge bug 21, 26 November 2006). Richard Griswold fixed that class of mistake in `8b255b9` (2 April 2002). `dev` passes `$fileName.excl`. `main` still has the `.incl` call at the line `hatto60` named. Randy did not post.

SourceForge user `mackpwd` wrote the same tar ordering fix later shipped as Christian Schiffler's `04d8742`: `-X` has to come before `-T` (SourceForge bug 36). Randy did not post.

Luis Miguel Cruz wrote a Spanish manual while the project was on SourceForge. `docs/MANUALS` records it. The old address was <http://www.flcnet.es/tbe/luismi/Documentos/reoback.htm>.

## Unread, and not in this tree

Randy did not post on any of these. The tracker export has the description and the comments. It does not have the attached files.

Peter Pramberger, SourceForge `peterpramb`, sent SourceForge patch 2 (30 December 2005, updated 1 January 2006 and 24 March 2006). It adds a `retention` setting, default 2, for how many full cycles to keep. His example is `backupdays = 7` and `retention = 4`. He wrote that a second attachment fixed expiration of old cycles, and that the current file lived at `ftp://ftp.pramberger.at/software/patches/`. Andy Swanner wrote "This should be integrated shortly" on 15 November 2006. The robot then closed the patch. The attachment is not in the export, and that FTP host no longer resolves, so the patch was not opened as a pull request.

`lostlogic` asked for the same setting on SourceForge bug 26 and said he would try to write it. No patch followed. Andy assigned the bug to himself.

An anonymous poster named Andreas, on SourceForge bug 11 (3 August 2002), wrote that adding `close FILESTATUS;` after the status file is read stopped `status.dat` from being emptied on Perl 5.6.0, which had been forcing a full backup every run. The read of `status.dat` on `dev` is still not closed. `php-tom` asked on 13 September 2002 why nobody had answered.

SourceForge user `tyrspace` reported that FreeBSD 4.9 rejects `wsize` and `rsize` on the NFS mount (SourceForge bug 23, 21 April 2004). Removing those options made the mount work. `conf/settings.conf` on `dev` still has `wsize=8192,rsize=8192`.

An anonymous 2012 post on SourceForge bug 35 is titled "Whitespace patch" and describes stripping the `Skip:` tag and trailing spaces. The post body in the export is only that title. The patch file is not there.

`bchapman26` suggested `split -b 2000m` before an upload, for filesystems that stop at 2GB (SourceForge feature request 9, 7 November 2002). It is not implemented.

SourceForge feature request 20 asks for GnuPG and points at a forum post where someone had added GnuPG and bzip2. That code is not in the tracker export.

Mark Arnold, SourceForge `markarnold`, posted a diff for Perl's `utf8_heavy.pl` and closed SourceForge bug 20 himself (12 May 2003). `e_elbarbary` confirmed the workaround. It patches Perl, not REOBack. Randy did not post.
