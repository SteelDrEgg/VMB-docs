---
title: "Warudo"
linkTitle: "Warudo"
description: "在 Warudo 中使用 VMB 驱动角色的表情和视线。"
weight: 20
---

VMB 把面捕数据发送给 Warudo。角色的 Face Profile 记录每个数值对应的形态键、动画参数和视线设置。[VMB Face Tracking]({{< relref "/docs/integrations/warudo/face-tracking" >}}) 插件读取这份配置，驱动你选中的角色。

> [!NOTE]
> **从 0.1.0 升级到 0.2.0**
>
> 已导出的 v1 角色无需重导，VMB 本体继续使用 0.0.2。新导出的 v2 面捕角色需要 Warudo 端的 **VMB Face Tracking 0.2.0**。
>
> 在 Unity 的 **Warudo Exporter → FT Profile** 中添加并启用 **VMB FT Exporter** 才会嵌入面捕配置。只导出普通角色时，保持 None 或停用组件即可，Warudo 端也无需安装面捕插件。

## 准备角色

- **已有内嵌 Face Profile 的 `.warudo` 角色**，直接在 Warudo 中加载即可，无需安装 Unity。
- **只有 VRChat 模型工程**，可用 [Warudo Exporter]({{< relref "/docs/integrations/unity/warudo-exporter" >}})（Unity 插件 0.2.0）导出角色并嵌入配置。
- **角色没有内嵌配置**，如果作者提供了匹配的 JSON，可在插件的 **Face Profile** 中选择它。不同模型的形态键和动画参数可能不同，请使用与角色版本匹配的文件。

## 连接面捕

1. 在 [Steam 创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3857134932)订阅 VMB Face Tracking，或按[安装说明]({{< relref "/docs/integrations/warudo/face-tracking" >}})手动安装。只选一种安装方式。
2. 在 Warudo 中添加 **VMB → VMB 面部追踪** 资源，选择目标角色，开启 **Enable Receiver**。
3. 在 VMB 中将面捕输入接到 [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})，确认目标端口与接收端一致，默认为 `39590`。
4. 确认状态显示 `Receiving face data`，**Profile Status** 显示 `Ready`。试着眨眼、张嘴和左右看。若只有部分动作生效，请查看[面捕兼容性]({{< relref "/docs/integrations/warudo/compatibility" >}})中的作者设置。
