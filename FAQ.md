# Troubleshooting

[English](FAQ) · [简体中文](FAQ-zh-CN)

| Symptom | Next step |
| --- | --- |
| A credential is listed, but the Agent has no local setup | Run the installation prompt on this device and project. A web credential record cannot verify local installation. |
| Skill or project binding missing | Use the full command from Report → Agent, or install from Agent credentials. Install the Skill for each Agent that needs it. |
| 401 | Check expiry, revocation, and membership; install a valid credential for the intended team. |
| 403 or wrong team/member | Check the account/team and required permission. A read-only token cannot report. Do not switch identities to bypass access. |
| Cannot reach localhost | Use the correct machine-local address, or a reachable HTTPS instance URL for a remote Agent. |
| Cross-site writes rejected | Use the configured frontend origin; ask the operator to check `COFLOW_WEB_ORIGIN` and proxy routing. |
| Timeout after sending | The result may be uncertain. Check Timeline / the existing source ID before retrying; keep the same `source_id`. |
| Deleted source ID returns 409 | Review web Trash and let an authorized person decide whether to restore; do not create a replacement source ID. |
| Shared report unavailable | Check sign-in and current team; deleted or inaccessible content is not shared publicly. |
| Duplicate reports | Reuse the same work-unit `source_id`, member, and team. |
| No change in a daily check | No report is expected; unchanged runs stay quiet. |
| Dates differ between users | Check Personal profile → Profile → Display time zone. |

Changing a known password is supported; forgotten-password recovery, email verification, automatic invitation emails, and administrator transfer are not available.

Deleting a local token file does not revoke the server credential. Revoke credentials for retired/lost devices in Agent credentials.

When reporting a bug, use synthetic examples and redact tokens, cookies, invitation links, account emails, and team data. [Issues](https://github.com/Vic020/CoFlow/issues/new/choose) · [Security policy](https://github.com/Vic020/CoFlow/blob/main/SECURITY.md). The canonical Skill includes detailed recovery guidance for validation, TLS, rate limits, server failures, and local checkpoint failures.
