# 如何搭建 Android 开发环境

如果你想为 Android 项目做贡献，但还没有搭好开发环境，请按本文档的步骤操作。

## 前置条件

* [Android Studio](https://developer.android.com/studio/)

如果尚未安装，请用默认选项安装 Android Studio。

## 配置 Android Studio

1. 在 Android Studio 中打开 `Source/Android` 项目，等待后台任务全部结束，Android Studio 会自动下载所需的 SDK 组件和工具链。
2. 点击锤子图标，或使用 **Build > Assemble 'app' Run Configuration** 编译 `:app` 模块；随后选择 **Build > Generate App Bundles or APKs > Generate APKs**，APK 会生成在 `Source/Android/app/build/outputs/apk`。

## 导入 Dolphin 代码风格

项目维护了一份自定义的 IntelliJ/Android Studio 风格配置，用于保持 Java 和 Kotlin 代码格式一致。

* 打开 **File > Settings > Editor > Code Style**（macOS 上为 **Android Studio > Settings > Editor > Code Style**）。
* 点击齿轮图标，选择 **Import Scheme**。
* 从仓库中选择 `Source/Android/code-style-java.xml`。
* 确认选中了 Dolphin-Java。

## 提交 pull request 前格式化代码

在提交或发起 pull request 之前，请重新格式化你修改过的 Java 或 Kotlin 文件：

* 在选中 Dolphin 代码风格的前提下，使用 **Code > Reformat Code**（或按 `Ctrl+Alt+L`／macOS 上的 `⌥⌘L`）。
* 每次编辑后都重新格式化一次，让空格、import 和换行风格与项目其余部分保持一致。

## 从命令行编译

命令行用户可以执行 `cd Source/Android`，然后运行 `gradlew <任务名>`。其中 `gradlew assemble` 会同时构建应用的 debug 和 release 版本（产物位于 `Source/Android/app/build/outputs/apk`）。
