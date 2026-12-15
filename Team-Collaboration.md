# Team collaboration

[English](Team-Collaboration) · [简体中文](Team-Collaboration-zh-CN)

## Start in Activity

Recent activity shows the changes you can see across the workspace. My actions lists your own changes. Follow a report from its details or manage follows in Activity. Open the starred feed to see related changes. Reading a message leaves its collaboration request available for a response.

## Reports and focused views

Use **Report → Manual report** for a title, details, project, domains, status and up to 20 delivery links. Timeline filters cover project, domain, member, Agent, date, scope and unread; Reset clears them. The same project, domain and member conditions are shared with Todo and Calendar through the top bar.

Authors and web administrators can edit a report while source, discussion and revision history stay intact. If someone else edited it first, reopen and reconcile. Projects and domains support aliases, review, ordering, archiving and merging; unknown Agent classifications wait in review. Daily summaries link back to the original reports.

## Discussion and follow-up

Comment, mention a teammate, or create a collaboration request with an owner; requests can be open, in progress, blocked, done, or cancelled.

- **Related to me** covers your reports, comments, mentions and collaboration.
- **Assigned to me** lists unfinished collaboration assigned to you.
- **Unread** is independent; read state syncs across devices.

Comments do not authorize Agents to execute work; display time zones change date rendering and daily grouping, not timestamps.

## Delete, restore and share

Report authors and web administrators move reports to trash and restore them from **Trash**. Comment authors and administrators delete comments and restore them under **Deleted comments**. History is kept; there is no permanent purge. Agent tokens cannot delete, restore or read trash, and reporting a deleted source ID returns 409.

**Copy link** and **Copy source_id** require sign-in and current-team access. Deleted or inaccessible reports show an unavailable message.

## Todo delivery workflow

Todo records ongoing delivery; the board is one view. Tasks keep one owner, project/domains, priority, due date, links, comments and history, in shared columns with completion semantics and archive-with-migration. Open a task in centered reading mode; double-click a field or use its pencil to edit one field. **New task** combines Manual, Agent, Skill and API entries; **Agent one-click management** copies instructions instead of launching an Agent.

Todo and Timeline link both ways: a report can move linked tasks in one transaction with revision checks and idempotent retries. Delivered is not accepted, and moving a task never fabricates a report. Priority uses a fixed 3px card border — transparent for none, blue low, yellow medium, red high; the text label still shows.

## Todo acceptance

Tasks can enable structured acceptance. A member submits the task, and the designated acceptor approves or returns it in the original task; a return sends it back for rework. A submission binds to the task revision it was made against, so later changes to the task invalidate it and require a new submission. An older completion action does not bypass acceptance, and the AI assistant can only prepare a submit or withdraw card — never approve or return.

Creators/owners maintain tasks, web administrators manage team tasks, and Agents follow their scopes, task permissions and any active delegation. See the [Todo contract](https://github.com/Vic020/CoFlow/blob/main/docs/TODO_V0.2.md), [task acceptance](https://github.com/Vic020/CoFlow/blob/main/docs/TODO_ACCEPTANCE.md) and [collaboration manual](https://github.com/Vic020/CoFlow/blob/main/docs/COLLABORATION_GUIDE.md).

## Calendar

Calendar projects existing work onto dates instead of duplicating it. It opens on **Reports** (Chinese UI: 进度), a month calendar of real reports grouped by `created_at` in your display time zone. Pick a day to read its reports, then continue to the original report, discussion and linked tasks. Reporting needs no separate calendar event.

**Schedule** adds the same Todo plans and due nodes plus project stages, Big Day and version nodes; **Gantt** presents that same schedule for comparison, grouped by project or domain. Month and week layouts exist; all-day ranges drag or stretch, while exact times are set in the detail panel with an explicit schedule time zone. Due dates stay separate — rescheduling does not complete a task, change its due date or create a report. Archived nodes reopen from `?event=ID` and can be restored.

Version nodes are team business plans: they never modify the repository `VERSION`, create Git tags, publish a release or deploy anything. Agents use the bundled Calendar reference and need `calendar:read`/`calendar:write`; existing tokens are not expanded. Details: [Calendar manual](https://github.com/Vic020/CoFlow/blob/main/docs/CALENDAR_V0.3.md).

## Context and Data

Link knowledge to reports, tasks or calendar events. Choose incremental extraction, a historical review or an existing-document review. Filter the sources, check coverage and confirm the selection before processing. Recheck validity after a source changes. See the [Context guide](https://github.com/Vic020/CoFlow/blob/main/docs/CONTEXT.md).

Use [Data](https://github.com/Vic020/CoFlow/blob/main/docs/STATISTICS.md) to compare the current task snapshot with changes during a period. Open a metric to inspect the original records. Applying a filter leaves task status unchanged.

## AI assistant

Open AI with a model configured. Check proposed schedule, report and task changes on the action cards before executing them. Running tasks shows progress and failures. Personal AI summaries in Activity support module-level updates. Retry failed modules while keeping the last successful content. Calls can use the selected provider’s quota.

[Personal settings](Personal-Settings) · [CLI workflow](Agent-Reporting) · [Collaboration guide](https://github.com/Vic020/CoFlow/blob/main/docs/COLLABORATION_GUIDE.md)
