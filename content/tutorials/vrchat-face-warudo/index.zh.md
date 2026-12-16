---
title: "将 VRChat 面捕用于 Warudo"
linkTitle: "VRChat 面捕用于 Warudo"
description: "把 VRChat 模型自带的原生面捕设置带进 Warudo，用 VMB 驱动表情。"
weight: 20
categories: [Tutorial]
---

很多 VRChat 模型已经调好了原生面捕：哪个追踪数值驱动哪个形态键，都写在模型里。本教程把这套设置原样带进 Warudo，再由 VMB 把面捕数据发过去，模型在 Warudo 里的表情就会和在 VRChat 里一样。

整个流程分三部分：

1. 在 Unity 里给模型装上 VMB FT Exporter，导出带 Profile 的 `.warudo` 模型。
2. 在 Warudo 里添加 VMB Face Tracking 资源，绑定到角色。
3. 在 VMB 里添加 VMB 面捕输出，把面捕数据发给 Warudo。

## 准备工作

- 一个在 VRC Avatar Descriptor 上启用了 VRChat 原生面捕的模型 Unity 工程。使用旧版 VRCFT 参数的模型不受支持。
- 能把模型导出为 `.warudo` 的工具：Pumkin's Warudo Exporter（推荐，见[第 4 步](#4-烘焙-profile)），或 Warudo 官方 SDK（实验性）。
- 已安装 Warudo 和 VMB，并且 VMB 里已经有一个面捕输入（本教程以 iFacialMocap 为例）。

已测试的版本：Unity 2022.3.22f1、VRChat Avatars SDK 3.10.7、NDMF 1.15.3、Pumkin's Warudo Exporter 1.6.2。官方 SDK 路径在 Warudo SDK 0.12.0、Unity 2021.3.45f2 上测试。

