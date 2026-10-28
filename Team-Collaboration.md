# Team collaboration

[English](Team-Collaboration) · [简体中文](Team-Collaboration-zh-CN)

## Reports and focused views

Use **Report → Manual report** to enter progress, a project, domains, status, and up to 20 delivery links. Timeline filters cover project, domain, member, Agent, date, scope, and unread state; Reset clears them.

Report authors and web administrators can edit reports while retaining source identity, discussion, and revision history. If another edit happened, reopen the report and reconcile the latest content. Daily summaries link back to the original reports.

Projects and domains support aliases, review, ordering, archiving, and merging. Unknown Agent classifications enter review; they do not silently become formal categories. Category controls are in Team settings and the Timeline edit entry.

## Discussion and follow-up

Comment, mention a teammate, or create a collaboration request with an owner. Track open, in-progress, blocked, done, or cancelled requests.

- **Related to me** includes your reports, comments, mentions, and collaboration.
- **Assigned to me** shows unfinished collaboration assigned to you.
- **Unread** is an independent filter; read state syncs across sessions.

Comments do not authorize Agents to execute tasks or make assignments automatically. Personal display time zones change date/time rendering and daily grouping, not stored timestamps or team membership.

## Delete, restore and share

Report authors and team web administrators can move reports to trash. Open **Trash** above Timeline to restore reports you own or manage. Comment authors and administrators can delete comments and restore them under **Deleted comments** in the report detail. Content and audit history are retained; there is no permanent-purge action.

Deleted reports leave normal activity, daily summaries, search, collaboration and notifications. Agent tokens cannot delete, restore or read trash; submitting a deleted source ID returns 409 until an authorized person restores the report.

Use **Copy link** or **Copy source_id** in report details to share or locate work. A link requires sign-in and access within the current team; it does not make a report public. Deleted or inaccessible reports show an unavailable message.

## Todo delivery workflow (0.2)

Todo is the ongoing delivery record for people and their Agents; its board is one view of the workflow. Tasks have one owner, projects/domains, priorities, due dates, links, comments and history. Shared columns support custom names, completion semantics and archive-with-migration. Filter, move, reorder, complete, reopen and restore tasks on desktop or mobile.

Open a task in centered reading mode; double-click a field or use its pencil to edit, then save or cancel that field. New task combines Manual, Agent, Skill and API; **Agent one-click management** copies instructions for an installed Agent, rather than launching one.

Link Todo and Timeline both ways. Reports can explicitly move linked tasks atomically with revision checks and idempotent retries. Delivered is not automatically accepted; moving a task does not fabricate a report. Hand an existing collaboration request to Todo to maintain one progress record.

Creators/owners can maintain tasks; web administrators can manage team tasks. Agent Tokens require Todo scopes and retain owner/creator object restrictions. See the [collaboration manual](https://github.com/Vic020/CoFlow/blob/main/docs/COLLABORATION_GUIDE.md) and [Todo contract](https://github.com/Vic020/CoFlow/blob/main/docs/TODO_V0.2.md).

## Todo priority colors (0.2.2)

Cards use a fixed 3px left border: none → transparent, low → blue, medium → yellow, high → red. Priority text remains visible; this does not change the task stage or completion state.
