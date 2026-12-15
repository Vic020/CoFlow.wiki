# 快速开始

[English](Quick-Start) · [简体中文](Quick-Start-zh-CN)

## 体验演示

打开[离线演示](https://vic020.github.io/CoFlow/)，从 [Todo](https://vic020.github.io/CoFlow/todo/) 选一条任务，到 [Calendar](https://vic020.github.io/CoFlow/calendar/) 查看排期。Pages 只提供合成数据，不提供团队 API、账号登录或真实模型调用。

## 加入团队

通过管理员发来的邀请加入，确认工作空间和项目后再创建任务。自建实例请按[部署指南](https://github.com/Vic020/CoFlow/blob/main/docs/DEPLOYMENT.md)配置 PostgreSQL 并初始化首位管理员。本地开发参考[开发指南](https://github.com/Vic020/CoFlow/blob/main/docs/DEVELOPMENT.md)。

## 连接 CLI

[发布页](https://github.com/Vic020/CoFlow/releases/tag/v0.8.0)提供 Linux x64 和 Apple Silicon macOS 归档以及 SHA-256 校验文件。执行前可先[查看安装脚本](https://github.com/Vic020/CoFlow/blob/main/scripts/install-cli.sh)。

```sh
curl --disable -fsSL --proto '=https' --proto-redir '=https' https://raw.githubusercontent.com/Vic020/CoFlow/main/scripts/install-cli.sh | bash
```

脚本校验归档并安装到 `~/.coflow/bin`，为 Bash、Zsh 或 Fish 配置 PATH。打开新终端，将示例地址和团队 ID 换为自己实例的信息。

```sh
coflow --version
export COFLOW_URL=https://coflow.example.com
coflow auth login --space TEAM_ID
coflow whoami --space TEAM_ID --json
```

打开终端给出的配对页面。先核对账号、空间和权限，再确认授权。回到终端核对返回的身份后继续。[Agent 协作](Agent-Reporting-zh-CN) · [其他安装方式](https://github.com/Vic020/CoFlow/blob/main/docs/CLI_RELEASE.md) · [常见问题](FAQ-zh-CN)
