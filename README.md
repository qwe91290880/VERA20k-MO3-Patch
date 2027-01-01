# VERA20k × 心灵终结 3 |Reshade滤镜一站式便携补丁包

非官方社区兼容 / 便携整合方案。**本仓库不包含心灵终结游戏本体或任何游戏素材**，使用者需要自行合法安装一份完整可运行的 Mental Omega 3.3.6。

如果你不知道要干什么，请直接按路线B，下载除 `VERA20k-MO3-Portable-v0.5.3.zip` 以外的所有压缩包，并解压到游戏目录，正常启动即可。

路线A是写给想直接打Vera20k并打其它模组的玩家的，目前在MO3环境下配置比较复杂。

如果你还是不知道干什么，请直接复制以下内容给你的AI Agent：
```text
请阅读https://github.com/qwe91290880/VERA20k-MO3-Patch/ ，并帮我安装最新版本到我电脑上的MentalOmega游戏目录中。
```

发布页：[GitHub Releases](https://github.com/qwe91290880/VERA20k-MO3-Patch/releases/latest)

## 下载与校验

| 压缩包 | 路线 | 版本/基线 | 大小（字节） | SHA-256 |
| --- | --- | --- | ---: | --- |
| `VERA20k-MO3-Portable-v0.5.3.zip` | 便携独立包 | 官方 VERA20k v0.5.3（未修改） | 42,933,966 | `AED99F6AB5E1EF05E7D29742AFB9C846F9F207DF9CC361DC0D1CFE76946DC15B` |
| `VERA20k-MO3-CNCNet-Patch.zip` | 组合补丁第 1 份（必需） | MO 适配 fork v0.5.0 重编 + 中文 + 启动器 v1.4.0.0（原生内部分辨率） | 89,052,632 | `EB3E56004C9381CF1C88A707DB65D3E8F2D52A9FED67F14C149BEA1B9434F479` |
| `MO3-ReShade-6.9.1-64bit-Patch.zip` | 组合补丁第 2 份（可选） | ReShade 6.9.1.2253 本地 Vulkan 层 | 24,601,618 | `8DC2FC6F7358D6BB2BAC767178592FB0CC9636123747682474AD268AEDCA720E` |
| `MO3-Phobos-0.4.0.2-Patch.zip` | 组合补丁第 3 份（可选） | Phobos 0.4.0.2 + SyringeEx 0.1.0.4 | 8,887,462 | `21C2717611F5184772A731922C9171BF90539ACA104041E5AE031BF22D8424A2` |

所有已发布文件的 SHA-256 汇总见仓库根目录 [`SHA256SUMS.txt`](SHA256SUMS.txt)。下载的压缩包建议先校验：

```powershell
Get-FileHash .\VERA20k-MO3-Portable-v0.5.3.zip -Algorithm SHA256
```

或解压后进入相应目录运行 `SHA256SUMS.txt` 的逐文件校验。压缩包为便携解压版，**不要在压缩包里直接运行**。

## 选择哪条路线

### 路线 A：便携独立包（不改动 MO 安装目录）

`VERA20k-MO3-Portable-v0.5.3.zip`

- 适合只想把 VERA20k 当作独立便携引擎，通过独立的 `data\` 目录读取现有 MO 3.3.6 规则和资源。
- 解压整个文件夹（需本地 NTFS 磁盘），双击 `Play-MO3.cmd`；找不到 MO 目录时会提示输入或拖入路径。
- 配置、存档、日志全部保存在包内 `data\` 与 `logs\`；通过目录链接（Junction）指向真实的 MO 目录，不复制、不修改、不分发 MO 文件。
- 引擎为官方 VERA20k v0.5.3 **未修改版**，已实测规则/资源加载、主菜单、含空格和中文路径迁移；完整战役、遭遇战对局、存读档、联机未逐项验证。
- 详见 [`docs/portable.md`](docs/portable.md)。

### 路线 B：MO 官方 CnCNet 客户端 + 组合补丁

适合已有 MO 3.3.6 并使用 `MentalOmegaClient.exe` 启动单人游戏的用户。**三条补丁是叠加关系：先装第 1 份，再按需安装第 2、3 份。**

1. 完全退出 MO 客户端和游戏。
2. 将 `VERA20k-MO3-CNCNet-Patch.zip` 解压到 MO 3.3.6 根目录（与 `MentalOmegaClient.exe`、`rulesmo.ini` 同级）并允许覆盖同名文件。安装后，客户端通过 `VERA20k-MO-Loader.exe -SPAWN` 启动随包重新编译的 `vera20k.exe`（中文界面 + 全中文作弊面板 + 同步 CnCNet 分辨率、真实游戏内 100% 缩放以及当前渲染器的窗口/无边框设置）。
3. 如需 ReShade，把 `MO3-ReShade-6.9.1-64bit-Patch.zip` 直接解压到同一根目录。它提供本地 64 位 ReShade Vulkan 层（6.9.1.2253）、配置、预设和 Shader；第 1 份补丁的加载器会自动检测并启用，无需额外脚本。**必须先有第 1 份补丁。**
4. 如需更新原版 32 位 `gamemd.exe` 路径的扩展，再把 `MO3-Phobos-0.4.0.2-Patch.zip` 解压到根目录。此包会替换 `Phobos.dll`/`Phobos.pdb`/`Syringe.exe`；**VERA20k 路径不会加载 32 位 Phobos 或运行 SyringeEx**，所以它只影响原版 32 位启动路径。
5. 正常启动 `MentalOmegaClient.exe`，在客户端里设置画面，进入离线单人遭遇战/战役并开始。联机房间不属于 VERA20k 的兼容范围。

CNCNET 补丁使用说明见 [`docs/cncnet-patch.md`](docs/cncnet-patch.md)，ReShade 说明见 [`docs/reshade-patch.md`](docs/reshade-patch.md)，Phobos 说明见 [`docs/phobos-patch.md`](docs/phobos-patch.md)。

## 已验证要点与已知限制

- **CNCNET 启动链**：加载器 v1.2.0.0 在管理员客户端环境下过滤 `__COMPAT_LAYER`，通过桌面 shell 令牌去提权启动 VERA，并显式传递本地 Vulkan 层与画面变量；已用管理员启动链路验证全屏 1920×1080、窗口化 1920×1080、无边框窗口均能加载 ReShade 6.9.1.2253。
- **CnC_DDraw 窗口/分辨率修复（v1.3.0.0）**：CnCNet 在 CnC_DDraw 渲染器下把窗口/无边框状态写入 `ddraw.ini [ddraw]`（`windowed`、反向的 `border`），并把 `RA2MO.ini [Video] Windowed` 写成 `False`。v1.3 按 `Resources\Renderers.ini` 读取当前渲染器自己的窗口配置后，用户原始配置（2560×1440、窗口带边框）、1600×900 无边框窗口、1600×900 独占全屏均已实测生效，VERA 渲染表面与请求分辨率一致；隔离矩阵 13 项通过。详见 `docs/cncnet-patch.md`。
- **真实游戏内部分辨率（v1.4.0.0）**：VERA 的“缩放：自动”在 2560×1440 下会按 200% 选取 1280×720 源帧再放大到 2K，因此窗口分辨率正确但内部渲染并非 2K。v1.4 加载器传递 `VERA20K_MO_ZOOM=100`，VERA 仅对本次由 CnCNet 加载器启动的进程把保存的“自动”解析为 100%，不写回 `VERA.INI`。实测 2K 无边框窗口与 surface 均为 2560×1440，VERA 选项页“缩放”显示 `100% (2560x1440)`；以管理员权限使用 `-SPAWN` 进入遭遇战通过，直接启动 VERA 时仍为 `自动 (1280x720)`。
- **中文与作弊面板**：已实测简体中文界面，以及 `Ctrl+Alt+C` 面板的五个页签（常规/战斗/超级武器/单位生成/电脑）与中文状态提示；截图见压缩包内 `Screenshots\cheat-panel-*.png`。
- **ReShade CnCUIskip 修正**：预设现启用 `UI_Before` 第一、`UI_After` 最后，且 `Isolate_UI=1`，用于保护右侧 C&C 侧栏不被 Bloom/HDR/锐化效果处理；A/B 测试右侧 168 像素区域有 180,606 / 181,440 像素差异。`ReShade.ini` 的“性能模式”默认会隐藏变量编辑区，如需改 `Isolate_UI` 请先关闭性能模式。
- **仅单人离线**：VERA20k fork 不支持 CnCNet 联机协议；官方客户端只作为离线单人游戏的启动入口，请不要用于官方联机房间。
- **版本边界**：路线 A 是官方 VERA20k v0.5.3；路线 B 的引擎基于 MO 适配 fork（v0.5.0，`mo-2026.12.26`，commit `6dc22594`）重新编译。两者不是同一二进制，功能与界面不同，按需选择，不要混合覆盖。
- **MO 资产不随仓库分发**：四个压缩包都不包含 `gamemd.exe`、地图、音频、规则等 MO 游戏资产；`ReShade` 包中的 Shader/纹理及其许可、`Phobos`/`SyringeEx`/`VERA20k`/中文字体的许可均以各包内的 `Licenses\` 文件为准。

## 目录

```text
README.md              本总览
SHA256SUMS.txt         四个发布压缩包的 SHA-256
docs/portable.md       便携包详细说明
docs/cncnet-patch.md   CnCNet 组合补丁第 1 份说明
docs/reshade-patch.md  ReShade 第 2 份说明（含 CnCUIskip 修正）
docs/phobos-patch.md   Phobos/SyringeEx 第 3 份说明
```

## 来源与致谢

- VERA20k：<https://github.com/YuriPlanet/vera20k>（GPLv3）；MO 适配 fork：<https://github.com/928274/vera20k-MO>。
- ReShade：<https://reshade.me> / <https://github.com/crosire/reshade>（BSD-3-Clause）。
- Phobos：<https://github.com/Phobos-developers/Phobos>（GPL-3.0）；SyringeEx：<https://github.com/Phobos-developers/SyringeEx>（LGPL-3.0）。
- 中文字体 Noto Sans CJK SC：SIL Open Font License 1.1。
- 心灵终结（Mental Omega）由 MO 团队制作；本项目是非官方社区兼容方案，与 MO 团队及 VERA20k 上游无隶属关系。
