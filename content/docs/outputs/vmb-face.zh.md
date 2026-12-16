---
title: VMB 面捕输出
linkTitle: VMB 面捕
description: 通过 VMB 协议发送 Unified Expressions 面捕和头部，可直接配合 Warudo 的 VMB Face Tracking 插件。
weight: 80
---

VMB 面捕输出用 VMB 协议发送面捕：每个 Unified Expressions（UE）表情一条消息，加上眼睛和头部。它既可以发给另一个 VMB，也是驱动 Warudo 的 **VMB Face Tracking** 插件的方式：插件接收这些数据，再按模型的面捕配置驱动表情，可以直接复用 VRChat 模型自带的原生面捕设置。

完整的操作流程见教程[将 VRChat 面捕用于 Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})，插件见[Warudo 集成]({{< relref "/docs/integrations/warudo" >}})。

| 项目 | 说明 |
|---|---|
| 接收 | [面捕]({{< relref "/docs/vmb/data-types#面捕" >}}) |
| 发送 | VMB 协议的面捕 |
| 收发方式 | VMB 发射器 |
| 默认端口 | 39590（发射器的目标端口） |
| 配置 kind | `vmb-face` |

## 设置

没有输出自己的设置，网络设置在发射器里（**发射器** 下拉列表选择或 **新建…**）：

| 字段（界面文字） | 默认值 | 说明 |
|---|---|---|
| **发射器** | 无 | 没有选发射器时不会发出任何数据。 |
| **目标地址** | `127.0.0.1` | 接收方 VMB 所在电脑的地址；同一台电脑填 `127.0.0.1`。 |
| **端口** | 39590 | 接收方监听的端口，VMB 协议默认 39590。 |
| **频率 (Hz)** | 60 | 每秒发送多少批。 |

给同一台电脑上的 Warudo 用时，目标就是默认的 `127.0.0.1:39590`；Warudo 在另一台电脑上时，目标填那台电脑的局域网地址。

## 条目

条目是 Unified Expressions 表情名、眼睛条目（`EyeLeftX` 等）和 `Head`。和 [VMC 面捕输出]({{< relref "vmc-face" >}})不同，VMB 面捕输出 **接受 Head**，头部位姿会一起发出去。一帧里的全部标量约 4 KB，会被拆成几个数据报，接收方靠结尾的 `End` 一起让它生效。

## 典型用法

1. 添加面捕输入（例如 [iFacialMocap 输入]({{< relref "/docs/inputs/ifacialmocap" >}})或 [VRCFT 输入]({{< relref "/docs/inputs/vrcft" >}})）。
2. 添加 **VMB 面捕** 输出，新建发射器，目标填 Warudo 所在电脑，端口 39590。
3. 在输入的转发页里全选条目，路由到这个输出。
4. 在 Warudo 里添加 VMB Face Tracking 资源并启用 **Enable Receiver**。

具体步骤和截图见[教程]({{< relref "/tutorials/vrchat-face-warudo" >}})。

> [!WARNING]
> Warudo 的 VMB Face Tracking 接收器监听所有 IPv4 网卡，请在可信网络中使用。

## 相关

- [VMB 面捕输入]({{< relref "/docs/inputs/vmb-face" >}})
- [Warudo 集成]({{< relref "/docs/integrations/warudo" >}})
- [教程：将 VRChat 面捕用于 Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})
- [VMB 协议]({{< relref "/docs/vmb/protocol" >}})
