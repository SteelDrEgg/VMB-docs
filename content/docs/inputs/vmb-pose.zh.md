---
title: VMB 姿态输入
linkTitle: VMB 姿态
description: 通过 VMB 协议接收另一个 VMB 发来的根节点和人形骨骼姿态。
weight: 70
---

VMB 姿态输入接收另一个 VrMocapBox 用 [VMB 协议]({{< relref "/docs/vmb/protocol" >}})发来的姿态数据，用来在两个 VMB 之间转发动捕。对端用 [VMB 姿态输出]({{< relref "/docs/outputs/vmb-pose" >}})发送。

| 项目 | 说明 |
|---|---|
| 接收 | VMB 协议的姿态 |
| 发送 | [姿态]({{< relref "/docs/vmb/data-types#姿态" >}}) |
| 收发方式 | VMB 接收器 |
| 默认端口 | 39590（接收器的默认端口） |
| 配置 kind | `vmb-pose` |

## 设置

| 字段（界面文字） | 默认值 | 说明 |
|---|---|---|
| **接收器** | （未选择） | 选择一个 VMB 接收器，或选 **新建…**。接收来自另一台电脑的数据时，不要勾选 **只监听本机** |

## 条目

`/VMB/Pose/Root` 对应 `Root`，`/VMB/Pose/Bone` 对应一根骨骼，骨骼名是 Unity `HumanBodyBones` 的名字（如 `Hips`、`LeftHand`）。不认识的骨骼名（包括 `Root`）被丢弃并计数，不算畸形。一帧以 `/VMB/Pose/End` 结尾，收到它时才生效。

## 状态与诊断

| 状态文字 | 含义 |
|---|---|
| 协议版本不一致：发送方使用 VMB 版本 X，本程序使用版本 Y。数据已被忽略。 | 协议版本不同，数据被忽略，直到收到版本一致的 `Hello`。把两边升级到同一版本 |
| 已忽略 N 条畸形消息 | 地址正确但参数不对 |
| 已忽略 N 个未知骨骼名 | 收到了不认识的骨骼名 |

## 典型用法

把另一台电脑上的动捕姿态接到本机，再通过 [VMC 姿态输出]({{< relref "/docs/outputs/vmc-pose" >}})发给 Warudo 等程序：添加 VMB 姿态输入并选择接收器，添加 VMC 姿态输出，在输入的转发页里全选。

## 注意事项

- 协议版本必须一致。
- 跨机器要放行防火墙，见[跨机器转发]({{< relref "/docs/vmb/network" >}})。
- `Root` 和 `Hips` 应来自同一个输入，否则输出的转发页会显示警告。

## 相关

- [VMB 协议]({{< relref "/docs/vmb/protocol" >}})
- [VMB 姿态输出]({{< relref "/docs/outputs/vmb-pose" >}})
- [VMC 姿态输入]({{< relref "/docs/inputs/vmc-pose" >}})
