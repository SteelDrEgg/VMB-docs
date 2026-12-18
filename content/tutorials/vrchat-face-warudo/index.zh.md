---
title: "将 VRChat 面捕用于 Warudo"
linkTitle: "VRChat 面捕用于 Warudo"
description: "用 VMB 把面捕数据发给 Warudo，让角色跟着你眨眼、张嘴和转动视线。"
weight: 20
categories: [Tutorial]
---

本例用 iPhone 上的 iFacialMocap 采集表情，由电脑上的 VrMocapBox（VMB）转发给 Warudo。

## 准备工作

- 准备一个带面捕配置的 `.warudo` 角色文件。只有 Unity 工程时，先[导出角色]({{< relref "/tutorials/unity-warudo-exporter" >}})，在第 4 步带上面捕配置。
- 在运行 Warudo 的电脑上[安装并打开 VMB]({{< relref "/docs/vmb/install" >}})。
- 在 [Steam 创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3857134932)订阅 **VMB Face Tracking**，下载完成后重启 Warudo。已有手动安装版时，直接[更新到 0.2.0]({{< relref "/docs/integrations/warudo/face-tracking#安装升级与卸载" >}}) 即可。

## 1. 在 Warudo 中选择要驱动的角色

在 Warudo 中[加载你的角色]({{< relref "/tutorials/unity-warudo-exporter#load-character" >}})。点击资源列表下方的 **+**，在 **VMB** 分类里选择 **VMB 面部追踪（VMB Face Tracking）**。

![在添加资源窗口选择 VMB Face Tracking](warudo-add-vmb-face-asset.png)

在新添加的资源里，把 **Enable Receiver** 设为 **Yes**，**Port** 保持 `39590`。在 **Target Character** 中选择你的角色，图中选的是 **Character 1**。

**Profile Status** 显示 `Ready` 和 `(embedded)`，说明插件已读到角色自带的面捕配置。**Face Profile** 留空即可。

![Profile Status 已就绪，顶部显示 Receiver started, waiting for data](/img/warudo-vmb-ft-properties.png)

顶部的 `Receiver started, waiting for data` 表示 Warudo 正在等 VMB 发送数据。接下来切到 VMB。

## 2. 在 VMB 中转发表情

### 接收手机面捕

如果 VMB 已经能收到面捕数据，直接[添加输出](#output)。

1. 让 iPhone 和电脑连到同一个局域网，打开手机上的 iFacialMocap。
2. 在 VMB 左下方的 **输入源（Sources）** 面板点 **+**，选择 **面捕 → iFacialMocap**。
3. 在 **手机 IP 地址** 填入手机应用顶部显示的地址，点击 **应用（Apply）**。
4. 点击右上角的 **启动（Start）**。如果按钮显示 **停止（Stop）**，说明 VMB 已在运行。

等输入卡片上的接收速率大于 `0 pps`，就可以转发表情了。

### 把表情发给 Warudo {#output}

在右下方的 **输出（Outputs）** 面板点 **+**，选择 **面捕 → VMB 面捕（VMB face）**。

![在输出面板点击加号，选择 VMB face](vmb-add-vmb-face-out.png)

在 **参数（Settings）** 里确认 **发射器（Transmitter）** 指向 `127.0.0.1:39590`。这是本机 Warudo 的接收地址。图中把这个输出命名为 `Warudo face`，你可以沿用默认名称。

![输出的发射器指向本机 127.0.0.1:39590](vmb-rename-warudo-face-out.png)

选中左下方的**面捕输入**，打开 **转发（Routing）** 页。在刚才添加的输出那一列，勾选要转发的表情分组。图中勾选了从 **Eyes** 到 **Tongue** 的所有组，**Head** 留空。

![选中 iFacialMocap 输入，在 Warudo face 一列勾选表情分组](vmb-setup-ifacialmocap-forward.png)

## 3. 确认效果

回到 Warudo，打开 **VMB Face Tracking**。顶部变成 `Receiving face data`，说明面捕数据已经到达。

试着张嘴、单眼眨眼，再左右看。角色能跟着你做这些动作，就可以保存 Warudo 场景了。

![Warudo 中的角色跟随面捕微笑](warudo-salt-fermate-smile.png)

想让表情更明显或调整视线幅度，可以使用[输入映射]({{< relref "/docs/integrations/warudo/face-tracking#input-mapping" >}})。

## 常见问题

| 遇到的情况 | 处理方法 |
|---|---|
| 输入一直显示 `0 pps` | 检查手机 IP、网络和[防火墙设置]({{< relref "/docs/inputs/ifacialmocap#状态与诊断" >}})。 |
| Warudo 一直在等数据 | 检查**转发**页是否勾对了输出列，以及发射器端口是否和 Warudo 一致。 |
| **Profile Status** 显示 `Select a profile` | 角色文件里没有面捕配置。请[带上面捕配置重新导出]({{< relref "/tutorials/unity-warudo-exporter#face-tracking" >}})，或[使用已有的外部配置]({{< relref "/docs/integrations/warudo/face-tracking#内嵌-profile-与外部-profile" >}})。 |
| 已收到数据，但表情不动 | 确认 **Profile Status** 显示 `Ready`，再查[面捕兼容性表]({{< relref "/docs/integrations/warudo/compatibility" >}})。Hash 原生面捕还要[用蓝图开启眼部和嘴部追踪](#animator-parameters)。 |
| 左右反了 | 切换 **Mirror Tracking**。 |
| 能眨眼，眼球却不转 | 把 **Eye Bone Tracking** 设为 **On**。如果视线转动幅度过大，改回 **Profile** 或选 **Off**。 |

Warudo 在另一台电脑上时，按[跨电脑连接说明]({{< relref "/docs/integrations/warudo/face-tracking#与-vmb-连接" >}})设置发射器地址。请只在可信的局域网内使用。

## 用蓝图开启 Hash 原生面捕 {#animator-parameters}

Hash 的原生面捕有两个开关，分别控制眼睛和嘴巴。可以用一张蓝图在启用时把它们都打开。其他角色需要的参数以[面捕兼容性表]({{< relref "/docs/integrations/warudo/compatibility" >}})或作者说明为准。

1. 等角色加载完成，在 Warudo 的蓝图页新建蓝图，命名为 `Enable FT`。
2. 添加一个 **On Enable Blueprint** 节点，再从 **Animation** 分类添加两个 **Set Animator Controller Float** 节点。
3. 两个 Float 节点的 **Asset** 都选之前绑定的角色，**Value** 都填 `1`。第一个节点的 **Parameter** 选 `EyeTrackingActive`，第二个选 `LipTrackingActive`。
4. 从 **On Enable Blueprint** 的 **Exit** 拖到第一个 Float 节点的 **Enter**，再把它的 **Exit** 连到第二个节点的 **Enter**。

![蓝图启用时依次把 EyeTrackingActive 和 LipTrackingActive 设为 1](warudo-animator-parameters.png)

启用蓝图，再试着眨眼和张嘴。如果连线前蓝图就已启用，关闭再重新启用一次，让这两个设置生效。
