# Agent 接入与协作

[English](Agent-Reporting) · [简体中文](Agent-Reporting-zh-CN)

全平台使用**唯一 CoFlow Skill 1.1.0**：`SKILL.md` 与 `references/installation.md`、`reporting.md`、`todos.md`，按需读取。升级整套四文件，保留私有凭证与项目关联。

1. 在真实实例创建个人 Agent 凭证，按需授予 `reports:read/write`、`todos:read/write`、`comments:write`；旧 Token 不自动扩权。
2. 将仅展示一次的安装提示词交给指定 Agent，核对服务模式、团队和成员，凭证不入 Git。规范下载从该实例的 `/agent/coflow/` 开始。真实凭证不能发送给公开演示。
3. 日常请求明确「使用 coflow」及交付目标或已有任务。[工具指南](https://github.com/Vic020/CoFlow/blob/main/docs/COLLABORATION_GUIDE.md#3-按-ai-coding-工具接入)覆盖 Codex、Claude Code、Cursor、Gemini CLI；本机安装不自动同步至远程或云端 Agent。

## Skill 1.1 协作闭环

明确委托持续协作后，读取相关任务与反馈、推进授权工作、主动告诉人协作／验收需求，在实质进展或阻塞时同步。没有变化不编造简报。单次上报保持单次范围；定时检查和外部 Agent 调度需有独立授权与工具能力。

上报具体进行中、已确认未来工作或已结束工作时，复用或补齐对应任务再关联简报。使用真实阶段：进行中、待办、已验收完成；已交付未验收进入待确认。任务标识持续工作，独立进展各有简报 source_id，不因每次会话或上报重复建任务。

创建任务与提交简报是独立调用。部分成功保留返回 ID，说明已同步和未同步部分，重试不重复创建。明确仅上报或缺少 Todo 权限时保留仅简报退路。并发修改重新读取修订；管理员 Agent 也不能管理共享列。

分配、评论和上报不自动启动其他 Agent 或授权执行；只有获得 API 成功证据才声称同步完成。目前提供 HTTP API，正式 CoFlow CLI／MCP、Calendar 操作尚未提供。

[规范 Skill](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/SKILL.md) · [Agent 接入协议](https://github.com/Vic020/CoFlow/blob/main/docs/AGENT_REPORTING.md) · [OpenAPI](https://github.com/Vic020/CoFlow/blob/main/docs/openapi.yaml)。
