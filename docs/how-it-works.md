# How the diff is built

> [Docs home](README.md) · [Project README](../README.md)

## Diffs are pinned to the latest iteration

A PR diff is computed between the PR's **merge base** (`commonRefCommit`) and its
**source commit** (`sourceRefCommit`) from the latest iteration — not between
live branch tips. So it:

- works on **completed / abandoned** PRs (branch tips may have moved or been deleted), and
- produces right-side line numbers that match what Azure DevOps anchors inline
  comments against (so `--output lines` numbers line up with an inline-comment tool).

The PR and its iteration list are read on every run (two calls), and everything else is cached
under the **commit pair**. A new push is a new iteration with a new source commit, so the cache can
never serve a stale diff and `--force` is only needed to rule the cache out.

A PR whose latest iteration reports no commits is diffed between the live branch tips instead, with
a warning that line numbers may not match Azure's anchors; that diff is not cached, and `--repo` and
`--since-iteration` refuse it (exit 2).

## Two backends: the REST API (default) or a local clone (`--repo`)

| | REST API (default) | `--repo <clone>` |
|---|---|---|
| How | downloads both versions of each changed file (6 in parallel, `--workers`), diffs in Python | `git diff` between the two commits |
| Speed | one request per file side | two `git diff` calls (file list, then patches); missing commits are fetched by SHA |
| Algorithm | `difflib` with autojunk off (on when both versions together pass 40,000 lines) + git-style slider placement | git `histogram` |
| Hunk headers | `@@ -a,b +c,d @@` | `@@ -a,b +c,d @@ public void Method()` (built-in funcname drivers for C#, Java, Python, Go, …; the repo's own `.gitattributes` wins) |
| `--function-context` | no | yes (whole enclosing function) |
| Binaries | NUL-sniffed: size + short sha256 (+ image dimensions) | the same, also for `.png`/`.dll`/… that the REST backend skips |

`--repo` reads git objects only: it never checks out, never moves a branch and never touches the
working tree, so it is safe on a clone with uncommitted work. Both backends give the same
`file:line` anchors in practice; where a block can be aligned two valid ways they may differ by a
few lines (checked on real PRs: 2 of 3 identical, the third 7 lines of 545 placed differently).

## What the diff reports

- **Renames** are one entry with `oldPath` (Azure sends the old path in `sourceServerItem` and a
  separate `delete, sourceRename` entry, which is dropped), not a full addition plus a full
  deletion.
- **A file without a final newline** gets git's `\ No newline at end of file` marker; lines are
  split on `\n` only, so `\x0c` or `\u2028` inside a line never shifts the numbering.
- **Whitespace-only** changes are flagged (`whitespaceOnly: true`), never hidden: a whitespace
  change inside a string literal is still a change.
- **Binary files** (a NUL in the first 8000 bytes; UTF-16 with a BOM is read as text) carry
  `binary: {old, new}` with size, short sha256 and, for PNG/GIF/JPEG, dimensions.
- **Submodules** show as `Subproject commit <sha>` lines, as in `git diff`.
- **Skipped files** are listed with a reason (`binary-extension`, `generated`, `excluded`). The
  defaults skip images, fonts, archives, executables/libraries, PDFs and media by extension
  (`binary-extension`), and `*.Designer.cs`, `*.min.js`, `*.min.css`, `node_modules/`, `*.resx`,
  `package-lock.json`, `packages.lock.json` and `yarn.lock` (`generated`).
  `--include '*.resx'` brings back a file the defaults skip; `--exclude 'Migrations/*'` adds one.
- **Any read failure is an error** (exit 2, message on stderr even when stdout is redirected).
  A file that could not be downloaded is never reported as added or deleted, and nothing is cached
  for it. A rejected PAT (Azure DevOps answers HTTP 203 with its sign-in page) is an error too,
  never read as file content. Each request times out after 30 s. HTTP 429/503 are retried up to 3
  times, honouring `Retry-After` (1–60 s); network errors are retried with backoff (2, 4, 8 s).
- Change lists are paged until Azure marks the last page (`allChangesIncluded`), so big PRs and
  tag comparisons list every changed file. The `tags` commit list is paged with `$top`/`$skip`
  until an empty page (a short page is not taken as the last), so it is complete past 1000 commits.

## Second review round: `--since-iteration N`

`pr <url> --since-iteration 2` diffs iteration 2's source commit against the latest one: what the
author changed since you last looked. Line numbers are still the latest iteration's, so anchors stay
valid. If the author merged the target branch in between, the merge base moved and the diff also
carries everything that came from the target; the tool says so (`targetMergedSince: true` and a
warning). An iteration the PR does not have, or the latest one, is an error (exit 2).

## Cache

Results are cached in `~/.git-diff-analysis.db` (SQLite), keyed by the commit pair a diff
compares (and the `--context` width), so they never go stale and need no expiry. The cache holds
changed-file lists, patches, file metadata and commit metadata, not full file contents.
Every key starts with one canonical spelling of the PR or commit, built from the parsed URL:
`https://dev.azure.com/<org>/<project>/_git/<repo>/pullrequest/<id>` (or `/commit/<sha>`), lowercased,
with the visualstudio.com host, `DefaultCollection`, a query string, a fragment and a trailing slash
dropped and `%20` and a space read alike. The same PR typed two ways is one cache entry, and
`cache clear <url>` drops exactly that PR's or commit's rows (`.../pullrequest/12` leaves
`.../pullrequest/123` alone), plus any rows keyed by the URL exactly as typed, which is how 1.x wrote
them. Other 1.x rows are never read again and leave with `cache prune`.
`cache prune` drops rows older than `--days` (default 30), clears any full file contents left by
an older cache format, then compacts the file. The `--repo` backend is not cached: local git is
already fast.
