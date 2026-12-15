# EzModo CLI smoke tests

This repository holds one GitHub Actions workflow and nothing else. It installs
the [EzModo CLI](https://ezmodo.com/docs/emo/ezmodo/help/cli-mcp) and launches
it on macOS (Apple silicon and Intel) and Windows, before a release reaches the
download site and again after it does.

There is no CLI source here. The binaries are built and signed elsewhere; a
release under test is attached to a draft release in this repository for the
length of one run and deleted afterwards.

## Installing the CLI

```bash
curl -fsSL https://ezmodo.com/cli/install/scripts/latest/install.sh | sh
```

```powershell
irm https://ezmodo.com/cli/install/scripts/latest/install.ps1 | iex
```

## This repository is generated

Its contents are copied from EzModo's main repository on every change, and an
edit made here is overwritten by the next copy. Please don't open pull requests
here. To report a problem with the CLI, write to help@ezmodo.com.
