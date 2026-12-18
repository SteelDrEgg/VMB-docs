---
title: VMB FT Exporter
linkTitle: FT Exporter
description: "在 Unity 中检查 Native 或 VRCFT 面捕，生成角色的 Face Profile。"
weight: 20
---

**VMB FT Exporter** 是 Unity 里的可选组件。它读取角色的面捕设置，生成一份 Face Profile，告诉 Warudo 插件该驱动哪些目标。只导出普通角色时可以跳过这个组件。

## 在角色上启用面捕

1. [安装 Unity 插件]({{< relref "/docs/integrations/unity" >}})，在 Unity 2022 打开 **Tools → VMB → Warudo Exporter**，选择带 VRC Avatar Descriptor 的角色根节点。
2. 在 **FT Profile** 旁点 **Add**，已有组件时点 **Edit**。也可以直接在根节点选择 **Add Component → VMB → VMB FT Exporter**。
3. 在 Inspector 勾选组件，选择 **Mode**，点 **Analyze** 检查结果。分析需要 VRChat Avatars SDK 3.10.7 或更高版本。
4. 回到 [Warudo Exporter]({{< relref "/docs/integrations/unity/warudo-exporter" >}}) 导出角色。导出器会自动嵌入配置，无需点 **Export Profile** 或 **Bake Profile**。界面示例见[导出教程]({{< relref "/tutorials/unity-warudo-exporter" >}})第 4 步。

组件未添加或未启用时，直接导出会生成普通角色。组件已启用却没有有效目标时，导出会中止。0.2.0 生成的 Face Profile v2 需要 Warudo 插件 0.2.0。

## 选择模式（Mode）

在 Unity 中按角色安装的面捕方案选择。Warudo 会读取导出时写入的配置，无需再选模式。

| Mode | 适用情况 |
|---|---|
| **Auto** | 默认选项。优先使用已启用的原生面捕，否则检查 VRCFT。原生配置已启用但无效时会报错。 |
| **Native** | 读取 VRC Avatar Descriptor 的原生面捕规则，将表情映射到形态键和 Animator 参数。 |
| **VRCFT** | 从 Expression Parameters 读取支持的 VRCFT 参数，由角色的 FX 控制器处理表情。两套方案并存时，选此项可指定使用 VRCFT。 |

模式与 VMB 的输入来源相互独立。例如，用 iFacialMocap 驱动 VRCFT 角色时，只需把 iFacialMocap 输入连接到 [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})，无需额外运行 VRCFaceTracking。

## 查看分析结果

**Analyze** 不会导出角色。装有受支持的 NDMF 时，它会构建临时副本，显示 **NDMF preview**。否则显示 **Source**，只统计源角色。部分参数在构建时才生成，最终绑定以导出的角色为准。

- **Native** 显示 Animator 浮点参数、形态键、眼骨状态和自定义表达式数量。需要包含未激活的网格时，勾选 **Advanced → Include Inactive Meshes**。
- **VRCFT** 显示直写输入（direct）、二进制输入（binary inputs）、开关（switches）和眼骨状态。若提示缺少 Expression Parameters 或找不到支持的 VRCFT v2 输入，先确认角色已安装对应方案和构建依赖。
- 展开 **Warnings** 查看缺失或跳过的项目。**Details and eye tracking** 提供网格和视线详情。选择 VRCFT 时会隐藏原生网格选项。

## 单独导出 JSON

**Export Profile** 会重新分析角色并保存 JSON，无需先点 Analyze。没有有效目标时不会写文件。独立 JSON 无法核对最终角色的绑定，请使用与角色版本匹配的文件。

Warudo 优先读取角色内嵌的配置。只有角色没有内嵌配置时，才会使用 **Face Profile** 选中的外部 JSON。详见 [Face Tracking]({{< relref "/docs/integrations/warudo/face-tracking" >}})。

## 烘焙报告

**Last Bake · All Avatars** 显示当前 Unity 会话里所有角色共用的最近一次烘焙报告。核对时间和 prefab 路径。Embedded 表示配置已嵌入并回读验证，Skipped 或 Failed 会附带原因。展开 **Binding details** 查看详情。

## 用 Pumkin's Warudo Exporter 自动烘焙

