# Getting started

> [Docs home](README.md) · [Project README](../README.md)

## Requirements

- **Python 3.8+** (standard library only — no third-party packages). On a machine where a legacy Python 2
  comes first on `PATH`, bare `python` fails with `SyntaxError: Non-ASCII character '\xe2'`: run it through the
  `git-diff-analysis.cmd` shim (it calls `py -3`, falling back to `python3`) or `py -3 git_diff_analysis.py`. The `python` in the examples
  below means a Python 3 interpreter.
- An Azure DevOps **PAT**, read from `~/.azure-connector.json` or the `AZURE_PAT`
  environment variable.

## Setup

Provide a PAT one of two ways:

- Set `AZURE_PAT` (and optionally `AZURE_ORG`, `AZURE_BASE_URL`) in your shell, or
- Write `~/.azure-connector.json` with `{ "pat": "...", "org": "...",
  "baseUrl": "https://dev.azure.com" }` (only `pat` is required).

The org is normally read from the PR/commit URL; only `tags` with a bare project
name falls back to the configured org.

## Shell notes


On Windows, `git-diff-analysis.cmd` is a thin shim so you can drop `python` and
just run `git-diff-analysis <command>`.

> **PowerShell note:** `%20` and other `%xx` sequences in URLs are expanded by
> PowerShell before reaching the tool. Double the percent signs (`%%20`) or put
> the command in a `.bat` file. A mangled URL ends with `ERROR: Cannot parse PR URL`.
