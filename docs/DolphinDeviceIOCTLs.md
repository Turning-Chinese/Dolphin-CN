# /dev/dolphin

这是 Dolphin 模拟器提供的一个 IOS 设备，用于让自制程序和游戏模组判断自己是否运行在 Dolphin 上，以及了解模拟器当前的运行方式。

如果打开该设备成功，就说明自制程序/模组一定运行在模拟器上，从而可以跳过某些无法工作的流程（例如给 IOS 打补丁），并启用仅模拟器支持的功能。

## IOCTL 列表

| 请求号 | 名称 | 输入 | 输出 | 说明 |
|---|---|---|---|---|
| 0x01 | GetElapsedTime | 无 | 4 字节（u32） | 返回自模拟开始以来经过的时间，单位毫秒。 |
| 0x02 | GetVersion | 无 | null 结尾的字符串 | 返回 Dolphin 当前版本，基于 SCM 版本字符串。 |
| 0x03 | GetSpeedLimit | 无 | 4 字节（u32） | 返回模拟可达到的最大速度，以百分比表示（即 100%）。 |
| 0x04 | SetSpeedLimit | 4 字节（u32） | 无 | 修改模拟速度上限。计算方式为 float(val) / float(100)。 |
| 0x05 | GetCpuSpeed | 无 | 4 字节（u32） | 返回被模拟 CPU 的时钟频率。 |
| 0x06 | GetRealProductCode | 无 | null 结尾的字符串 | 返回 Wii NAND 中 setting.txt 文件的 CODE 字段。 |
| 0x07 | SetDiscordClient | char* | 无 | 修改 Discord Rich Presence 的客户端 ID。 |
| 0x08 | SetDiscordPresence | 10 个向量：[details (char*), state (char*), large_image_key (char*), large_image_text (char*), small_image_key (char*), small_image_text (char*), start_timestamp (u64), end_timestamp (u64), party_size (u32), party_max (u32)] | 无 | 更新当前的 Discord Rich Presence 活动状态。API 的完整说明请参阅 [Discord 开发者文档](https://discord.com/developers/docs/rich-presence/using-with-the-game-sdk)。 |
| 0x09 | ResetDiscord | 无 | 无 | 将 Discord Rich Presence 重置为 Dolphin 的默认状态。 |
| 0x0A | GetSystemTime | 无 | 8 字节（u64） | 返回自 UNIX 纪元以来的系统时间，单位毫秒。 |

本文信息最初由 AndrewPiroli 和 ProfElements 整理于 WiiBrew，后被移植到本文档。

# 参考

- [Dolphin 源代码](/Source/Core/Core/IOS/DolphinDevice.cpp)
