[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/Drupito/cli/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Drupito/cli/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/Drupito/cli)](https://github.com/Drupito/cli/commits)
[![release](https://img.shields.io/github/v/release/Drupito/cli)](https://github.com/Drupito/cli/releases/latest)

# Drupito CLI

## Overview

This repository serves two purposes:
1. Provides CLI script(s) for interacting with Drupito's consumer-friendly Drupal hosting plattform.
2. Adds the `ddev drupito` command to your [DDEV](https://ddev.com/) project.

You are the MVP! And this is Drupito CLI's MVP :). We recommend checking for updates periodically:

```bash
ddev add-on update drupito        # with DDEV
composer update drupito/cli       # without DDEV
```

## With DDEV

### Installation

```bash
ddev add-on get drupito/cli
```

After installation, make sure to commit the `.ddev` directory to version control.

### Usage with DDEV

`ddev drupito deploy` creates a deployment-ready git tag (`--tag`) or branch (`--branch`) based on the currently checked-out branch of a Drupal project.

## Without DDEV

The same tool is a Composer package:

### Installation

```bash
composer require --dev drupito/cli
vendor/bin/drupito deploy --tag=1.4.0
```

### Usage without DDEV

`vendor/bin/drupito deploy` creates a deployment-ready git tag (`--tag`) or branch (`--branch`) based on the currently checked-out branch of a Drupal project.

## Detailed Usage

The following examples demonstrate how to use the commands. The same flags can be used with the non-DDEV commands as well.

| Command | Description |
| ------- | ----------- |
| `ddev drupito` | List the Drupito commands |
| `ddev drupito deploy --tag=1.4.0` | Build the current branch and tag the build `1.4.0` |
| `ddev drupito deploy --branch` | Build the current branch onto `<current branch>-build` |
| `ddev drupito deploy --test` | Build and verify, then discard the result |

`deploy` does one or more of these:

| Option | Description |
| ------ | ----------- |
| `--tag[=NAME]` | Create a deployable tag NAME. Without NAME: `YYYYMMDDHHMMSS-build` (UTC). Drupito's live environment deploys tags. |
| `--branch[=NAME]` | Create a deployable branch NAME. Without NAME: `<current branch>-build`. |
| `--test` | Validate a deployment: build and verify, then discard the result. |
| `--set-remote=NAME` | Set NAME as the Git remote deployments are pushed to. |
| `--push` | Push the last deployment's branch and tag to that remote. |

Options for `--tag`, `--branch` and `--test`:

| Option | Description |
| ------ | ----------- |
| `--message=TEXT` | First line of the commit message. |
| `--ignore-untracked` | Build even when there are untracked files. They are not included in the build. |
| `--lenient` | Do not throw an error even when a submodule's folder is empty. |

## Credits

**Contributed and maintained by [@Drupito](https://drupito.com)**
