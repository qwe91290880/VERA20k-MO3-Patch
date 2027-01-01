# 更新记录

## 2027-01-01

- CNCNET 基础补丁 v1.4.0.0：修复“2K 无边框窗口仍是错误分辨率”。根因是 VERA 的 `Zoom::Auto` 在 2560×1440 下选择 200%，实际战斗源帧为 1280×720 后放大铺满窗口。加载器新增运行期环境变量 `VERA20K_MO_ZOOM=100`；VERA 仅在本次由 CnCNet 加载器启动、且 `VERA.INI` 保存的缩放为“自动”时把缩放解析为 100%，不把 100 写回配置文件，独立启动仍为自动。实测 2K 无边框选项页显示 `100% (2560x1440)`、surface `2560x1440`，以管理员权限 `-SPAWN` 进入遭遇战通过，直接启动显示 `自动 (1280x720)`。
- 同时更新 `VERA20k.exe`（源码补丁新增运行时缩放处理，18 个文件）、加载器源码与 `VERA20k-MO-Loader.exe` 到 v1.4.0.0，并更新随包说明与校验。`VERA20k-MO3-CNCNet-Patch.zip`（89,052,632 字节，SHA-256 `EB3E56004C9381CF1C88A707DB65D3E8F2D52A9FED67F14C149BEA1B9434F479`）。

## 2026-12-31

- CNCNET 基础补丁：`VERA20k-MO-Loader.exe` 升级到 v1.3.0.0，修复使用 CnC_DDraw 渲染器时全屏/窗口模式失效和分辨率异常。加载器现在读取 `Resources\Renderers.ini`，对 CnC_DDraw 读取 `ddraw.ini [ddraw]` 的 `windowed` / `border`（边框键反义），对 DxWnd 读取 `dxwnd.ini [DxWnd]` 的 `RunInWindow` / `NoWindowFrame`，其他渲染器仍回退 `RA2MO.ini [Video]`；分辨率继续取 `RA2MO.ini` 的 `ScreenWidth` / `ScreenHeight`，并在日志增加 `Video source:` 行。实机验证 2560×1440 窗口带边框、1600×900 无边框窗口、1600×900 独占全屏均与所选分辨率一致；隔离矩阵 13 项通过。更新 `VERA20k-MO3-CNCNet-Patch.zip`（89,078,404 字节，SHA-256 `D81C0FA7BFB7349FA291E5443F14D25BF66B3B939FDF083A18CCB2CBDF9D6CB9`）。

## 2026-12-29

- ReShade 补丁：修正 `ReShadePreset.ini` 的 CnCUIskip 预设。启用顺序改为 `UI_Before@CnCUIskip.fx` 第一、`UI_After@CnCUIskip.fx` 最后，并设置 `Isolate_UI=1`，保护右侧侧栏不被 Bloom/HDR/锐化等效果处理。更新 `MO3-ReShade-6.9.1-64bit-Patch.zip`（SHA-256 `8DC2FC6F7358D6BB2BAC767178592FB0CC9636123747682474AD268AEDCA720E`）。
- CNCNET 基础补丁：`VERA20k-MO-Loader.exe` v1.2.0.0 过滤客户端兼容层注入的 `__COMPAT_LAYER`，修复去提权启动返回 Win32 740 的问题；验证管理员场景下本地 ReShade 6.9.1 正常加载，并同步客户端分辨率/窗口设置。

## 2026-12-28

- 首次打包：VERA20k × MO 3.3.6 便携包（VERA20k v0.5.3）、CnCNet 中文/作弊面板/启动适配基础补丁、ReShade 6.9.1 本地 Vulkan 层补丁（修复后的 2026-12-29 版本见上）、Phobos 0.4.0.2 + SyringeEx 0.1.0.4 补丁。
