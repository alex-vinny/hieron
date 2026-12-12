# Review checks

> [Docs home](README.md) · [Project README](../README.md)

Both read the PR's **added lines** — the same reconstruction `--output lines` uses — and both
read the file they compare against **at the PR's head commit**, not from your working tree.
A local clone answers a question about whichever branch happens to be checked out, so a key
the PR does add can come back "missing". Pinning to the commit (not the branch name) also
means a push mid-review cannot change the answer. Given several PR URLs, each PR's added lines
are checked against the file at **that PR's own head**, and the output is grouped per PR.

A file that does not exist at the head commit is reported as such. Any other read failure
(expired PAT, network) is an `ERROR` with exit code 2, never a "missing" finding.

The added lines come from the PR's diff with the default skip rules, so lines added to a skipped
file (`*.min.js`, `node_modules/`, …) are not scanned. `--force` bypasses the diff cache.

```bash
# every arbitrary-value class the PR introduces, checked against the built CSS
python git_diff_analysis.py check-tailwind <pr-url> --css web/static/css/tailwind.css
```

`--css` is a **repo path**, read at the PR head. Use `--css-local <file>` only when the CSS is
built in CI and never committed — the output labels that mode `NOT the PR's tree`, because then
a "missing" class may just mean a stale local build.

Tailwind escapes brackets in the emitted selector (`.tw-text-\[10px\]`), so searching the CSS
for the raw class name reports every arbitrary-value class as missing. Both forms are tried.

```bash
# every Engine.Get("...") key the PR introduces, checked in each locale
python git_diff_analysis.py check-resx <pr-url> \
  --resx "src/App/Resources/Strings.{locale}.resx" --locales pt-BR,en-US,es-ES
```

`--getter` names the accessor to scan for (default `Engine.Get`, matching `Engine.Get("Key")`); only a
string-literal key of letters, digits, `_` and `.` is collected, and a key counts as present when the
resx has an element with `name="Key"`. `--locales` defaults to `pt-BR,en-US,es-ES`.

`--root <clone>` switches `check-resx` to a local tree. It then prints the clone's branch next
to the PR head and **warns loudly when they differ**. Prefer the default. Exit code is 0 when
everything is found (or the PR adds nothing to check), 1 when something is missing and 2 for any
error (a file that could not be read, a bad URL, a missing PAT), so both commands work in a pipeline. A comparison file absent at the head
commit exits 2 in both: `check-tailwind` stops there, `check-resx` reports it on that locale's line
(as it does a file unreadable under `--root`), checks the other locales, and still exits 2, since
an incomplete answer outranks a finding.
