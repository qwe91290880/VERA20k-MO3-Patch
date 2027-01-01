# VERA20k × Mental Omega 3.3.6 解压即用补丁（简体中文 · 作弊面板全中文 · CNCNET 画面/ReShade 适配）

让 **MO 官方 CnCNet 启动器（MentalOmegaClient.exe）** 在点击开战时通过随包的 `VERA20k-MO-Loader.exe` 启动 `vera20k.exe`，不需要 cmd 脚本、PowerShell 脚本或注册表修改。本包已内置 **VERA20k 简体中文语言包和 Noto Sans CJK SC 字体**，**内置作弊面板全部中文化**；同时加载器会把 CnCNet 写入的游戏分辨率和窗口模式传给 VERA（按当前渲染器读取 `ddraw.ini` 或 `dxwnd.ini` 等渲染器配置），让 ReShade 在管理员令牌下也能加载本地的 64 位 Vulkan 层。v1.4.0.0 起，加载器还会把 CnCNet 所选分辨率作为 VERA 的真实游戏内渲染分辨率（100% 缩放）使用，不再只是把 1280×720 的自动缩放画面放大到 2K 窗口。

> 本包是三份独立补丁中的第 1 份，只包含 **VERA20k 本体、中文语言包、CNCNET 启动适配与启动加载器**；不包含 `ReShade64.dll`、`ReShade64.json`、ReShade 配置/着色器，也不包含 Phobos 或 SyringeEx。它们分别在第 2、3 份补丁包里，可单独安装。加载器只在检测到同目录的 `ReShade64.dll` 和 `ReShade64.json` 时才启用本地 ReShade 层；未安装第 2 份补丁时不会加载任何 ReShade，也不会影响游戏启动。

> 非官方社区兼容方案：引擎基于 928274/vera20k-MO 适配分支（commit `6dc22594`）源码，在本地加入作弊面板中文化补丁与启动画面参数支持后重新编译；不是 YuriPlanet 官方发布，也不是 Mental Omega 官方发布。未包含任何 Mental Omega 游戏资产或原版 `gamemd.exe`。

## 一、安装（解压即用）

1. **完全退出 MO 客户端和游戏**（包括任务栏里的 MO Client）。
2. 把本压缩包内的内容**直接解压到 Mental Omega 3.3.6 根目录**并允许覆盖同名文件。
   - 根目录必须同时存在 `MentalOmegaClient.exe`、`gamemd.exe`、`rulesmo.ini`（本机为 `D:\Mental Omega`）。
   - 解压后根目录里应直接出现 `vera20k.exe`、`VERA20k-MO-Loader.exe`、`config.toml`，以及 `Resources\ClientDefinitions.ini`；如果多出一层 `VERA20k-MO3-CNCNet-Patch\...` 子文件夹，说明解压目标选错了，请把里面的内容移到 MO 根目录。
3. 完成。以后照常在 MO 官方客户端里改画面设置并开始游戏即可；不需要安装或运行其他脚本。

完成后：启动 `MentalOmegaClient.exe`（不要在 MO 启动器里选择 gamemd）→ 在客户端里设置窗口化/分辨率 → 进入单人遭遇战、挑战或战役 → 点击开始。客户端会按 `Resources\ClientDefinitions.ini` 的配置执行：

```text
D:\Mental Omega\VERA20k-MO-Loader.exe -SPAWN
```

`VERA20k-MO-Loader.exe` 读取 CnCNet 的分辨率（`RA2MO.ini`）以及当前渲染器实际保存的窗口模式（例如 CnC_DDraw 的 `ddraw.ini [ddraw]`）后启动同目录的 `vera20k.exe` 并等待其退出；不会经过 `Syringe.exe`、`gamemd.exe`、`Play-MO3.cmd` 或 `Launcher.ps1`。客户端写入的 `spawn.ini`（地图、AI、国家、颜色、出生点等）照常由 `vera20k.exe` 读取。启动器会在根目录写 `VERA20k-MO-Loader.log` 记录本次识别到的画面参数及其来源、是否去除了管理员令牌、是否启用本地 ReShade。

**注意：如果修改配置时 MO 客户端已经开着，它不会重新读取配置，必须完全退出并重新打开。** 以后若 MO 客户端或补丁更新覆盖了 `Resources\ClientDefinitions.ini`，重新应用本补丁即可（也可只恢复该文件）。

