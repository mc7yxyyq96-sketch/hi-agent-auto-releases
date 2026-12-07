# Hi Agent Auto 下载 · v0.3.0

**Hi Agent Auto** 是一款面向软件编程与工业工程（照明、PLC、配电柜、PCB/原理图）的桌面 AI Agent 工作台，内置多 Agent 协作内核、全栈代码工作台、SSH 远程与终端/CLI 集成、全平台在线自动更新，以及 **V3 Fortress 六层防逆向 / 防篡改 / 防扒闭源加固体系**。

> 这是**闭源分发仓库**：本仓库**仅存放各平台编译后的安装包、SHA-256 校验文件与在线更新清单，不含任何源代码**。

## 最新版本：v0.3.0（V3 Fortress 闭源加固版）

- **V3 Fortress 原生 C++ 二进制护盾（`da_shield.node`，macOS / Windows / Linux 原生编译）**：每次构建生成独立 256-bit 种子与 8 路内存屏障白盒重构表，内嵌独立常量时间 SHA-256 / HMAC-SHA256 / HKDF-SHA256 / AES-256-GCM，密钥永不进入 JS 内存；C++ 原生 OS I/O 直读 `app.asar` 并验证代码绑定 + 宿主 Electron Fuses 熔断哨兵，篡改任意 1 字节即触发密钥雪崩拒绝启动。
- **Electron V8 Ignition 字节码封装（`DAE2`）+ 多态 AST 字符串保险库**：主进程经近 7 万处字符串 AST 加密混淆与反美化投毒保护后，由各平台原生 Electron V8 急切编译为二进制字节码并加密封装（零主进程 JS 源码落盘）。
- **跨平台内核反调试 / 反 Frida / 持续看门狗 + 渲染端防扒**：覆盖 macOS（`ptrace` / `sysctl` / Mach 异常端口 / `_dyld`）、Linux（`prctl` / `procfs` / Landlock）、Windows（`ThreadHideFromDebugger` / `NtQueryInformationProcess` / DLL 扫描），运行期随机周期持续巡检，渲染端强制 `Cache-Control: no-store` 与 DevTools 封锁，全平台 S1–S6 静态门禁全通过。
- **跨平台在线自动更新（macOS / Windows / Linux）**：内置 SHA-512 完整性校验、签名/格式防篡改检查、macOS 与 Linux AppImage 原子替换及启动失败自动回滚、Windows NSIS 官方安装向导无缝升级，支持 `v0.2.0` 直接应用内在线升级至 `v0.3.0`。

完整版本说明与历史版本请见 [Releases](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/latest)。

## 直接下载（v0.3.0）

| 系统 / 架构 | 安装包 | 大小 | 说明 |
| --- | --- | --- | --- |
| macOS（Apple Silicon M1–M4） | [desktop-agent-0.3.0-arm64.dmg](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.3.0/desktop-agent-0.3.0-arm64.dmg) | 155 MB | 推荐首次安装（原生 Clang C++ 护盾 + V8 字节码 `DAE2`） |
| macOS（Apple Silicon 压缩包） | [desktop-agent-0.3.0-arm64.zip](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.3.0/desktop-agent-0.3.0-arm64.zip) | 155 MB | 便携解压 / 应用内自动更新包 |
| macOS（Intel x64） | [desktop-agent-0.3.0-x64.dmg](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.3.0/desktop-agent-0.3.0-x64.dmg) | 178 MB | 推荐首次安装（原生 Clang x64 C++ 护盾 + 多态加密） |
| macOS（Intel x64 压缩包） | [desktop-agent-0.3.0-x64.zip](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.3.0/desktop-agent-0.3.0-x64.zip) | 178 MB | 便携解压 / 应用内自动更新包 |
| Windows 10/11（x64 绿色压缩包） | [desktop-agent-0.3.0-win-x64.zip](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.3.0/desktop-agent-0.3.0-win-x64.zip) | 185 MB | **Edge 首选推荐**，无 NSIS 自解压壳，解压后直接运行 `Hi Agent Auto\Hi Agent Auto.exe` |
| Windows 10/11（x64 安装版压缩包） | [desktop-agent-0.3.0-win-x64-setup.zip](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.3.0/desktop-agent-0.3.0-win-x64-setup.zip) | 139 MB | 安装向导压缩包，解压后双击 `setup.exe` 安装，支持应用内自动更新 |
| Windows 10/11（x64 安装版直链） | [desktop-agent-0.3.0-win-x64-setup.exe](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.3.0/desktop-agent-0.3.0-win-x64-setup.exe) | 139 MB | 原生 MSVC C++ 护盾 + V8 字节码 `DAE2`，支持应用内自动更新 |
| Windows 10/11（x64 便携版直链） | [desktop-agent-0.3.0-win-x64-portable.exe](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.3.0/desktop-agent-0.3.0-win-x64-portable.exe) | 139 MB | 单文件免安装版（原生 MSVC C++ 护盾 + V8 字节码 `DAE2`） |
| Linux（x86_64 AppImage） | [desktop-agent-0.3.0-x86_64.AppImage](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.3.0/desktop-agent-0.3.0-x86_64.AppImage) | 153 MB | 原生 GCC C++ 护盾 + V8 字节码 `DAE2` + Landlock，支持应用内原子替换 |
| 校验清单 | [SHA256SUMS.txt](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.3.0/SHA256SUMS.txt) | < 1 KB | 全部安装包与更新清单的 SHA-256 校验值 |

