# Agent 上报

[English](Agent-Reporting) · [简体中文](Agent-Reporting-zh-CN)

## 安装一次

1. 在「Agent 凭证」为设备创建个人凭证，选择权限和有效期。
2. 把仅展示一次的「安装提示词」交给当前项目的 Agent。
3. Agent 校验服务、团队与成员，安装 Skill、保存本机凭证并记录项目关联；安装本身不发布简报。

凭证保存在用户目录：

```text
~/.coflow/credentials/<encoded-origin>/<encoded-team-id>/<encoded-member-id>.token
```

目录权限 `0700`、文件 `0600`，不写入项目或 Git。已有不同凭证时先确认再替换。新电脑需要重新配置，每个 Agent 需要能发现已安装 Skill；不支持的环境仍使用完整上报指令。

## 以后上报

在同一项目里说 **「上报 CoFlow」** 即可。Timeline 和「上报 → Agent」也提供简短指令，指向 Skill、本机凭证路径和目标身份，不携带密钥。

同一项工作复用 `source_id`，新工作才创建新标识；汇报实质结果、交付链接、阻塞与下一步。团队和上报人由凭证确定。

## 可选每日检查

安装后可建议创建每日检查任务，先确认同意、时间和时区，并复用相同任务。定时提示词只保存本机凭证路径，不放入密钥。有实质变化才上报，无变化静默跳过。定时能力由 Agent 的调度器提供，CoFlow 不会默认创建后台任务。

失败时 Skill 会明确下一步该做什么，见[[故障处理|FAQ-zh-CN]]。

实例提供 `/agent/coflow-report/SKILL.md` 和 `/agent/openapi.yaml`。[仓库 Skill](https://github.com/Vic020/CoFlow/blob/main/skills/coflow-report/SKILL.md) · [API 协议](https://github.com/Vic020/CoFlow/blob/main/docs/openapi.yaml)。CLI／MCP 未来支持。

## 已删除的工作

沿用原 source_id 上报返回「已删除」409 时停止，让用户在网页回收站核对；不要换标识绕过删除。Agent 凭证不能删除、恢复或读取回收站。