## 二、补丁改了什么

### 1. ClientDefinitions.ini

`Resources\ClientDefinitions.ini` 相对原版的差异：

```ini
;GameExecutableNames=gamemd.exe
GameExecutableNames=VERA20k-MO-Loader.exe
;GameLauncherExecutableName=Syringe.exe
;ExtraCommandLineParams= -CD -SPEEDCONTROL
```

- 把游戏可执行文件换成随包的 `VERA20k-MO-Loader.exe`（加载器再启动 `vera20k.exe`），让官方 CnCNet 客户端方便地唤起适配引擎；
- 注释掉 MO 给 Syringe/gamemd 的额外参数（`-CD -SPEEDCONTROL -LOG -AFFINITY:65535 -b=32`）；
- 该文件其余设置与 MO 3.3.6 原版一致，未改动 `RA2MO.ini` 的用户设置。

### 2. VERA20k-MO-Loader.exe（启动加载器）

加载器是 64 位 WinForms 小工具，随包提供源码 `Source\VERA20k-MO-Loader.cs`：

- **同步 CnCNet 画面设置（v1.4.0.0）**：
  - 分辨率：始终读取 `RA2MO.ini` `[Video]` 的 `ScreenWidth` / `ScreenHeight`（缺省 1024×768，限制 256..16384 × 200..16384）。
  - 渲染器选择：读取 `RA2MO.ini` `[Compatibility]` 的 `Renderer`，再查 `Resources\Renderers.ini`。**CnC_DDraw** 的窗口状态在 `ddraw.ini` `[ddraw]`：`windowed=True` 为窗口化；`border=False` 表示无边框（该键在客户端里是反向的，加载器已按客户端同样逻辑取反）。**DxWnd** 的窗口状态在 `dxwnd.ini` `[DxWnd]`：`RunInWindow`、`NoWindowFrame`。其他渲染器（如 TS_DDraw）没有自定义窗口键，继续读 `RA2MO.ini` `[Video]`：优先 `Video.Windowed`，没有则 `Windowed`；无边框读 `NoWindowFrame=True`。
  - 渲染器配置或其中某个键缺失时回退到 `RA2MO.ini` 的窗口状态，避免把用户强制切到错误模式；实际来源会写入日志的 `Video source:` 行。
  - 通过进程级环境变量 `VERA20K_MO_FULLSCREEN`、`VERA20K_MO_BORDERLESS`、`VERA20K_MO_SCREEN_WIDTH`、`VERA20K_MO_SCREEN_HEIGHT` 传给 `vera20k.exe`。这些变量只影响由加载器启动的进程；直接双击 `vera20k.exe` 时仍按 VERA 自己的 `VERA.INI` 配置运行。
  - **原生内部分辨率（v1.4.0.0）**：额外传递 `VERA20K_MO_ZOOM=100`。当 `VERA.INI` 保存的缩放为“自动”时，VERA 仅在本次由 CnCNet 加载器启动的进程中把“自动”解析为 100%，使 `ScreenWidth × ScreenHeight` 同时成为真实游戏内渲染分辨率与窗口/surface 尺寸；不把 100 写回 `VERA.INI`，直接启动 `vera20k.exe` 时仍按 VERA 原生“自动”缩放运行（2560×1440 下为 1280×720 源帧放大）。
  - **不修改** `RA2MO.ini`、`spawn.ini` 或 `VERA.INI`。
- **管理员令牌兼容 + ReShade 加载**：本机 MO 客户端及其子进程带有“以管理员身份运行”兼容性标记。Windows 会给这类进程注入 `__COMPAT_LAYER=RunAsAdmin Installer`；如果加载器把它原样带进 `CreateProcessWithTokenW` 的环境块，系统会误判子进程需要提升而返回 `Win32 740`，导致去提权失败并回退为高权限启动（ReShade 不加载）。加载器 v1.2.0.0 起在启动 VERA 前清除/过滤 `__COMPAT_LAYER*`，再通过桌面资源管理器（explorer）的用户令牌以普通权限启动 `vera20k.exe`，并显式传递 Vulkan 层变量和画面变量到完整环境块（`CreateProcessWithTokenW` 不会自动把加载器的变量交给 shell-token 子进程）。若仍去提权失败，会在日志写 `WARNING`，回退为高权限启动（此时 ReShade 可能无法加载）。
- **本地 ReShade Vulkan 层**：始终禁用 ProgramData 的全局 `reshade` 层（`DISABLE_VK_LAYER_reshade_1=1`）；只有同目录存在 `ReShade64.dll` 与 `ReShade64.json` 时，才设置 `VK_ADD_LAYER_PATH` / `VK_LAYER_PATH` 为游戏根目录、`VK_INSTANCE_LAYERS=VK_LAYER_reshade_mo`，加载本地 ReShade（第 2 份补丁提供，版本 6.9.1.2253）。这样即使用户仅安装第 1 份补丁也不会加载到全局旧版 ReShade。
- 加载器同目录找不到 `vera20k.exe` 时弹出中文错误提示，不启动游戏。

