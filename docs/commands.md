# Commands and output

> [Docs home](README.md) · [Project README](../README.md)

## Examples

```bash
# PR diff as JSON chunks (default, for AI analysis)
python git_diff_analysis.py pr https://dev.azure.com/your-org/YourProject/_git/your-repo/pullrequest/123

# Human-readable file list + line stats
python git_diff_analysis.py pr <pr-url> --output summary

# Markdown with fenced diff blocks
python git_diff_analysis.py pr <pr-url> --output md

# One line per added line (file:line content) for inline-comment anchoring
python git_diff_analysis.py pr <pr-url> --output lines

# A single commit by commit URL
python git_diff_analysis.py commit <commit-url>

# Compare two tags of a repo
python git_diff_analysis.py tags "YourProject" "your-repo" "v1.0.0" "v1.1.0"
python git_diff_analysis.py tags "https://dev.azure.com/your-org/YourProject/_git/your-repo" "v1.0.0" "v1.1.0"

# Force re-fetch, then inspect the cache
python git_diff_analysis.py pr <pr-url> --force
python git_diff_analysis.py cache stats
python git_diff_analysis.py cache clear <pr-url>
```

## Command reference

| Command | What |
|---|---|
| `pr <url> [<url> ...]` | fetch and diff one or more PRs |
| `commit <url> [<url> ...]` | fetch and diff one or more commits, each against its first parent (a root commit is an error) |
| `tags <project> <repo> <oldTag> <newTag>` | compare two tags: commits + changed files (needs a configured org) |
| `tags <repo-url> <oldTag> <newTag>` | same, org/project/repo taken from the URL |
| `cache stats` | show cache size, entry counts and the oldest entry's age |
| `cache clear [<url>]` | clear the whole cache, or one PR/commit; prints how many rows went |
| `cache prune [--days N]` | drop rows older than N days (default 30) and compact the file |
| `check-tailwind <pr-url> [<pr-url> ...] --css <repo-path> \| --css-local <file> [--prefix tw-] [--force]` | are the arbitrary-value Tailwind classes the PR adds actually compiled? |
| `check-resx <pr-url> [<pr-url> ...] --resx "<repo path with {locale}>" [--root <clone>] [--locales a,b,c] [--getter Engine.Get] [--force]` | does every resource key the PR adds exist in all localized `.resx` files? |

