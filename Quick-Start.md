# Quick start

[English](Quick-Start) · [简体中文](Quick-Start-zh-CN)

## Try the demo

Open the [offline demo](https://vic020.github.io/CoFlow/) and follow a task from [Todo](https://vic020.github.io/CoFlow/todo/) to [Calendar](https://vic020.github.io/CoFlow/calendar/). Pages uses synthetic records only. It has no team API, sign-in or real model connection.

## Join a team

Accept an invitation from your team administrator. Confirm the workspace and project before creating your first task. If you operate the instance, follow the [deployment guide](https://github.com/Vic020/CoFlow/blob/main/docs/DEPLOYMENT.md) for PostgreSQL and first administrator setup. For local development, use the [development guide](https://github.com/Vic020/CoFlow/blob/main/docs/DEVELOPMENT.md).

## Connect the CLI

Linux x64 and Apple Silicon macOS packages include SHA-256 checksums on the [Release page](https://github.com/Vic020/CoFlow/releases/tag/v0.8.0). Review the [installer](https://github.com/Vic020/CoFlow/blob/main/scripts/install-cli.sh) before running it.

```sh
curl --disable -fsSL --proto '=https' --proto-redir '=https' https://raw.githubusercontent.com/Vic020/CoFlow/main/scripts/install-cli.sh | bash
```

The script checks the archive, installs in `~/.coflow/bin` and configures Bash, Zsh or Fish. Open a new terminal. Replace the sample origin and team ID with values from your instance.

```sh
coflow --version
export COFLOW_URL=https://coflow.example.com
coflow auth login --space TEAM_ID
coflow whoami --space TEAM_ID --json
```

Open the pairing page printed by the CLI. Check the account, workspace and requested permissions before approving. Check the returned identity before continuing. [Agent workflow](Agent-Reporting) · [Installation options](https://github.com/Vic020/CoFlow/blob/main/docs/CLI_RELEASE.md) · [Troubleshooting](FAQ)
