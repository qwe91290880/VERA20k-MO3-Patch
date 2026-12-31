# 心灵终结 3.3.6 × VERA20k — ReShade 6.9.1（64 位）独立补丁

打包日期：2026-12-28（2026-12-29 修正 CnCUIskip 预设）  
适用目录：MO 3.3.6 + 新版 VERA20k 本体补丁（`VERA20k-MO3-CNCNet-Patch.zip`）安装根目录（本机为 `D:\Mental Omega`）

> 这是三份独立补丁中的第 **2** 份，**只包含 ReShade 6.9.1 的 64 位 Vulkan 本地层、配置、预设、Shader 与纹理**。  
> 不含 VERA20k 引擎本体、加载器、`ClientDefinitions.ini`（这些由第 1 份补丁提供），不含 Phobos/SyringeEx，不包含任何 MO 游戏资产。  
> 另外两份：第 1 份 `VERA20k-MO3-CNCNet-Patch.zip`（VERA20k 本体 + 中文 + 启动加载器）、第 3 份 `MO3-Phobos-0.4.0.2-Patch.zip`（Phobos + SyringeEx）。

## 前置条件

必须先安装 **新版 `VERA20k-MO3-CNCNet-Patch.zip`**（包含带画面/ReShade 适配功能的 `VERA20k-MO-Loader.exe`、`Source\VERA20k-MO-Loader.cs`，且 `Resources\ClientDefinitions.ini` 第 9 行为 `GameExecutableNames=VERA20k-MO-Loader.exe`），游戏已能通过 MO 官方客户端 `MentalOmegaClient.exe` 正常运行。

ReShade 补丁是叠加在第 1 份补丁之上的可选插件包：安装后不需要再改 `ClientDefinitions.ini`，也不需要单独运行任何脚本或加载器——第 1 份补丁的加载器会自动检测同目录的 `ReShade64.dll` 与 `ReShade64.json` 并启用本地 Vulkan 层。

## 安装步骤

1. 完全退出 MO 官方客户端和游戏（任务管理器中不应有 `MentalOmegaClient.exe`、`clientdx.exe`、`vera20k.exe`）。
2. 把本压缩包内的所有内容**直接解压到 MO 根目录**并允许覆盖同名文件。只会覆盖/新增：
   - `ReShade.ini`（相对路径版配置）；
   - `ReShade64.dll`、`ReShade64.json`；
   - `ReShadePreset.ini`；
   - `reshade-shaders\Shaders\*`、`reshade-shaders\Textures\*`；
   - `Licenses\BSD-3-Clause-ReShade.txt`。
   本包**不会**覆盖 `VERA20k-MO-Loader.exe`、`Resources\ClientDefinitions.ini`、`RA2MO.ini`、`vera20k.exe`、`config.toml` 或 Phobos 文件。
3. 解压后根目录应直接看到 `ReShade64.dll`、`ReShade64.json`、`ReShade.ini`、`ReShadePreset.ini` 与 `reshade-shaders\` 文件夹，而不是多套一层 `MO3-ReShade-6.9.1-64bit-Patch\...`。
4. 正常启动 `MentalOmegaClient.exe` → 单人遭遇战/战役 → 开始游戏。加载器会启动同目录的 `vera20k.exe -SPAWN`，同时通过进程环境变量启用本地 ReShade 层：
   - `DISABLE_VK_LAYER_reshade_1=1`（屏蔽系统级旧 ReShade 全局层）；
   - `VK_ADD_LAYER_PATH` / `VK_LAYER_PATH` = 游戏根目录；
   - `VK_INSTANCE_LAYERS=VK_LAYER_reshade_mo`。
5. 验证：
   - 进入游戏后 `D:\Mental Omega\ReShade.log` 顶部应显示：
     `Initializing crosire's ReShade version '6.9.1.2253' (64-bit) loaded from 'D:\Mental Omega\ReShade64.dll' ...` 并出现 `Initialized.`；
   - 日志中出现预设 Shader 的 `Successfully compiled`；
   - 进程模块加载的是 `D:\Mental Omega\ReShade64.dll`（不是 `C:\ProgramData\ReShade\ReShade64.dll`）；按 `Home` 打开 ReShade 面板，`PrintScreen` 截图。

> 不要直接双击 `vera20k.exe` 启动：那样不会经过加载器，本地 ReShade 层不会启用。请从 MO 官方客户端启动，或手工运行 `VERA20k-MO-Loader.exe -SPAWN`。

## 本包内容