URLs take the `https://dev.azure.com/<org>/<project>/_git/<repo>/...` form (`/pullrequest/<id>`,
`/commit/<sha>`, or the bare repo URL for `tags`), or the older
`https://<org>.visualstudio.com/[DefaultCollection/]<project>/_git/<repo>/...` form, where the org is
the host's first label. `tags` always prints JSON (it takes no `--output`).
`cache clear <url>` takes any spelling of the PR or commit (see [Cache](how-it-works.md#cache)); a URL
with `stats`/`prune`, `--days` with `stats`/`clear`, or a negative `--days` is refused.

Shared flags for `pr` / `commit`:

| Flag | What |
|---|---|
| `--output json\|summary\|md\|lines\|stats` | output format (default `json`) |
| `--chunk N` | `json` only: most lines of hunks per patch chunk, file header not counted (default 300, at least 1); a longer hunk gets a chunk of its own |
| `--force` | bypass the cache and re-fetch |
| `--quiet`, `-q` | suppress progress on stderr (also auto-off when stdout is redirected); errors and warnings still show |
| `--repo <clone>` | diff in a local clone with git instead of the REST API (the path must exist; warns when its `origin` does not look like the PR's repo) |
| `--context N`, `-U N` | context lines per hunk (default 5, at least 0) |
| `--function-context` | with `--repo` only: the whole enclosing function around each change |
| `--include GLOB`, `--exclude GLOB` | repeatable; match the full path or the file name, case-insensitive; `--exclude` wins (defaults in [What the diff reports](how-it-works.md#what-the-diff-reports)) |
| `--workers N` | parallel downloads through the API (default 6, at least 1; unused with `--repo`) |
| `--since-iteration N` | `pr` only, N at least 1: diff iteration N against the latest (see [How the diff is built](how-it-works.md#second-review-round---since-iteration-n)) |

Exit codes, grep-style:

| Code | Meaning |
|---|---|
| 0 | the command ran; a check found nothing (or the PR adds nothing to check) |
| 1 | a `check-tailwind` / `check-resx` finding; no other command exits 1 |
| 2 | any error: unknown flag or bad value, URL that cannot be parsed, missing PAT or org, HTTP/auth/network failure, git failure, a file that cannot be read, an iteration the PR does not have, or an unexpected exception (its traceback goes to stderr) |

Ctrl+C exits 130. Errors and warnings always go to stderr, so `--output json > out.json` stays clean.

`--output lines` emits `file:line  content` for every added line, reconstructing
new-file line numbers from the hunk headers — useful for pinpointing exact
line numbers before posting inline PR comments. Because diffs are pinned to the
iteration's source commit, those numbers match Azure's right-side anchor. Past the file
header, `+++`/`---` lines are content: an added `++i;` is an added line, not a header.

`--output summary` prints, per PR or commit, the header (for a PR: title, author, branches, status,
compared commits and iteration; for a commit: id, message, author, date), file and line totals, one line per file marked `[+]` added, `[-]` deleted, `[~]`
edited, `[R]` renamed or `[B]` binary (with a `whitespace only` note when it applies), and the
skipped files counted by reason. `--output md` gives one `###` section per file with a fenced
`diff` block.

`--output stats` breaks the **added** lines down into code / comment / blank per file,
with a comment:code ratio and a total. Added-only is deliberate: a review judges what
is being introduced, and counting whole files measures the codebase's history instead.
Comment syntax is chosen by file extension (`//`, `#`, `--`, `%`, `'`, `<!-- -->`, `/* */`,
Python `"""`), and a
multi-line block is tracked so every line of it counts as comment, not only the first. Treat the ratio
as evidence, not a verdict.

## JSON output shape

```json
[
  {
    "pr": {
      "id": 123,
      "title": "feat: add widget endpoint",
      "author": "Ada Lovelace",
      "status": "active",
      "sourceRef": "features/widget",
      "targetRef": "main",
      "sourceCommit": "a1365ce6...",
      "baseCommit": "2e0ee3fc...",
      "iteration": 3,
      "iterations": 3,
      "comparedFrom": "merge base",
      "targetMergedSince": false,
      "pinned": true,
      "createdDate": "2026-01-15T10:00:00Z",
      "description": "..."
    },
    "files": [
      {
        "path": "/src/Widget/WidgetService.cs",
        "changeType": "add",
        "stats": { "added": 120, "removed": 0 },
        "chunks": ["--- a/src/Widget/WidgetService.cs\n+++ b/src/Widget/WidgetService.cs\n@@ -0,0 +1,120 @@\n+using System;\n+..."]
      }
    ],
    "skipped": [ { "path": "/src/Widget/Widget.Designer.cs", "reason": "generated" } ]
  }
]
```

Each `chunks` entry is a valid patch on its own: the file header followed by whole hunks, each
starting at its own `@@` line, so it can be fed to a model independently and line numbers rebuilt
from any chunk match the full patch. Hunks are packed while the chunk stays within `--chunk` lines;
a single hunk longer than that gets a chunk of its own and is never cut. A file
entry also carries `oldPath` (rename), `binary` (`{old, new}`, each side `{size, sha256,
dimensions}` or `null`) and `whitespaceOnly: true` when they apply; a binary entry has
`stats` of 0/0 and no chunks. A file whose diff has no text change (a mode-only change, for example)
is left out of `files`. `skipped` (present only when files were skipped) lists each left-out file with its
reason. `commit` output uses a `commit` header (id / shortId / author / date / shortMessage /
fullMessage / parents) instead of `pr`.

## `tags` output shape

```json
{
  "project": "YourProject",
  "repo": "your-repo",
  "oldTag": "v1.0.0",
  "newTag": "v1.1.0",
  "aheadCount": 5,
  "behindCount": 0,
  "baseCommit": "2e0ee3fc...",
  "targetCommit": "a1365ce6...",
  "changeCounts": { "Edit": 50, "Add": 2, "Rename": 3 },
  "commits": [ { "id": "a1365ce6de", "author": "...", "date": "...", "comment": "..." } ],
  "changes": [ { "change": "edit", "path": "/path/to/file.cs" } ]
}
```
