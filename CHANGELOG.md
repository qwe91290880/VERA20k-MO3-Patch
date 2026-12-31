# 更新记录

## 2026-12-29

- ReShade 补丁：修正 `ReShadePreset.ini` 的 CnCUIskip 预设。启用顺序改为 `UI_Before@CnCUIskip.fx` 第一、`UI_After@CnCUIskip.fx` 最后，并设置 `Isolate_UI=1`，保护右侧侧栏不被 Bloom/HDR/锐化等效果处理。更新 `MO3-ReShade-6.9.1-64bit-Patch.zip`（SHA-256 `8DC2FC6F7358D6BB2BAC767178592FB0CC9636123747682474AD268AEDCA720E`）。
- CNCNET 基础补丁：`VERA20k-MO-Loader.exe` v1.2.0.0 过滤客户端兼容层注入的 `__COMPAT_LAYER`，修复去提权启动返回 Win32 740 的问题；验证管理员场景下本地 ReShade 6.9.1 正常加载，并同步客户端分辨率/窗口设置。

## 2026-12-28

- 首次打包：VERA20k × MO 3.3.6 便携包（VERA20k v0.5.3）、CnCNet 中文/作弊面板/启动适配基础补丁、ReShade 6.9.1 本地 Vulkan 层补丁（修复后的 2026-12-29 版本见上）、Phobos 0.4.0.2 + SyringeEx 0.1.0.4 补丁。
