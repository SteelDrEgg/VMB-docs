---
title: "用 VMB 从 Unity 导出 Warudo 角色"
linkTitle: "从 Unity 导出 Warudo 角色"
description: "把 VRChat 角色导出成 Warudo 能直接加载的 .warudo 文件。角色已有的面捕配置也可以一起导出。"
weight: 10
categories: [Tutorial]
---

## 准备工作

在 Windows 上用 **Unity 2022** 打开角色的 VRChat 工程。角色的骨骼类型应为 **Humanoid**，工程中需要安装 **VRChat Avatars SDK 3.10.7** 或更高版本。

| 需要准备什么 | 用途 |
|---|---|
| [下载 VMB Unity 插件](https://github.com/SteelDrEgg/VrMocapBox/releases)（`.unitypackage`） | 在 Unity 2022 中添加角色导出工具 **Warudo Exporter**。 |
| [安装 Unity 2021.3.45f2](https://unity.com/releases/editor/whats-new/2021.3.45f2) | Warudo SDK 的运行环境。插件会在后台启动它。 |
| [下载 Warudo SDK 0.14.5.1（ZIP）](https://files.warudo.app/modsdk/Warudo%20SDK%200.14.5.1%20Modding%20Project.zip) | Warudo 官方工程模板，用来把角色打包成 `.warudo` 文件。 |

## 1. 导入 VMB 安装包 {#import}

在 **Unity 2022** 的菜单栏选择 **Assets → Import Package → Custom Package...**，打开 `io.dregg.vmb.face-0.2.0.unitypackage`。

![在 Assets 菜单中选择 Custom Package](import-menu.png)

保持默认勾选，点击右下角的 **Import**。

![在 Import Unity Package 窗口导入 FaceInstaller.cs](import-package.png)

## 2. 安装并打开 Warudo Exporter

等 Unity 编译完成。在弹出的 **Install FT Exporter 0.2.0?** 窗口点击 **Install**。这个安装包也包含 **Warudo Exporter**。

![点击 Install 安装插件](confirm.png)

<details>
<summary>没有弹出安装窗口？</summary>

在菜单栏选择 **Tools → VMB → Install FT Exporter**。如果已有旧版，点击 **Upgrade**。

![从 Tools 菜单打开安装窗口](install.png)

</details>

安装完成后，选择 **Tools → VMB → Warudo Exporter**。

![安装后菜单中出现 Warudo Exporter](exporter.png)

## 3. 首次设置打包环境

首次导出前，VMB 需要用 Warudo SDK 创建一个独立的打包工程。在 **Warudo Exporter** 窗口展开 **Settings**。

1. 检查路径是否指向 Unity **2021.3.45f2** 的 `Editor\Unity.exe`。如果路径为空或版本不对，点击 **Select Unity.exe** 选择它。
2. 点击 **Initialize from SDK ZIP**，选择下载的 `Warudo SDK 0.14.5.1 Modding Project.zip`。

![Settings 中的 Unity 路径和 Initialize from SDK ZIP 按钮](init.png)

看到 `Build project ready.` 就可以选角色了。以后导出时可以跳过这一步。

## 4. 选择角色并填写作者

从 **Hierarchy** 把角色的根节点拖到 **Avatar**。选中这个节点时，右侧 **Inspector** 里能看到 **VRC Avatar Descriptor**。

![把 Hierarchy 里的角色拖到 Avatar](select.png)

在 **Author** 中填写作者名。**Mod name** 决定导出文件名，默认用角色名。**Version** 和 **Icon** 可以保持默认。

![图中的角色名是 Salt_FT_Hash，Author 还需要填写](vmb-warudo-exporter.png)

**只导出模型**时，看 **FT Profile（面捕配置）** 一栏。显示 `None` 或 `Disabled` 就可以[进入第 5 步](#export)。如果显示其他值，点 **Edit**，在 Inspector 里取消勾选 **VMB FT Exporter**。

### 一起导出面捕配置（可选） {#face-tracking}

面捕配置告诉 Warudo 怎样控制角色的表情和视线。先按作者的说明给角色装好面捕方案和依赖。

1. 在 **FT Profile** 旁点击 **Add**。已有组件时点击 **Edit**。
2. 在 **Inspector** 中勾选 **VMB FT Exporter**，保持 **Mode** 为 **Auto**，点击 **Analyze**。
3. 看按钮下方的结果。原生面捕应显示 **Native**，VRCFT 方案应显示 **VRCFT**。

![示例角色使用原生面捕，Analyze 下方显示 Native](vmb-ft-exporter-0.2.0.png)

确认结果后回到 **Warudo Exporter**。导出角色时会自动带上面捕配置。

## 5. 导出角色文件 {#export}

保存场景，在 **Output** 旁点击 **Browse…** 选择保存位置，然后点击 **Export Warudo Mod**。

出现 `Unity 2021 startup / import` 表示后台打包已开始。请保持 Unity 2022 打开，直到导出完成。

![Unity 2021 在后台启动并导入角色资源](building.png)

看到 `Exported` 和文件路径后，点击 **Show last successful export** 打开文件所在的文件夹。

![导出成功后点击右下角的 Show last successful export](result-actions.png)

本例的角色文件是 **`Salt_FT_Hash.warudo`**。

![文件夹中选中的 Salt_FT_Hash.warudo](file.png)

## 在 Warudo 中加载角色 {#load-character}

1. 在 Warudo 中点击 **菜单 → 打开数据文件夹**，把导出的 `.warudo` 文件复制到 `Characters` 文件夹。
2. 在左侧资源列表选中[角色](https://docs.warudo.app/zh/docs/assets/character)，在 **源（Source）** 中选择刚复制的模型。

看到角色出现在场景里，导入就完成了。如果一起导出了面捕配置，接下来可以[连接面捕，让角色跟着你做表情]({{< relref "/tutorials/vrchat-face-warudo" >}})。

## 常见问题

| 遇到的情况 | 处理方法 |
|---|---|
| 设置时提示 `Missing SDK file` | 重新选择准备工作中的 Warudo SDK 0.14.5.1 ZIP。如果已经解压，按[首次设置说明]({{< relref "/docs/integrations/unity/warudo-exporter#首次设置" >}})选择完整工程。 |
| 找不到场景中的角色 | 如果角色还在 **Project** 里，先把预制体拖到 **Hierarchy**，再从那里选择带 **VRC Avatar Descriptor** 的根节点。 |
| **Analyze** 没有识别到预期的面捕 | 两套方案同时存在时，**Auto** 优先选原生面捕。要用 VRCFT，把 **Mode** 改为 **VRCFT** 再点 **Analyze**。如果仍没有结果，展开 **Warnings**，按[面捕组件说明]({{< relref "/docs/integrations/unity/ft-exporter" >}})检查依赖。 |
| **Export Warudo Mod** 是灰色的 | 按按钮上方的提示补齐信息。例如 `Enter an author.` 表示还没填 **Author**。 |
| 打包失败 | 点击 **View Unity 2021 log** 查看日志，或按[导出问题排查]({{< relref "/docs/integrations/unity/warudo-exporter#排查问题" >}})检查出错的步骤。 |

## 其他导出方式 {#other-exporters}

### 使用 Pumkin's Warudo Exporter {#pumkin}

[Pumkin](https://www.patreon.com/notPumkin/posts/warudo-exporter-131719177) 只能自动写入原生面捕配置。VRCFT 角色请用[上面的 VMB 导出流程](#import)。

1. 按第 1、2 步安装 VMB Unity 插件。在 **Hierarchy** 选中角色根节点，点击 **Add Component**，搜索 `vmb`，添加 **VMB FT Exporter**。
2. 点击 **Analyze**，确认结果为 **Native**。

![从 Add Component 添加 VMB FT Exporter](unity-component-vmb.png)

在 Pumkin 中勾选 **Assign FX Controller to Avatar Animator**，让角色的动画控制器能驱动表情，然后点击 **Export Warudo Mod**。

![勾选 Assign FX Controller to Avatar Animator](pumkin-check-assign-fx.png)

导出后，组件的 **Last Bake** 显示 `Embedded` 就表示配置已写入角色文件。接下来可以[在 Warudo 中加载角色](#load-character)。

### 使用 Warudo 官方 SDK 手动写入面捕配置（实验性） {#manual-bake}

1. 按第 1、2 步在 VRChat 工程中安装插件。给角色根节点添加 **VMB FT Exporter**，点击 **Export Profile**，保存面捕配置 JSON。
2. 在 Warudo SDK 工程中[安装 VMB Unity 插件]({{< relref "/docs/integrations/unity" >}})，用官方 SDK 准备好 Mod 目录里的 `Character.prefab`，保存并退出预制体编辑模式。
3. 在场景中的角色上添加 **VMB FT Exporter**，点击 **Bake Profile**。装有 VRChat SDK 时，这个按钮在 **Advanced** 里。
4. 选择直接包含 `Character.prefab` 的文件夹。弹出文件选择窗口时，选第 1 步保存的 JSON。如果组件已直接读取原生面捕配置，核对结果后点击 **Bake**。

![在 Advanced 中点击 Bake Profile](unity-vmb-exporter-bake-profile.png)

等 Console 出现 `[VMB] Baked profile into` 后，用官方 SDK 打包，再[到 Warudo 加载角色](#load-character)。打包时保留生成的 `VmbProfile_<GUID>.cs` 和对应的 `.meta` 文件。
