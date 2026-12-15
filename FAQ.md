# Troubleshooting

[English](FAQ) · [简体中文](FAQ-zh-CN)

Current release 0.8.0, Skill 1.7.0. Match the version shown in your account menu before comparing behaviour.

| Symptom | Next step |
| --- | --- |
| A credential is listed, but the Agent has no local setup | Run the installation prompt on this device and project. A web credential record cannot verify local installation. |
| Skill or project binding missing | Install Skill 1.7.0 for each Agent that needs it, then retry from Report → Agent with the full command. |
| 401 | Check expiry, revocation, and membership; install a valid credential for the intended team. |
| 403 or wrong team/member | Check the account/team and required scopes; a read-only token cannot report. Do not switch identities to bypass access. |
| Cannot reach localhost | Use the correct machine-local address, or a reachable HTTPS instance URL for a remote Agent. |
| Cross-site writes rejected | Use the configured frontend origin; have the operator check `COFLOW_WEB_ORIGIN` and proxy routing. |
| Timeout after sending | The result may be uncertain. Check Timeline or the existing source ID before retrying; keep the same `source_id`. |
| Deleted source ID returns 409 | Review web Trash and let an authorized person decide whether to restore; do not create a replacement source ID. |
| Shared report unavailable | Check sign-in and current team; deleted or inaccessible content is not shared publicly. |
| Duplicate reports | Reuse the same work-unit `source_id`, member, and team. |
| No change in a daily check | No report is expected; unchanged runs stay quiet. |
| Dates differ between users | Check Personal profile → Profile → Display time zone. |
| A day in Calendar has no reports | An empty day means no visible report under the current filters, not that no work happened; check author, project and status filters. |
| Task is complete but not accepted | Completion is not acceptance. Check whether the task requires structured acceptance and who the designated acceptor is. |
| AI assistant has no usable service | Configure and verify a model service before chatting; an unverified connection cannot be saved. |
| Web search has no usable config | Configure and verify web services under Personal AI settings (or workspace Settings for team), then enable web access for the turn; jobs and the offline demo stay offline. |
| Shell cannot find coflow | Open a new terminal or run `$HOME/.coflow/bin/coflow --version`. |
| Cannot read activity or follow an item | Check the workspace, underlying read access and `activity:read` with `coflow whoami --json`. Writes also need `activity:write`. |
| Cannot find a receipt | Check the original credential and request ID. Only `--submit` registers a request. `--prepare` creates a local draft. Pending requests expire after 30 minutes. Receipts are retained for 30 days. |
| Unknown approval outcome | Check the original record first. Polling is read-only. Submitting a new request can duplicate a change. |
| A read item still needs a reply | Respond to the original request. Reading updates only the notification. |

Deleting a local token file does not revoke the server credential. Revoke credentials for retired or lost devices in Agent credentials.

When reporting a bug, use synthetic examples and redact tokens, cookies, invitation links, account emails, and team data. [Issues](https://github.com/Vic020/CoFlow/issues/new/choose) · [Security policy](https://github.com/Vic020/CoFlow/blob/main/SECURITY.md)

## Loading and cache

0.8.0 renders structure-matched skeletons on first reads of the workspace, Timeline, Todo, Calendar, settings and assistant lists; background refresh keeps valid content visible under a fixed progress strip instead of inserting a loading row or masking existing data. Stale responses for a previous team, filter or date are discarded.

Lists use a 10-second browser-memory cache scoped by account, team and role, with in-flight deduplication and a 100-entry cap. Writes, identity/session changes, 401, refocus and cross-tab updates invalidate it; auth, credentials and item details stay fresh. Other users and Agents still appear through roughly 30-second polling, so the cache is not a live subscription.

No server business cache was added. Private APIs retain `no-store`; JS/CSS keep long-lived browser/CDN caching. Network latency remains a separate factor. A released version does not mean a given instance has been upgraded.

[Detailed troubleshooting](https://github.com/Vic020/CoFlow/blob/main/docs/TROUBLESHOOTING.md#页面加载与缓存).
