# GBot-PluginMarketplace（rust 分支）

本分支仅供 **Rust 版 BotDock** 使用：`marketplace.json` 与 `packages/` 只收录用 Rust 插件契约编译的原生动态库插件（`cdylib`，导出 `gbot_plugin_entry`）。

- 插件契约（Rust）：https://github.com/a1515333102/GBot.PluginAbstractions/tree/rust
- 开发文档：https://github.com/a1515333102/GBot.PluginAbstractions/blob/rust/rust/%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3.md
- 上架流程：见 [CONTRIBUTING.md](CONTRIBUTING.md)

## 重要限制

- **不要放 C# 插件 DLL**：C# 插件与 Rust 宿主 ABI 不兼容，无法加载。
- 插件 zip 根目录平铺，只包含入口 DLL（及私有依赖 DLL）、可选 `plugin.json`；禁止打包宿主/契约相关文件。

## 已上架插件

| id | 名称 | 版本 | 入口 DLL | 说明 |
|----|------|------|----------|------|
| `backend` | Backend | 1.0.15 | `gbot_plugin_backend.dll` | 代发（HTTP 代发协议、群绑定、入退群提示、设置面板；被动回复窗口默认 60 分钟） |
| `gh_release_watch` | GitHub 版本监控 | 1.3.3 | `gbot_plugin_gh_release_watch.dll` | 监控 GitHub Releases 新版本推多群；「获取版本」列表与点击产品名发送更新日志 |
| `join_verify` | 入群核验 | 1.0.0 | `gbot_plugin_join_verify.dll` | 入群申请按答案核验飞鸟快验账号/卡号，不存在自动拒绝、存在可选自动同意，定时轮询兜底 |
| `guli_group_admin` | 故里群管 | 2.6.125 | `gbot_plugin_guli_group_admin.dll` | 群管理：关键词撤回/禁言/问答/入群审批/成员流水/邀请统计/定时消息/娱乐点歌/发言统计/官方号管理/发卡与卡密/DNF 私服(DOF) 等 |

## 客户端默认清单

`https://raw.githubusercontent.com/a1515333102/GBot-PluginMarketplace/rust/marketplace.json`

Rust 版 BotDock 默认读取本分支；`config/app.json` 的 `marketplace.catalogUrl` 可覆盖。

---

## rust 分支说明

本分支与 `master`（C# 版市场）内容隔离：C# 版继续使用 `master` 分支清单与 C# 插件包。
