# Getting started

> [Docs home](README.md) · [Project README](../README.md)

## Requirements

- **Python 3.8+** (standard library only — no third-party packages). On a machine where a legacy Python 2
  comes first on `PATH`, bare `python` fails with `SyntaxError: Non-ASCII character '\xe2'`: run it through the
  `git-diff-analysis.cmd` shim (it calls `py -3`, falling back to `python3`) or `py -3 git_diff_analysis.py`. The `python` in the examples
  below means a Python 3 interpreter.
- An Azure DevOps **PAT** with *Code (Read)*, read from `~/.azure-connector.json` or the `AZURE_PAT`
  environment variable.

## Setup

Provide a PAT one of two ways:

- Set `AZURE_PAT` (and optionally `AZURE_ORG`, `AZURE_BASE_URL`) in your shell, or
- Write `~/.azure-connector.json` with `{ "pat": "...", "org": "...",
  "baseUrl": "https://dev.azure.com" }` (only `pat` is required; UTF-8, a BOM is fine).

An environment variable wins over the same key in the file. A file that exists but is not a JSON
object is reported on stderr (`WARNING: ignoring ...`) and skipped. With no PAT at all, every command
except `cache` stops with exit 2.

The org is read from the PR/commit/repo URL (`https://dev.azure.com/<org>/<project>/_git/<repo>/...`,
or the host of `https://<org>.visualstudio.com/...`);
only `tags <project> <repo>` with a bare project name uses the configured org, and without one it
stops with exit 2. API calls go to `baseUrl` (default `https://dev.azure.com`) whatever host the URL
names.

`pip install .` in the clone also installs a `hieron` command that runs the same CLI.

## Shell notes

On Windows, `git-diff-analysis.cmd` is a thin shim: with its folder on `PATH` you can drop `python`
and run `git-diff-analysis <command>`. It passes the exit code through.

> **Percent signs in URLs:** PowerShell and the `cmd` prompt pass `%20` through unchanged, directly
> or through the shim; do not double it there. Inside a `.bat`/`.cmd` file, `%2` is the batch's second
> argument, so write `%%20`. A mangled URL fails with `ERROR: Cannot parse PR URL` or an HTTP 404
> (exit 2 either way).
