# Blender 创作辅助插件（dsh-blender-helper）

给 **DSH（DeepSeek Harness）** 用的 Blender 创作辅助插件：让 AI 助手**直接读你正开着的 Blender、并且改它**——
声明式生成/修改模型、出预览图、按你此刻的界面状态教你怎么操作、按需联网搜素材、MMD 工作流（PMX/VMD）、只读的模型拓扑分析。

## 下载

到 [**Releases**](https://github.com/GA17-LHY/dsh-blender-helper/releases) 下载**最新版**（当前 **v0.2.6**）：

- 文件：`Blender-helper-plugin-v0.2.6-win.zip`
- SHA256：`D1D9566360293C7BCFA325ABCD01F546493D828DB7721A324841C80AD009F6D0`

```powershell
Get-FileHash .\Blender-helper-plugin-v0.2.6-win.zip -Algorithm SHA256
```

> ⚠️ **不要使用 v0.1.0**（已撤回）：那版的三个安装脚本是 UTF-8 **无 BOM**，在中文 Windows 上会被
> Windows PowerShell 5.1 按 ANSI(GBK) 读，中文注释撑坏引号而**根本无法运行**；`安装到DSH.ps1`
> 还可能写坏你的 `cordis.patch.yml`。v0.1.3 起已修复。

## 本版更新（0.2.6）

- **子扩展框架**：让助手可以接入并使用你另行安装的第三方工具与 Blender 扩展，用来完成建模、格式转换、模型检查等工作。例如，安装 Sculta 后，可以在对话里让助手按建模代码生成模型，并直接加入当前 Blender 场景（也可以只保存模型与预览图）；已安装的 glTF 检查与优化、网格修复、CAD、VRM 转换工具，以及 Paper Anime Render Helper、MikuMikuToon、MikuMikuPhysics 等 Blender 扩展提供的部分功能也可以这样使用。这些工具与扩展不随本插件分发，需要自行安装。
- **导入 VRM**：`blender_import` 支持 `.vrm`（读取模型、骨架、蒙皮与材质；暂不加载 VRM 特有的弹簧骨骼与表情扩展）。
- **教学按 Blender 版本匹配**：`blender_teach` 按现场版本给出对应教学内容（5.0～5.3 共 236～252 条，含各版本新增功能）；5.3 的界面中文名称也改用对应版本的语言包校对。
- **二次元风格的脸部阴影**：新增「脸部阴影边宽」滑块；支持镜像 UV 的脸部模型；可指定参与阴影烘焙的材质或对象；新增「局部修正」开关与配置文件路径入口。
- **脸部阴影的脚本接口**：新增标准阈值图导出接口（16 位 PNG / EXR，供外部着色器使用）；局部修正的数据也需通过脚本准备。
- **修复**：带 `.blend` 启动时自动启动服务失效；Blender 5.3 界面中文名称错位；脸部阴影面积与深度的问题。
- 完整变更、默认值调整与已知问题见 `CHANGELOG.md`（随包也有一份 `dsh侧插件\CHANGELOG.md`）。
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
- **pnpm**（必需：`dsh plugin add` 内部就是 pnpm 的转发器）
- **dsh**
- **Blender 4.2+**（本版回归在 5.3.0 上完成，另在 5.0.1 上做过功能验证）
- 可选：**MMD Tools** 扩展（只有 PMX/VMD 相关功能需要）；Sculta、glTF 工具等外接服务（不随包，需另行安装并在 `services/registry.local.json` 配置本机路径）

## 安装

1. 解压到**不含空格、最好是纯英文**的目录
2. `cd <解压目录>\dsh侧插件` → `powershell -ExecutionPolicy Bypass -File .\安装到DSH.ps1`
3. **重启 dsh**
4. 让助手执行 `blender_live action=doctor` 验收

Blender 侧：`cd <解压目录>\blender侧插件` → `powershell -ExecutionPolicy Bypass -File .\安装到Blender.ps1`，
然后**重启 Blender** → `编辑 → 偏好设置 → 插件` 搜「创作助手」启用 → 3D 视图按 `N` → 侧栏「创作助手」→ 点「启动创作助手服务」。

> 新面板（二次元风格 / 眼透）随 Blender 重启出现。

## 已知边界

- **写权限默认只读**：要允许写，只能在 Blender 侧栏 N 面板点「允许写操作」（助手自己开不了）。被拒时它会明说，不会假装成功。宿主动作与写命令走同一权限闸门，并保留撤销点与写入后审计。
- **外接工具不随包**：`services/registry.json` 是模板（不含本机路径）。要启用已安装的外部工具，请复制为同目录的 `services/registry.local.json` 再填真实命令，或设 `BH_SUBEXT_REGISTRY`；升级不会覆盖该本地文件。
- 依赖按打包机器的宿主版本固化（`@deepseek-ai/dsh-tools` 等）。目标机 dsh 版本差异较大而加载失败时，
  在 `dsh侧插件\` 里跑 `pnpm install` 重新解析依赖，再重启 dsh。
- Blender 4.2~5.x 应当可用（manifest 声明最低 4.2.0）；本版在 **5.3.0** 上完成回归。
- **脸部阴影的局部修正**目前只有 JSON / Python 数据与开关入口，没有画笔编辑器；镜像 UV、重接与旧版模式不支持修正。标准阈值图导出暂无面板按钮，也未经外部着色器回放验证。
- 服务只监听 `127.0.0.1`，不对外开放端口。
- 三个安装脚本都是 **UTF-8 带 BOM**（这是必须的：脚本含中文注释，而 PowerShell 5.1 在中文系统上
  会把无 BOM 的 UTF-8 按 GBK 读；删掉 BOM 会让脚本无法运行）。
- 发布前已对包内内容做过个人信息扫描：不含发布者的用户名、账号、家目录、工作区路径或本机服务路径。
