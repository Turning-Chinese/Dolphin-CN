# Dolphin 动态输入纹理规范（v1）

## 格式
动态输入纹理是根据用户输入生成的纹理，由一组 png 文件和 json 文件构成。

```
\__ Dolphin 用户目录
    \__ Load（目录）
        \__ DynamicInputTextures（目录）
            \__ FOLDER（目录）
                \__ PNG 与 JSON 文件放在这里
```

``FOLDER`` 可以是一个或多个目录，命名方式为：
* 完整的游戏 ID（例如 ``SMNE01``，对应「New Super Mario Bros. Wii (NTSC)」）
* 不带区域信息的 ID（例如 ``SMN``，对应「New Super Mario Bros. Wii（全部区域）」）
* 任意文件夹名，但需在其中放一个空的 ``<GAMEID>.txt``

## 如何启用

按上述格式放置文件，并确保在图形设置的高级选项卡中启用了「加载自定义纹理」。

### PNG 文件

至少需要两张图片才能支持生成（一张底图 + 按键图），外加任意数量的「按键」图片。这些图片必须是 PNG 格式。

### JSON 文件

至少需要一个 json 文件来描述生成参数。如果你出于组织管理的考虑，也可以拆成多个 JSON 文件。

#### 纹理 JSON 中可用的字段

在每个 json 中，可以指定一个或多个待生成的纹理。每个纹理可包含以下字段：

| 标识符                    | 是否必需 | 起始版本 |
|--------------------------|---------|---------|
|``image``                 | **是**  | v1      |
|``emulated_controls``     | **是**  | v1      |
|``host_controls``         | 否      | v1      |

*image* —— 包含你要替换的输入按键的图片，可以根据需要放大或重绘。

*emulated_controls* —— 一个「被模拟设备」（例如 ``Wiimote1``、``GCPad2``）的映射，每个设备各自有一段被模拟按键的定义，这些按键映射到一组「区域」。每个区域是一个矩形，用包含四个元素的 json 数组表示。矩形边界是相对于图片的偏移量，表示替换发生的位置（左坐标、上坐标、右坐标、下坐标）。

*host_controls* —— 一个「设备」（例如 ``DInput/0/Keyboard Mouse``、``XInput/1/Gamepad``，或留空表示通配）的映射，每个设备各自有一组实体按键（键盘或手柄取值），各自映射到一张图片。当某个按键被映射到 ``emulated_controls`` 段落中的某个按键时，这张图片就会替换到原图中。如果在全局段落中未定义 ``default_host_controls``，则此字段为必需。

#### JSON 中应用于所有纹理的全局字段

以下字段作用于该 json 文件中的所有纹理：

| 标识符                    | 起始版本 |
|--------------------------|---------|
|``generated_folder_name`` | v1      |
|``preserve_aspect_ratio`` | v1      |
|``default_host_controls`` | v1      |

*generated_folder_name* —— 纹理生成到的文件夹名。可选，默认为 `<gameid>_Generated`

*preserve_aspect_ratio* —— 用图片替换彩色方块时是否保持宽高比。可选，默认开启

*default_host_controls* —— 默认的设备映射，每个设备映射到一组实体按键（键盘或手柄取值），各自对应一张图片。

#### 示例

下面这个例子生成单张图片：把 Wiimote1 的「A」和「B」按键替换成键盘按键或手柄按键，具体取决于用户使用的设备和所映射的输入：

```js
{
    "generated_folder_name": "MyDynamicTexturePack",
    "preserve_aspect_ratio": false,
    "output_textures":
    {
        "tex1_128x128_02870c3b015d8b40_5.png":
        {
            "image": "icons.png",
            "emulated_controls": {
                "Wiimote1":
                {
                    "Buttons/A": [
                      [0, 0, 30, 30],
                      [500, 550, 530, 580],
                    ]
                    "Buttons/B": [
                      [100, 342, 132, 374]
                    ]
                }
            },
            "host_controls": {
                "DInput/0/Keyboard Mouse": {
                    "A": "keyboard/a.png",
                    "B": "keyboard/b.png"
                },
                "XInput/0/Gamepad": {
                    "`Button A`": "gamepad/a.png",
                    "`Button B`": "gamepad/b.png"
                }
            }
        }
    }
}
```

再举个例子：你在为一个单人游戏制作资源包，想提供 DS4 手柄图标，但不关心用户实际用什么设备。这时可以用通配符：

```js
{
    "preserve_aspect_ratio": false,
    "output_textures":
    {
        "tex1_128x128_02870c3b015d8b40_5.png":
        {
            "image": "icons.png",
            "emulated_controls": {
                "Wiimote1":
                {
                    "Buttons/A": [
                      [0, 0, 30, 30],
                      [500, 550, 530, 580]
                    ]
                    "Buttons/B": [
                      [100, 342, 132, 374]
                    ]
                }
            },
            "host_controls": {
                "": {
                    "`Button X`": "ds4/x.png",
                    "`Button Y`": "ds4/y.png"
                }
            }
        }
    }
}
```

下面这个例子生成多张图片，除其中一个纹理外，其余都使用全局段落中的默认值：

```js
{
    "default_host_controls": {
        "DInput/0/Keyboard Mouse": {
            "A": "keyboard/a.png",
            "B": "keyboard/b.png"
        }
    },
    "default_device": "DInput/0/Keyboard Mouse",
    "output_textures":
    {
        "tex1_21x26_5cbc6943a74cb7ca_67a541879d5fe615_9.png":
        {
            "image": "icons1.png",
            "emulated_controls": {
                "Wiimote1":
                {
                    "Buttons/A": [
                      [62, 0, 102, 40]
                    ]
                    "Buttons/B": [
                      [100, 342, 132, 374]
                    ]
                }
            }
        },
        "tex1_21x26_5e71c27dad9cda76_3d76bd5d1e73c3b1_9.png":
        {
            "image": "icons2.png",
            "emulated_controls": {
                "Wiimote1":
                {
                    "Buttons/A": [
                      [857, 682, 907, 732]
                    ]
                    "Buttons/B": [
                      [100, 342, 132, 374]
                    ]
                }
            }
        },
        "tex1_24x24_003f3a17f66f1704_82848f47946caa41_9.png":
        {
            "image": "icons3.png",
            "emulated_controls": {
                "Wiimote1":
                {
                    "Buttons/A": [
                      [0, 0, 30, 30],
                      [500, 550, 530, 580]
                    ]
                    "Buttons/B": [
                      [100, 342, 132, 374]
                    ]
                }
            },
            "host_controls":
            {
                "DInput/0/Keyboard Mouse": {
                    "A": "keyboard/a_special.png",
                    "B": "keyboard/b.png"
                }
            }
        }
    }
}
```
