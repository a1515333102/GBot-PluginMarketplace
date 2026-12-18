# GBot-PluginMarketplace（rust 分支）

本分支仅供 **Rust 版 BotDock** 使用：`marketplace.json` 与 `packages/` 只收录用 Rust 插件契约编译的原生动态库插件（`cdylib`，导出 `gbot_plugin_entry`）。

- 插件契约（Rust）：https://github.com/a1515333102/GBot.PluginAbstractions/tree/rust
- 开发文档：https://github.com/a1515333102/GBot.PluginAbstractions/blob/rust/rust/%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3.md
- 上架流程：见 [CONTRIBUTING.md](CONTRIBUTING.md)

## 重要限制

- **不要放 C# 插件 DLL**：C# 插件与 Rust 宿主 ABI 不兼容，无法加载。
- 插件 zip 根目录平铺，只包含入口 DLL（及私有依赖 DLL）、可选 `plugin.json`；禁止打包宿主/契约相关文件。
- 当前清单为空，待 Rust 原生插件发布后按 CONTRIBUTING 上架。

## 客户端默认清单

`https://raw.githubusercontent.com/a1515333102/GBot-PluginMarketplace/rust/marketplace.json`

Rust 版 BotDock 默认读取本分支；`config/app.json` 的 `marketplace.catalogUrl` 可覆盖。

---

## rust 分支说明

本分支与 `master`（C# 版市场）内容隔离：C# 版继续使用 `master` 分支清单与 C# 插件包。
