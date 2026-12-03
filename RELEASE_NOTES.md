# v0.7.2

非官方实验性 TeleAgent → DSH 集成，双平台（macOS / Windows）。

- 修复 TUI-only profile（如 dsh-tui）仍无法激活插件的问题：v0.7.1 只移除了 `connection`，但 `webServer` 仍是硬性 inject；dsh-tui 不组合宿主 webserver，插件因此一直停在 PENDING，`teleagent-direct` 适配器从未注册、模型不出现在选择器中。
- `webServer` 改为可选依赖：设置面板 RPC 路由通过 `ctx.inject(['webServer'], …)` 挂载（与 `tools` 注册相同模式）。Web / Desktop 行为不变（有 webServer 时照常挂载）。
- 新增 `.gitattributes`（`* text=auto eol=lf`），发布 tgz 不再受 Windows CRLF 签出影响。
- 开发环境自动化测试 65 项：Windows 63/65（`platform.test.mjs` 两项 POSIX 路径断言在 0.7.1 上同样失败，与本次改动无关）；macOS 未在本次改动后复测。
- dsh-tui 用户注意：`list_subagent_models` 要列出 teleagent 模型，还需在 profile 的 `cordis.patch.yml` 中配置 `dsh-tui-subagent-model-selection-settings` 白名单（无白名单时只返回父 Agent 当前模型），并对新 Session 生效。

## Windows 安装

下载本 Release 附件 `local-dsh-teleagent-auth-0.7.2.tgz`。在 Windows 的 DSH 中提供文件完整路径，请 DSH 使用插件管理器安装；按提示重启后，在 设置 → TeleAgent 连接 中显式导入本机已登录的 TeleAgent 账号。

要求：DSH `^0.2.2-rc.5`，TeleAgent 3.1.1 或更新版本。没有附带任何账号授权记录；初次连接必须使用自己的账号。原生图片输入、结构化输出及自动续期不支持。

SHA256 (`local-dsh-teleagent-auth-0.7.2.tgz`):
`3bfa4d26416193b8866a526af00e0d54fe59798466ea92350851b7ed9af261e3`
