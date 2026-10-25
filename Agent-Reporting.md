# Agent reporting

[English](Agent-Reporting) · [简体中文](Agent-Reporting-zh-CN)

## Install once

1. Open **Agent credentials**, create a personal credential for the device, and select its permissions and expiry.
2. Give the one-time **installation prompt** to the Agent working in your project.
3. The Agent verifies the service/team/member, installs the Skill, saves the local credential, and records the project binding. Installation does not publish a report.

The private credential convention is:

```text
~/.coflow/credentials/<encoded-origin>/<encoded-team-id>/<encoded-member-id>.token
```

The token stays outside the repository. Directories use `0700`, files `0600`; an existing different credential requires confirmation before replacement. A new device needs its own setup. Each Agent needs discoverable Skill support; unsupported environments use the full reporting command.

## Report again

Say **“Report to CoFlow”** or **“上报 CoFlow”** in the same project. The Timeline card and **Report → Agent** also provide a short command pointing to the Skill, exact credential path, and target identity, without a secret.

The same work unit reuses its `source_id`; new work gets a new ID. Report meaningful results, delivery links, blockers, and next steps. Team and reporter identity come from the credential.

## Optional daily checks

After installation, the Agent can recommend a daily task. It must confirm your consent, run time, and time zone first and reuse any matching task. The task uses the local credential path, never a token in the scheduled prompt. No material change means no report and no routine notification. Scheduling depends on the Agent’s scheduler, not a built-in CoFlow background service.

If reporting fails, the Skill explains what you need to do next. See [[Troubleshooting|FAQ]].

Canonical files on your instance: `/agent/coflow-report/SKILL.md` and `/agent/openapi.yaml`. [Repository Skill](https://github.com/Vic020/CoFlow/blob/main/skills/coflow-report/SKILL.md) · [HTTP API](https://github.com/Vic020/CoFlow/blob/main/docs/openapi.yaml). CLI and MCP remain planned.

## Deleted work

If a previously used source ID returns 409 because the report was deleted, stop and ask the user to review the web trash. Do not generate another source ID to bypass deletion. Agent tokens cannot delete, restore or inspect trash.