### 校验下载文件完整性

- **macOS**：`shasum -a 256 -c SHA256SUMS.txt --ignore-missing`（或 `shasum -a 256 desktop-agent-0.3.0-arm64.dmg` 与 `SHA256SUMS.txt` 逐字比对）
- **Linux**：`sha256sum -c SHA256SUMS.txt --ignore-missing`
- **Windows (PowerShell)**：`Get-FileHash .\desktop-agent-0.3.0-win-x64.zip -Algorithm SHA256`

## 安装指南

### macOS

1. Apple 芯片（M1–M4）下载 `desktop-agent-0.3.0-arm64.dmg`，Intel 芯片下载 `desktop-agent-0.3.0-x64.dmg`。
2. 双击打开 DMG，将 **Hi Agent Auto** 拖入「应用程序（Applications）」文件夹（升级旧版时选择替换）。
3. 本版本暂未经过 Apple 公证：首次打开请前往「应用程序」**右键 → 打开**；若系统提示“已损坏”或无法验证开发者，可在终端运行：
   ```bash
   xattr -dr com.apple.quarantine "/Applications/Hi Agent Auto.app"
   ```
4. 后续版本支持在应用内 **设置 → 关于与更新** 中一键下载、校验、原子替换并重启。

### Windows

1. **推荐优先下载 `.zip` 压缩包**：
   - `desktop-agent-0.3.0-win-x64.zip`：完整解压版（不含 NSIS 自解压壳，规避 Edge / Defender 对未签名 `.exe` 的误拦），解压后直接双击 `Hi Agent Auto\Hi Agent Auto.exe` 启动。
   - `desktop-agent-0.3.0-win-x64-setup.zip`：标准安装向导压缩包，解压后双击 `desktop-agent-0.3.0-win-x64-setup.exe` 安装（支持自定义安装路径与应用内自动更新）。
2. **若 Edge 浏览器提示“无法下载 - 出现问题。请重试，或联系你的组织。”**：
   - 原因是未签名的 `.exe` 直链触发了 Edge SmartScreen / Windows Attachment Manager 或公司/学校账号的下载策略拦截。
   - 请改下载上方 `.zip` 压缩包，或直接在 **PowerShell / 终端** 运行以下命令下载并自动校验 SHA-256：
     ```powershell
     curl.exe -fL -o desktop-agent-0.3.0-win-x64.zip https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/download/v0.3.0/desktop-agent-0.3.0-win-x64.zip
     Get-FileHash .\desktop-agent-0.3.0-win-x64.zip -Algorithm SHA256
     ```
     （校验值应与 `SHA256SUMS.txt` 中 `44B03AD03D42AB9CFA7CB3C37093EA8B3DA0E3603926070DF096F7D42DF06B8E` 一致）
   - 若为个人电脑仍被 Edge 拦截，可访问 `edge://policy` 检查是否残留组织策略，或在 `edge://settings/privacy` 中临时关闭 Microsoft Defender SmartScreen 后重试。
3. 当前安装包尚未配备商业代码签名证书，首次运行 SmartScreen 可能提示“Windows 已保护你的电脑”。核对 `SHA256SUMS.txt` 无误后，点击 **更多信息 → 仍要运行** 即可。

### Linux（AppImage）

```bash
chmod +x desktop-agent-0.3.0-x86_64.AppImage
./desktop-agent-0.3.0-x86_64.AppImage
```

若系统未安装 FUSE（如部分容器环境），请使用 `APPIMAGE_EXTRACT_AND_RUN=1 ./desktop-agent-0.3.0-x86_64.AppImage`。将 AppImage 置于用户私有可写目录（如 `~/Applications/`）即可在应用内自动更新并支持失败回滚。

## 数据与隐私

- 本地配置、记忆与会话数据保存在本机 `~/.desktop-agent/`，不会被主动上传至发布服务器。
- 在线更新仅向本仓库 Releases（或您自行配置的 `HI_AGENT_MIRROR_BASE` 镜像）请求更新清单与安装包，并执行强制 HTTPS 与 SHA-512 完整性验证。

---

## English

**Hi Agent Auto** is a closed-source desktop AI agent workbench for software engineering and industrial engineering (lighting, PLC, cabinet, and PCB/schematic workflows), hardened with the **V3 Fortress 6-layer anti-reverse / anti-tamper / anti-scrape shield** and built-in cross-platform online auto-updates for macOS, Windows, and Linux.

This repository hosts **compiled installers, SHA-256 checksums, and update feed manifests only** — no source code is published here. Download the latest binaries from [Releases](https://github.com/mc7yxyyq96-sketch/hi-agent-auto-releases/releases/latest) and verify against `SHA256SUMS.txt`.
