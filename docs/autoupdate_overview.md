# 自动更新流程概览
Dolphin 的自动更新流程分散在多个文件中，本文概述整个更新流程。

## 通用说明：
* 更新器仅在 Windows 和 macOS 上受支持。
* 共有四种更新频率通道：Dev（每次提交都更新）、Beta（每年数次）、
  Stable（极少更新）和 Disabled（禁用）。
* 应用无法覆盖自身，因此由一个独立的应用负责实际更新 Dolphin 可执行文件及其他文件。
* 更新器应用自身也需要能被更新，因此它会创建一个副本，由该副本同时更新 Dolphin 和
  原更新器。Dolphin 每次启动时都会删除这个更新器副本（如果存在）。

## 类与文件的职责：
* AutoUpdateChecker（UICommon/AutoUpdate.h）：检查是否有可用更新。
    * 确认当前平台支持更新器，且更新未被禁用。
    * 从更新服务器获取新版本信息。
    * 复制更新器应用并启动该副本。
* Updater（DolphinQt/Updater.h）：充当 AutoUpdateChecker 与 Qt 之间的接口。
    * Dolphin 启动时派生一个后台线程，由它调用 AutoUpdateChecker。
    * 有可用更新时创建更新提示窗口。
    * 若用户选择立即更新，则关闭 Dolphin。
* MacUpdater/main.m 与 MacUpdater/AppDelegate.mm：macOS 更新器入口。
    * 将命令行参数转换为 vector\<string\> 并传给
      UpdaterCommon::RunUpdate()。
* WinUpdater/main.cpp：Windows 更新器入口。
    * 将命令行参数转换为 vector\<string\>。
    * 检查更新器对 Dolphin 可执行文件所在目录是否有写权限。若没有，则尝试以管理员权限
      重新启动自身（会弹出用户账户控制提示）。
    * 将参数向量传给 UpdaterCommon::RunUpdate()。
* UpdaterCommon/UpdaterCommon.cpp：执行实际的更新过程。
    * 管理更新器界面。
    * 从更新服务器获取当前版本和新版本的文件清单。
    * 计算两个版本之间的文件差异。
    * 下载并添加/替换已更改的文件，删除已移除的文件。
    * 校验文件哈希。
    * 如果用户选择了立即更新（而不是等 Dolphin 关闭后再开始更新），则在更新完成后
      重新启动 Dolphin。

## 更新流程：
* 更新检查有两种触发方式：
    * Dolphin 启动时（NoGUI 或批处理模式下除外）：
         * 在 main.cpp 中创建 Updater 实例并调用 start()，该方法继承自 QThread，
           会创建一个新线程在主线程之外执行检查。
         * QThread::start() 调用 run()，Updater 重写了该方法，进而调用
           AutoUpdateChecker::CheckForUpdate()。
    * 用户在主菜单中选择「帮助 -> 检查更新…」时：
         * 该菜单项执行回调 MenuBar::InstallUpdateManually()。
         * 更新通道的 Config 值会被备份到临时变量，然后被覆写为 "dev" 以强制检查
           最新版本。检查完成后恢复原来的 Config 值。
         * 随后调用 Updater::CheckForUpdate()，它再调用 AutoUpdateChecker::CheckForUpdate()。
* AutoUpdateChecker::CheckForUpdate() 检查所选通道是否有新版本可用。
    * 若没有，检查结束；如果是用户手动触发的，则返回 Updater::CheckForUpdate()，
      告知用户已是最新版本。
* 更新信息被传给 OnUpdateAvailable()，该方法由 Updater 重写。
* OnUpdateAvailable() 创建一个显示更新日志的窗口，询问用户是要立即更新、在 Dolphin
  关闭后更新、不更新，还是永不自动更新。
* 如果用户选择更新，则调用 AutoUpdateChecker::TriggerUpdate()。
* TriggerUpdate() 构造更新器进程的命令行参数，复制更新器可执行文件，然后在新进程中
  运行该副本。
* TriggerUpdate() 返回到 OnUpdateAvailable()。如果用户选择了立即更新，Dolphin 的
  主窗口会被关闭，Dolphin 进程随之结束。
* 更新器进程启动。
    * 在 macOS 上（从 MacUpdater/main.m 的 main() 开始）：
         * 检查进程是否收到命令行参数；若没有，则告知用户更新器不能直接启动并退出。
         * 调用 NSApplicationMain()，将控制权交给 MacUpdater/AppDelegate.mm 中定义的
           AppDelegate。
         * 命令行参数被转换为 vector\<string\> 并传给 UpdaterCommon.h 中的 RunUpdater()。
    * 在 Windows 上（从 WinUpdater/Main.cpp 的 wWinMain() 开始）：
         * 检查进程是否收到命令行参数；若没有，则告知用户更新器不能直接启动并退出。
         * 尝试在 Dolphin.exe 所在目录中打开 Updater.log。若失败，则检查该进程是否具有
           管理员权限。
             * 若没有，则尝试以管理员身份重新启动更新器，这会弹出用户账户控制提示。
             * 若用户拒绝了 UAC 提示，或更新器已具备管理员权限，则中止更新。
         * 将命令行参数转换为 vector\<string\> 并传给 UpdaterCommon.h 中的 RunUpdater()。
* RunUpdater() 解析并校验命令行参数，隐藏更新器界面，然后等待 Dolphin 进程退出。
* RunUpdater() 开始实际更新。
    * 从更新服务器获取当前版本和新版本的文件清单。
    * 解压清单并校验其签名。
    * 下载并添加/替换已更改的文件，删除已移除的文件。
    * 校验下载文件的哈希是否与清单一致。
* 如果用户选择了立即更新（而不是等 Dolphin 关闭后再开始更新），Dolphin 会重新启动。
* 作为 Dolphin 正常启动流程的一部分，更新器副本会被删除。
