# Blender 创作辅助插件（dsh-blender-helper）

给 **DSH（DeepSeek Harness）** 用的 Blender 创作辅助插件：让 AI 助手**直接读你正开着的 Blender、并且改它**——
声明式生成/修改模型、出预览图、按你此刻的界面状态教你怎么操作、按需联网搜素材、MMD 工作流（PMX/VMD）、只读的模型拓扑分析。

## 下载

到 [**Releases**](https://github.com/GA17-LHY/dsh-blender-helper/releases) 下载最新正式版 **v0.2.7**（[Release 页面](https://github.com/GA17-LHY/dsh-blender-helper/releases/tag/v0.2.7) 附有详细升级与回滚说明）：

- 文件：`Blender-helper-plugin-v0.2.7-win.zip`
- 大小：3,803,146 字节
- SHA256：`D49B20CA4E7341A10AF1457545B662E062C99C093E2C8D34A9412D269B5C815D`
- 下载直链：https://github.com/GA17-LHY/dsh-blender-helper/releases/download/v0.2.7/Blender-helper-plugin-v0.2.7-win.zip

```powershell
Get-FileHash .\Blender-helper-plugin-v0.2.7-win.zip -Algorithm SHA256
```

> ⚠️ **不要使用 v0.1.0**（已撤回）：那版的三个安装脚本是 UTF-8 **无 BOM**，在中文 Windows 上会被
> Windows PowerShell 5.1 按 ANSI(GBK) 读，中文注释撑坏引号而**根本无法运行**；`安装到DSH.ps1`
> 还可能写坏你的 `cordis.patch.yml`。v0.1.3 起已修复。

## 本版更新（0.2.7）

- **安全双闸门，默认只读**：实时连接需要本机 `live-token` 鉴权；插件默认只能看不能改，必须由你在 Blender 侧栏点「开启」才允许写场景，点「收回」立即恢复只读。
- **多开不串台、改场景更稳**：同时开多个 Blender 时锁定目标实例防止误改另一个窗口；实时生成只改你要求的参数，不再顺带清空场景、删灯或重置相机。
- **安装与更新更可靠**：修复 Windows PowerShell 5.1 下更新配置失败、重跑覆盖自定义路径、指定路径无效被静默替换、回滚遇文件占用失败等问题；安装会保留你自放的非受管文件并说明备份位置。
- **渲染与下载更可控**：显式指定 CYCLES 等渲染引擎不再被静默换掉；搜素材默认只给链接、确认后才下载；支持取消正在执行的实时任务。
- 完整变更、升级行为调整与已知问题见 [CHANGELOG.md](./CHANGELOG.md)（随包也有一份 `dsh侧插件\CHANGELOG.md`）。
- **安全与权限模型**：[SECURITY.md](./SECURITY.md)　|　**版本与平台兼容明细**：[COMPATIBILITY.md](./COMPATIBILITY.md)

## 包里有什么（两半，都要装）

| 目录 | 装到哪 | 作用 |
|---|---|---|
| `dsh侧插件\` | dsh | 提供 9 个 `blender_*` 工具；含 `安装到DSH.ps1` |
| `blender侧插件\` | Blender | 让助手能读改你正开着的场景；含 `安装到Blender.ps1` / `卸载.ps1` |
| `给DSH的安装说明.md` | —— | 可执行 runbook（前置条件、手工步骤、排错表、回滚） |
| `给创作者的注意事项.md` | —— | 给使用者看的：能力、写权限、最容易吃亏的几件事 |

只装一半会出现两种典型症状：只装 dsh 侧 → 实时功能报「live 未连接」；只装 Blender 侧 → 有面板但没人给它发指令。

## 前置条件

- Windows 10 / 11
- **Node.js 20+（建议 22+）**
- **pnpm**（必需：`dsh plugin` 底层经 pnpm 处理依赖并由 DSH 同步插件 bundles）
- **dsh**
- **Blender**（本版在 **5.3.1** 完成主回归与桌面实测、另在 **5.0.1** 验证；manifest 声明最低 4.2.0，但 **4.2–4.5 未实测**且眼透/后期在 4.x 不可用，详见 [COMPATIBILITY.md](./COMPATIBILITY.md)）
- 可选：**MMD Tools** 扩展（只有 PMX/VMD 相关功能需要）；Sculta、glTF 工具等外接服务（不随包，需另行安装并在 `services/registry.local.json` 配置本机路径）

## 安装

1. 解压到**不含空格、最好是纯英文**的目录
2. `cd <解压目录>\dsh侧插件` → `powershell -ExecutionPolicy Bypass -File .\安装到DSH.ps1`
3. **重启 dsh**
4. 让助手执行 `blender_live action=doctor` 验收

Blender 侧：`cd <解压目录>\blender侧插件` → `powershell -ExecutionPolicy Bypass -File .\安装到Blender.ps1`，
然后**重启 Blender** → `编辑 → 偏好设置 → 插件` 搜「创作助手」启用 → 3D 视图按 `N` → 侧栏「创作助手」→ 点「启动创作助手服务」。

> 新面板（二次元风格 / 眼透）随 Blender 重启出现。
>
> **升级与回滚**：应通过 DSH 的插件管理机制完成（推荐直接在 DSH 对话里让助手处理，或执行 `dsh plugin` / 包内官方安装脚本），不建议手动改 profile 的 `package.json`。从 v0.2.6 升级前请先看上面「本版更新」与 Release 页附带的[升级与回滚说明](https://github.com/GA17-LHY/dsh-blender-helper/releases/tag/v0.2.7)（默认只读、token 鉴权、不自动下载素材等变化）。卸载请使用包内 `blender侧插件\卸载.ps1`（会移到 `removed` 目录而非直接删除）。

## 已知边界

- **写权限默认只读**：要允许写，只能在 Blender 侧栏 `N` →「创作助手」点「开启」（恢复只读点「收回」，默认不持久保留，助手自己开不了）。被拒时它会明说，不会假装成功。写前保留撤销点、写入后记录审计，写前撤销点失败则拒绝执行。
- **外接工具不随包**：`services/registry.json` 是模板（不含本机路径）。要启用已安装的外部工具，请复制为同目录的 `services/registry.local.json` 再填真实命令，或设 `BH_SUBEXT_REGISTRY`；升级不会覆盖该本地文件。
- 依赖按打包机器的宿主版本固化（`@deepseek-ai/dsh-tools` 等）。目标机 dsh 版本差异较大而加载失败时，
  在 `dsh侧插件\` 里跑 `pnpm install` 重新解析依赖，再重启 dsh。
- **Blender 兼容边界**：manifest 声明最低 4.2.0，但本版在 **5.3.1** 与 **5.0.1** 验证；**4.2–4.5 未实测**，眼透/后期在 4.x 不可用。
- **脸部阴影的局部修正**目前只有 JSON / Python 数据与开关入口，没有画笔编辑器；镜像 UV、重接与旧版模式不支持修正。标准阈值图导出暂无面板按钮，也未经外部着色器回放验证。
- 服务只监听 `127.0.0.1`，不对外开放端口，且连接需携带本机 `live-token`（详见 [SECURITY.md](./SECURITY.md)）。
- 三个安装脚本都是 **UTF-8 带 BOM**（这是必须的：脚本含中文注释，而 PowerShell 5.1 在中文系统上
  会把无 BOM 的 UTF-8 按 GBK 读；删掉 BOM 会让脚本无法运行）。
- 发布前已对包内内容做过个人信息扫描：不含发布者的用户名、账号、家目录、工作区路径或本机服务路径。
