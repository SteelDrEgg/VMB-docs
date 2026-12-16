---
title: "Unity 插件（VMB FT Exporter）"
linkTitle: "Unity 插件"
description: "在 Unity 里提取模型的 VRChat 原生面捕设置，生成 Face Profile 并嵌入 Warudo 模型。"
weight: 10
---

VMB FT Exporter 是装在 Unity 工程里的编辑器插件。VRChat 模型的原生面捕设置写在 VRC Avatar Descriptor 里，Warudo 读不懂，导出 `.warudo` 后就丢了。这个插件在导出前把这些设置整理成一份 Face Profile，再嵌进导出的模型。之后 [Warudo 插件]({{< relref "/docs/integrations/warudo" >}})读取它来驱动表情。

插件包名是 `io.dregg.vmb.face`，装在制作模型的 Unity 工程里（`Packages/io.dregg.vmb.face`），在 Unity 里表现为 **VMB FT Exporter** 组件和 **Tools → VMB** 菜单。它读取模型根节点上 VRC Avatar Descriptor 里的原生面捕设置，不支持旧版 VRCFT 参数。插件本身不和 VMB 通信；导出的模型在 Warudo 里配合 [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})使用。

在 [Releases 页面](https://github.com/SteelDrEgg/VrMocapBox/releases/latest)下载 `.unitypackage`（安装器）或 UPM ZIP。当前版本 0.1.0，Face Profile v1，已在 Unity 2022.3.22f1 + VRChat Avatars SDK 3.10.7 + NDMF 1.15.3 + Pumkin's Warudo Exporter 1.6.2 下测试；Warudo 官方 SDK 路径在 Warudo SDK 0.12.0 + Unity 2021.3.45f2 下测试。


> [!NOTE]
> 已经拿到带 Profile 的 `.warudo` 模型，就不需要这个插件。完整的操作流程见教程 [将 VRChat 面捕用于 Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})。

## Face Profile 是什么

Face Profile 是一份映射表，记录每个面捕数值（张嘴、眨眼、视线……）应该驱动哪些形态键或 Animator 参数，以及怎么算。当前格式是 Profile v1，单份最多 2048 条规则、1 MiB。

Profile 有两种存放方式：

- **嵌入模型。** 烘焙（Bake）后 Profile 就存在导出的模型里，Warudo 加载模型即可读到。这是主要用法。
- **外部 JSON。** 用 **Export Profile** 保存成 `.json` 文件，在 Warudo 里手动选择。

## 安装

两种安装方式只选一种。

### 用 .unitypackage 安装器（推荐）

1. 双击下载的 `.unitypackage`，或用 **Assets → Import Package → Custom Package...** 导入，点击 **Import**。
2. 等 Unity 编译完成，弹出安装提示时选择 **Install**。没有弹窗时，打开 **Tools → VMB → Install FT Exporter**。
3. 安装器会把同版本的 ZIP 解压到 `Packages/io.dregg.vmb.face`。

<!-- TODO: 截图：Tools → VMB 菜单 -->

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

升级和卸载会把原来的包完整移到工程根目录的 `VmbFaceBackups/`，具体路径见 Console。安装器不会修改场景、prefab 或外部 Profile。确认用不到旧包后，可以自己清理备份。

## VMB FT Exporter 组件

在 Hierarchy 里选中模型根节点（挂着 VRC Avatar Descriptor 的物体），Inspector 底部点 **Add Component**，搜索 `vmb`，添加 **VMB FT Exporter**，也可以走 **Add Component → VMB → VMB FT Exporter**。组件只保存数据，不影响运行。

以下按钮和字段中，**Analyze**、**Export Profile**、**Advanced**、**Include Inactive Meshes** 需要工程里有 VRChat Avatars SDK 3.10.7 或更新版本。没有 VRChat SDK 时，组件上只有 **Last Bake** 和 **Bake Profile**。

<!-- TODO: 截图：VMB FT Exporter 组件的 Inspector 全貌 -->

