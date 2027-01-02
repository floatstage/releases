# FloatStage Releases

[English](#english) | [简体中文](#简体中文)

## English

Official public releases, `.dmg` installers, SHA-256 checksums, and release notes for **FloatStage for macOS** (Apple silicon, macOS 14.0 or later).

> **Looking for the `.dmg` installer?** Open **[Latest Release](https://github.com/floatstage/releases/releases/latest)** (or click **Releases** in the right sidebar) and expand **Assets** to download the `.dmg` file.

### Quick Links

- **Latest Release (`.dmg`)**: [Download Latest on GitHub](https://github.com/floatstage/releases/releases/latest) · [floatstage.com/download](https://floatstage.com/download)
- **All Releases & Changelogs**: [Browse All Releases](https://github.com/floatstage/releases/releases)
- **Hardware Support & Drivers**: [github.com/floatstage/drivers](https://github.com/floatstage/drivers)
- **Feedback & Bug Reports**: [floatstage.com/feedback](https://floatstage.com/feedback)

### Installation & First Launch

1. Open [Latest Release](https://github.com/floatstage/releases/releases/latest) and download the `.dmg` installer from **Assets**.
2. Drag `FloatStage.app` into your **Applications** folder.
3. For self-signed beta builds, right-click `FloatStage.app` and choose **Open**. If macOS blocks the launch, open **System Settings > Privacy & Security** and click **Open Anyway**.
4. Before connecting your AR glasses for the first time, turn off built-in 3DoF hover, stabilization, or follow modes on the glasses so they do not conflict with FloatStage.

### Verify Checksum (Optional)

Download both the `.dmg` and its matching `.dmg.sha256` file into the same folder, then run:

```sh
shasum -a 256 -c FloatStage-*.dmg.sha256
```

### Requirements

- Mac with Apple silicon (M1 or later)
- macOS 14.0 or later

---

## 简体中文

**FloatStage for macOS**（Apple 芯片，macOS 14.0 及以上）的官方公开版本发布仓库，提供 `.dmg` 安装包、SHA-256 校验值与完整更新日志。

> **安装包在哪里下载？** 请点开 **[GitHub 最新版本](https://github.com/floatstage/releases/releases/latest)**（或点击页面右侧栏的 **Releases**），展开底部 **Assets** 即可下载 `.dmg` 安装包。

### 常用入口

- **最新版本下载（`.dmg`）**：[GitHub 最新版本](https://github.com/floatstage/releases/releases/latest) · [官网下载页](https://floatstage.com/download)
- **全部历史版本与更新日志**：[查看全部 Releases](https://github.com/floatstage/releases/releases)
- **设备适配与开源驱动**：[github.com/floatstage/drivers](https://github.com/floatstage/drivers)
- **问题反馈与适配申请**：[floatstage.com/feedback](https://floatstage.com/feedback)

### 安装与首次打开

1. 前往 [GitHub 最新版本](https://github.com/floatstage/releases/releases/latest)，在 **Assets** 中下载最新的 `.dmg` 安装包。
2. 打开 `.dmg`，将 `FloatStage.app` 拖入「应用程序」文件夹。
3. 公测自签名版首次打开时，请在应用程序中右键 `FloatStage.app` 选择「打开」；如 macOS 提示无法验证开发者，前往「系统设置」>「隐私与安全性」，在底部点按「仍要打开」。
4. 首次连接 AR 眼镜前，请关闭眼镜自带的 3DoF 悬停、防抖或随行模式，以免与 FloatStage 空间渲染叠加产生重影。

### 校验安装包（可选）

将 `.dmg` 与同名的 `.dmg.sha256` 文件放在同一目录下，在终端执行：

```sh
shasum -a 256 -c FloatStage-*.dmg.sha256
```

### 运行环境

- 配备 Apple 芯片的 Mac（M1 及更新芯片）
- macOS 14.0 或更高版本
