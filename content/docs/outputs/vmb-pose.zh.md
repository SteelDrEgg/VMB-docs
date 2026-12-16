---
title: VMB 姿态输出
linkTitle: VMB 姿态
description: 通过 VMB 协议把身体骨骼姿态发给另一个 VMB。
weight: 70
---

VMB 姿态输出用 VMB 协议把姿态（根节点和人体骨骼）发给另一个 VMB，对方用 [VMB 姿态输入]({{< relref "/docs/inputs/vmb-pose" >}})接收。

| 项目 | 说明 |
|---|---|
| 接收 | [姿态]({{< relref "/docs/vmb/data-types#姿态" >}}) |
| 发送 | VMB 协议的姿态 |
| 收发方式 | VMB 发射器 |
| 默认端口 | 39590（发射器的目标端口） |
| 配置 kind | `vmb-pose` |

## 设置

没有输出自己的设置，网络设置在发射器里（**发射器** 下拉列表选择或 **新建…**）：

| 字段（界面文字） | 默认值 | 说明 |
|---|---|---|
| **发射器** | 无 | 没有选发射器时不会发出任何数据。 |
| **目标地址** | `127.0.0.1` | 接收方 VMB 所在电脑的地址；同一台电脑填 `127.0.0.1`。 |
| **端口** | 39590 | 接收方监听的端口，VMB 协议默认 39590。 |
| **频率 (Hz)** | 60 | 每秒发送多少批。 |

## 条目

条目是 `Root` 和 Unity `HumanBodyBones` 的骨骼名。`Root` 发 `/VMB/Pose/Root`，各骨骼发 `/VMB/Pose/Bone`。接收方不认识的骨骼名会被丢弃并计数。

## 典型用法

把电脑 1 上的 VMC 姿态输入（动捕软件）转发到电脑 2 的 VMB：电脑 1 添加 VMC 姿态输入和 VMB 姿态输出，新建发射器指向电脑 2；电脑 2 添加 VMB 姿态输入，再接 [VMC 姿态输出]({{< relref "vmc-pose" >}})给 Warudo。

## 相关

- [VMB 姿态输入]({{< relref "/docs/inputs/vmb-pose" >}})
- [VMB 协议]({{< relref "/docs/vmb/protocol" >}})
- [路由]({{< relref "/docs/vmb/routing" >}})
