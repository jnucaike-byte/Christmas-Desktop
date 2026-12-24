# 圣诞桌面 🎄

[View the English edition](README.en.md)

圣诞桌面是一款 macOS 桌面整理工具。可以将文件和文件夹拖到圣诞树上，双击挂件打开原件。

### 🎁 选择一颗你喜欢的圣诞树

三个版本独立运行，下载其中一个即可。

![从左到右依次为经典版、红丝绒版、绘本版](trees.png)

从左到右依次为 经典版、红丝绒版、绘本版。应用背景透明，图中底色仅用于展示。

| 版本 | 风格 | 下载文件 |
| --- | --- | --- |
| 🎄 经典版 | 深绿松枝、暖金灯光和复古礼盒 | [Christmas-Desktop-Classic.zip](https://github.com/jnucaike-byte/Christmas-Desktop/releases/download/v1.0.0/Christmas-Desktop-Classic.zip) |
| 🎀 红丝绒版 | 酒红蝴蝶结，点击灯串就能开灯或关灯 | [Christmas-Desktop-Burgundy.zip](https://github.com/jnucaike-byte/Christmas-Desktop/releases/download/v1.0.0/Christmas-Desktop-Burgundy.zip) |
| ⭐ 绘本版 | 手绘金星、拐杖糖和彩色礼物 | [Christmas-Desktop-Storybook.zip](https://github.com/jnucaike-byte/Christmas-Desktop/releases/download/v1.0.0/Christmas-Desktop-Storybook.zip) |

### 安装与首次打开

仅支持 macOS。在本仓库的发布页下载对应的压缩包，解压后将应用拖入「应用程序」文件夹。

### 关于安全性

本应用由个人独立开发，在本地运行，无需注册或联网。应用本身不会将你的文件上传至服务器。如果桌面已开启云同步，文件移动仍可能随系统同步。

当前版本尚未使用苹果开发者证书签名，也未经过苹果公证，首次打开时系统可能提示无法验证开发者。请先核对下载来源。如果系统提示应用会损坏电脑，请勿继续打开。[查看苹果的安全说明](https://support.apple.com/zh-cn/102445)

应用会临时移动桌面原件，建议首次使用时先用非重要文件试用。

### 功能

- **文件整理** — 将文件或文件夹拖到树上，拖动挂件可调整位置。鼠标悬停显示完整文件名，双击打开原件。
- **图片预览** — 图片以拍立得样式显示在树上。
- **礼物盒** — 不常用的文件可收纳到礼物盒。点击树下的礼物盒查看文件图标和图片缩略图。
- **移动与缩放** — 拖动树身移动圣诞树。鼠标停在树上时，向上滚动放大，向下滚动缩小。也支持触控板双指捏合缩放。
- **文件恢复** — 将挂件拖出树冠可把文件放回桌面。正常退出应用时，树上和礼物盒里收纳的桌面原件会自动返回桌面。

### 文件存储与恢复

**应用会移动桌面原件。** 直接放在桌面上的普通文件和文件夹会暂存到下方的隐藏目录。从其他目录拖入的项目只创建快捷入口，原件留在原处。

### 为什么应用请求控制「访达」？

首次使用时，系统可能会请求允许应用控制「访达」，以便记录和调整桌面图标的位置。

- **手动拖出时**，应用会尝试将图标放在鼠标松开的位置。
- **正常退出时**，应用会尝试把图标放回首次挂上树之前的位置，包括你已经手动拖回桌面的项目。

这项权限可以拒绝。正常退出时，文件仍会回到桌面，但图标可能换个位置。桌面自动排列也可能影响摆放。之后可以在「系统设置」→「隐私与安全性」→「自动化」中更改授权。[查看苹果的权限说明](https://support.apple.com/zh-cn/guide/mac-help/mchl108e1718/mac)

### 意外退出后如何找回文件？

如果应用被强制退出或意外中断，请在「访达」中按 **⌘⇧G**，输入对应路径查看原件。移回文件前，请先检查桌面是否有同名项目。

| 经典版 | 红丝绒版 | 绘本版 |
| --- | --- | --- |
| `~/Desktop/.ChristmasTreeFolders` | `~/Desktop/.ChristmasTreeFoldersBow` | `~/Desktop/.ChristmasTreeFoldersStory` |

---

**圣诞快乐！🎄**
