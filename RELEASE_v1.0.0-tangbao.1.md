# Hermes Agent v1.0.0-tangbao.1

糖包定制版，基于 [Hermes Agent v1.0.0 — The Olympus Release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)，不新增、不重放家庭功能补丁。

- **准备日期：** 2026-12-10（UTC+08:00）
- **上游基线：** `v1.0.0` → `2e0157dd930767521e3f9ed1a7f61a7b59a0576d`
- **受保护的家庭基线：** `master-v1.0.0`，同一 SHA，基线文件差异为零
- **计划 annotated tag：** `v1.0.0-tangbao.1`（保留官方 SemVer 原文）

## 本次升级

- Hermes 官方结束 Beta；桌面端和 Web 界面重做，支持跨机器群聊和新的 MCP 管理界面。
- `v1.0.0` 汇总了 `v0.23.1` 至 `v0.23.6` 补丁周期：网关支持运行时接入频道，飞书等平台从核心迁移到插件。
- 线上 `v0.22.5-tangbao.1` 的跟踪文件与官方 `v0.22.5` 相比，只多 `RELEASE_v0.22.5-tangbao.1.md`。`keep=0`、`adapt=0`、功能差异为零；历史发布说明留在旧版本线。

## 验证

- 家庭基线 SHA 与上游 tag 解引用 SHA 完全一致；GitHub 报告 `protected: true`，适用规则包含必须通过 PR。
- 在 ARM64 开发工作区用上游锁文件和 Python 3.14.9 建立独立环境；已核对 15,119 个源码、配置和测试文件的 Git blob，没有不匹配。CLI `--version` 和 `--help` 均通过，版本为 `v1.0.0`。
- 目标测试：版本/配置迁移 20 项、飞书插件迁移/配置别名/Google 插件迁移判定 74 项、网关重载/飞书 cron 路由 30 项，均通过。广域多平台路由命令计时超限；最终使用飞书相关子集复验，本次未跑完整套件，也未用真实飞书账号联通。
- 变更范围：发布说明一份，不修改运行时代码或 `.github/workflows`。

## 发布与部署门槛

- 发布说明合并后，只能在有授权时，对经过核验的合并提交打 annotated tag，再创建 GitHub Release。合并、打 tag、发 Release 与部署是独立操作。
- 部署前用独立测试 profile 和非生产飞书机器人验证插件实际安装、网关启动、收发、配对、各 profile 的路由和 cron 回投；留存配置备份和回滚版本。不要用第二个网关连接生产飞书账号来冒烟。
- 通用 webhook 如仍签旧版 body-only header，必须先验证客户端支持新版 `X-Webhook-Signature-V2`。
- 官方 Google 插件支持试点 Ultra 登录，但 [官方插件政策](https://github.com/NousResearch/hermes-official-plugins/tree/436d7be866a2fafa046a1c14e97ac1474bb7f767/google) 明确禁止 fork 复用 Nous 的 OAuth Client ID。定制版不承诺 Ultra OAuth；没有获批客户端时使用 Gemini API Key 路线。
- 本 PR 不切生产 symlink、不重启网关、不修改生产 profile。

准备与验证：Brownie。
