# FloatStage Releases

English | [简体中文](README.zh-CN.md)

Official public releases, `.dmg` installers, SHA-256 checksums, and release notes for **FloatStage for macOS** (Apple silicon, macOS 14.0 or later).

## Quick Links

- **Latest Release**: [Download Latest on GitHub](https://github.com/floatstage/releases/releases/latest) · [floatstage.com/download](https://floatstage.com/download)
- **All Releases & Changelogs**: [Browse All Releases](https://github.com/floatstage/releases/releases)
- **Hardware Support & Drivers**: [github.com/floatstage/drivers](https://github.com/floatstage/drivers)
- **Feedback & Bug Reports**: [floatstage.com/feedback](https://floatstage.com/feedback)

## Installation & First Launch

1. Open [Latest Release](https://github.com/floatstage/releases/releases/latest) and download the `.dmg` installer.
2. Drag `FloatStage.app` into your **Applications** folder.
3. For self-signed beta builds, right-click `FloatStage.app` and choose **Open**. If macOS blocks the launch, open **System Settings > Privacy & Security** and click **Open Anyway**.
4. Before connecting your AR glasses for the first time, turn off built-in 3DoF hover, stabilization, or follow modes on the glasses so they do not conflict with FloatStage.

## Verify Checksum (Optional)

Download both the `.dmg` and its matching `.dmg.sha256` file into the same folder, then run:

```sh
shasum -a 256 -c FloatStage-*.dmg.sha256
```

## Requirements

- Mac with Apple silicon (M1 or later)
- macOS 14.0 or later
