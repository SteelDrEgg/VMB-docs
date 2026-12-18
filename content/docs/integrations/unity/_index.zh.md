---
title: Unity
description: "在 VRChat 模型工程中安装 VMB，选择角色导出或面捕配置工具。"
weight: 10
---

在制作角色的 Unity 工程中安装 `io.dregg.vmb.face`。如果手上已经有内嵌 Face Profile 的 `.warudo` 文件，可以直接配置 [Warudo Face Tracking]({{< relref "/docs/integrations/warudo/face-tracking" >}})。


> [!NOTE]
> **从 0.1.0 升级到 0.2.0**
>
> 已导出的 v1 角色无需重导，VMB 本体继续使用 0.0.2。新导出的 v2 面捕角色需要 Warudo 端的 **VMB Face Tracking 0.2.0**。
>
> 在 Unity 的 **Warudo Exporter → FT Profile** 中添加并启用 **VMB FT Exporter** 才会嵌入面捕配置。只导出普通角色时，保持 None 或停用组件即可，Warudo 端也无需安装面捕插件。

| 你想做什么 | 使用哪个工具 |
|---|---|
| 直接从 VRChat 工程生成可选面捕的 `.warudo` 角色 | [Warudo Exporter]({{< relref "/docs/integrations/unity/warudo-exporter" >}})（0.2.0 新增） |
| 检查映射、导出 JSON，或配合 Pumkin 和手动烘焙流程 | [FT Exporter]({{< relref "/docs/integrations/unity/ft-exporter" >}}) |

普通导出无需面捕组件。需要 Native 或 VRCFT 面捕时，在 FT Profile 添加并启用组件。测试环境为 Unity 2022.3.22f1、VRChat Avatars SDK 3.10.7、NDMF 1.15.3。Warudo Exporter 还需要 Windows、Unity 2021.3.45f2 和 Warudo SDK 0.14.5.1。

## 安装

从 [Releases](https://github.com/SteelDrEgg/VrMocapBox/releases) 下载对应版本的 Unity 安装器（`.unitypackage`）或 UPM ZIP。

两种安装方式只选一种。

### 用 .unitypackage 安装器（推荐）

1. 双击下载的 `.unitypackage`，或用 **Assets → Import Package → Custom Package...** 导入，点击 **Import**。
2. 等 Unity 编译完成，弹出安装提示时选择 **Install**。没有弹窗时，打开 **Tools → VMB → Install FT Exporter**。
3. 安装器会把同版本的 ZIP 解压到 `Packages/io.dregg.vmb.face`。

安装菜单和确认窗口见[导出教程]({{< relref "/tutorials/unity-warudo-exporter" >}})。

### 用 ZIP 手动安装

把 UPM ZIP 解压到 Unity 工程的 `Packages/io.dregg.vmb.face/`，确认 `package.json` 直接位于这个目录里。

> [!WARNING]
> Pumkin's Warudo Exporter 1.6.2 打包时会直接读取 `Packages/io.dregg.vmb.face` 下的脚本。通过 Package Manager 的 **Add package from disk** 指向外部目录会引发 CS2001 错误，而且安装在 `Assets` 下可能导致打包时脚本被跳过。要配合 Pumkin 使用，请保持安装在工程的 `Packages` 目录里。只想分析或导出 JSON 的话，**Add package from disk** 可以用。

### 升级

导入新版 `.unitypackage`，允许更新安装器脚本，选择 **Upgrade**。不需要从模型上移除组件。同版本或更高版本的已安装包保持原样。

如果旧的测试工程里有 `Assets/VmbFaceInstaller`，Unity 可能按 GUID 在旧位置更新脚本。要迁移到新目录，先在 Unity 里移除旧安装器文件夹，等编译完成后再导入新版。这不会影响 `Packages/io.dregg.vmb.face` 里已装的插件。

### 卸载

1. 先从场景和 prefab 中移除所有 **VMB FT Exporter** 组件并保存，避免出现 Missing Script。
2. 选择 **Tools → VMB → Uninstall FT Exporter**，确认后等 Unity 编译完成。
3. 可以删除 `Assets/VMB/FTInstaller`。没有这个菜单项时，重新导入安装器即可。

从 0.2.0 开始，升级和卸载不再创建永久备份。安装器会保留已有的 `VmbFaceBackups/`。
