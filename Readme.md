# Dolphin —— GameCube 与 Wii 模拟器

[主页](https://dolphin-emu.org/) | [项目源码](https://github.com/dolphin-emu/dolphin) | [Buildbot](https://dolphin.ci/) | [论坛](https://forums.dolphin-emu.org/) | [Wiki](https://wiki.dolphin-emu.org/) | [GitHub Wiki](https://github.com/dolphin-emu/dolphin/wiki) | [问题追踪](https://bugs.dolphin-emu.org/projects/emulator/issues) | [代码风格](https://github.com/dolphin-emu/dolphin/blob/master/Contributing.md) | [Transifex 翻译页](https://app.transifex.com/dolphinemu/dolphin-emu/dashboard/) | [统计](https://mon.dolphin-emu.org/)

Dolphin 是一款可在 Windows、Linux、macOS 以及较新的 Android 设备上运行
GameCube 和 Wii 游戏的模拟器。它基于 GNU 通用公共许可证第 2 版及更高版本
（GPLv2+）的条款发布。

使用 Dolphin 之前，请先阅读[常见问题](https://dolphin-emu.org/docs/faq/)。

## 系统需求

### 桌面端

* 操作系统
    * Windows（10 1903 或更高版本）。
    * Linux。
    * macOS（11.0 Big Sur 或更高版本）。
    * 除 Linux 之外的类 Unix 系统未获官方支持，但可能可以运行。
* 处理器
    * 支持 SSE2 的 CPU。
    * 强烈建议使用较新的 CPU（3 GHz 双核，2008 年之后的产品）。
* 显卡
    * 一台较新的显卡（支持 Direct3D 11.1 / OpenGL 3.3）。
    * 推荐支持 Direct3D 11.1 / OpenGL 4.4 的显卡。

### Android

* 操作系统
    * Android（7.0 Nougat 或更高版本）。
* 处理器
    * 支持 64 位应用的处理器（ARMv8 或 x86-64）。
* 显卡
    * 支持 OpenGL ES 3.0 或更高版本的 GPU。实际性能受[驱动质量](https://dolphin-emu.org/blog/2013/09/26/dolphin-emulator-and-opengl-drivers-hall-fameshame/)影响极大。
    * 推荐使用支持桌面级标准 OpenGL 特性的 GPU，以获得最佳性能。

Dolphin 只能安装在满足上述要求的设备上。在不支持的设备上尝试安装会失败并提示错误。

## 构建

你可以在对应操作系统的 wiki 页面找到构建说明：

* [Windows](https://github.com/dolphin-emu/dolphin/wiki/Building-for-Windows)
* [Linux](https://github.com/dolphin-emu/dolphin/wiki/Building-for-Linux)
* [macOS](https://github.com/dolphin-emu/dolphin/wiki/Building-for-macOS)
* [Android](#android-构建说明) <!-- TODO: Create a "Building for Android" wiki page and link it here -->
* [OpenBSD](https://github.com/dolphin-emu/dolphin/wiki/Building-for-OpenBSD)（不受支持）

构建之前，请确保已拉取所有子模块：

```sh
git submodule update --init --recursive
```

### Android 构建说明

以下步骤假定你熟悉 Android 开发。如果尚未搭建 Android 开发环境，请参阅
[AndroidSetup.md](AndroidSetup.md)。

如果使用 Android Studio，请导入位于 `./Source/Android` 的 Gradle 项目。

Android 应用由一个名为 Gradle 的构建系统编译，而 Dolphin 的原生部分则由
CMake 编译。在编译 Java 代码时，Gradle 脚本会自动尝试执行 CMake 构建。

## 卸载

在 Windows 上，直接删除解压出的目录即可；如果当初是用 NSIS 安装器安装的，
则可以像卸载其他 Windows 应用一样卸载 Dolphin。

Linux 用户可以在构建目录下以 root 身份执行 `cat install_manifest.txt | xargs -d '\n' rm`，
将 Dolphin 从系统中卸载。

macOS 用户删除 Dolphin.app 即可卸载。

此外，如果你不打算重新安装 Dolphin，建议一并删除全局用户目录。

## 命令行用法

```
Usage: Dolphin.exe [options]... [FILE]...

Options:
  --version             show program's version number and exit
  -h, --help            show this help message and exit
  -u USER, --user=USER  User folder path
  -m MOVIE, --movie=MOVIE
                        Play a movie file
  -e <file>, --exec=<file>
                        Load the specified file
  -n <16-character ASCII title ID>, --nand_title=<16-character ASCII title ID>
                        Launch a NAND title
  -C <System>.<Section>.<Key>=<Value>, --config=<System>.<Section>.<Key>=<Value>
                        Set a configuration option
  -s <file>, --save_state=<file>
                        Load the initial save state
  -d, --debugger        Show the debugger pane and additional View menu options
  -l, --logger          Open the logger
  -b, --batch           Run Dolphin without the user interface (Requires
                        --exec or --nand-title)
  -c, --confirm         Set Confirm on Stop
  -v VIDEO_BACKEND, --video_backend=VIDEO_BACKEND
                        Specify a video backend
  -a AUDIO_EMULATION, --audio_emulation=AUDIO_EMULATION
                        Choose audio emulation from [HLE|LLE]
```

可用的 DSP 模拟引擎有 HLE（高级模拟）和 LLE（低级模拟）。HLE 速度更快但精度较低，
LLE 速度较慢但接近完美。注意 LLE 有两种子模式（解释器和重编译器），但无法从命令行指定。

可用的视频后端有 "D3D" 和 "D3D12"（仅 Windows 可用）、"OGL" 和 "Vulkan"。
此外还有 "Null"（不渲染任何内容）和 "Software Renderer"（用 CPU 渲染，
仅供调试目的使用）。

## DolphinTool 用法

```
usage: dolphin-tool COMMAND -h

commands supported: [convert, verify, header, extract]
```

```
Usage: convert [options]... [FILE]...

Options:
  -h, --help            show this help message and exit
  -u USER, --user=USER  User folder path, required for temporary processing
                        files. Will be automatically created if this option is
                        not set.
  -i FILE, --input=FILE
                        Path to disc image FILE.
  -o FILE, --output=FILE
                        Path to the destination FILE.
  -f rvz|iso|gcz|wia, --format=rvz|iso|gcz|wia
                        Container format to use. Default is RVZ.
  -s, --scrub           Scrub junk data as part of conversion.
  -b BLOCK_SIZE, --block_size=BLOCK_SIZE
                        Block size for GCZ/WIA/RVZ formats, as an integer.
                        Suggested value for RVZ: 131072 (128 KiB)
  -c none|zstd|bzip2|lzma|lzma2, --compression=none|zstd|bzip2|lzma|lzma2
                        Compression method to use when converting to WIA/RVZ.
                        Suggested value for RVZ: zstd
  -l COMPRESSION_LEVEL, --compression_level=COMPRESSION_LEVEL
                        Level of compression for the selected method. Ignored
                        if 'none'. Suggested value for zstd: 5
```

```
Usage: verify [options]...

Options:
  -h, --help            show this help message and exit
  -u USER, --user=USER  User folder path, required for temporary processing
                        files. Will be automatically created if this option is
                        not set.
  -i FILE, --input=FILE
                        Path to input file.
  -a crc32|md5|sha1|rchash, --algorithm=crc32|md5|sha1|rchash
                        Optional. Compute and print the digest using the
                        selected algorithm, then exit.
```

```
Usage: header [options]...

Options:
  -h, --help            show this help message and exit
  -i FILE, --input=FILE
                        Path to disc image FILE.
  -b, --block_size      Optional. Print the block size of GCZ/WIA/RVZ formats,
then exit.
  -c, --compression     Optional. Print the compression method of GCZ/WIA/RVZ
                        formats, then exit.
  -l, --compression_level
                        Optional. Print the level of compression for WIA/RVZ
                        formats, then exit.
```

```
Usage: extract [options]...

Options:
  -h, --help            show this help message and exit
  -i FILE, --input=FILE
                        Path to disc image FILE.
  -o FOLDER, --output=FOLDER
                        Path to the destination FOLDER.
  -p PARTITION, --partition=PARTITION
                        Which specific partition you want to extract.
  -s SINGLE, --single=SINGLE
                        Which specific file/directory you want to extract.
  -l, --list            List all files in volume/partition. Will print the
                        directory/file specified with --single if defined.
  -q, --quiet           Mute all messages except for errors.
  -g, --gameonly        Only extracts the DATA partition.
```