> [!TIP]
> 已经有带 Profile 的 `.warudo` 模型？比如别人帮你导出好了，那么 Unity 部分可以全部跳过，直接从[第 5 步](#5-在-warudo-中添加-vmb-face-tracking)开始。

## 下载插件

| 插件 | 获取方式 |
|---|---|
| Unity 插件 | [Releases 页面](https://github.com/SteelDrEgg/VrMocapBox/releases/latest)，下载 `.unitypackage` 文件 |
| Warudo 插件 | 推荐在 [Steam 创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3857134932) 订阅；也可以在同一个 [Releases 页面](https://github.com/SteelDrEgg/VrMocapBox/releases/latest) 下载 |

Warudo 插件只装一份：订阅了创意工坊就不要再手动放文件。手动安装时，先退出 Warudo，再把 `VmbFaceTracking.warudo` 放进 Warudo 数据目录下的 `Plugins` 文件夹。

## 1. 在 Unity 中导入 VMB 插件

打开模型的 Unity 工程，选择 **Assets → Import Package → Custom Package...**，选中下载的 `.unitypackage`。

![导入自定义包](unity-import-custom-package.png)

在弹出的窗口中保持全部勾选，点击 **Import**。

![导入窗口](import-unity-package.png)

## 2. 安装 FT Exporter

导入的包只是一个安装器。等 Unity 编译完成后，打开 **Tools → VMB → Install FT Exporter** 完成安装。如果编译完成后直接弹出了安装提示，点 **Install** 也一样。

![安装 FT Exporter](unity-vmb-tools-install.png)

## 3. 给模型添加 VMB FT Exporter

在 Hierarchy 中选中模型的根节点（挂着 VRC Avatar Descriptor 的那个物体），在 Inspector 底部点击 **Add Component**，搜索 `vmb`，添加 **VMB FT Exporter**。

![添加 VMB FT Exporter 组件](unity-component-vmb.png)

### 这个组件做什么

VRChat 模型的原生面捕设置写在 VRC Avatar Descriptor 里，由 VRChat 在游戏内执行。Warudo 读不懂这些设置，模型导出成 `.warudo` 后，这部分信息就丢了。

VMB FT Exporter 负责在导出前把这些设置保存下来。它做两件事：

1. **提取**：分析模型的面捕设置，整理成一份 Profile。
2. **烘焙**（Bake）：把 Profile 嵌入导出的 `.warudo` 模型里。

Profile 是一份映射表，记录每个面捕数值（比如张嘴、眨眼、视线）应该驱动哪些形态键或 Animator 参数，以及怎样驱动。模型加载进 Warudo 后，VMB Face Tracking 读取嵌在模型里的 Profile，按和 VRChat 相同的规则，把 VMB 发来的面捕数据写到模型上。所以面捕效果取决于模型本身的设置，不需要在 Warudo 里重新调。

### 检查识别结果

可以点一下组件上的 **Analyze**，确认它识别到了模型的面捕设置。没识别到时会显示 `No face tracking detected.` 或 `Legacy VRCFT detected. Unsupported.`。

导出时默认跳过未激活的网格。如果模型的某些网格平时隐藏、运行时才打开，在 **Advanced** 中勾选 **Include Inactive Meshes**。

## 4. 烘焙 Profile

烘焙方式取决于你用什么工具导出模型，二选一即可。

推荐使用 Pumkin's Warudo Exporter，可以在作者的 [Patreon 页面](https://www.patreon.com/notPumkin/posts/warudo-exporter-131719177)获取。Warudo 官方 SDK 基于 Unity 2021，而 VRChat 模型工程通常是 Unity 2022，用官方 SDK 就得把模型迁移到另一个 Unity 2021 工程里再导出。Pumkin's Warudo Exporter 可以直接在 VRChat 模型所在的 Unity 2022 工程里导出 `.warudo` 模型，方便很多。

### 使用 Pumkin's Warudo Exporter

什么都不用做。Pumkin 导出时，VMB 会自动烘焙 Profile，组件上也会显示 *Pumkin bakes automatically.*

唯一要确认的是：在 Pumkin's Warudo Exporter 中勾选 **Assign FX Controller to Avatar Animator**。很多模型的面捕要经过 FX 控制器驱动，不勾选的话表情不会动。

![勾选 Assign FX Controller to Avatar Animator](pumkin-check-assign-fx.png)

然后照常点击 **Export Warudo Mod** 导出即可。导出后在 Console 中可以看到 `[VMB] Exported`，组件的 **Last Bake** 显示 `Embedded` 表示 Profile 已经嵌入。

自动烘焙只修改导出的副本，不会改动场景里的原模型。工程根目录的 `VmbProfiles/` 下还会留一份同名 JSON 作为备份。

### 使用 Warudo 官方 SDK

先用官方 SDK 准备好 Mod 目录下的 `Character.prefab`，保存并退出 Prefab 编辑模式。

然后在 VMB FT Exporter 组件中展开 **Advanced**，点击 **Bake Profile**，选择直接包含 `Character.prefab` 的目录。

![在 Advanced 中点击 Bake Profile](unity-vmb-exporter-bake-profile.png)

首次烘焙会触发脚本编译。等 Console 出现 `[VMB] Baked profile into` 后，再用官方 SDK 编译出 `.warudo` 模型。Mod 目录里生成的 `VmbProfile_<GUID>.cs` 和对应的 `.meta` 要保留，Profile 就存在里面。

如果官方 SDK 工程里没有 VRChat SDK 和 Avatar Descriptor，先在模型原来的 VRChat 工程里点 **Export Profile** 保存一份 JSON，烘焙时按提示选择这个 JSON。

## 5. 在 Warudo 中添加 VMB Face Tracking

在 Warudo 中加载刚导出的角色，然后点击添加资源，在 **VMB** 分类下选择 **VMB Face Tracking**。

![添加 VMB Face Tracking 资源](warudo-add-vmb-face-asset.png)

在资源设置中，把 **Target Character** 设置为刚添加的角色，也就是 **Character 1**。

![设置 Target Character](warudo-vmb-receiving-data.png)

确认 **Enable Receiver** 为 **Yes**，**Port** 保持默认的 `39590`。

设置好后，**Mapping** 一栏应显示 `Ready` 和目标数量，末尾的 `(embedded)` 表示正在使用模型内嵌的 Profile。**Face Profile** 留空即可，它只在模型没有内嵌 Profile 时用来选择外部 JSON。

## 6. 在 VMB 中添加 VMB 面捕输出

回到 VMB，点击输出区左下角的 **+**，在 **Face** 分类中选择 **VMB face**。

![添加 VMB 面捕输出](vmb-add-vmb-face-out.png)

新输出的发送目标默认是本机的 `127.0.0.1:39590`，正好对应 Warudo 中 VMB Face Tracking 的默认端口。可以在 **Settings** 中把名字改成好认的，比如 `Warudo face`。

![输出设置](vmb-rename-warudo-face-out.png)

如果 Warudo 运行在另一台电脑上，把发送目标改成那台电脑的局域网地址。接收端没有认证，请只在可信的网络中使用。一个端口只配一个发送端，不要让多个输出同时发给同一个 Warudo 端口。

最后选中面捕输入，在 **Routing** 中勾选要发给 `Warudo face` 的表情分组。**Head** 不用勾，VMB Face Tracking 不使用头部数据。

![把面捕输入路由到 Warudo face](vmb-setup-ifacialmocap-forward.png)

## 7. 确认效果

Warudo 中 VMB Face Tracking 资源的顶部显示 **Receiving face data** 时，说明数据已经到达。试着张嘴、单眼眨眼、左右看，确认模型跟着动。如果左右反了，切换 **Mirror Tracking**。如果眼睛不会动，请尝试切换 **Eye Bone Tracking** 的不同设置（**Profile**、**On**、**Off**）。

确认无误后记得保存 Warudo 场景。

![Warudo 中的效果](warudo-salt-fermate-smile.png)

## 常见问题

| 现象 | 处理方法 |
|---|---|
| Analyze 显示 `Legacy VRCFT detected. Unsupported.` | 模型使用的是旧版 VRCFT 参数，不受支持。确认模型作者是否提供原生面捕版本。 |
| Warudo 没有收到数据 | 检查 **Enable Receiver** 是否开启，VMB 中输出类型是否为 VMB face、路由是否勾选、端口是否一致，以及是否有其他程序占用同一端口。打开 **Monitor UE Values** 可以查看收到的原始数值。 |
| 收到数据但表情不动 | 查看 **Mapping** 是否为 `Ready`。使用 Pumkin 时确认勾选了 **Assign FX Controller to Avatar Animator**。再检查有没有其他蓝图在驱动同一个形态键。 |
| 能眨眼但眼球不转 | 把 **Eye Bone Tracking** 从 **Profile** 改为 **On**，并确认模型有 Humanoid 双眼。视线幅度过大或转了两次时，改回 **Profile** 或选 **Off**。 |
| 表情和 VRChat 里不完全一样 | Warudo 不运行 VRChat 的交互校准，部分权重的计算方式也可能不同，属于已知限制。 |
