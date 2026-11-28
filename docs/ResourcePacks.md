# Dolphin 资源包规范 v2

本文档供制作资源包、或编写需要处理资源包的程序时作为参考。

## 格式
Dolphin 资源包是 ``zip`` 压缩包，文件结构如下：

```
resource-pack.zip
\__ manifest.json
\__ logo.png（可选）
\__ textures（目录）
    \__ GAMEID（目录）
        \___ 纹理文件放在这里
```

**如果你想使用 v1：** 你的 zip 文件不能经过压缩，否则**资源包将无法加载**（可以用 7-Zip 之类的软件创建不压缩的 zip）。

（这样做是为了保证「直接从资源包加载纹理」这一能力在未来仍然可行）

**v2：** 当 ``compressed`` 为 ``true`` 时，支持压缩的纹理包。

``GAMEID`` 可以是一个或多个目录，命名方式为：
* 完整的游戏 ID（例如 ``SMNE01``，对应「New Super Mario Bros. Wii (NTSC)」）
* 不带区域信息的 ID（例如 ``SMN``，对应「New Super Mario Bros. Wii（全部区域）」）


### logo.png

提供的 logo 必须是 ``PNG`` 格式，尺寸不应超过 ``256x256`` 像素。
支持 alpha 通道，因此 logo 可以部分透明。

### manifest.json

``manifest.json`` 文件存放用于让用户识别资源包的元数据，因此是必需的。

#### 可用字段

| 标识符         | 作用                              | 是否必需 | 起始版本 |
|---------------|-----------------------------------|---------|---------|
|``name``       | 纹理包名称                          | **是**  | v1      |
|``id``         | 资源包的字母数字标识                  | **是**  | v1      |
|``version``    | 版本（任意字符串）                    | **是**  | v1      |
|``description``| 描述                                | 否      | v1      |
|``authors``    | 作者列表                            | 否      | v1      |
|``website``    | 你的网站链接（需带协议）               | 否      | v1      |
|``compressed`` | 允许压缩纹理（见注释 1）              | 否      | v2      |

* （1）这会带来一个副作用：如果 Dolphin 将来实现了直接从纹理包加载纹理，你的资源包*可能*不受支持

如果你的 manifest 缺少任何必需字段，**资源包将无法加载**。

#### 示例

下面是一个包含所有受支持字段的 ``manifest.json`` 示例：

```js
{
"name": "My Texture Pack!",
"id" : "my-texture-pack-by-doe",
"version": "2",
"authors": ["John Doe", "Jane Doe"],
"website": "https://example.com/my-texture-pack",
"description": "A cool texture pack made by me!"
}
```

## 冲突

当出现冲突（两个纹理包提供同一个文件）时，按用户设定的顺序解决：列表中位置更靠上的条目总是覆盖排在它后面的条目。

## 安装

资源包从 ``$DOLPHIN_USER_FOLDER/ResourcePacks`` 加载。

## 移除

请通过资源包管理器移除资源包，而不是直接删除文件，否则它们会一直保持激活状态。

## 激活

实际的安装过程（*激活*）只是把资源包 ``textures`` 目录的内容复制到 ``$DOLPHIN_USER_FOLDER/Load/Textures``。

## 停用

停用纹理包（*Deactivation*）时，会从 ``$DOLPHIN_USER_FOLDER/Load/Textures`` 中删除对应的文件。

如果存在一个*优先级更高且已激活的纹理包*提供了同一个文件，Dolphin 不会删除该文件，因为它已经被覆盖了。

## 迁移

如果用户执行了迁移，那些无法归属到任何特定资源包的*资源包出现之前的文件*会被合并进一个 ``legacy.zip``，从而可以像其他资源包一样被管理。
