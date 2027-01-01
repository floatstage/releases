# FloatStage Releases

Public release notes and version archive for **FloatStage for macOS** (Apple silicon, macOS 14.0 or later).  
**FloatStage for macOS**（Apple 芯片，macOS 14.0 及以上）的公开更新日志与版本记录。

## Current Release / 当前版本

- **Version / 版本**: `v0.3.0` (Closed Beta / 封闭内测)
- **Closed Beta installer SHA-256 / 封闭内测安装包 SHA-256** (2027-01-01):
  `e581d8ba1ef931ac8b619f7a9bac65ec27e45ef0442c6ed2beff00d503346d00`
- **Download & Beta Invitations / 下载与内测申请**: [floatstage.com/download](https://floatstage.com/download)
- **Update Feed / 版本检查接口**: [floatstage.com/version.json](https://floatstage.com/version.json)

## Distribution Note (Closed Beta) / 内测期分发说明

During Closed Beta, this repository publishes **release notes and installer checksums**. Beta builds and invitations are distributed in batches via [floatstage.com/download](https://floatstage.com/download) and `support@floatstage.com`. Public `.dmg` installers and SHA-256 checksums will be published here starting with the notarized public beta.

封闭内测期间，本仓库发布**版本更新日志与安装包 SHA-256 校验值**，内测安装包与邀请码通过 [floatstage.com/download](https://floatstage.com/download) 及 `support@floatstage.com` 分批发放；待公测版本完成 Apple 公证后，将在此同步提供 `.dmg` 安装包与 SHA-256 校验值。

## Changelog / 更新日志

### `v0.3.0` — Closed Beta / 封闭内测

- Multi-display and curved spatial workspace for macOS and USB-C AR glasses.  
  面向 macOS 与 USB-C AR 眼镜的空间多屏与曲面工作台。
- One-click Privacy Mode with disconnect protection.  
  一键隐私模式与拔镜断连保护。
- 3DoF head-tracking support (RayNeo) with recenter and spatial zoom controls.  
  支持 3DoF 头部追踪（RayNeo），提供画面回正与空间缩放控制。
- Built-in update checker (`version.json`), offline Pioneer license activation, and bilingual English/Chinese interface.  
  内置轻量检查更新（`version.json`）、离线先行者许可证激活及中英双语界面。

#### 2027-01-01 Closed Beta fixes / 元旦封板修复

- Fixed recording startup for multi-display and ultrawide curved workspaces.<br>
  修复多屏及超宽曲面工作台录屏的首帧超时。
- Improved display recovery when using the quit shortcut with Privacy Mode enabled.<br>
  改善隐私模式下通过快捷键退出时的屏幕恢复。
- Fixed window rescue while the glasses are connected.<br>
  修复眼镜连接时收回全部窗口失效的问题。
- Improved shake-to-recall for the cursor across displays.<br>
  改善跨屏晃动召回鼠标。
- Improved update messaging in About and clarified the spatial zoom instructions in Quick Start.<br>
  优化关于页的更新提示和快速上手中的空间缩放说明。
