# Hi Agent Auto 下载 · v0.2.0

**Hi Agent Auto** 是一款面向软件编程与工业工程（照明、PLC、配电柜、PCB/原理图）的桌面 AI Agent 工作台，内置多 Agent 协作内核、全栈代码工作台、SSH 远程与终端/CLI 集成，以及全平台在线自动更新。

> 这是**闭源分发仓库**：本仓库**仅存放各平台编译后的安装包、SHA-256 校验文件与在线更新清单，不含任何源代码**。

## 最新版本：v0.2.0

- **跨平台在线自动更新（macOS / Windows / Linux）**：内置 SHA-512 完整性校验、签名/格式防篡改检查、macOS 与 Linux AppImage 原子替换及启动失败自动回滚、Windows NSIS 官方安装向导无缝升级，支持 `latest`（稳定版）与 `beta`（测试版）双频道。
- **Agent 核心能力升级**：长会话上下文自动压缩、Checkpoint 回退与分支、多 Agent 子任务协作与 DAG 并行编排、结构化规划与浏览器自动化。
- **全栈代码与远程工作台**：内建文件树、Diff 审阅、Git 面板、多标签集成终端、SSH 远程工作区与无头 CLI/Skills 生态。
- **工业工程工作台**：覆盖照明、PLC（IEC 61131-3 ST / 仿真）、配电柜与 PCB/原理图工程审查与验证链路。

完整版本说明与历史版本请见 [Releases](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/latest)。

## 直接下载（v0.2.0）

| 系统 / 架构 | 安装包 | 大小 | 说明 |
| --- | --- | --- | --- |
| macOS（Apple Silicon M1–M4） | [desktop-agent-0.2.0-arm64.dmg](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.2.0/desktop-agent-0.2.0-arm64.dmg) | 170 MB | 推荐首次安装（拖拽至「应用程序」） |
| macOS（Apple Silicon 压缩包） | [desktop-agent-0.2.0-arm64.zip](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.2.0/desktop-agent-0.2.0-arm64.zip) | 170 MB | 便携解压 / 应用内自动更新包 |
| macOS（Intel x64） | [desktop-agent-0.2.0-x64.dmg](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.2.0/desktop-agent-0.2.0-x64.dmg) | 177 MB | 推荐首次安装 |
| macOS（Intel x64 压缩包） | [desktop-agent-0.2.0-x64.zip](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.2.0/desktop-agent-0.2.0-x64.zip) | 177 MB | 便携解压 / 应用内自动更新包 |
| Windows 10/11（x64 安装版） | [desktop-agent-0.2.0-win-x64-setup.exe](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.2.0/desktop-agent-0.2.0-win-x64-setup.exe) | 155 MB | **推荐**，支持应用内一键下载并自动更新 |
| Windows 10/11（x64 便携版） | [desktop-agent-0.2.0-win-x64-portable.exe](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.2.0/desktop-agent-0.2.0-win-x64-portable.exe) | 155 MB | 免安装绿色版（升级需手动替换） |
| Linux（x86_64 AppImage） | [desktop-agent-0.2.0-x86_64.AppImage](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.2.0/desktop-agent-0.2.0-x86_64.AppImage) | 169 MB | 通用免依赖包，支持应用内原子替换更新 |
| 校验清单 | [SHA256SUMS.txt](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.2.0/SHA256SUMS.txt) | < 1 KB | 全部安装包与更新清单的 SHA-256 校验值 |

### 校验下载文件完整性

- **macOS**：`shasum -a 256 -c SHA256SUMS.txt --ignore-missing`（或 `shasum -a 256 desktop-agent-0.2.0-arm64.dmg` 与 `SHA256SUMS.txt` 逐字比对）
- **Linux**：`sha256sum -c SHA256SUMS.txt --ignore-missing`
- **Windows (PowerShell)**：`Get-FileHash .\desktop-agent-0.2.0-win-x64-setup.exe -Algorithm SHA256`

## 安装指南

### macOS

1. Apple 芯片（M1–M4）下载 `desktop-agent-0.2.0-arm64.dmg`，Intel 芯片下载 `desktop-agent-0.2.0-x64.dmg`。
2. 双击打开 DMG，将 **Hi Agent Auto** 拖入「应用程序（Applications）」文件夹（升级旧版时选择替换）。
3. 本版本暂未经过 Apple 公证：首次打开请前往「应用程序」**右键 → 打开**；若系统提示“已损坏”或无法验证开发者，可在终端运行：
   ```bash
   xattr -dr com.apple.quarantine "/Applications/Hi Agent Auto.app"
   ```
4. 后续版本支持在应用内 **设置 → 关于与更新** 中一键下载、校验、原子替换并重启。

### Windows

1. 推荐下载 `desktop-agent-0.2.0-win-x64-setup.exe` 双击安装（支持自定义安装路径，后续支持应用内自动更新）。
2. 当前安装包尚未配备商业代码签名证书，SmartScreen 可能提示“Windows 已保护你的电脑”。核对 `SHA256SUMS.txt` 无误后，点击 **更多信息 → 仍要运行** 即可。

### Linux（AppImage）

```bash
chmod +x desktop-agent-0.2.0-x86_64.AppImage
./desktop-agent-0.2.0-x86_64.AppImage
```

若系统未安装 FUSE（如部分容器环境），请使用 `APPIMAGE_EXTRACT_AND_RUN=1 ./desktop-agent-0.2.0-x86_64.AppImage`。将 AppImage 置于用户私有可写目录（如 `~/Applications/`）即可在应用内自动更新并支持失败回滚。

## 数据与隐私

- 本地配置、记忆与会话数据保存在本机 `~/.desktop-agent/`，不会被主动上传至发布服务器。
- 在线更新仅向本仓库 Releases（或您自行配置的 `HI_AGENT_MIRROR_BASE` 镜像）请求更新清单与安装包，并执行强制 HTTPS 与 SHA-512 完整性验证。

---

## English

**Hi Agent Auto** is a closed-source desktop AI agent workbench for software engineering and industrial engineering (lighting, PLC, cabinet, and PCB/schematic workflows), with built-in cross-platform online auto-updates for macOS, Windows, and Linux.

This repository hosts **compiled installers, SHA-256 checksums, and update feed manifests only** — no source code is published here. Download the latest binaries from [Releases](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/latest) and verify against `SHA256SUMS.txt`.
