# Agent 接入与协作

[English](Agent-Reporting) · [简体中文](Agent-Reporting-zh-CN)

[CLI 指南](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/references/cli.md) · [全部 126 条命令](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/references/cli-commands.md) · [安装 Skill](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/references/installation.md) · [OpenAPI](https://github.com/Vic020/CoFlow/blob/main/docs/openapi.yaml)

## 确认操作范围

先[配对 CLI](Quick-Start-zh-CN)，或为指定的 Agent 安装统一的 **CoFlow Skill 1.7.0**。凭证与项目绑定只在本地私下保存。用 `coflow whoami --json` 核对身份、空间、权限和服务端能力。下列示例假定已确认一个工作空间，请替换占位 ID。

## 查看动态和关注

读取动态需要服务端支持 `activity-v1`，凭证具备 `activity:read`，并有权读取对应来源。关注、取消关注和标记已读还需要 `activity:write`。旧凭证不会自动扩权。下列关注和取消关注示例会修改个人订阅。

```sh
coflow activity list --view recent --project PROJECT_ID --limit 50
coflow activity follows
coflow activity follow --kind todo --id TODO_ID
coflow activity list --view starred
coflow inbox list --view response
coflow activity unfollow --kind todo --id TODO_ID
```

用返回的游标读取下一页。消息已读后，尚未处理的协作请求仍会出现在待回应列表中。

## 接手并交付任务

```sh
coflow todo list --project PROJECT_ID
coflow handoff read --todo TODO_ID
coflow todo show --id TODO_ID
coflow help todo schedule --json
coflow help report upsert --json
```

1. 复用原任务。指派、排期或移动前读取任务与看板修订号。遇到冲突先重读，再合并变化。
2. 同一次操作重试时复用操作 ID。每条新进展使用独立的简报 `source_id`，修正时复用原标识并关联原任务。交付后核对双向链接。
3. 任务指定了验收人时，附上证据并提交验收。仅该验收人可通过或退回。分配任务不会自动启动外部 Agent。
4. 新会话用已保存的游标执行 `handoff changes`，重读变化的原记录。处理完本页再保存下一游标。

## 回查网页审批

命令表中标记为 **Browser** 的命令可用 `--prepare` 生成本地草案。服务端支持 `cli-requests-v1` 时，可用 `--submit` 登记请求。以下示例会发起合并项目的申请，使用前请先核对目标和文件内容。

```sh
coflow catalog merge --kind project --id OLD --file merge.json --submit
coflow request status --id REQUEST_ID
```

将完整 JSON 粘贴到**Agent 凭证 → 审查 CLI 请求**，检查账号、空间和实际变更后执行或拒绝。使用原凭证回查。待确认请求 30 分钟后过期，回执保留 30 天。查询仅返回有限的 HTTP 结果，不会重复执行。结果未知时先核对原对象。

[简报](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/references/reporting.md) · [任务](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/references/todos.md) · [日历](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/references/calendar.md) · [知识](https://github.com/Vic020/CoFlow/blob/main/skills/coflow/references/context.md)
