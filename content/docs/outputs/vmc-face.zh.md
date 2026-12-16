---
title: VMC 面捕输出
linkTitle: VMC 面捕
description: 以 Perfect Sync（ARKit 52）通过 VMC 协议发送面捕。
weight: 50
---

VMC 面捕输出把面捕类型的数据按 Perfect Sync 发出去：每个 ARKit 表情一条 `Blend/Val`，名字是 ARKit 52 个表情名。接收端模型要带有这 52 个表情剪辑（也就是“Perfect Sync”模型），Warudo、VSeeFace 等程序可以直接接收。

VMC 协议本身只定义 `Blend/Val` 和 `Blend/Apply`，没有规定用哪套名字，所以输出提供两种命名风格，要和接收端模型的剪辑名一致。

| 项目 | 说明 |
|---|---|
| 接收 | [面捕]({{< relref "/docs/vmb/data-types#面捕" >}}) |
| 发送 | VMC 协议的 Perfect Sync 面捕 |
| 收发方式 | VMC 发射器 |
| 默认端口 | 39539（发射器的目标端口） |
| 配置 kind | `vmc-face` |

## 设置

| 字段（界面文字） | 默认值 | 说明 |
|---|---|---|
| **命名风格**（`naming`） | **Unity（EyeBlinkLeft）**（`unity`） | 表情名的写法，要和接收端模型的表情剪辑名一致。大多数 Perfect Sync 模型用 Unity 风格。**苹果（eyeBlinkLeft）**（`apple`）是苹果原名的小驼峰写法。 |
| **发射器** | 无 | 下拉列表选择或 **新建…**，没有选发射器时不会发出任何数据。 |

发射器的网络设置：**目标地址** 默认 `127.0.0.1`，**端口** 默认 39539，**频率 (Hz)** 默认 60。

## 条目

输出接收 Unified Expressions 表情名的条目和眼睛条目，发送时换算成 ARKit 52：同一个 ARKit 表情对应的几个 UE 条目取平均，所以从 UE 换回 ARKit 不丢信息；眨眼对应 `eyeBlink*`，视线按 `eyeLook*` 换算。没有任何对应条目的表情不发。

**拒收 Head**：头部位姿是姿态数据（`Bone/Pos Head`），不属于 Perfect Sync，所以转发页里 `Head` 那一格不能勾。要发头部，请另外使用 [VMC 姿态]({{< relref "vmc-pose" >}})输出。

VRM 预设表情（开心、生气等）不会发送，VMB 也不做这样的推断。

## 典型用法

让 Warudo 里的 Perfect Sync 模型动起来：添加面捕输入（例如 [iFacialMocap 输入]({{< relref "/docs/inputs/ifacialmocap" >}})），添加 VMC 面捕输出，新建发射器（目标 Warudo，默认 `127.0.0.1:39539`），在输入的转发页里勾选表情。如果表情不动，先检查 **命名风格**。

> [!TIP]
> 只用 VRChat 模型自带的原生面捕驱动 Warudo，请用 [VMB 面捕输出]({{< relref "vmb-face" >}})和 Warudo 的 VMB Face Tracking 插件，见[教程]({{< relref "/tutorials/vrchat-face-warudo" >}})。

## 注意事项

- 同一个发射器上同时挂了 [VMC 姿态]({{< relref "vmc-pose" >}})等输出时，它们合成一批发送。面捕和姿态不会冲突（面捕不发 `Head`）。
- 视线角度的换算按 `eyeLook*` 为 1 时转 30° 处理，这是 VMB 自己的假设，因为发送端并没有说明这个值。

## 相关

- [VMC 面捕输入]({{< relref "/docs/inputs/vmc-face" >}})
- [VMB 面捕输出]({{< relref "vmb-face" >}})
- [iFacialMocap 输出]({{< relref "ifacialmocap" >}})
- [数据类型：面捕]({{< relref "/docs/vmb/data-types#面捕" >}})
