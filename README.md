# hieron — Azure DevOps diffs for AI code review

**Turn any Azure DevOps pull request into a compact, chunked unified diff a model can actually
read, with line numbers that match where inline comments land.**

A PR that would be several megabytes of full-file content becomes a compact patch of changed
lines, split into chunks that fit a context window. Standard-library Python, no packages to install.

```bash
python git_diff_analysis.py pr https://dev.azure.com/your-org/YourProject/_git/your-repo/pullrequest/123
python git_diff_analysis.py pr <pr-url> --output lines             # file:line for every added line
python git_diff_analysis.py pr <pr-url> --since-iteration 2        # only what changed since your last review
```

---

## Why it exists

Azure DevOps hands out changed files, not diffs. Feeding whole files to a reviewer model wastes
the context window on code nobody touched, and computing a diff between branch tips gives line
numbers that drift as soon as someone pushes. `hieron` builds the real patch from the PR's own
merge base and latest iteration, so what the model reads and where a comment gets anchored are
the same lines.

## What makes it different

- **Real unified patches, chunked.** Only changed lines plus context, split at hunk boundaries
  into pieces of about `--chunk` lines, each with its file header, ready to feed to a model one
  at a time.
- **Pinned to the latest iteration.** Diffs run from the merge base to the iteration's source
  commit, so they work on completed and abandoned PRs, and `--output lines` numbers match Azure's
  inline-comment anchors.
- **Second-round reviews.** `--since-iteration N` shows only what the author changed since
  iteration N, with anchors still valid on the latest one.
- **Honest about edge cases.** Renames are one entry, whitespace-only changes are flagged (never
  hidden), binaries carry size, hash and image dimensions, skipped files say why, and any read
  failure is an error (exit 2), never a silently "added" file.
- **Two backends.** The REST API by default, or a local clone with `--repo` for git's histogram
  diff, method names in hunk headers and whole-function context. Never touches your working tree.
- **Cached by commit.** Results are keyed by the commit pair, so the cache can't serve a stale
  diff and a re-run costs two API calls (the PR and its iterations).
- **More than PRs.** Single commits, two tags of a repo (commits plus changed files), added-line
  stats (code / comment / blank), and checks that the Tailwind classes and resource keys a PR adds
  really exist at the PR's head.

## Quick start

Python 3.8+ and an Azure DevOps PAT with *Code (Read)*.

```bash
git clone https://github.com/alex-vinny/hieron.git
cd hieron
export AZURE_PAT=<token>        # or ~/.azure-connector.json with {"pat": "..."}

python git_diff_analysis.py pr <pr-url> --output summary
```

On Windows, `git-diff-analysis.cmd` runs it through `py -3`.

## Documentation

| | |
|---|---|
| [Getting started](docs/getting-started.md) | requirements, PAT, shell notes |
| [Commands and output](docs/commands.md) | every command and flag, output formats, JSON shapes, examples |
| [How the diff is built](docs/how-it-works.md) | iteration pinning, the two backends, what the diff reports, cache |
| [Review checks](docs/review-checks.md) | `check-tailwind`, `check-resx` |
| [Contributing](docs/contributing.md) | tests |

## License

[MIT](LICENSE)
