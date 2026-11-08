# Personal settings

[English](Personal-Settings) · [简体中文](Personal-Settings-zh-CN)

Open the account menu at the bottom left. Its footer shows the current application version — 0.4.2, the latest stable release (2026-11-07).

## Profile

**Personal profile → Profile** lets you change or remove an avatar, edit your current team nickname, and choose your display time zone.

Avatars are cropped and resized in the browser before being stored on your instance. Avatars follow the account; nicknames remain independent per team.

The time-zone field supports region prefixes, city names, and fuzzy search. Use arrows and Enter to select, or Esc to cancel. Selection saves automatically and updates activity times, dates, daily summaries, and credential dates. It does not change the underlying timestamps or team time zone.

## Password

**Personal profile → Password** requires the current password, a new password of at least 8 characters, and confirmation. A successful change signs out other web sessions while keeping the current session. Agent credentials are revoked separately in Agent credentials.

## Language

Choose **Language** directly from the account menu. English and Simplified Chinese apply and save immediately. Interface text changes; your reports, names, comments, and categories keep their original content.

## AI service

Open **Account menu → AI settings** (or **Settings → AI services**) to configure the assistant's model service, with a switch between your personal configuration and the team-shared one. Administrators maintain the team configuration for members of that space; your personal one is yours alone — other members and administrators cannot read or use it through the API.

Choose the provider, Base URL, model, and API key; verify in the form, then save. Keys are encrypted and stored server-side by Go; responses return only a masked value, and keys never enter the model context, browser storage, or logs. The key account pays: the team key for shared configurations, your own account for personal ones.

Personal preferences follow your account across teams and sessions. Public/local demos do not expose real account, password, or AI configuration editing.
