# VERA20k × 心灵终结3（Mental Omega 3）便携适配包

> 非官方、第三方整合包。**不包含**任何心灵终结（Mental Omega）游戏素材；内置引擎为 VERA20k v0.5.3 官方未修改版本。

## 这是什么

VERA20k 是用 Rust 重写的《尤里的复仇》兼容引擎。v0.5.3 已原生支持读取心灵终结3（MO 3.3.6）的规则、美术、AI、战场与客户端资源（`rulesmo.ini`、`artmo.ini`、`aimo.ini`、`*mo.ini`、`expandmo99.mix` 等）。

本包在上述官方能力之上做“便携适配”：

- 自动定位你电脑上已安装的心灵终结3（也可手动指定/拖入文件夹）；
- 以独立 mod 方式加载 MO，设置、日志、存档全部隔离在包内 `data\` 与 `logs\`；
- 不复制、不修改、不重新分发 MO 的任何文件——只在自己的 `data\Mods\Mental Omega` 建一个指向真实 MO 目录的目录链接（Junction）；
- 整包可复制或移动到别的本地路径，首次启动自动修正路径。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `vera20k.exe` | 官方 v0.5.3 引擎二进制（未修改） |
| `Play-MO3.cmd` | 双击入口 |
| `Launcher.ps1` | 便携启动器（自动探测、写入配置、建立目录链接、启动引擎） |
| `data\` | 运行时生成/保存：`VERA.INI`、`logs\`、存档、`Mods\Mental Omega` 链接 |
| `Licenses\` | GPLv3、LEGAL.md、Ares/KratosPP/OpenCC 许可证 |
| `README.md` | 本说明 |

## 使用前提

- Windows 10/11 x64，已安装 .NET 之外的系统自带 Windows PowerShell 5.1 即可（无需安装任何运行库）。
- 你已拥有一份完整且可运行的心灵终结3 安装（本包针对 3.3.6 测试）。安装根目录至少应包含：`rulesmo.ini`、`artmo.ini`、`expandmo99.mix`、`gamemd.exe`。
- 请把本包完整解压到本地 **NTFS** 磁盘（不要直接在压缩包里双击运行）。

## 快速开始

1. 解压整个 `VERA20k-MO3-Portable` 文件夹。
2. 双击 `Play-MO3.cmd`。
   - 启动器会在常见位置（如 `D:\Mental Omega`）和上次记住的路径中查找；
   - 找不到时会提示输入 MO 安装目录，可直接把文件夹拖进窗口后回车。
   - 也可以一开始就指定：`Play-MO3.cmd "D:\Mental Omega"`。
3. 启动成功后，VERA20k 会以心灵终结3 规则进入游戏。下次直接双击 `Play-MO3.cmd` 即可。

### 可选参数

| 命令 | 作用 |
| --- | --- |
| `Play-MO3.cmd -Probe` | 只做自检并把探测报告写入 `data\MO3-probe.json`，不进入游戏 |
| `Play-MO3.cmd -WIN` | 窗口模式启动 |
| `Play-MO3.cmd -NOAUDIO` | 禁用音频启动 |
| `Play-MO3.cmd -SPEEDCONTROL` | 透传给引擎（MO 客户端常用参数） |
| `Play-MO3.cmd "D:\Mental Omega" -WIN` | 手动指定 MO 目录并以窗口模式启动 |

启动器把除自身参数（`-Probe`）外的其余参数原样传给 `vera20k.exe`。

## 便携性说明

- `--settings-dir` 指向包内 `data`，引擎的设置（`VERA.INI`）、用户配置、存档与日志都随包保存，不写入 `%APPDATA%` 或注册表。游戏运行日志在 `logs\ra2.log`。
- 移动/复制整个文件夹（包括含空格、中文、括号的路径）后，再次运行 `Play-MO3.cmd` 会自动把 `data\VERA.INI` 的 `[Paths]` 和 `data\Mods\Mental Omega` 链接修正到当前状态。
- 启动器只更新 `[Paths]` 下的 `GameDir` 与 `Mod` 两项，`VERA.INI` 里的其它设置（例如游戏内保存的选项）会保留。
- `data\Mods\Mental Omega` 是指向真实 MO 目录的目录链接，不会复制 MO 文件。该功能需要 NTFS 文件系统；若链接创建失败，启动器会给出明确提示。

## 已验证内容（2026-12-28，本机实测）

- 引擎：VERA20k 0.5.3（`0.5.3:025784c4…`，commit `04f30c2`），SHA-256 `3FC6714FD9C080138AC4F48F9A46BE29B227F60C6A3C0AFCD32901D27EBBA961`。
- 心灵终结3：3.3.6，测试安装路径 `D:\Mental Omega`。
- 通过 `Play-MO3.cmd` 实测启动：
  - 加载 `rulesmo.ini`、`artmo.ini`、`aimo.ini`、`*mo.ini` 等规则/美术/AI 分片；
  - 从 `expandmo99.mix` 读取 `MPModesMD.ini`，使用 MO 的遭遇战界面资源；
  - 规则统计：1728 objects（151 inf、370 veh、51 air、1156 bld）、1073 weapons、734 warheads、354 projectiles；
  - 约 8.7 秒到达主菜单（`VERA20k 0.5.3 main menu ready`），进程正常响应。
- 分别从工作区路径与含空格/中文/括号的 `D:\VERA20k MO3 测试 (便携)\...` 路径启动成功，日志与配置均写入各自包内，未修改 MO 安装目录。
- `-Probe` 自检退出码 0，报告含游戏模式、国家、颜色、战役、art_check 等信息。

## 已知限制与说明

- 本包验证范围到“规则/资源加载 + 主菜单 + 会话存续”。战役、遭遇战完整对局、存档读档、多人联机等流程尚未逐项验证，请自行测试。
- 启动日志会提示 MO 的 `MPModesMD.ini` 引用了 `MPBattleMO.ini`、`MPFreeForAllMO.ini`、`MPUnholyMO.ini`、`MPCoopMO.ini` 而文件缺失。这是 MO 3.3.6 发行文件本身的情况，VERA20k 会以引擎默认值继续，不阻止启动。
- 本包不是 MO 官方客户端 `MentalOmegaClient.exe` 的替代品：MO 客户端特有的服务器大厅、自动更新、主题音乐播放等不在本包范围；联机对战未验证。
- MO 中依赖 Ares/Phobos 高级扩展或客户端注入的功能，只有 VERA20k 已实现的部分可用；本包没有修改引擎代码去补齐这些功能。
- 启动日志还会出现 Ares 相关警告：缺少 `ares.mix`，以及 MO 使用的自定义护甲（如 `concrete_b`、`power`、`fact` 等）未被识别。这属于引擎对 Ares 扩展兼容范围的限制，可能影响部分单位/建筑的数值表现，但不阻止加载到主菜单。
- 本包为基础引擎适配整合包，未对源码打补丁；若未来官方新版引擎进一步改进 MO 兼容性，建议关注上游发行。

## 许可证与致谢

- VERA20k 是 GPLv3 自由软件，版权归 Halvor Nikolai Rusten 及 VERA20k 贡献者所有；本包原样再分发官方 v0.5.3 构建，详见 `Licenses\LEGAL.md`、`Licenses\LICENSE-GPL.txt` 及随附第三方许可证。
- 上游项目：<https://github.com/YuriPlanet/vera20k>（发行版：<https://github.com/YuriPlanet/vera20k/releases>）。
- 心灵终结（Mental Omega）由 MO 团队制作；本包与 MO 团队无隶属关系，不含其素材，使用本包需要你自行合法安装 MO。
