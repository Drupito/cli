[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/Drupito/cli/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Drupito/cli/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/Drupito/cli)](https://github.com/Drupito/cli/commits)
[![release](https://img.shields.io/github/v/release/Drupito/cli)](https://github.com/Drupito/cli/releases/latest)

# Drupito CLI

## Overview

This repository provides CLI commands for interacting with the most consumer-friendly Drupal hosting platform, Drupito.

You are the MVP! And this is Drupito CLI's MVP :). Unfortunately, we cannot blame AI for this pun.

Because CLI updates are expected regularly, we recommend checking for updates periodically:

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

### Creating code deployments

If you are using a custom codebase on Drupito, you will use the `ddev drupito deploy` for pushing code. Specifically, create tags with (`--tag`) and branches  with (`--branch`); they are based on your currently checked-out branch.

### Pushing/Pulling DB & File backups to Drupito

As is standard in DDEV:
- `ddev pull drupito` to download then import the latest backups (DB & files) from Drupito to local.
- `ddev push drupito` creates new db & file backups from local and pushes them to Drupito _as backups_. Nothing on the Drupito site changes until you restore the backup from the Drupito UI. In the near future, support for restoring backups directly via CLI/MCP will be added.

#### Initial setup for push/pull backups
You need to:
1. Create a site in Drupito (https://app.drupito.com)
2. Create an API token in Drupito for the site (https://app.drupito.com/manage/api-tokens)

Then add it to your environment:

```bash
ddev dotenv global set .ddev/.env.web.local --drupito-api-token=YOUR_DRUPITO_TOKEN
# Per project: the site's machine name
ddev dotenv set .ddev/.env.web --drupito-site=your_site
ddev restart
ddev pull drupito
```

More options are described at the top of `.ddev/providers/drupito.yaml`.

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
| `ddev drupito deploy --tag=1.4.0 --push` | Build a tag (`1.4.0`) from current branch & push it|
| `ddev drupito deploy --branch` | Build the current branch onto `<current branch>-build`; does not push |
| `ddev drupito deploy --test` | Build and verify, then discard the result |

`deploy` flags / usage:

| Option | Description |
| ------ | ----------- |
| `--tag[=NAME]` | Create a deployable tag NAME. Without NAME: `YYYYMMDDHHMMSS-build` (UTC). **Drupito's live environment ONLY accepts tags.** |
| `--branch[=NAME]` | Create a deployable branch NAME. Without NAME: `<current branch>-build`. |
| `--test` | Validate a deployment: build and verify, then discard the result. |
| `--set-remote=NAME\|URL` | The Git remote deployments are pushed to: a remote's name (e.g. origin) or a URL (https:// or SSH). |
| `--push` | Push the last deployment's branch and tag to that remote. |

Options for `--tag`, `--branch` and `--test`:

| Option | Description |
| ------ | ----------- |
| `--message=TEXT` | First line of the commit message. |
| `--ignore-untracked` | Build even when there are untracked files. They are not included in the build. |
| `--lenient` | Do not throw an error even when a submodule's folder is empty. |

## Credits

**Contributed and maintained by [@drupito](https://drupito.com)**
