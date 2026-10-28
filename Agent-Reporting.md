# Agent reporting and collaboration

[English](Agent-Reporting) · [简体中文](Agent-Reporting-zh-CN)

Use **one CoFlow Skill 1.1.0**, comprising `SKILL.md` and `references/installation.md`, `reporting.md`, `todos.md`. Read only the reference needed. Update all four files together; preserve credentials and project bindings.

1. Create a personal Agent credential in your real instance. Select required scopes: `reports:read/write`, `todos:read/write` and `comments:write` as needed. Existing tokens never gain new scopes automatically.
2. Copy the one-time installation prompt to the intended Agent, verify service mode, exact team and member, and keep credentials outside Git. Download paths start at `/agent/coflow/` on that instance. Never send a real credential to the public demo.
3. For routine work, say “use coflow” and give the delivery goal or existing task. Codex, Claude Code, Cursor and Gemini CLI setup is covered in the [tool guide](https://github.com/Vic020/CoFlow/blob/main/docs/COLLABORATION_GUIDE.md#3-按-ai-coding-工具接入). Local installations do not automatically appear on remote or cloud Agents.

## Skill 1.1 collaboration loop

Under an explicitly delegated ongoing assignment, read relevant tasks and feedback, advance authorized work, explain collaboration/review needs to people, and sync meaningful progress or blockers. No change means no fabricated report. One-off reporting remains one-off; schedules and external Agent dispatch need their own authorization and capabilities.

When reporting concrete ongoing, confirmed future or finished work, reuse or create the corresponding tasks and link the report. Use actual team stages: doing, backlog, accepted completion, or review when delivered but not accepted. A task has a stable work ID; each independent progress report has its own report source_id. Do not create duplicate tasks per session or report.

Task creation and report submission are separate calls. On partial success, retain returned IDs, explain what synced, and retry without duplication. Explicit report-only instructions and missing Todo scopes retain a report-only fallback. Concurrent changes require fresh revisions; Agent admin tokens still cannot manage shared columns.

Assignment, comments and reports do not start another Agent or grant execution authority. Only claim successful synchronization after actual API evidence. HTTP API is available; formal CoFlow CLI/MCP and Calendar operations are not yet provided.

[Canonical Skill](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/SKILL.md) · [Agent contract](https://github.com/Vic020/CoFlow/blob/main/docs/AGENT_REPORTING.md) · [OpenAPI](https://github.com/Vic020/CoFlow/blob/main/docs/openapi.yaml).
