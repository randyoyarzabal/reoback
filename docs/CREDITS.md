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

## Suggestions that shipped, and one patch that did not

SourceForge user `canadian_guy` reported that AIX tar treats `tar cpfz` differently from `tar -cpzf`. 1.0 Release 3 uses `-cpzf`. That report is SourceForge feature request 5.

SourceForge user `nek` showed that `rename` fails when the temporary directory and the data directory are on different filesystems, and pointed at `File::Copy`'s `move`. That change is in 1.0 Release 3. The report is SourceForge bug 4.

Peter Pramberger, SourceForge `peterpramb`, sent SourceForge patch 2, a `retention` setting for how many full cycles to keep. Andy Swanner marked it to be integrated. It is not in this tree.

Luis Miguel Cruz wrote a Spanish manual while the project was on SourceForge. `docs/MANUALS` records it. The old address was <http://www.flcnet.es/tbe/luismi/Documentos/reoback.htm>.
