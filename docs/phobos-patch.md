# 心灵终结 3.3.6 — Phobos 0.4.0.2 + SyringeEx 0.1.0.4 独立补丁

打包日期：2026-12-28  
适用目录：`D:\Mental Omega`（MO 3.3.6 根目录）

> 这是三份独立补丁中的第 **3** 份，**只包含 Phobos 0.4.0.2 与所需的 SyringeEx 0.1.0.4**。
> 不包含 VERA20k 引擎、ReShade 64 位插件、包装器，也**不修改** `Resources\ClientDefinitions.ini` 或其他启动配置，可单独安装，也可与已有 VERA/ReShade 补丁共存。
>
> 另外两份：第 1 份 `VERA20k-MO3-CNCNet-Patch.zip`（VERA20k 本体）、第 2 份 `MO3-ReShade-6.9.1-64bit-Patch.zip`（64 位 ReShade）。

## 安装步骤

1. 完全退出 MO 客户端和游戏。
2. 将本压缩包内的全部文件直接解压到 MO 根目录，覆盖同名文件：
   - `Phobos.dll`（更新为 0.4.0.2）
   - `Phobos.pdb`（对应 0.4.0.2 的符号文件）
   - `Syringe.exe`（更新为 SyringeEx 0.1.0.4）
3. 无需修改启动器配置，也无需运行任何 cmd/安装程序。本包不会把启动目标改成 VERA，也不会覆盖 `ClientDefinitions.ini`、`ReShade.ini`、`d3d9.dll` 等文件。

更新后：
- 走**原版 32 位** MO 路径（官方启动器恢复指向 `gamemd.exe`、由 `Syringe.exe` 注入 `Ares.dll` + `Phobos.dll`）时，会使用新的 Phobos 0.4.0.2 + SyringeEx 0.1.0.4；
- 走 **VERA20k 64 位**路径时，VERA 是独立重写引擎，**不会加载 32 位 `Phobos.dll`，也不会运行 SyringeEx**。这是引擎性质决定的，不是本补丁安装失败。Phobos 的功能只在原版 gamemd 路径生效。

## 版本与文件

| 文件 | 版本/说明 | 大小（字节） | SHA-256 |
| --- | --- | ---: | --- |
| `Phobos.dll` | Phobos 0.4.0.2（最新 GH release） | 1,064,960 | `7B8C37E1B82E2296E4DBABD2F00C7B53B9D52590E021684FAFADDAE32218FC85` |
| `Phobos.pdb` | 0.4.0.2 对应 PDB | 23,498,752 | `0447B4F9AD07DA5F4F407D48B907CE3DBD66DEA8BD1586399F10913D97288983` |
| `Syringe.exe` | SyringeEx 0.1.0.4 | 1,127,424 | `CDA64BE81B86D99EBEFA4FE21B54BF71158F639F9F4BAA9B3C92D9DE5F22B972` |

完整文件校验见 `SHA256SUMS.txt`。上述文件替换了原 MO 3.3.6 自带的旧 Phobos 0.3.0.1（2024-01-03，616,960 bytes）和旧 Syringe 0.7.3.0（326,144 bytes）。

## 验证情况与边界

已在本机验证：
- `Syringe.exe` 版本为 **SyringeEx 0.1.0.4**；`syringe.log` 显示其识别并加载了 `Ares.dll`、`Phobos.dll`、`cncnet5.dll`，完成注入流程；
- 用 SyringeEx 直接以官方参数启动原版 `gamemd.exe` 时，进程能够启动；但未经过 MO 官方客户端的完整原始对局流程。
- 0.4.0.2 是 Phobos 仓库最新 release（2026-01-28），官方安装说明要求新版 Phobos 使用 SyringeEx 0.1.0.2+，因此本包同时附带 0.1.0.4 注入器。

未验证/注意事项：
- `Phobos` 0.4.x 相对 MO 自带的 0.3.0.1 有规则/钩子层面变化；直接命令行启动原版 gamemd 会出现 MO 的“仅支持 CnCNet 5”提示框并以退出码 1 结束。通过 MO 官方客户端进入原版 32 位完整战役/遭遇战的流程未做自动化点击验证；如需测试原版路径，可在安装前备份并切回原版 `ClientDefinitions.ini` 后用官方客户端启动。
- 在 VERA20k 路径下不加载 Phobos，Phobos 的更新不会给 VERA 增加功能；VERA 内置作弊面板属于 VERA 自身配置，与本包无关。
- 若原版 MO 模式因 Phobos 版本变化出现异常，请按下方回退。

## 回退

本机旧文件备份在工作区（不在本压缩包内）：
- `...\agent\mo-updates\backup-original-2026-12-28\Phobos.dll`（0.3.0.1，616,960 bytes）
- `...\agent\mo-updates\backup-original-2026-12-28\Phobos.pdb`
- `...\agent\mo-updates\backup-original-2026-12-28\Syringe.exe`（0.7.3.0，326,144 bytes）

将这三个旧文件复制回 MO 根目录覆盖即可回退。如没有备份，也可通过重新安装/校验 MO 3.3.6 原始文件恢复。

## 来源与许可

- Phobos：<https://github.com/Phobos-developers/Phobos>，release `v0.4.0.2`，GPL-3.0（见 `Licenses\GPL-3.0-Phobos.txt`）。
- SyringeEx：<https://github.com/Phobos-developers/SyringeEx>，release `v0.1.0.4`，LGPL-3.0（见 `Licenses\LGPL-3.0-SyringeEx.txt`）。
- 本包只含上述 32 位扩展/注入器与许可文件，不包含任何 Mental Omega 游戏资产、VERA20k、ReShade 或加载器。
