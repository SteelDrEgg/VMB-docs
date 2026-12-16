---
title: 输出
linkTitle: 输出
description: VrMocapBox 的所有输出：把路由过来的数据发到 SteamVR、Warudo、另一台电脑上的 VMB 或面捕接收程序。
weight: 30
icon: fa-solid fa-right-from-bracket
---

输出把 VrMocapBox（VMB）里的数据发出去：发给 SteamVR 做虚拟追踪器，发给 Warudo 这样的接收程序，或者发给另一台电脑上的 VMB。每个输出只接收一种[类型]({{< relref "/docs/vmb/data-types" >}})的数据，数据通过[路由]({{< relref "/docs/vmb/routing" >}})从输入过来，你在输出的转发页里勾选要发哪些条目。

在主窗口的输出面板点 **+**，在添加窗口里选择要添加的输出。添加窗口按类型分成 **面捕**、**动捕**、**其他** 三类：面捕类型在 **面捕**，追踪器和姿态在 **动捕**，VMC（原始）在 **其他**。

VMC 和 VMB 这两个协议里有好几种类型，所以它们的输出不自带网络设置，而是挂在共享的[发射器]({{< relref "/docs/vmb/transceivers" >}})上。SteamVR 和 iFacialMocap 输出自带收发，网络设置直接写在输出里。

| 名称 | kind | 类型 | 发送到 | 收发方式 | 默认端口 |
|---|---|---|---|---|---|
| [SteamVR 输出]({{< relref "steamvr" >}}) | `vmt` | 追踪器 | 本机 SteamVR 里的虚拟追踪器 | 本机 SteamVR（经 VMB 驱动） | 39580（驱动，本机） |
| [VMC（原始）]({{< relref "vmc" >}}) | `vmc` | VMC（原始） | Warudo 等 VMC 接收程序 | VMC 发射器 | 39539 |
| [VMC 追踪器]({{< relref "vmc-tracker" >}}) | `vmc-tracker` | 追踪器 | VMC 接收程序 | VMC 发射器 | 39539 |
| [VMC 姿态]({{< relref "vmc-pose" >}}) | `vmc-pose` | 姿态 | VMC 接收程序 | VMC 发射器 | 39539 |
| [VMC 面捕]({{< relref "vmc-face" >}}) | `vmc-face` | 面捕 | VMC 接收程序（Perfect Sync） | VMC 发射器 | 39539 |
| [VMB 追踪器]({{< relref "vmb-tracker" >}}) | `vmb-tracker` | 追踪器 | 另一个 VMB | VMB 发射器 | 39590 |
| [VMB 姿态]({{< relref "vmb-pose" >}}) | `vmb-pose` | 姿态 | 另一个 VMB | VMB 发射器 | 39590 |
| [VMB 面捕]({{< relref "vmb-face" >}}) | `vmb-face` | 面捕 | 另一个 VMB、Warudo 的 VMB Face Tracking 插件 | VMB 发射器 | 39590 |
| [iFacialMocap 输出]({{< relref "ifacialmocap" >}}) | `ifacialmocap` | 面捕 | VSeeFace、Warudo 等 iFacialMocap 接收程序 | 自带（UDP） | 49983 |

> [!NOTE]
> 表里的端口是新建时的默认值，可以改。“默认端口”对 VMC、VMB 是发射器的目标端口，对 iFacialMocap 是接收程序的端口。

输入见[输入]({{< relref "/docs/inputs" >}})。
