# Personal settings

[English](Personal-Settings) · [简体中文](Personal-Settings-zh-CN)

Open the account menu at the bottom left. Its footer shows the installed version.

## Profile

**Personal profile → Profile** lets you change or remove an avatar, edit your current team nickname, and choose your display time zone.

Avatars are cropped and resized in the browser before being stored on your instance. Avatars follow the account; nicknames remain independent per team.

The time-zone field supports region prefixes, city names, and fuzzy search. Use arrows and Enter to select, or Esc to cancel. Selection saves automatically and updates activity times, dates, daily summaries, and credential dates. It does not change the underlying timestamps or team time zone.

## Password

**Personal profile → Password** requires the current password, a new password of at least 8 characters, and confirmation. A successful change signs out other web sessions while keeping the current session. Agent credentials are revoked separately in Agent credentials.

## Language

Choose **Language** directly from the account menu. English and Simplified Chinese apply and save immediately. Interface text changes; your reports, names, comments, and categories keep their original content.

## Personal AI settings

**Account menu → Personal AI settings** opens a dedicated dialog with **Model services** and **Web services**. Personal model configuration and defaults belong to the account and work across your workspaces; team-shared configuration stays in **Settings → AI services**, maintained by administrators for that space. Other members and administrators cannot read or use your personal configuration through the API.

Model services choose the provider, Base URL, model ID, and API key; verify in the form, then save. Web services choose Tavily, DeepSeek, Exa or Firecrawl with a separate key; web access is opt-in per turn and stays disabled for scheduled jobs and the offline demo, and no model key is copied into web services. Keys are encrypted and stored server-side by Go, responses return only a masked value, and keys never enter the model context, browser storage, or logs. Each key account pays for its own usage.

Personal preferences follow your account across teams and sessions. Public/local demos do not expose real account, password, or AI configuration editing.

## Agent credentials

Use Agent credentials to connect the CLI, review CLI requests or manage your credentials. Choose the minimum scopes per module. Reading comments uses report or task read permissions. Follows require Activity scopes and access to the source. Revoke unused credentials. Agents using a revoked credential must be authorized again.

[CLI workflow](Agent-Reporting)

[Usage guide](https://github.com/Vic020/CoFlow/blob/main/docs/USAGE.md) · [AI assistant guide](https://github.com/Vic020/CoFlow/blob/main/docs/ASSISTANT_V0.4.md) · [Web services](https://github.com/Vic020/CoFlow/blob/main/docs/WEB_SERVICES.md).
