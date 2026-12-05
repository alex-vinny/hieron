# Contributing

> [Docs home](README.md) · [Project README](../README.md)

Unit tests (stdlib `unittest`, no network; the `--repo` tests build a throwaway git repository
and are skipped when `git` is not on `PATH`):

```bash
python -m unittest test_git_diff_analysis -v
```

Covers patch building (final-newline marker, slider placement, autojunk), line-number
reconstruction, rename/paging normalization of the Azure response, binary detection, git output
parsing, both backends end to end (network replaced by fakes), the review checks, the exit codes
and the cache.
