# Agent 接入与协作

[English](Agent-Reporting) · [简体中文](Agent-Reporting-zh-CN)

全平台使用**唯一 CoFlow Skill 1.4.0**，版本与应用 0.4.3（最新稳定版，2026-11-08）独立：`SKILL.md` 与 `references/installation.md`、`reporting.md`、`todos.md`、`calendar.md`，共 5 个文件。按需读取；升级时整套五文件一起更新，保留私有凭证、项目关联与映射。

1. 在真实实例创建个人 Agent 凭证，按需授予 `reports:read/write`、`todos:read/write`、`comments:write`、`calendar:read/write`。旧 Token 不自动扩权；Calendar 权限要求实例实际部署对应接口。
2. 将仅展示一次的安装提示词交给指定 Agent：先核对服务模式、团队和成员，再安装 Skill、私下保存凭证并记录项目关联。凭证不入 Git，规范下载从该实例的 `/agent/coflow/` 开始，真实凭证不能发送给公开演示。
3. 日常请求明确「使用 coflow」并给出交付目标或已有任务。[工具指南](https://github.com/Vic020/CoFlow/blob/main/docs/COLLABORATION_GUIDE.md#3-按-ai-coding-工具接入)覆盖 Codex、Claude Code、Cursor、Gemini CLI；本机安装不会自动出现在远程或云端 Agent。

## Skill 1.4 协作闭环

明确委托持续协作后，读取相关任务、简报与反馈，推进授权工作，主动告知需要谁验收或协助，并在实质进展或阻塞时同步。单次上报保持单次范围，无变化不编造简报。定时检查、后台常驻和外部 Agent 调度需独立授权与工具能力。

上报进行中、已确认未来或已结束的工作时，复用或补齐对应任务再关联简报，并使用团队真实阶段：进行中、待办、已验收完成；已交付未验收进入待确认。任务标识稳定，独立进展各有简报 source_id，任务与简报标识互相独立。重试和补正沿用原简报；跨上报日期的新进展即使同一会话也新建简报。

创建任务与提交简报是独立调用。部分成功时保留返回 ID，说明已同步部分，重试不重复创建。明确仅上报或缺少 Todo 权限时保留仅简报退路。并发修改需重新读取修订；管理员 Agent 也不能管理共享列或网页回收站。分配、评论和上报不自动启动其他 Agent 或授权执行，只有拿到 API 证据才声称同步完成。当前支持 HTTP API 与该 Skill，不提供 CLI／MCP。

## 能力发现与增量反馈（0.4.1）

`/meta.agent_capabilities` 声明 `context-v1` 或 `changes-v1` 时，按增量接续恢复：用 `GET /api/v1/agent/context` 读取已验证项目或任务的上下文，先按已保存游标读取 `GET /api/v1/agent/changes`，再重读有变化的原对象。旧服务沿用原有流程。游标不是长期知识，新会话不等于新任务，事件不授权执行。

## 任务验收（0.4.1）

`/meta.agent_capabilities` 声明 `todo-review-v1` 时，任务可带可选验收标准和一名指定验收人。维护者提交带交付证据的验收申请（待处理时可撤回），只有该验收人可通过或退回，任务保留提交、结论与证据历史。完成以该验收为界：测试通过或简报已保存都不等于验收，直接移动也不能绕过已配置的验收。

[规范 Skill](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/SKILL.md) · [Agent 接入协议](https://github.com/Vic020/CoFlow/blob/main/docs/AGENT_REPORTING.md) · [OpenAPI](https://github.com/Vic020/CoFlow/blob/main/docs/openapi.yaml)。
