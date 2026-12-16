---
title: 安装
linkTitle: 安装
description: 下载、首次启动、配置文件位置、更新与卸载 VrMocapBox。
weight: 10
---

## 系统要求

Windows 10 或更高版本，64 位（x64）。

## 下载

打开 [GitHub Releases](https://github.com/SteelDrEgg/VrMocapBox/releases/latest)，下载 `VrMocapBox-<版本>-win-x64.zip`。

解压后得到一个 `VrMocapBox` 文件夹，里面有：

| 文件 | 说明 |
|---|---|
| `VrMocapBox.exe` | 图形界面 |
| `vrmocapbox-cli.exe` | 命令行，适合没有显示器或不想开界面的机器，见[命令行与配置文件]({{< relref "/docs/vmb/cli" >}}) |
| `driver` | VMB 驱动，使用 SteamVR 输出时才需要安装，见[SteamVR 输出]({{< relref "/docs/outputs/steamvr" >}}) |
| `vmb_papertracker.json` | PaperTracker 的参数模板，见[PaperTracker 输入]({{< relref "/docs/inputs/papertracker" >}}) |

把整个文件夹放到你喜欢的位置即可。同一个 Releases 页面里还有 Warudo 和 Unity 的插件，见[集成]({{< relref "/docs/integrations" >}})。

> [!NOTE]
> 不能把 exe 单独拿出来运行。

## 首次启动

双击 `VrMocapBox.exe`。第一次启动时配置是空的：

1. 点下方**输入源**面板里的“+”，添加一个输入。
2. 点**输出**面板里的“+”，添加一个类型相同的输出。
3. 选中输入，在**转发**页里勾选要发给输出的条目。
4. 点标题栏右边的**启动**。

详细的界面说明见[界面]({{< relref "/docs/vmb/interface" >}})，路由的概念见[路由]({{< relref "/docs/vmb/routing" >}})。

<!-- TODO: 截图：首次启动的空主窗口 -->

## 自动载入与自动保存

- 启动时，程序自动载入上次的配置并启动。
- 每次修改约 1.5 秒后自动保存到 `last.json`，不需要手动点保存。
- 想保留多套配置，用菜单 **文件 → 另存为…** 保存成 JSON 文件，用 **文件 → 打开…** 载入。

> [!NOTE]
> 打开了命名的配置文件、又有未保存的修改时，切换配置会提示“当前配置有未保存的更改（仍会自动保存到 last.json）”。

## 文件位置

| 文件 | 说明 |
|---|---|
| `%APPDATA%\VrMocapBox\last.json` | 当前配置，自动载入和自动保存 |
| `%APPDATA%\VrMocapBox\settings.json` | 界面偏好：语言、主题、窗口分隔条位置 |
| `%LOCALAPPDATA%\VrMocapBox\driver` | 安装后的 VMB 驱动 |
| `VrMocapBox.exe` 旁边的 `locales\` | 可选。放入 `<语言>.json` 可以修改翻译或新增语言，见[界面]({{< relref "/docs/vmb/interface" >}}) |

在资源管理器地址栏输入 `%APPDATA%\VrMocapBox` 回车即可打开数据文件夹。

## 更新

1. 关闭 VMB（命令行版也要停掉）。
2. 下载新版本的 zip，解压覆盖旧的 `VrMocapBox` 文件夹。
3. 配置在 `%APPDATA%\VrMocapBox`，不受影响。
4. 如果你用 SteamVR 输出：打开 **工具 → SteamVR 设置…**，在 **VMB 驱动** 里点 **更新**，然后重启 SteamVR。

> [!WARNING]
> VMB 目前处于早期阶段，不保证旧版本的配置能被新版本读取。更新前可以先用 **另存为…** 备份一份配置。

## 卸载

1. 如果安装过 VMB 驱动：打开 **工具 → SteamVR 设置…**，在 **VMB 驱动** 里点 **卸载**，然后重启 SteamVR。也可以在命令行运行 `vrmocapbox-cli driver uninstall`。
2. 关闭 VMB，删除 `VrMocapBox` 文件夹。
3. 想清除所有数据：删除 `%APPDATA%\VrMocapBox` 和 `%LOCALAPPDATA%\VrMocapBox`。
4. 如果用过防火墙的一键放行，在 Windows 防火墙的入站规则里删除 **VrMocapBox (UDP-In)**，见[网络与防火墙]({{< relref "/docs/vmb/network" >}})。
5. 如果改过 SteamVR 的无头显设置，先在 **工具 → SteamVR 设置…** 里点 **还原备份**。

> [!WARNING]
> 请先卸载驱动，再删除程序文件夹。否则 SteamVR 里会留下指向已不存在位置的驱动注册。