### 3. VERA20k 本体的改动

在适配分支源码上重新构建，包含：

- 作弊面板 100 余处硬编码英文改为语言键，并新增 125 条英文/简体中文键值；其他 11 种语言追加英文回退；
- 启动窗口支持加载器传入的画面参数：`LauncherVideoOverride`。全屏时优先选用与 `RA2MO.ini` 分辨率一致的独占全屏模式（同一显示器模式列表中取尺寸相同、刷新率最高的模式）；显示器没有该模式时回退为无边框全屏（桌面分辨率）。窗口化/无边框窗口按指定物理像素尺寸创建；
- 读取加载器传入的 `VERA20K_MO_ZOOM=100`：仅当保存的缩放为“自动”时，选项页和渲染逻辑在本次进程内把缩放解析为 100%；不改写保存的配置，也不改变独立启动行为；
- 这些改动以源码补丁形式附在 `Licenses\VERA20k-MO-zh-video.patch`（GPLv3 对应源码改动，基线 commit `6dc22594`，`git apply` 可应用）。

### 4. 包内其他文件

- `config.toml`：适配 fork 自带的配置，指定 `rulesmo.ini`/`artmo.ini`/`aimo.ini`/`soundmo.ini`/`evamo.ini`/`thememo.ini` 等 MO 规则与资源根文件，`ra2_dir = "."` 即从 `vera20k.exe` 所在目录读取 MO 资产。引擎只读自己旁边的这份配置。
- `Resources\ClientDefinitions.ini.mo-original`：安装前本机 MO 3.3.6 原版 `ClientDefinitions.ini` 的备份，用于一键还原。
- `languages\vera20k.zh-CN.ini` 与 `languages\NotoSansCJKsc-Regular.otf`：简体中文界面文本（已追加作弊面板中文键值）与 Noto Sans CJK SC 中文字体；`Licenses\OFL-CJK.txt` 为字体许可。引擎从 `languages\` 目录加载外置语言；未显式选择时跟随 Windows 显示语言，本机为 zh-CN。
- 若 `%LOCALAPPDATA%\VERA20k\VERA.INI` 已经存在并保存了其他语言，请在 `[VERA]` 下设置 `Language=zh-CN`（也可在游戏选项里切换语言后重启）以强制中文；本机已设置并验证。
- `Screenshots\cheat-panel-*.png`：作弊面板五个页签的实机中文截图。

本补丁**不含** `gamemd.exe`、`Syringe.exe`、`MentalOmegaClient.exe`、`ReShade64.dll`、`Phobos.dll`、地图或任何 MO 资产；这些都是你自己已有的安装或第 2/3 份补丁中的文件，本补丁不会改动它们。

## 三、本次验证范围

测试环境：本机 `D:\Mental Omega`（MO 3.3.6）、2560×1440 显示桌面；测试结束后已把 `RA2MO.ini` 恢复原样。

- **中文界面与作弊面板**：启动日志 `Interface language: zh-CN (简体中文)`；实测离线遭遇战/战役中 `Ctrl+Alt+C` 面板的标题、五个页签、资金操作、九项作弊开关、超级武器、单位生成、电脑玩家名称与状态提示均为中文。切换“无限资金”后底部显示“已开启: 无限资金”，点击“重置全部”后显示“已重置全部作弊与授予的超级武器”。五张页签截图见 `Screenshots\`。
- **v1.4.0.0 真实游戏内部分辨率修复（本轮实机）**：用户反馈 2K 无边框窗口仍显示错误分辨率。定位到 VERA 的 `Zoom::Auto` 在 2560×1440 下按 `(2560/800).min(1440/600)=3` 得到 200%，实际战斗源帧只有 1280×720、再由放大通道铺满窗口，所以窗口虽为 2K，内部并非 2K。v1.4 由加载器传入 `VERA20K_MO_ZOOM=100`，VERA 仅在本次启动中把保存的“自动”解析为 100%，且不写回保存值：
  - 2K 无边框（`RA2MO.ini` 2560×1440，`ddraw.ini windowed=True border=False`）：加载器日志 `video=[fullscreen=False borderless=True size=2560x1440]`；VERA 日志 `CnCNet launcher resolution: battle zoom is 100% (2560x1440)`、`Configuring the surface: 2560x1440`、`GPU initialized: 2560x1440`；CUA 窗口 bounds `{x:0,y:0,width:2560,height:1440}`；VERA 选项页“缩放”显示 `100% (2560x1440)`。
  - 正常退出后 `VERA.INI` 的 `Zoom=0` 保持“自动”，未被写回 100；直接启动 `vera20k.exe`（不带加载器环境变量）时选项页显示 `自动 (1280x720)`，保持原始行为。
  - 以 `-Verb RunAs` 启动 `VERA20k-MO-Loader.exe -SPAWN`（等价 CnCNet 客户端管理员启动）：加载器日志 `elevated=True, local_reshade=True, video=[fullscreen=False borderless=True size=2560x1440]`、`De-elevation: started VERA pid=10548 via desktop shell token`；VERA 日志 `battle zoom is 100% (2560x1440)`、surface `2560x1440`，进入遭遇战并记录 `External launch: match on screen at frame 0`。
  - 以上测试结束后已停止所有游戏/loader 进程，并还原 `RA2MO.ini`、`ddraw.ini` 和 `VERA.INI`。
- **v1.3.0.0 窗口模式与分辨率修复（上一轮实机）**：根因是 CnC_DDraw 在 CnCNet 选项页把窗口/无边框状态写入 `ddraw.ini [ddraw]`，并故意把 `RA2MO.ini [Video] Windowed` 写成 `False`；v1.2 只读 `RA2MO.ini`，用 CnC_DDraw 时始终强制全屏。v1.3 改为按渲染器读取正确配置：
  - 隔离矩阵 13 项全部通过（C# 假引擎记录环境变量）：CnC_DDraw 窗口+边框、窗口+无边框、全屏、边框键反向；DxWnd 窗口/全屏；TS_DDraw 忽略 `ddraw.ini` 读 `RA2MO.ini`；未知渲染器、缺失渲染器文件或缺失配置键均正确回退；`Video.Windowed` 优先于 `Windowed`。
  - 用户原始配置（`RA2MO.ini 2560×1440`，`ddraw.ini windowed=True border=True`）：日志 `video=[fullscreen=False borderless=False size=2560x1440]`，VERA 日志 surface `2560x1440`；CUA 窗口 bounds `{x:8,y:0,width:2562,height:1479}`（带标题栏/边框，客户区 2560×1440），窗口模式生效。
  - 临时把 `RA2MO.ini` 改为 1600×900，`ddraw.ini windowed=True border=False`：日志 `video=[fullscreen=False borderless=True size=1600x900]`，VERA surface `1600x900`，CUA bounds `{x:480,y:270,width:1600,height:900}`（无边框窗口）。
  - 临时改为 1600×900 全屏（`ddraw.ini windowed=False`）：日志 `video=[fullscreen=True borderless=False size=1600x900]`，VERA surface `1600x900`，CUA bounds `{x:0,y:0,width:1600,height:900}`（独占全屏）。
  - 以上测试后已还原 `RA2MO.ini`、`ddraw.ini` 和 `VERA.INI`，根目录 `VERA20k-MO-Loader.exe` 保留为 v1.3.0.0。
- **CNCNET 管理员兼容层复现与修复（v1.2.0.0）**：先用注册表 `RUNASADMIN` 兼容性标记的探测程序确认 Windows 会把 `__COMPAT_LAYER=RunAsAdmin Installer` 注入子进程；在提升权限、注入同变量的环境下，加载器 v1.1.0.0 触发 `De-elevation: CreateProcessWithTokenW failed (Win32 740)` 并回退为高权限，`ReShade.log` 不生成。v1.2.0.0 过滤/清除 `__COMPAT_LAYER*` 后，同一场景日志变为 `elevated=True, local_reshade=True` → `De-elevation: started VERA ... via desktop shell token`，`ReShade.log` 显示从 `D:\Mental Omega\ReShade64.dll` 加载 6.9.1.2253，VERA surface 1920×1080，游戏窗口正常进入全屏战役。
- **全屏 + 管理员场景（与 CNCNET 启动等价）**：以 `-Verb RunAs` 启动加载器模拟管理员客户端 → 加载器日志：
  - `elevated=True, local_reshade=True, video=[fullscreen=True borderless=False size=1920x1080]`
  - `De-elevation: started VERA ... via desktop shell token`
  - VERA 日志 `Configuring the surface: 1920x1080`、`GPU initialized: 1920x1080`；
  - CUA 窗口 bounds `{x:0,y:0,width:1920,height:1080}`；
  - `ReShade.log`：`Initializing crosire's ReShade version '6.9.1.2253' (64-bit) loaded from 'D:\Mental Omega\ReShade64.dll' into 'D:\Mental Omega\vera20k.exe'`。