- **ReShade 6.9.1（64 位）本地层**：旧方案是 VERA 从 `C:\ProgramData\ReShade\ReShade64.dll`（6.1.1.1848，系统级 Vulkan 隐式层）加载 ReShade。本包将 64 位 ReShade 升级到最新的 **6.9.1.2253**，全部放在 MO 根目录随包走：
  - `ReShade64.dll`；
  - `ReShade64.json`：自定义本地 Vulkan 层名 `VK_LAYER_reshade_mo`，`library_path` 为相对路径 `.\ReShade64.dll`；
  - `ReShade.ini`：`EffectSearchPaths=.\reshade-shaders\Shaders`、`TextureSearchPaths=.\reshade-shaders\Textures`、`PresetPath=.\ReShadePreset.ini`、`IntermediateCachePath=.\reshade-shaders\Temp`；
  - `ReShadePreset.ini` 与原 MO 的 30 个 Shader、27 个纹理全部保留；`reshade-shaders\Temp` 缓存（约 700 个文件）**未打包**，首次运行自动生成。
- **不与旧 32 位 ReShade 冲突**：MO 根目录原有的 32 位 `d3d9.dll`（6.1.1.1847，原版 gamemd 使用）不在本包内、未被修改；本包只迁移 VERA 使用的 64 位 ReShade。
- **不需要修改系统环境或注册表**：加载器只在子进程环境中设置层变量，不写系统环境变量、不写注册表、不改变 `C:\ProgramData\ReShade`。

## CnCUIskip 配置说明（2026-12-29 修正）

`CnCUIskip.fx` 不是显示/隐藏界面的开关，而是 **保护 C&C 风格侧栏不被其他 ReShade 效果处理** 的隔离器：

- `UI_Before@CnCUIskip.fx` 必须在所有画面效果之前，先保存包含右侧侧栏的原始画面；
- 其他效果（Blooming_HDR、Pirate_LumaSharpen、Pirate_Bloom、Pirate_Curve）在中间处理画面；
- `UI_After@CnCUIskip.fx` 必须在所有效果之后，用 `Isolate_UI=1` 还原右侧 168 像素（以及顶部 1 像素）的界面；
- 两个 technique 缺一不可，且顺序不能颠倒。`Isolate_UI=0` 时 `UI_After` 只会原样采样当前 BackBuffer，因此开关它看起来没有任何变化。

本包的 `ReShadePreset.ini` 已修正为：

```ini
Techniques=UI_Before@CnCUIskip.fx,Blooming_HDR@BloomingHDR.fx,Pirate_LumaSharpen@Pirate_Lumasharpen.fx,Pirate_Bloom@Pirate_Bloom.fx,Pirate_Curve@Pirate_Curve.fx,UI_After@CnCUIskip.fx
TechniqueSorting=UI_Before@CnCUIskip.fx,Blooming_HDR@BloomingHDR.fx,Pirate_LumaSharpen@Pirate_Lumasharpen.fx,Pirate_Bloom@Pirate_Bloom.fx,Pirate_Curve@Pirate_Curve.fx,UI_After@CnCUIskip.fx

[CnCUIskip.fx]
Isolate_UI=1
```

旧预设只启用了 `UI_After`，没有启用 `UI_Before`，且 `Isolate_UI=0`，所以无论怎么开关 `UI_After` 都不会改变画面。另外 `ReShade.ini` 默认 `PerformanceMode=1`（面板底部的“性能模式”已勾选），此模式会让 ReShade 隐藏变量编辑列表，因此在 ReShade Home 面板里看不到或不能切换 `Isolate_UI` 变量。要手动调它，先取消“性能模式”勾选（或把 `ReShade.ini` 的 `PerformanceMode` 改为 `0`）并重新加载效果；若只想正常使用，保持预设中的 `Isolate_UI=1` 即可。

注意：`ReShade.ini` 中 `SkipLoadingDisabledEffects=1` 时，被停用的 `UI_Before` 会显示为灰色/跳过加载；要把两个 technique 都启用并重新加载。若在 Home 面板拖动效果顺序，请保持 `UI_Before` 第一、`UI_After` 最后。

## 验证情况与限制