Pumkin 自动烘焙仅支持 **Native**。VRCFT 角色请使用上面的 VMB Warudo Exporter 直接导出。Pumkin 下载见作者的 [Patreon 页面](https://www.patreon.com/notPumkin/posts/warudo-exporter-131719177)。

1. 在角色根节点启用 VMB FT Exporter，确认 Analyze 显示 Native。
2. 需要 Animator 参数时，让 Pumkin 的 **Assign FX Controller to Avatar Animator** 保持勾选。没勾时点组件上的 **Enable FX Assignment**。很多模型的面捕要经过 FX 控制器驱动，不勾选表情不会动。
3. 正常点 Pumkin 的 **Export Warudo Mod** 导出。不用点 **Bake Profile**。
4. 在 Console 里看到 `[VMB] Exported`，组件的 **Last Bake** 显示 `Embedded`，就表示 Profile 已经嵌入。

自动烘焙只修改导出的副本，不会改动场景里的原模型。根节点上没有 VMB FT Exporter 组件时，自动流程会跳过。遇到问题时 Pumkin 会照常导出模型，只是跳过 Profile，原因记录在 Console 和 **Last Bake** 里。

## Warudo 官方 SDK 手动烘焙（实验性）

不用 Pumkin 时，可以用 Warudo 官方 SDK 导出，再手动烘焙。已验证烘焙和打包流程；完整 Humanoid 角色，以及多个手动烘焙的 Mod 同时加载，仍待验证。

1. 用官方 SDK 准备好 Mod 目录下的 `Character.prefab`，保存并退出 Prefab 编辑模式。建议先保存工程，首次烘焙会触发脚本编译。
2. 在 VMB FT Exporter 组件上点 **Bake Profile**（有 VRChat SDK 时在 **Advanced** 里），选择 Assets 下直接包含 `Character.prefab` 的目录。
   - 角色启用原生面捕且 Mode 未指定 VRCFT 时，会按源模型的相对网格路径，核对参数和形态键是否存在于目标 prefab，检查 Console 里的跳过项后弹窗确认 **Bake**。
   - 其他情况下（比如官方 SDK 工程里没有 VRChat SDK），选择一份已有的 Profile JSON (v1 / v2)。此路径只校验格式，能否匹配目标由 Warudo 检查。JSON 可以先在原来的 VRChat 工程里用 **Export Profile** 导出。
3. 等 Console 出现 `[VMB] Baked profile into` 后，再用官方 SDK 打包。
4. 保留 Mod 目录里生成的 `VmbProfile_<Prefab GUID>.cs` 和对应的 `.meta`，内嵌配置保存在目标 prefab 的组件上。再次烘焙会更新同一个组件。移除源模型上的组件不会撤销已经写入的副本。

官方 SDK 可以单独安装此包，不需要 Pumkin、NDMF 或 VRChat SDK 就能走 JSON 路径。

## 备份：VmbProfiles/

Pumkin 自动烘焙时，会在 Unity 工程根目录的 `VmbProfiles/` 下留备份：

- `<模型对象名>.json`：Profile 的 JSON，可在 Warudo 里当外部 Profile 用。
- `<模型对象名>.txt`：prefab 路径和绑定报告，记录缺失或跳过的目标。

同名再次导出会覆盖原文件。

## 常见问题

| 现象 | 处理方法 |
|---|---|
| 未识别到面捕 | 检查 Mode、角色依赖和构建后的参数。 |
| Analyze 显示 `No valid FT mappings.` | 原生面捕已启用但没有可绑定的目标，展开 **Warnings** 查看缺失项。 |
| 摘要里统计为空 | 部分模型的映射在构建时才生成。点 **Analyze**（需要 NDMF）检查构建副本。 |
| Last Bake 显示 `Skipped` | 看原因：根组件缺失、没有有效映射等。修好后重新导出。 |
| 导出后表情不动 | 使用 Pumkin 时确认勾选了 **Assign FX Controller to Avatar Animator**。再查 Warudo 里的 **Profile Status** 是否为 `Ready`。 |
| 某些网格上的形态键没有被导出 | 这些网格平时是隐藏的。勾选 **Include Inactive Meshes** 后重新导出。 |
| 打包时报 CS2001 或脚本被跳过 | 插件没有安装在工程的 `Packages/io.dregg.vmb.face` 里，改用安装器或 ZIP 方式。 |
| 卸载后出现 Missing Script | 卸载前没有移除模型上的 **VMB FT Exporter** 组件。重新安装插件，移除组件后再卸载。 |
| 表情和 VRChat 里不完全一样 | Warudo 不运行 VRChat 的交互校准，也不重现 VRChat 菜单触发的集合切换。VMB 的面捕帧不含 Voice 和 Viseme，引用这些输入的规则会整条跳过。属于已知限制。 |

## 相关

- 教程：[将 VRChat 面捕用于 Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})
- [Warudo 插件（VMB Face Tracking）]({{< relref "/docs/integrations/warudo/face-tracking" >}})
- [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})