- **窗口化**：临时把 `RA2MO.ini` 改为 `Video.Windowed=True` → 加载器识别 `fullscreen=False size=1920x1080`，VERA surface 1920×1080，窗口外框 bounds 1922×1119（客户区 1920×1080），ReShade 6.9.1.2253 同时加载成功。
- **无边框窗口化**：再加 `NoWindowFrame=True` → 日志 `fullscreen=False borderless=True size=1920x1080`，VERA 窗口 bounds `{x:320,y:180,width:1920,height:1080}`（无标题栏边框），ReShade 6.9.1.2253 加载成功。
- **仅第 1 份补丁（未安装 ReShade 时）**：临时移走 `ReShade64.dll`/`ReShade64.json` 后管理员启动 → 日志 `local_reshade=False`，`ReShade.log` 未生成，VERA 仍以 1920×1080 正常启动；之后已恢复本地 ReShade 文件并校验哈希一致。说明第 1 份补丁可单独使用，不会强制依赖任何 ReShade 文件。
- **原始 `spawn.ini` 与官方 `-SPAWN` 链路**：此前已用 MO 官方客户端生成的原始 `spawn.ini` 验证：读出 5 名玩家与种子 198848795，载入 MO 地图 **Heavyobject Challenge**（66×171、22401 格、375 个实体），生成 5 个玩家开局 MCV。日志见 `logs\ra2.log`。
- CnCNet 客户端“点击 Play”的最后一步在本机需要交互，机器人无法代为点击；本次用与管理员客户端相同的令牌/工作目录/`-SPAWN` 参数验证了加载器、VERA 与 ReShade 全链路，并由用户在实机确认启动正常。

