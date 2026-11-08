# Team collaboration

[English](Team-Collaboration) · [简体中文](Team-Collaboration-zh-CN)

0.4.3 (latest stable release, 2026-11-08) · Skill 1.4.0 · Node.js 24, Go 1.25.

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

## Todo delivery workflow (0.2)

Todo records ongoing delivery; the board is one view. Tasks keep one owner, project/domains, priority, due date, links, comments and history, in shared columns with completion semantics and archive-with-migration. Open a task in centered reading mode; double-click a field or use its pencil to edit one field. **New task** combines Manual, Agent, Skill and API entries; **Agent one-click management** copies instructions instead of launching an Agent.

Todo and Timeline link both ways: a report can move linked tasks in one transaction with revision checks and idempotent retries. Delivered is not accepted, and moving a task never fabricates a report. Priority uses a fixed 3px card border — transparent for none, blue low, yellow medium, red high; the text label still shows.

## Todo acceptance (0.4.1)

Tasks can enable structured acceptance. A member submits the task, and the designated acceptor approves or returns it in the original task; a return sends it back for rework. A submission binds to the task revision it was made against, so later changes to the task invalidate it and require a new submission. An older completion action does not bypass acceptance, and the AI assistant can only prepare a submit or withdraw card — never approve or return.

Creators/owners maintain tasks, web administrators manage team tasks, and Agent Tokens keep the creator/owner restriction. See the [Todo contract](https://github.com/Vic020/CoFlow/blob/main/docs/TODO_V0.2.md), [task acceptance](https://github.com/Vic020/CoFlow/blob/main/docs/TODO_ACCEPTANCE.md) and [collaboration manual](https://github.com/Vic020/CoFlow/blob/main/docs/COLLABORATION_GUIDE.md).

## Calendar (0.3)

Calendar projects existing work onto dates instead of duplicating it. It opens on **Reports** (Chinese UI: 进度), a month calendar of real reports grouped by `created_at` in your display time zone. Pick a day to read its reports, then continue to the original report, discussion and linked tasks. Reporting needs no separate calendar event.

**Schedule** adds the same Todo plans and due nodes plus project stages, Big Day and version nodes; **Gantt** presents that same schedule for comparison, grouped by project or domain. Month and week layouts exist; all-day ranges drag or stretch, while exact times are set in the detail panel with an explicit schedule time zone. Due dates stay separate — rescheduling does not complete a task, change its due date or create a report. Archived nodes reopen from `?event=ID` and can be restored.

Version nodes are team business plans: they never modify the repository `VERSION`, create Git tags, publish a release or deploy anything. Agents use the bundled Calendar reference and need `calendar:read`/`calendar:write`; existing tokens are not expanded. Details: [Calendar manual](https://github.com/Vic020/CoFlow/blob/main/docs/CALENDAR_V0.3.md).

## AI assistant (0.4.0)

The **AI assistant** button on the right edge opens a panel; the panel top expands it into a standalone page. Three starting points — review project progress, schedule task times, tidy a delivery report — fill the prompt instead of running as background jobs. The assistant reads only current-team objects and returns links back to them.

Every write arrives as a confirmation card: scheduling shows old and new times, a report draft stays editable, and canceling writes nothing. Batch scheduling runs at most eight cards one by one; one failure does not hide the others and the batch is not atomic. It reuses each module's permissions through your web session; Agent Tokens gain nothing, and it cannot delete, manage members or dispatch other Agents. Since 0.4.3, model and web-service configuration is opened from the account menu's Personal AI settings; workspace settings keep shared configuration, and web access stays opt-in per turn. See the [AI assistant manual](https://github.com/Vic020/CoFlow/blob/main/docs/ASSISTANT_V0.4.md).
