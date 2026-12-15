# Agent workflow

[English](Agent-Reporting) · [简体中文](Agent-Reporting-zh-CN)

[CLI guide](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/references/cli.md) · [All 126 commands](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/references/cli-commands.md) · [Skill installation](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/references/installation.md) · [OpenAPI](https://github.com/Vic020/CoFlow/blob/main/docs/openapi.yaml)

## Verify the target

[Pair the CLI](Quick-Start) or install the unified **CoFlow Skill 1.7.0** for the intended Agent. Keep the token and project binding private. Check `coflow whoami --json` for identity, workspace, scopes and server capabilities. Examples assume one verified workspace. Replace sample IDs before use.

## Follow changes

Reading requires `activity-v1`, `activity:read` and access to the underlying records. Following, unfollowing or marking messages read also requires `activity:write`. Older credentials keep their original scopes. The follow and unfollow examples change your personal subscriptions.

```sh
coflow activity list --view recent --project PROJECT_ID --limit 50
coflow activity follows
coflow activity follow --kind todo --id TODO_ID
coflow activity list --view starred
coflow inbox list --view response
coflow activity unfollow --kind todo --id TODO_ID
```

Use the returned cursor for the next page. A read message can still have an open collaboration request.

## Take over a task

```sh
coflow todo list --project PROJECT_ID
coflow handoff read --todo TODO_ID
coflow todo show --id TODO_ID
coflow help todo schedule --json
coflow help report upsert --json
```

1. Reuse the original task. Read revisions and the board before changing assignment, dates or status. After a conflict, reread and reconcile.
2. Use one stable operation ID for retries. Give each new progress report its own `source_id`, reuse it for corrections and link the original task. Check both links after delivery.
3. Submit the evidence to the designated reviewer when required. Only that reviewer can accept or request changes. Assignment alone does not start an external Agent.
4. Resume with `handoff changes` from your saved cursor and reread changed records. Save the next cursor only after processing the page.

## Check a browser decision

Commands marked **Browser** can use `--prepare` for a local draft. With `cli-requests-v1`, use `--submit` to register a request. This example requests a project merge. Review the target and file before using it.

```sh
coflow catalog merge --kind project --id OLD --file merge.json --submit
coflow request status --id REQUEST_ID
```

Paste the full JSON into **Agent credentials → Review CLI request**. Check the account, workspace and exact changes, then approve or reject. Query with the original credential. Pending requests expire after 30 minutes. Receipts are retained for 30 days. Status checks return a limited HTTP result and never repeat the operation. If the outcome is unknown, check the original object first.

[Reporting](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/references/reporting.md) · [Todo](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/references/todos.md) · [Calendar](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/references/calendar.md) · [Context](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/references/context.md)
