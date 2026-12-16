---
title: "集成"
linkTitle: "集成"
description: "VrMocapBox 为第三方程序提供的插件：Unity 导出器和 Warudo 接收插件。"
weight: 40
icon: fa-solid fa-puzzle-piece
---

VrMocapBox（VMB）本体通过[输入]({{< relref "/docs/inputs" >}})和[输出]({{< relref "/docs/outputs" >}})与其他程序交换数据。有些程序没法只靠协议对接，需要在对方那边装一个插件。目前 VMB 提供两个插件，用来把 VRChat 模型自带的原生面捕设置带进 Warudo。

| 插件 | 装在哪里 | 作用 |
|---|---|---|
| [Unity 插件（VMB FT Exporter）]({{< relref "/docs/integrations/unity" >}}) | 制作模型的 Unity 工程 | 从模型的 VRChat 面捕设置里提取 Face Profile，嵌入导出的 `.warudo` 模型 |
| [Warudo 插件（VMB Face Tracking）]({{< relref "/docs/integrations/warudo" >}}) | Warudo | 接收 VMB 发来的面捕数据，按 Face Profile 驱动角色的表情和视线 |

## 两个插件的关系

二者是一条流水线的两端：

1. **Unity 侧导出。** VMB FT Exporter 读取模型的 VRChat 原生面捕设置，生成一份 Face Profile（哪个面捕数值驱动哪个形态键或 Animator 参数），并在导出 `.warudo` 模型时把它嵌进去。
2. **Warudo 侧读取。** VMB Face Tracking 资源读出模型里的 Face Profile，把 VMB 通过 [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})发来的面捕数据按 Profile 写到角色上。

只需制作模型的人才需要 Unity 插件。拿到别人导出好的 `.warudo` 模型时，只装 Warudo 插件即可。完整的一步步操作见教程：[将 VRChat 面捕用于 Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})。

## 获取

两个插件都在 [Releases 页面](https://github.com/SteelDrEgg/VrMocapBox/releases/latest)下载。Warudo 插件也可以在 Steam 创意工坊订阅。
