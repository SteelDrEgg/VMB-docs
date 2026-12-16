---
title: VMC 姿态输出
linkTitle: VMC 姿态
description: 通过 VMC 协议把身体骨骼姿态发给 Warudo 等 VMC 接收程序。
weight: 40
---

VMC 姿态输出把姿态类型的数据（根节点和人体骨骼）按 VMC 协议发出去，常用来驱动 Warudo 里的角色。默认目标 `127.0.0.1:39539`，就是同一台电脑上 Warudo 的 VMC 接收端口。

| 项目 | 说明 |
|---|---|
| 接收 | [姿态]({{< relref "/docs/vmb/data-types#姿态" >}}) |
| 发送 | VMC 协议的骨骼 |
| 收发方式 | VMC 发射器 |
| 默认端口 | 39539（发射器的目标端口） |
| 配置 kind | `vmc-pose` |

## 设置

没有输出自己的设置，网络设置在发射器里（**发射器** 下拉列表选择或 **新建…**）：

| 字段（界面文字） | 默认值 | 说明 |
|---|---|---|
| **发射器** | 无 | 没有选发射器时不会发出任何数据。 |
| **目标地址** | `127.0.0.1` | 接收程序所在电脑。 |
| **端口** | 39539 | 接收程序监听的端口。 |
| **频率 (Hz)** | 60 | 每秒发送多少批。 |

## 条目

条目是 `Root` 和 Unity `HumanBodyBones` 的骨骼名（例如 `Hips`、`LeftHand`）。路由过来的哪些存在，就发哪些。

`Root` 对应 `Root/Pos`，`Hips` 对应一条 `Bone/Pos`。两者含义不同，路由页会对 Root / Hips 的组合给出提示，详见[路由]({{< relref "/docs/vmb/routing" >}})。

每一帧末尾由发射器追加 `T` 和 `OK` 控制消息。

## 典型用法

把 VMC 姿态输入（例如动捕软件发来的）转发给 Warudo：添加 [VMC 姿态输入]({{< relref "/docs/inputs/vmc-pose" >}})，再添加 VMC 姿态输出，新建发射器（目标 Warudo 的地址和端口，默认 `127.0.0.1:39539`），在输入的转发页里勾选全部骨骼。

## 注意事项

- 如果同一个发射器上还有 [VMC（原始）]({{< relref "vmc" >}})输出，两边发了同一根骨骼会报 **条目冲突**。取消其中一边的勾选。
- 发出的消息和 VMC（原始）里对应的消息是同一条（`Bone/Pos|Hips` 之类），所以姿态输出可以替换透传里的这些骨骼。

## 相关

- [VMC 姿态输入]({{< relref "/docs/inputs/vmc-pose" >}})
- [VMB 姿态输出]({{< relref "vmb-pose" >}})
- [接收器与发射器]({{< relref "/docs/vmb/transceivers" >}})
- [Warudo 集成]({{< relref "/docs/integrations/warudo" >}})
