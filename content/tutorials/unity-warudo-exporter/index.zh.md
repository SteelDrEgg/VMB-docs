---
title: "用 VMB 从 Unity 导出 Warudo 角色"
linkTitle: "从 Unity 导出 Warudo 角色"
description: "从 Unity 导出普通角色，或添加 Native、VRCFT 面捕配置。"
weight: 10
categories: [Tutorial]
---

本例从 Unity 2022 导出 `Salt_FT_Hash.warudo`，无需 Pumkin。需要面捕时，在第 4 步添加组件。

## 准备工作

在 Windows 上打开 Unity 2022 工程，使用 Humanoid 角色和 VRChat Avatars SDK 3.10.7 或更高版本。需要面捕时，先按作者说明安装 Native 或 VRCFT 方案及其依赖（如 NDMF）。

准备好以下文件和工具，两个安装包的用途不同。

| 准备项 | 用途 |
|---|---|
| [VMB Unity 插件](https://github.com/SteelDrEgg/VrMocapBox/releases)安装器（`.unitypackage`） | 导入角色所在的 Unity 2022 工程。 |
| Unity **2021.3.45f2** | 用 Unity Hub 另行安装。VMB 会在后台启动它，无需用它打开 VRChat 工程。 |
| [Warudo SDK 0.14.5.1 Modding Project](https://docs.warudo.app/docs/modding/sdk-installation) | 保留原始 ZIP，稍后交给导出器初始化。 |

## 1. 导入安装器

在 Unity 2022 中选择 **Assets → Import Package → Custom Package...**，打开下载的 `.unitypackage`。

![在 Assets 菜单中选择 Custom Package](import-menu.png)

确认包名以 `io.dregg.vmb.face` 开头，保持默认勾选，点击 **Import**。窗口里只有安装器脚本是正常的。

![导入 VMB 安装器脚本](import-package.png)

## 2. 安装插件并打开导出器

等 Unity 编译完成，选择 **Tools → VMB → Install FT Exporter**。如果已经出现安装提示，直接点击 **Install**。

![从 Tools 菜单运行 Install FT Exporter](install.png)

安装提示里写的是 **FT Exporter**，安装器会一并安装 **Warudo Exporter**。已有旧版时选择 **Upgrade**。

![确认安装 FT Exporter](confirm.png)

等 Unity 完成包导入和脚本编译，再次打开 **Tools → VMB**，选择新出现的 **Warudo Exporter**。

![安装后菜单中出现 Warudo Exporter](exporter.png)

## 3. 首次初始化 Warudo SDK

展开 **Settings**，检查路径是否指向 Unity **2021.3.45f2** 的 `Editor\Unity.exe`。如果路径为空或版本不对，用 **Select Unity.exe** 重新选择。

点击 **Initialize from SDK ZIP**，选中 `Warudo SDK 0.14.5.1 Modding Project.zip`。

![选择 Unity 2021 并从 Warudo SDK ZIP 初始化](init.png)

等到 **Settings** 自动折叠，窗口顶部出现 `Build project ready.`，就可以选择角色了。以后导出可以复用这个工程，保持它关闭即可。

> [!TIP]
> 如果出现 `Missing SDK file`，先核对 SDK 版本和文件名。已经完整解压的工程也可以用 **Initialize from SDK project** 选择工程根目录，前提是保留了 `Library/PackageCache`。

## 4. 选择角色并填写信息

保存场景。从 **Hierarchy** 把挂有 **VRC Avatar Descriptor** 的角色根节点拖到 **Avatar**。本例选的是 `Salt_FT_Hash`。

![从 Hierarchy 拖动场景中的角色到 Avatar](select.png)

如果看到 `Select a scene avatar with a VRChat descriptor.`，先检查选中的对象。只有 Project 里的 prefab 时，先把它拖到场景中，再从 Hierarchy 选取带有 Descriptor 的根节点。

- **Mod name** 决定导出文件名。本例保留 `Salt_FT_Hash`，无需填写扩展名。
- **Author** 填写作者名。**Version** 可以保留默认的 `1.0.0`。
- **Icon** 可留空，也可以从 Project 拖入 PNG 或 JPEG 图片。

![Salt_FT_Hash 的 FT Profile 显示 Auto，右侧有 Edit 按钮，底部提示填写作者名](vmb-warudo-exporter.png)

### 要把面捕一起导出吗？

上图中 **FT Profile** 显示 **Auto**，说明角色已启用面捕组件。点击 **Edit** 可以查看设置。底部的 `Enter an author.` 提示表示 **Author** 还是空的，填入作者名后才能导出。

- **只导出角色**。保持 `None`，直接进入第 5 步。如果已有组件，点 **Edit**，在 Inspector 取消勾选组件。加载普通角色无需安装 Warudo 面捕插件。
- **同时导出面捕**。点 **Add**，已有组件就点 **Edit**。在 Inspector 确认 **VMB FT Exporter** 已勾选。即使角色已经装好面捕方案，也需要启用这个组件。

![Auto 识别到 Native，显示 28 个 Animator 参数和 26 个形态键](vmb-ft-exporter-0.2.0.png)

保留 **Mode → Auto**，点 **Analyze**。本例识别为 Native，数字因角色而异。使用 Triturbo 等 VRCFT 方案时，请检查结果是否为 VRCFT。Auto 优先选择已启用的 Native。如果角色同时具备两套配置，可在 **Mode** 指定要用的一套。

没有有效目标时，展开 **Warnings** 检查依赖和模式。修复后重新分析，或停用组件只导出角色。直接导出会自动嵌入配置，无需点 **Export Profile** 或 **Bake Profile**。

## 5. 导出并找到文件

在 **Output** 一行点击 **Browse…** 选择保存目录，然后点击 **Export Warudo Mod**。如果按钮是灰色的，先按按钮上方的提示补齐信息。

出现 `Unity 2021 startup / import` 时，后台正在启动 Unity 2021 并导入资源。首次构建可能要下载依赖，请保持 Unity 2022 打开，等待状态更新。

![后台导入资源时显示的进度和取消按钮](building.png)

窗口顶部出现 `Exported` 和文件路径后，点击 **Show last successful export** 定位文件。如果构建失败，点击 **View Unity 2021 log** 查看后台日志，或参阅[导出问题排查]({{< relref "/docs/integrations/unity/warudo-exporter#排查问题" >}})。

![导出窗口底部的日志和文件定位按钮](result-actions.png)

本例将文件保存到了下载目录。只需把选中的 **`Salt_FT_Hash.warudo`** 复制到 Warudo 数据目录的 `Characters` 文件夹。

![文件夹中选中的 Salt_FT_Hash.warudo 是导出的角色](file.png)

## 下一步

在 Warudo 的角色资源中选择刚导入的模型。

普通角色到这里就完成了。带面捕的角色请安装 Warudo 端的 **VMB Face Tracking 0.2.0**。从[《将 VRChat 面捕用于 Warudo》第 5 步]({{< relref "/tutorials/vrchat-face-warudo#5-在-warudo-中添加-vmb-face-tracking" >}})继续连接面捕，无需重复前面的 Unity 操作。如果面捕作者要求额外设置参数，请参照[蓝图示例]({{< relref "/tutorials/vrchat-face-warudo#animator-parameters" >}})配置。