## 四、已知限制（请先阅读）

- **仅遭遇战/挑战/战役向**：fork Release 原话为“适配遭遇战，未测试战役。联机应该不支持”；本补丁的战役由同一加载器路径启动，已验证可进入战役场景（中文界面与作弊面板同样可用），但个别战役脚本可能仍有差异。
- **CnCNet 联机/在线匹配不支持**：MO 官方客户端界面仍是原样，但 VERA20k 这套 fork 不与 CnCNet 的联机协议兼容，请只把它当作“用官方启动器方便地开单人游戏”的补丁，不要用于官方联机房间。
- **不是所有 MO 机制都保证还原**：例如日志中会出现缺失 `MPBattleMO.ini` 等 Skirmish MPMode 覆盖、使用 native 默认构造的提示；可正常启动，但个别 MO 特色逻辑可能表现不同。
- **画面设置只镜像以下项**：`ScreenWidth`/`ScreenHeight`；当前渲染器的窗口/全屏与无边框状态（CnC_DDraw 读 `ddraw.ini [ddraw]`，DxWnd 读 `dxwnd.ini [DxWnd]`，其他渲染器读 `RA2MO.ini [Video]` 的 `Video.Windowed`/`Windowed` 与 `NoWindowFrame`）。`BorderlessWindowedClient` 是客户端本身的无边框设置，不传给游戏。另外，v1.4 的 `VERA20K_MO_ZOOM=100` 只在 `VERA.INI` 保存的缩放为“自动”时生效；若用户手动选择其他缩放档位，VERA 会保留用户选择，真实内部分辨率可能不等于所选物理分辨率。若 `RA2MO.ini` 不存在或缺少 `[Video]`，加载器不传任何画面提示，VERA 按 `VERA.INI` 默认配置启动。
- **带边框窗口不要选与桌面同高**：窗口客户区会严格保持所选分辨率，但系统标题栏和边框额外占用约 39 像素；例如在 2560×1440 桌面上选择 2560×1440 的“带边框窗口”会得到 2562×1479 的窗口。此时请选较小分辨率，或改用无边框窗口（CnC_DDraw 中勾选“无边框”）。
- **全屏模式**：若显示器不支持 `RA2MO.ini` 中的分辨率，会改为桌面分辨率的无边框全屏，不会强行切换显示模式。
- **去提权依赖 explorer 桌面令牌**：在正常 Windows 桌面登录后工作；若受限环境（远程会话、安全软件拦截）无法取得桌面令牌，则回退为管理员令牌启动，日志有 `WARNING`，ReShade 可能不加载。
- 适配引擎基于上游 VERA20k **v0.5.0**（`f13dd5b`）的 MO 分支 `mo-2026.12.26`（commit `6dc22594c581da8de9e3f49d259dd1e6272d616d`），本包在其源码上重新编译并加入中文与启动画面参数改动；不是上游更新版 0.5.3，也不是所有 MO 版本通用。本补丁面向 **Mental Omega 3.3.6** 完整安装。
- 补丁针对的是**使用 MO 官方 CnCNet 客户端启动**这一场景；从其他 launcher（MoLauncher 等）或旧快捷方式直接启动 `gamemd.exe` 不会经过本补丁。

