# 如何上架 Rust 插件（向 rust 分支提 PR）

1. 用 Rust 插件契约开发原生插件（`cdylib`）
2. `cargo build --release`，把产物 DLL 打成扁平 zip，算 sha256
3. Fork 本仓库 → 基于 **`rust` 分支** 放入 `packages/` + 改 `marketplace.json` → 提 Pull Request（目标分支选 `rust`）
4. 维护者审核合并后，Rust 版用户刷新市场即可安装

---

## 1. 开发插件

契约仓库（`rust` 分支）：

https://github.com/a1515333102/GBot.PluginAbstractions/tree/rust

`Cargo.toml` 示例：

```toml
[package]
name = "my-weather-plugin"
version = "1.0.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
gbot-plugin-api = { git = "https://github.com/a1515333102/GBot.PluginAbstractions", branch = "rust" }
serde_json = "1"
```

实现 `gbot_plugin_entry` 与 `PluginEntry` 回调（详见开发文档 `rust/开发文档.md`）。
`PluginInfo.id` 用稳定英文（如 `my_weather`，不要用中文当 id）。
`abstractionsMajor` 填 **1**（与契约 `ABI_MAJOR` 一致）；`minAppVersion` 填最低宿主版本（当前 Rust 宿主 0.1.55）。

> **不要提交 C# 插件 DLL**：C# 与 Rust 宿主 ABI 不兼容。

## 2. 打 zip

```bash
cargo build --release
# 产物：target/release/my_weather_plugin.dll（Windows）
```

zip 结构（根目录平铺）：

```
my_weather-1.0.0.zip
  ├─ my_weather_plugin.dll   ← 入口（entryDll 填该文件名）
  ├─ SomePrivateDep.dll      ← 可选，私有依赖 DLL
  └─ plugin.json             ← 可选，建议带 {"id":"my_weather","name":"天气"}
```

**禁止打进 zip：**

- `BotDock.exe` / `botdock.exe`、`BotDock.dll`、`gbot.exe`、`gbot.dll`
- `GBot.Core.dll`、`GBot.PluginAbstractions.dll`、`Avalonia*.dll`、`GBot.Desktop*`
- 任何 C# 插件 DLL

可用脚本打包（把 `-DllDir` 指向 `target/release`）：

```powershell
.\tools\make-package.ps1 `
  -DllDir ".\target\release" `
  -Id "my_weather" `
  -Name "天气" `
  -Version "1.0.0" `
  -Author "你的名字" `
  -Description "查天气" `
  -EntryDll "my_weather_plugin.dll"
```

脚本会生成 `packages/<id>-<version>.zip` 并更新 `marketplace.json`（算 sha256）。

## 3. 清单字段

| 字段 | 说明 |
|------|------|
| `id` | 稳定 SKU，与 `PluginInfo.id` 一致 |
| `name` / `version` / `author` / `description` / `homepage` | 展示信息 |
| `minAppVersion` | 最低宿主版本（SemVer） |
| `abstractionsMajor` | 固定 `1`（宿主 `ABI_MAJOR`） |
| `downloadUrl` | `packages/<id>-<version>.zip`（相对清单目录）或 https 地址 |
| `sha256` | zip 的 SHA-256（小写 hex），强制校验 |
| `entryDll` | 入口动态库文件名（如 `my_weather_plugin.dll`） |

## 4. 提 Pull Request

1. Fork https://github.com/a1515333102/GBot-PluginMarketplace
2. 切到 `rust` 分支，提交：
   - `packages/你的插件-版本.zip`
   - 更新后的 `marketplace.json`
3. 打开 PR（base 选 `rust`），说明插件做什么、测试过的 Rust 版 BotDock 版本
4. 等维护者合并

合并后用户：**BotDock → 插件 → 市场 → 刷新清单 → 安装**（安装后默认关闭，需手动开开关）。

## 5. 审核会看什么

- 入口 DLL 导出 `gbot_plugin_entry`，`abi_version` 为 `1.13.x`（主+次版本与宿主一致）
- zip 能否解压、有入口 DLL、无宿主文件 / 无 C# DLL / 无 `..` 路径
- sha256 是否匹配
- `id` 是否稳定、是否与已有插件冲突
- `minAppVersion` / `abstractionsMajor` 是否合理
- 是否明显恶意 / 不可信

插件与宿主**同进程**，无沙箱——请只提交你信任、可维护的代码。
