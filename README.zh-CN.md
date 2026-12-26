[English](README.md) | **简体中文**

# PaperDownloadManager (PDM)

如果 PDM 对你有用，欢迎到 [仓库主页](https://github.com/ccxx48/PaperDownloadManager) 右上角点个 **Star**，这能让更多人发现它。
[![GitHub stars](https://img.shields.io/github/stars/ccxx48/PaperDownloadManager?style=social)](https://github.com/ccxx48/PaperDownloadManager)

用 Rust 编写的原生 Windows 下载管理器：内置八种可切换的界面语言，支持多线程分块下载、断点续传、全局限速，任务列表在重启后依然保留。单一可执行文件，无需安装程序、无需运行时、不依赖 DLL，不写注册表、不装服务、不上报遥测数据。

## 下载

**最新版本：<https://github.com/ccxx48/PaperDownloadManager/releases/latest>**

在 Release 页面的 **Assets** 里下载 `PDM-Release.zip`，解压后双击 `PDM.exe` 即可。压缩包内含 `UserGuide.txt`、`Uninstall.bat` 和 `SHA256.txt`。

需要 64 位 Windows 10 / 11。云母（Mica）窗口材质要求 Windows 11 22H2 或更新版本、且系统开启「透明效果」；不满足时自动回退为不透明深色窗口，功能不受影响。

## 功能

- 多线程分块下载（1–96 线程），运行中可即时调整线程数；当 CDN 把 Range 请求排队导致变慢时，仅对当前任务自动降低并发数。
- 断点续传；任务列表与进度在重启后保留。
- 令牌桶全局限速，从任务第一秒起生效；暂停期间用时定住。
- 平滑处理后的速度曲线，以及底部带一条精确 2px 实际进度线的详细信息视图。
- 八种界面语言：中文、英语、日语、法语、意大利语、德语、西班牙语、韩语。
- 云母材质一次性合成，无黑闪；窗口过程只投递命令，因此无效链接不会弹出阻塞式对话框。

**0.8.0 不支持磁力链接。** 项目只定义了类型化的 BT 后端边界，并未附带 DHT、Tracker、Peer Wire 或分片校验实现。这是有意为之：本产品是零依赖的单文件程序。

## 校验与未签名说明

本程序**未做 Authenticode 代码签名**。首次运行时 SmartScreen 或杀毒软件可能提示「未知发布者」。这既不代表文件有害，也不代表文件安全；真正有效的确认依据是：只从本仓库的 Releases 获取文件，并核对其 SHA-256 与页面公布的值一致。

核对方式（PowerShell）：

```powershell
Get-FileHash .\PDM.exe -Algorithm SHA256
```

每个 Release 都附带 `SHA256SUMS.txt`，并在说明里写明压缩包与 exe 两个哈希。出现 SmartScreen 提示时选「更多信息 → 仍要运行」，**不要**关闭系统防护。

## 程序会做什么

- 读取剪贴板，仅用于自动粘贴以 `http(s)://` 开头的链接；不上传、不保存剪贴板内容。
- 向用户输入的链接发起 HTTP/HTTPS 连接。
- 在 `%APPDATA%\PDM\` 下写入 `settings.ini`、`tasks.dat` 和英文 `log.txt`；临时文件使用 `.pdmpart` 和 `.pdmmeta` 后缀。
- 不写注册表、不装服务或驱动、不上报遥测数据。

排错时按 `Win + R` 输入 `%APPDATA%\PDM\log.txt`：末尾 10 行含 `CMD <name> begin/end` 阶段标记，可把卡死定位到某一条命令；另有 `Stalled task` / `Concurrency reduced` 行用于记录慢速 CDN。

## 卸载

运行解压目录中的 `Uninstall.bat` 并确认。它会关闭正在运行的程序，删除 `PDM.exe` 与 `%APPDATA%\PDM\`，随后清理包内文档和脚本自身。已下载的文件位于你设置的下载目录，不受影响。手动删除上述两项效果相同。

## 仓库内容

本仓库提供编译好的发布包与用户文档。Rust 源码、`BUILD.md`、`DevNotes.md` 和 `SelfCheckReport.md` 面向开发者；早期的 C/Win32 版本归档在 `legacy/`，仅供对照。

未附开源许可证。请仅用于下载你有权获取的内容。