已在本机验证（2026-12-28）：
- 第 1 份补丁的新版加载器在中权限/高权限（`-Verb RunAs`，模拟 MO 客户端管理员启动）下都会自动检测本地 ReShade 文件并启用本地层；高权限启动会先去提权到桌面用户令牌并显式传递环境块；
- 高权限场景 `ReShade.log` 确认：`Initializing crosire's ReShade version '6.9.1.2253' (64-bit) loaded from 'D:\Mental Omega\ReShade64.dll' into 'D:\Mental Omega\vera20k.exe'`，并成功初始化；
- 全屏 1920×1080、窗口化 1920×1080、无边框窗口化 1920×1080 三种模式下 ReShade 6.9.1.2253 均加载成功；
- 此前的日志确认 `Pirate_Curve.fx`、`Pirate_Lumasharpen.fx`、`CnCUIskip.fx`、`Pirate_Bloom.fx`、`BloomingHDR.fx` 全部编译成功；已进入离线遭遇战并截图确认 ReShade 与 VERA 中文作弊面板同时正常显示；
- 移走本地 `ReShade64.dll`/`ReShade64.json` 后，第 1 份补丁单独运行不会加载任何 ReShade（`VERA20k-MO-Loader.log` 中 `local_reshade=False`、不生成 `ReShade.log`），证明两包互不强依赖。
- CnCUIskip 修正后已在 1920×1080 战役暂停画面做 A/B：保持另外 4 个效果和顺序不变，仅将 `Isolate_UI` 从 1 改为 0，右侧 168 像素侧栏区域有 180,606 / 181,440 个像素发生差异，确认隔离器实际生效（日志中该 Shader 仅有两行无害的 X3206 向量截断 warning）。

限制：
- 官方 MO 客户端以管理员权限运行，自动化桌面不能代为点击其按钮；本机已用等价的 `VERA20k-MO-Loader.exe -SPAWN` 管理员启动链路验证加载器→VERA→ReShade 全流程。若实际点击后没有 ReShade：先完全退出客户端重启，查看根目录 `VERA20k-MO-Loader.log` 中 `local_reshade=True` 且无 `WARNING: de-elevated launch failed`，再确认 `Resources\ClientDefinitions.ini` 第 9 行为 `VERA20k-MO-Loader.exe`、同目录存在 `ReShade64.dll` 与 `ReShade64.json`。
- 若此前装过旧版第 2 份补丁，请先安装/更新第 1 份补丁到新版（覆盖 `VERA20k-MO-Loader.exe` 和 `Resources\ClientDefinitions.ini`），再安装本新版第 2 份补丁。
- ReShade 6.9.1 首次启动后会把 `ReShade.ini` 的 `IntermediateCachePath` 自动写回当前安装目录的绝对路径，这是 ReShade 的正常行为；本压缩包内是相对路径。若以后整体移动 MO 目录，把该行改回 `.\reshade-shaders\Temp` 或删除 `ReShade.ini` 让其重建。
- 直接双击 `vera20k.exe` 不会经过加载器，本地 ReShade 不会加载；如用户自行把 `ClientDefinitions.ini` 改回 `vera20k.exe`，也同理。

## 卸载 / 回退

1. 退出 MO 客户端与游戏。
2. 删除本包加入的 `ReShade64.dll`、`ReShade64.json`、`ReShade.ini`、`ReShadePreset.ini`、`reshade-shaders\`、`Licenses\BSD-3-Clause-ReShade.txt`（若这些原本是你自己的文件，请用安装前备份恢复；本机原文件备份在工作区 `mo-updates\backup-original-2026-12-28\`，不在压缩包内）。
3. 不需要改 `Resources\ClientDefinitions.ini` 或 `VERA20k-MO-Loader.exe`：删掉本地 ReShade 文件后，加载器会自动检测到 `local_reshade=False`，游戏继续正常运行，且不会再加载 ReShade。

## 文件清单关键哈希（完整校验见 `SHA256SUMS.txt`）

- `ReShade64.dll`（6.9.1.2253，64 位）：`6A8C5EEF0E68EDC7CBC97D5BB215A765345BF02D945D2FD16D7807F77CC4A5A5`
- `ReShade64.json`：本地 `VK_LAYER_reshade_mo` 层定义
- `ReShade.ini`：相对路径配置
- `ReShadePreset.ini`（CnCUIskip 修正版）：`6690BB9E31DE0EE23EB1F9DF2BCFED38ED78C8C7CB3C85BC4FCBD702E7F11CCF`
- 30 个 Shader、27 个纹理：原 MO ReShade 内容未改动

## 来源与许可

- ReShade 官方项目：<https://reshade.me> / <https://github.com/crosire/reshade>，版本 6.9.1（Setup 6.9.1 官方文件解出），BSD-3-Clause（见 `Licenses\BSD-3-Clause-ReShade.txt`）。
- 原有 Shader/纹理/预设来自本机 MO 安装，未做内容改动；`temp` 缓存排除。
- 本包不包含 Phobos、SyringeEx、VERA20k 引擎、加载器或 Mental Omega 游戏资产；加载器与 `ClientDefinitions.ini` 属于第 1 份补丁 `VERA20k-MO3-CNCNet-Patch.zip`。
