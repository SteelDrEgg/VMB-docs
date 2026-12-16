---
title: VMB
linkTitle: VMB
description: VrMocapBox（VMB）是什么、能做什么，以及本栏目的阅读顺序。
weight: 10
icon: fa-solid fa-box-open
---

VrMocapBox（VMB）是一个轻量的 Windows 桌面程序，用来连接 VR 生态（SteamVR、VRChat 面捕）和动捕生态（VMC 协议、面捕应用、Warudo 等）。它把多个来源的数据按类型、按条目整合起来，再转发给一个或多个输出。

## 能做什么

- **合并**：身体来自全身追踪（VMC），手指来自动捕手套（VMC），合并成一路 VMC 发给 Warudo。
- **跨机器转发**：机器 1 上的头显、手柄、追踪器，通过网络发到机器 2，在机器 2 的 SteamVR 里变成虚拟追踪器。
- **透传并替换**：把一路 VMC 原样转发，只把其中几根骨骼换成另一个输入的数据。
- **转发面捕**：把 PaperTracker、VRCFT、iFacialMocap 的面捕数据发给 Warudo 等程序。

VMB 不做 IK，不做滤波和平滑，数据原样转发，只在边界做坐标系和格式转换。

## 数据流

```
输入                      路由                       输出
┌───────────────┐                               ┌──────────────┐
│ SteamVR       │──[追踪器]──┐                ┌─│ VMB 追踪器    │──► 发射器 ──► 另一台电脑
├───────────────┤            │                │ ├──────────────┤
│ VMC 姿态       │──[姿态]────┼──► 按条目选择 ──┼─│ VMC 姿态     │──► 发射器 ──► Warudo
│ (接收器 :39540)│            │                │ ├──────────────┤
├───────────────┤            │                 │ │ SteamVR 输出 │──► 本机虚拟追踪器
│ iFacialMocap  │──[面捕]────┘                 └─│ VMB 面捕     │──► 发射器 ──► Warudo 插件
└───────────────┘                                └─────────────┘
```

每个输入产出一种类型的数据，每个输出接收一种类型的数据。路由决定“输出的每个条目来自哪个输入”。

## 本栏目导航

| 页面 | 内容 |
|---|---|
| [安装]({{< relref "/docs/vmb/install" >}}) | 系统要求、下载、首次启动、文件位置、更新与卸载 |
| [基本概念]({{< relref "/docs/vmb/concepts" >}}) | 输入、输出、类型、条目、路由、接收器、发射器 |
| [数据类型]({{< relref "/docs/vmb/data-types" >}}) | 追踪器、姿态、面捕、VMC（原始）的条目与坐标系 |
| [路由]({{< relref "/docs/vmb/routing" >}}) | 转发页、冲突、超时，以及合并和透传替换的例子 |
| [接收器与发射器]({{< relref "/docs/vmb/transceivers" >}}) | VMC、VMB 的网络设置 |
| [界面]({{< relref "/docs/vmb/interface" >}}) | 标题栏、菜单、面板和详情页 |
| [网络与防火墙]({{< relref "/docs/vmb/network" >}}) | 跨机器转发、Windows 防火墙、无头显的 SteamVR 设置 |
| [命令行与配置文件]({{< relref "/docs/vmb/cli" >}}) | `vrmocapbox-cli` 和配置文件格式 |
| [VMB 协议]({{< relref "/docs/vmb/protocol" >}}) | 两个 VMB 之间通信用的协议参考 |

具体的输入和输出见 [输入]({{< relref "/docs/inputs" >}}) 和 [输出]({{< relref "/docs/outputs" >}})。

> [!TIP]
> 第一次使用，建议先读[安装]({{< relref "/docs/vmb/install" >}})和[基本概念]({{< relref "/docs/vmb/concepts" >}})，再看[路由]({{< relref "/docs/vmb/routing" >}})里的两个例子。
