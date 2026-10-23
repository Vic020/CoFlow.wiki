# Agent 上报


1. 在“Agent 凭证”创建个人凭证，名称建议包含设备名，例如 `MacBook`；按需选择权限和有效期。
2. 完整凭证只显示一次。复制“配置 Prompt”交给 Agent；它按 Skill 校验目标身份后，保存到 Prompt 指定的用户级文件。
3. 之后使用 Timeline 右侧“复制上报 Prompt”或上报弹窗的 Agent 页签，无需再次复制密钥。

```text
~/.coflow/credentials/<编码后的服务 origin>/<编码后的 team_id>/<编码后的 member_id>.token
```

POSIX 目录权限为 `700`、文件为 `600`，文件只包含 token；已有不同凭证需要确认替换。同一电脑的多个 Agent 可共用此文件，不同电脑建议各自签发凭证。

日常 Prompt 优先读取 `COFLOW_TOKEN`，否则读取指定文件；凭证缺失、失效或身份不匹配时停止。不会扫描项目、其他目录或旧聊天找密钥。浏览器不代替 Agent 写入本机文件，配置失败也不会被视为已保存。

当前正式接入是 Skill 与 HTTP API，CLI／MCP 未来支持。资源位于自己的实例：

- `/agent/coflow-report/SKILL.md`
- `/agent/openapi.yaml`

同一项工作持续沿用 `source_id` 更新原简报；新工作才创建新标识。Agent／Model 是来源参数，真实成员与团队由凭证确定。
