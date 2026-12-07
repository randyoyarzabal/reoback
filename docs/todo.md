# Where we left off

Paused on December 6, 2026. This file is the revival checklist. The older list of product ideas is [`TODO`](TODO) (no extension). That file is still the historical feature list, and those items are GitHub issues #40–#49.

SourceForge is abandoned. REOBack is maintained at <https://github.com/randyoyarzabal/reoback>.

## Branches

| Branch | What it is |
| --- | --- |
| `main` | REOBack 1.0 Release 3 (23 March 2002), the last published release. This is the default branch. The program is that release. The MacKP hotfixes are not on this branch. Nothing from `dev` is merged here until a full review and cleanup. |
| `dev` | The hotfix line. SourceForge CVS through the unreleased Pre 1.1 tip (22 November 2007), then the three 2020 hotfixes from MacKP (`7400d86`, `04d8742`, `4b2734e`), then the later fixes in [`REVIVAL.md`](https://github.com/randyoyarzabal/reoback/blob/dev/docs/REVIVAL.md). The program still prints `Pre 1.1`. Version 1.1 was never published. |

The 2017 placeholder branch `master` was deleted on December 6, 2026. It is not part of the CVS history.

`README.md`, `LICENSE`, and this note were copied onto `main` before the review. GitHub reports the license as GPL-2.0. The project header that used to sit above the GPL text remains in `docs/LICENSE`. Further edits stay on `dev` until that review. Contributor names, including the 2020 hotfixes, are in `docs/CREDITS.md` on `dev`. The man page is `docs/man/reoback.1` (the `.gz` files are the same page). On `dev`, the man page and `reoback.pl --help` name GitHub as the project home and include `--full` and `--reset`.

## Tracker

Open SourceForge bugs, feature requests, and support requests are GitHub issues #3–#62. The map is in [`REVIVAL.md`](https://github.com/randyoyarzabal/reoback/blob/dev/docs/REVIVAL.md) on `dev`.

| Issues | What they are |
| --- | --- |
| [#3](https://github.com/randyoyarzabal/reoback/issues/3)–[#26](https://github.com/randyoyarzabal/reoback/issues/26) | SourceForge bugs that were still open. #20 is the same report as #19. |
| [#27](https://github.com/randyoyarzabal/reoback/issues/27)–[#39](https://github.com/randyoyarzabal/reoback/issues/39) | SourceForge feature requests that were still open. |
| [#40](https://github.com/randyoyarzabal/reoback/issues/40)–[#49](https://github.com/randyoyarzabal/reoback/issues/49) | Backlog from `docs/TODO` on `dev`. |
| [#50](https://github.com/randyoyarzabal/reoback/issues/50)–[#62](https://github.com/randyoyarzabal/reoback/issues/62) | Open SourceForge support requests. #50 is support requests 4 and 5 together. |
| [#1](https://github.com/randyoyarzabal/reoback/issues/1) | MacKP asked for the code to be migrated. The code is on `main` and `dev`. His comment points at <https://github.com/MacKP/reoback>. |
| [#2](https://github.com/randyoyarzabal/reoback/issues/2) | GNU tar `--exclude-from` ordering. Already closed by the reporter. The fix is on `dev` (commit `04d8742`), not on `main`. |
| [#63](https://github.com/randyoyarzabal/reoback/issues/63) | A permission test. The title looks like a checklist. The body is only the word "probe". |
| [#64](https://github.com/randyoyarzabal/reoback/issues/64) | The short list of steps that are still the owner's. |

These reports are already addressed on `dev`, and the issues are still open:

- #3, tar exclude order, commit `04d8742`. Same change as #2.
- #14 and #22, `mtime` instead of `ctime`, commit `693cd15`.
- #8, withdrawn by the reporter on SourceForge.
- #39, SMB backup, commit `e56552d`, with the `remotepasswd` / `remotepath` key fix in `6a10ea2`.

## Release

Use semantic versioning from here on.

The first release is this tree as it stands: the 2020 hotfixes and the minor fixes already on `dev`. That release comes before any major overhaul. The version number is not chosen yet, and the program still prints `Pre 1.1`. `main` stays 1.0 Release 3 until the review.

## Left for later

1. Close [#63](https://github.com/randyoyarzabal/reoback/issues/63). The agent can open issues and cannot edit, close, or comment. GitHub answers those calls with `Resource not accessible by integration` and asks for the app permission `issues=write`.
2. Close [#1](https://github.com/randyoyarzabal/reoback/issues/1) when the migration is accepted.
3. Comments on #3–#62 that say SourceForge is abandoned. The same sentence is already in `README.md`. Posting it on each issue needs Issues write on the Cursor GitHub app ([installed apps](https://github.com/settings/installations)). If that app does not request the permission, skip the comments.
4. Labels were not created. The same permission blocks them.
5. No git tag and no GitHub release for 1.0 Release 3.
6. The imported bugs, support requests, and `docs/TODO` items are tracked and not implemented, except the `dev` fixes named above. New work belongs on `dev`.
7. After the review, cut the first semver release from `dev`: the hotfixes and minor fixes only. No major overhaul in that release. Set the version string in the program to that number.
8. Contributions Randy never answered are listed at the end of `docs/CREDITS.md`. Still missing from the tree: Peter Pramberger's `retention` patch (the file is not in the SourceForge export, and `ftp.pramberger.at` no longer resolves), `lostlogic`'s same request, Andreas's `close FILESTATUS` after reading `status.dat`, `tyrspace`'s FreeBSD NFS options, the 2012 whitespace patch (attachment missing), and `bchapman26`'s `split` before upload. Do not reimplement the retention patch from the description alone.
