# 快速开始

[English](Quick-Start) · [简体中文](Quick-Start-zh-CN)

当前版本 0.4.3 · Skill 1.4.0。

## 先体验

直接打开[公开演示](https://vic020.github.io/CoFlow/)，无需登录，仅使用合成数据；本机演示需要 Node.js 24、Go 1.25：

```sh
npm ci
npm run dev:demo
```

另开终端运行 `npm run dev`，访问 `http://127.0.0.1:3000/`。公开演示刷新后重置；本地演示只保存在本机，不访问真实 API。

## 使用真实团队

按[部署指南](https://github.com/Vic020/CoFlow/blob/main/docs/DEPLOYMENT.md)或[开发指南](https://github.com/Vic020/CoFlow/blob/main/docs/DEVELOPMENT.md)启动 PostgreSQL 团队模式。

1. 实例维护者配置 `COFLOW_BOOTSTRAP_TOKEN`，私下提供一次性初始化链接：`https://coflow.example.com/?token=<setup-token>`。
2. 填写团队名、团队昵称、邮箱及至少 8 位密码。缺少或错误的初始化 token 无法创建首个管理员。
3. 左上角团队菜单可切换或新建团队，不同团队使用不同昵称。
4. 在「团队设置 → 邀请」输入成员邮箱，私下分享邀请链接。页面会提示邀请人和邮箱后缀。

邀请 7 天有效、只能使用一次，目前由用户手动发送。已有账号使用原密码加入；自动邀请邮件、找回密码暂未提供。

升级到 0.4.3 后，从侧栏「协作指南」打开静态 Docs 及随实例提供的 Skill 展示；Calendar 新增进度、排期与甘特视图，右侧贴边的「AI 助手」按钮打开助手面板。模型与联网服务在账号菜单的「个人 AI 设定」中配置，团队共用配置保留在空间设置。详见[完整指南](https://github.com/Vic020/CoFlow/blob/main/docs/COLLABORATION_GUIDE.md)。
