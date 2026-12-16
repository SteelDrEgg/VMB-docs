---
title: 输入
linkTitle: 输入
description: VrMocapBox 能接收的所有数据来源：SteamVR、VMC、VMB、iFacialMocap、PaperTracker、VRCFT。
weight: 20
icon: fa-solid fa-right-to-bracket
---

输入负责把外部的数据读进 VrMocapBox（VMB）。每个输入只产出一种[类型]({{< relref "/docs/vmb/data-types" >}})的数据，再通过[路由]({{< relref "/docs/vmb/routing" >}})交给同类型的[输出]({{< relref "/docs/outputs" >}})。

输入分两种接收方式：

- **自带收发**：在自己的设置里填端口（SteamVR 则直接读本机的 SteamVR）。iFacialMocap、PaperTracker、VRCFT 属于这一种。
- **接收器**：VMC 和 VMB 一个协议里有好几种类型，所以端口放在共享的[接收器]({{< relref "/docs/vmb/transceivers" >}})里，输入在参数页的下拉列表里选择或新建接收器。

在 VMB 里点输入面板底部的“+”，打开添加窗口，按“面捕 / 动捕 / 其他”分类添加。归类规则是：面捕类型归“面捕”，追踪器和姿态归“动捕”，其余（目前只有 VMC（原始））归“其他”。

## 一览

| 名称 | kind | 类型 | 接收自 | 收发方式 | 默认端口 |
|---|---|---|---|---|---|
| [SteamVR]({{< relref "/docs/inputs/steamvr" >}}) | `steamvr` | 追踪器 | 本机运行的 SteamVR | 本机 SteamVR | 无 |
| [VMC（原始）]({{< relref "/docs/inputs/vmc" >}}) | `vmc` | VMC（原始） | 任何 VMC 程序 | VMC 接收器 | 39540 |
| [VMC 追踪器]({{< relref "/docs/inputs/vmc-tracker" >}}) | `vmc-tracker` | 追踪器 | 发 VMC 的程序 | VMC 接收器 | 39540 |
| [VMC 姿态]({{< relref "/docs/inputs/vmc-pose" >}}) | `vmc-pose` | 姿态 | 发 VMC 的动捕程序 | VMC 接收器 | 39540 |
| [VMC 面捕]({{< relref "/docs/inputs/vmc-face" >}}) | `vmc-face` | 面捕 | 发 Perfect Sync 的程序 | VMC 接收器 | 39540 |
| [VMB 追踪器]({{< relref "/docs/inputs/vmb-tracker" >}}) | `vmb-tracker` | 追踪器 | 另一个 VMB | VMB 接收器 | 39590 |
| [VMB 姿态]({{< relref "/docs/inputs/vmb-pose" >}}) | `vmb-pose` | 姿态 | 另一个 VMB | VMB 接收器 | 39590 |
| [VMB 面捕]({{< relref "/docs/inputs/vmb-face" >}}) | `vmb-face` | 面捕 | 另一个 VMB | VMB 接收器 | 39590 |
| [iFacialMocap]({{< relref "/docs/inputs/ifacialmocap" >}}) | `ifacialmocap` | 面捕 | iPhone 上的 iFacialMocap | 自带（UDP） | 49983 |
| [PaperTracker]({{< relref "/docs/inputs/papertracker" >}}) | `papertracker` | 面捕 | PaperTracker 的“输出扩展” | 自带（UDP） | 9100 |
| [VRCFT]({{< relref "/docs/inputs/vrcft" >}}) | `vrcft` | 面捕 | VRCFaceTracking | 自带（UDP） | 9000 |

端口是新建接收器或添加输入时的默认值，可以改。VMC 和 VMB 的输入都需要在参数页里选一个接收器，没选的输入收不到数据。

## 相关

- [基本概念]({{< relref "/docs/vmb/concepts" >}})
- [接收器与发射器]({{< relref "/docs/vmb/transceivers" >}})
- [路由]({{< relref "/docs/vmb/routing" >}})