## 五、还原为原版 MO

1. 完全退出 MO 客户端与游戏。
2. 把 `Resources\ClientDefinitions.ini.mo-original` 复制覆盖为 `Resources\ClientDefinitions.ini`（去掉 `.mo-original` 后缀），或使用你安装前自己的备份；MO 客户端将重新使用 `Syringe.exe`/`gamemd.exe` 启动。
3. 删除本补丁加入的根目录文件：`vera20k.exe`、`VERA20k-MO-Loader.exe`、`VERA20k-MO-Loader.log`、`config.toml`、`Source\VERA20k-MO-Loader.cs`、`Source`（如为空），以及本补丁的 `Licenses` 目录和 `languages` 目录里由第 1 份补丁加入的文件（如同时装了第 2/3 份补丁，请按各自 README 还原，不要误删它们的文件）。`logs\ra2.log`、`VERA.INI`、`Mods` 等由 VERA 生成的文件可按需保留或删除。

## 六、文件清单与校验（SHA-256）

| 文件 | 字节数 | SHA-256 |
| --- | ---: | --- |
| `vera20k.exe`（中文 + 画面参数/原生内部分辨率重编版，strip 后） | 151879168 | `ADF6163FA77D52455318694937F57009757FE15BC5029F81E699BB87D4293E4A` |
| `VERA20k-MO-Loader.exe`（v1.4.0.0，同步 CnC_DDraw 窗口状态 + 传递原生内部分辨率） | 17920 | `4B595F8476267F88F65EE80F52329D8AB14215C363626A7BD7351E0F7A06DDCC` |
| `Source\VERA20k-MO-Loader.cs` | 26983 | `320CF6B62144E1AC9042CA74A7EBB1F0FEA0FD2EA258633FF0A244C374AF3B64` |
| `config.toml` | 1086 | `CB795407475B39A197FAB2555D3DF900DA65B01935A6E1848EB4D543C24136D6` |
| `languages\vera20k.zh-CN.ini` | 302659 | `0485638326EFF7CF59EB1B172ED0C9D1CFFE4CB9448AAA2B773B87DFF2437BC8` |
| `languages\NotoSansCJKsc-Regular.otf` | 16437364 | `2C76254F6FC379FDDFCE0A7E84FB5385BB135D3E399294F6EEB6680D0365B74B` |
| `Licenses\OFL-CJK.txt` | 4393 | `88F117575237307BDD86A17EF15E21790FC9A662FE4DFB103CA1CA077F0D9982` |
| `Licenses\VERA20k-MO-zh-video.patch`（中文 + 画面 + 原生内部分辨率源码补丁） | 130212 | `50F5FE776B189DC80DD5E4DCC304BCFA812072941BF3758D02BD62A810038F66` |
| `Resources\ClientDefinitions.ini`（补丁版） | 1780 | `25671DA7489EC7363C8FCB871AD3E08833B297B43D245945017BF9DB32E3C61C` |
| `Resources\ClientDefinitions.ini.mo-original`（原版备份） | 1608 | `55C3C7B52B3F1D40C4AAB2334C9AA90B59D9A4427FA8537704316C8059F9EBAE` |

