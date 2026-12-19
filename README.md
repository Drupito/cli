[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/Drupito/cli/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Drupito/cli/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/Drupito/cli)](https://github.com/Drupito/cli/commits)
[![release](https://img.shields.io/github/v/release/Drupito/cli)](https://github.com/Drupito/cli/releases/latest)

# DDEV Cli

## Overview

This add-on integrates Cli into your [DDEV](https://ddev.com/) project.

## Installation

```bash
ddev add-on get Drupito/cli
ddev restart
```

After installation, make sure to commit the `.ddev` directory to version control.

## Usage

| Command | Description |
| ------- | ----------- |
| `ddev describe` | View service status and used ports for Cli |
| `ddev logs -s cli` | Check Cli logs |
| `ddev ssh -s cli` | Open a shell in the Cli container |

## Advanced Customization

To change the Docker image:

```bash
ddev dotenv set .ddev/.env.cli --cli-docker-image="ddev/ddev-utilities:latest"
ddev add-on get Drupito/cli
ddev restart
```

Make sure to commit the `.ddev/.env.cli` file to version control.

All customization options (use with caution):

| Variable | Flag | Default |
| -------- | ---- | ------- |
| `CLI_DOCKER_IMAGE` | `--cli-docker-image` | `ddev/ddev-utilities:latest` |

## Credits

**Contributed and maintained by [@Drupito](https://github.com/Drupito)**