| 控件 | 说明 |
|---|---|
| **Analyze** | 分析模型的面捕设置。装有 NDMF 1.15.3 及以上时，在临时副本上跑一次构建，读取构建后的结果；没有可用的 NDMF 时，只刷新源配置。分析不会导出模型，也不影响 Bake。编译或播放模式期间不可用。 |
| 摘要框 | **Analyze** 下方的提示框。第一行 `Source` 表示统计的是源模型，`NDMF preview` 表示统计的是构建后的副本。下面列出 Animator 目标数（`Animator targets`）、直接形态键数（`Direct blendshapes`）、自定义表达式数（`Custom expressions`）和眼骨状态（`Eye bones`：`On`、`Optional in Warudo`、`Off`）。没有可用映射时显示相应原因。 |
| **Warnings** | 有警告时出现的折叠栏，列出缺失的输入或目标。 |
| **Details and eye tracking** | 折叠栏，列出被跳过的未激活网格和视线状态等详情。 |
| **Enable FX Assignment** | 仅在装了 Pumkin's Warudo Exporter 且它的 **Assign FX Controller to Avatar Animator** 没勾选时出现，旁边有提示 `Pumkin FX assignment is off.`。点击后自动帮你勾选该选项，并关闭表情重命名。 |
| **Export Profile** | 重新分析并把 Profile 保存为 JSON 文件，默认文件名取自模型名，不必先点 **Analyze**。没有有效目标时不会写文件。 |
| **Last Bake · All Avatars** | 本次 Unity 会话中最近一次烘焙的报告，所有模型共用，请核对时间和 prefab 路径。状态有三种：`Embedded`（已嵌入并回读验证）、`Skipped`（跳过，附原因）、`Failed`（失败，附原因）。**Binding details** 折叠栏里是详细的绑定情况。 |
| **Advanced** | 折叠栏，里面是下面三项。有 VRChat SDK 时才有这个折叠栏，没有时 **Bake Profile** 直接显示。 |
| **Include Inactive Meshes** | 默认导出时跳过未激活的网格。如果模型的某些网格平时隐藏、运行时才打开，请勾选。修改后分析结果会刷新。 |
| *Pumkin bakes automatically.* | 装了 Pumkin 时显示的提示：使用 Pumkin 导出时自动烘焙，不需要手动点 **Bake Profile**。 |
| **Bake Profile** | 手动烘焙，仅用于 Warudo 官方 SDK 路径，见[下面](#warudo-官方-sdk-手动烘焙实验性)。 |

### 识别结果与错误

**Analyze** 和 Pumkin 自动导出优先读取原生面捕。

| 提示 | 含义 |
|---|---|
| `No valid FT mappings.` | 启用了原生面捕，但没有找到有效的目标。 |
| `Legacy VRCFT detected. Unsupported.` | 没有启用原生面捕，且在 Expression Parameters、FX 或根 Animator 里发现了至少两个不同的 `FT/v2/` 参数。这是旧版 VRCFT 参数，不支持。 |
| `No face tracking detected.` | 没有启用原生面捕，也没找到 VRCFT 参数。 |

> [!NOTE]
> 旧版 VRCFT 的判断只看参数名，自定义命名的参数可能识别不出来。

### 不支持旧版 VRCFT 参数

这个插件只处理 VRChat 原生面捕，不支持使用旧版 VRCFT 参数（`FT/v2/...`）的模型。请确认模型作者是否提供了原生面捕版本。VRCFT 本身仍可以作为 VMB 的面捕输入，见 [VRCFT 输入]({{< relref "/docs/inputs/vrcft" >}})。

## 用 Pumkin's Warudo Exporter 自动烘焙

Pumkin's Warudo Exporter 可以在 VRChat 模型所在的 Unity 2022 工程里直接导出 `.warudo`，推荐用它。获取方式见作者的 [Patreon 页面](https://www.patreon.com/notPumkin/posts/warudo-exporter-131719177)。

1. 模型的 VRC Avatar Descriptor 上启用原生面捕，根节点上挂着 VMB FT Exporter。
2. 需要 Animator 参数时，让 Pumkin 的 **Assign FX Controller to Avatar Animator** 保持勾选。没勾时点组件上的 **Enable FX Assignment**。很多模型的面捕要经过 FX 控制器驱动，不勾选表情不会动。
3. 正常点 Pumkin 的 **Export Warudo Mod** 导出。不用点 **Bake Profile**。
4. 在 Console 里看到 `[VMB] Exported`，组件的 **Last Bake** 显示 `Embedded`，就表示 Profile 已经嵌入。

自动烘焙只修改导出的副本，不会改动场景里的原模型。根节点上没有 VMB FT Exporter 组件时，自动流程会跳过。遇到问题时 Pumkin 会照常导出模型，只是跳过 Profile，原因记录在 Console 和 **Last Bake** 里。

## Warudo 官方 SDK 手动烘焙（实验性）

不用 Pumkin 时，可以用 Warudo 官方 SDK 导出，再手动烘焙。已验证烘焙和打包流程；完整 Humanoid 角色，以及多个手动烘焙的 Mod 同时加载，仍待验证。

1. 用官方 SDK 准备好 Mod 目录下的 `Character.prefab`，保存并退出 Prefab 编辑模式。建议先保存工程，首次烘焙会触发脚本编译。
2. 在 VMB FT Exporter 组件上点 **Bake Profile**（有 VRChat SDK 时在 **Advanced** 里），选择 Assets 下直接包含 `Character.prefab` 的目录。
   - 工程里有原生 Descriptor 时，会按源模型的相对网格路径，核对参数和形态键是否存在于目标 prefab，检查 Console 里的跳过项后弹窗确认 **Bake**。
   - 工程里没有可用的 Descriptor（比如官方 SDK 工程里没有 VRChat SDK）时，选择一份已有的 Profile v1 JSON。此路径只校验格式，能否匹配目标由 Warudo 检查。JSON 可以先在原来的 VRChat 工程里用 **Export Profile** 导出。
3. 等 Console 出现 `[VMB] Baked profile into` 后，再用官方 SDK 打包。
4. 保留 Mod 目录里生成的 `VmbProfile_<Prefab GUID>.cs` 和对应的 `.meta`，Profile 就存在里面。再次烘焙会更新同一个组件。移除源模型上的组件不会撤销已经写入的副本。

官方 SDK 可以单独安装此包，不需要 Pumkin、NDMF 或 VRChat SDK 就能走 JSON 路径。

## 备份：VmbProfiles/

Pumkin 自动烘焙时，会在 Unity 工程根目录的 `VmbProfiles/` 下留备份：

- `<模型对象名>.json`：Profile 的 JSON，可在 Warudo 里当外部 Profile 用。
- `<模型对象名>.txt`：prefab 路径和绑定报告，记录缺失或跳过的目标。

同名再次导出会覆盖原文件。

## 常见问题

| 现象 | 处理方法 |
|---|---|
| Analyze 显示 `Legacy VRCFT detected. Unsupported.` | 模型用的是旧版 VRCFT 参数，不受支持。确认是否有原生面捕版本。 |
| Analyze 显示 `No face tracking detected.` | 确认 VRC Avatar Descriptor 里启用了原生面捕。 |
| Analyze 显示 `No valid FT mappings.` | 原生面捕已启用但没有可绑定的目标，展开 **Warnings** 查看缺失项。 |
| 摘要里统计为空 | 部分模型的映射在构建时才生成。点 **Analyze**（需要 NDMF）检查构建副本。 |
| Last Bake 显示 `Skipped` | 看原因：根组件缺失、没有有效映射等。修好后重新导出。 |
| 导出后表情不动 | 使用 Pumkin 时确认勾选了 **Assign FX Controller to Avatar Animator**。再查 Warudo 里的 **Mapping** 是否为 `Ready`。 |
| 某些网格上的形态键没有被导出 | 这些网格平时是隐藏的。勾选 **Include Inactive Meshes** 后重新导出。 |
| 打包时报 CS2001 或脚本被跳过 | 插件没有安装在工程的 `Packages/io.dregg.vmb.face` 里，改用安装器或 ZIP 方式。 |
| 卸载后出现 Missing Script | 卸载前没有移除模型上的 **VMB FT Exporter** 组件。重新安装插件，移除组件后再卸载。 |
| 表情和 VRChat 里不完全一样 | Warudo 不运行 VRChat 的交互校准，也不重现 VRChat 菜单触发的集合切换。VMB 的面捕帧不含 Voice 和 Viseme，引用这些输入的规则会整条跳过。属于已知限制。 |

## 相关

- 教程：[将 VRChat 面捕用于 Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})
- [Warudo 插件（VMB Face Tracking）]({{< relref "/docs/integrations/warudo" >}})
- [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})