完整文件清单与逐文件校验见压缩包内 `SHA256SUMS.txt`。

## 七、来源与许可

- MO 适配 fork 源码（本构建基线）：<https://github.com/928274/vera20k-MO>，tag/commit `mo-2026.12.26` = `6dc22594c581da8de9e3f49d259dd1e6272d616d`
- 本包改动对应的源码修改（GPLv3 要求随二进制提供对应源码改动）：`Licenses\VERA20k-MO-zh-video.patch`，在该基线 commit 上执行 `git apply` 即可还原；包含作弊面板中文化、启动画面参数/独占全屏支持与原生内部分辨率缩放支持，共 18 个文件。构建环境：Rust stable 1.101.0（GNU host/target 1.101.0）+ WinLibs GCC 16.2.0，`cargo build --profile fast --bin vera20k --no-default-features --locked`，随后 `strip --strip-all`。加载器源码见 `Source\VERA20k-MO-Loader.cs`（用 `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /nologo /optimize+ /target:winexe /out:VERA20k-MO-Loader.exe Source\VERA20k-MO-Loader.cs` 可重新编译）。
- 本补丁所用适配引擎原始发布页：<https://github.com/928274/vera20k-MO/releases/tag/mo-2026.12.26>（原发布 zip `vera20k-mo-2026.12.26.zip`，SHA-256 `89E0F5069AAFC866C3654D732D0772CC9F79E146C29785CACF1F43C548863831`；原发布的 `config.toml` 与本次保留的适配分支 `Resources\ClientDefinitions.ini` 基础内容随包；`Resources\ClientDefinitions.ini.mo-original` 是本机安装前 MO 3.3.6 原版备份；本包的 `vera20k.exe` 是重新编译版本，不是原发布二进制）
- 上游引擎：<https://github.com/YuriPlanet/vera20k>，本 fork 基于 v0.5.0（`f13dd5b`）
- 许可：VERA20k 为 GPLv3。完整许可与第三方声明见 `Licenses\LICENSE-GPL.txt`、`Licenses\LEGAL.md`、`Licenses\Ares.txt`、`Licenses\KratosPP.txt`。本补丁基于 fork 的公开源码重新编译并按 GPLv3 指明其对应源码位置。
- 中文字体：Noto Sans CJK SC，SIL Open Font License 1.1，许可见 `Licenses\OFL-CJK.txt`；简体中文界面文本来自上述适配分支源码（GPLv3）。

## 八、排查

- 游戏没有启动：先确认补丁确实解压到了 `MentalOmegaClient.exe` 所在目录，再确认已完全重启 MO 客户端。
- 画面不对：查看根目录 `VERA20k-MO-Loader.log` 的 `video=[...]` 与 `Video source:` 是否与 MO 客户端里所选的渲染器和窗口选项一致，以及 `logs\ra2.log` 的 `Configuring the surface: WxH`。使用 CnC_DDraw 时窗口状态以 `ddraw.ini [ddraw]` 的 `windowed` / `border` 为准，而不是 `RA2MO.ini [Video] Windowed`。v1.4 起还要看 VERA 选项页“缩放”是否为 `100% (2560×1440)`，以及 `logs\ra2.log` 是否有 `battle zoom is 100% (2560x1440)`；若没有，确认是通过 `VERA20k-MO-Loader.exe` 启动，且 `VERA.INI` 保存的缩放为“自动”。
- 没有 ReShade：确认第 2 份补丁已安装到同一根目录（`ReShade64.dll`、`ReShade64.json` 存在），并查看 `VERA20k-MO-Loader.log` 的 `elevated`、`local_reshade` 字段和根目录 `ReShade.log`；若日志出现 `WARNING: de-elevated launch failed`，说明当前环境无法取得桌面用户令牌，ReShade 在管理员令牌下可能不会加载。
