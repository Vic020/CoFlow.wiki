# Agent reporting and collaboration

[English](Agent-Reporting) · [简体中文](Agent-Reporting-zh-CN)

Use **one CoFlow Skill 1.4.0** — versioned separately from app 0.4.3 (latest stable, 2026-11-08): `SKILL.md` plus `references/installation.md`, `reporting.md`, `todos.md` and `calendar.md`. Read only the reference you need; update all five files together and keep existing credentials, bindings and mappings.

1. Create a personal Agent credential in your real instance. Select only the scopes you need: `reports:read/write`, `todos:read/write`, `comments:write`, `calendar:read/write`. Existing tokens never gain new scopes, and Calendar scopes need a build that actually exposes the Calendar endpoints.
2. Copy the one-time installation prompt to the intended Agent. It verifies the service mode, exact team and member, installs the Skill, saves the credential privately and records the project binding. Keep credentials outside Git; download paths start at `/agent/coflow/`. Never send a real credential to the public demo.
3. For routine work, say “use coflow” and give the delivery goal or existing task. Codex, Claude Code, Cursor and Gemini CLI setup is in the [tool guide](https://github.com/Vic020/CoFlow/blob/main/docs/COLLABORATION_GUIDE.md#3-按-ai-coding-工具接入). A local installation does not reach remote or cloud Agents by itself.

## Skill 1.4 collaboration loop

Under an explicitly delegated assignment, read the relevant tasks, reports and feedback, advance authorized work, tell people which review or help is needed, and sync meaningful progress or blockers. A one-off report stays one-off. No change means no fabricated report; schedules, background monitoring and external Agent dispatch need separate authorization and tools.

Report concrete ongoing, confirmed future or finished work with the matching task: reuse or create it and link the report. Use the team's real stages — doing, backlog, accepted completion, and review when delivered but not accepted. A task has a stable work ID; each independent progress report has its own report source_id, and task and report IDs stay independent. Corrections and retries reuse the original report; new progress on a later reporting day is a new report even in the same session.

Task creation and report submission are separate calls. On partial success, keep returned IDs, say what synced, and retry without duplicating. Explicit report-only instructions or missing Todo scopes keep a report-only fallback. Concurrent changes need fresh revisions; Agent admin tokens still cannot manage shared columns or the web trash. Assignment, comments and reports do not start another Agent or grant execution authority — claim synchronization only with API evidence. HTTP API and this Skill are supported; CLI and MCP are not provided.

## Capability discovery and incremental feedback (0.4.1)

When `/meta.agent_capabilities` advertises `context-v1` or `changes-v1`, resume through the incremental handoff: read `GET /api/v1/agent/context` for a verified project or task, and read `GET /api/v1/agent/changes` from a saved cursor before re-reading the changed originals. Older services keep the module workflow. A cursor is not durable knowledge, a new session is not a new task, and an event grants no execution authority.

## Task acceptance (0.4.1)

Where `/meta.agent_capabilities` advertises `todo-review-v1`, a task can carry optional acceptance criteria and one designated reviewer. The maintainer submits a review with delivery evidence (withdrawable while pending); only that reviewer approves or requests changes, and the task keeps its submission, decision and evidence history. Completion follows that acceptance — passing tests or a saved report are not acceptance, and direct moves cannot bypass a configured review.

[Canonical Skill](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/SKILL.md) · [Agent contract](https://github.com/Vic020/CoFlow/blob/main/docs/AGENT_REPORTING.md) · [OpenAPI](https://github.com/Vic020/CoFlow/blob/main/docs/openapi.yaml).
