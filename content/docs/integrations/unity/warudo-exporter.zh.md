---
title: Warudo Exporter
description: "从 Unity 2022 直接导出 Warudo 角色，面捕配置可选。"
weight: 10
---

Warudo Exporter 随 [Unity 插件]({{< relref "/docs/integrations/unity" >}}) 0.2.0 提供。它在后台调用 Unity 2021 打包角色，无需 Pumkin。

图文教程见[从 Unity 导出 Warudo 角色]({{< relref "/tutorials/unity-warudo-exporter" >}})。

## 首次设置

1. 在 Windows 上准备 Unity 2022 的 VRChat 工程，使用 VRChat Avatars SDK 3.10.7 或更高版本。角色须为 Humanoid。若面捕在构建时生成，请先按作者要求安装 NDMF 和相关依赖。
2. 另行安装 Unity **2021.3.45f2**，从 [Warudo 官方文档](https://docs.warudo.app/docs/modding/sdk-installation) 获取 **Warudo SDK 0.14.5.1 Modding Project** 原版 ZIP。仅支持此版本。
3. 回到 Unity 2022，打开 **Tools → VMB → Warudo Exporter**。在 **Settings** 中检查 Unity 2021 路径，必要时点击 **Select Unity.exe**。
4. 点击 **Initialize from SDK ZIP** 选择 SDK 压缩包。如果已经完整解压，关闭该工程，使用 **Initialize from SDK project** 选择保留了 `Library/PackageCache` 的工程根目录。

初始化成功后设置会折叠。专用工程保存在 `%LOCALAPPDATA%\VMB\Warudo`，后续导出可以复用。请保持该工程关闭，避免在 `Assets/VmbInput` 存放文件，导出时会覆盖此目录。

## 导出并加载角色

1. 保存资源，将场景中带 VRC Avatar Descriptor 的角色根节点拖入 **Avatar**。工具会在副本上执行可用的 NDMF 构建步骤。仅导出角色时保持 **FT Profile** 为 None 或停用组件。需要面捕时点 **Add** 或 **Edit**，启用 **VMB FT Exporter**，检查 Mode 和 Analyze 结果。
2. 填写 **Mod name**、**Author** 和 **Version**（默认 `1.0.0`，三段数字）。可从 Project 拖入 PNG 或 JPEG 作为 **Icon**。切换角色会重置版本和图标。
3. 在 **Output → Browse…** 选择输出目录，默认是“文档”下的 `Warudo Mods`。点击 **Export Warudo Mod**。如确认覆盖同名文件，只有成功后才会替换旧文件。
4. 保持 Unity 2022 打开，避免修改脚本。首次打包可能需要联网下载依赖。完成后点击 **Show last successful export** 定位文件。
5. 将 `.warudo` 文件复制到 Warudo 数据目录的 `Characters` 文件夹，在角色资源中选择该模型。启用了面捕时，再按 [Face Tracking]({{< relref "/docs/integrations/warudo/face-tracking" >}}) 连接面捕并检查内嵌配置。导出会保留原有 Animator 参数默认值，有些角色需要额外开启面捕开关。

## 排查问题

| 现象 | 操作 |
|---|---|
| 导出按钮不可用 | 查看按钮上方的提示，展开 **Settings** 点击 **Check setup**。旧版 SDK 工程需要用指定版本重新初始化。 |
| 构建失败 | NDMF 或源资源问题查看 Unity 2022 Console。后台导入、烘焙和打包问题点击 **View Unity 2021 log**。下次后台构建启动前保存需要的日志。 |
| 需要取消 | 点击 **Cancel export**，等待当前步骤结束和后台进程退出再重试。关闭窗口不会取消任务。 |
| 输出复制失败 | 从窗口提示的路径找回已验证的构建文件，检查目标目录权限和文件占用。 |
| 没有生成文件 | **Advanced → Stage Warudo Task** 仅暂存资源。请点击 **Export Warudo Mod** 完成打包。 |
