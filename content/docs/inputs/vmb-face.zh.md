---
title: VMB 面捕输入
linkTitle: VMB 面捕
description: 通过 VMB 协议接收另一个 VMB 发来的面捕数据（Unified Expressions、眼睛、头部）。
weight: 80
---

VMB 面捕输入接收另一个 VrMocapBox 用 [VMB 协议]({{< relref "/docs/vmb/protocol" >}})发来的面捕数据，数据原样使用，不做格式转换。对端用 [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})发送。

| 项目 | 说明 |
|---|---|
| 接收 | VMB 协议的面捕 |
| 发送 | [面捕]({{< relref "/docs/vmb/data-types#面捕" >}}) |
| 收发方式 | VMB 接收器 |
| 默认端口 | 39590（接收器的默认端口） |
| 配置 kind | `vmb-face` |

## 设置

| 字段（界面文字） | 默认值 | 说明 |
|---|---|---|
| **接收器** | （未选择） | 选择一个 VMB 接收器，或选 **新建…**。接收来自另一台电脑的数据时，不要勾选 **只监听本机** |

## 条目

`/VMB/Face/Val` 每条带一个条目名和值：条目名是 Unified Expressions 的表情名，或 `EyeLeftX` … `PupilDiameterRight` 这样的眼部条目。`/VMB/Face/Head` 对应头部位姿 `Head`。不认识的条目名被丢弃并计数。一帧的全部表情约 4 KB，会拆成几个数据报，靠 `/VMB/Face/End` 一起生效。

## 状态与诊断

| 状态文字 | 含义 |
|---|---|
| 协议版本不一致：发送方使用 VMB 版本 X，本程序使用版本 Y。数据已被忽略。 | 协议版本不同，数据被忽略。把两边升级到同一版本 |
| 已忽略 N 条畸形消息 | 地址正确但参数不对 |
| 已忽略 N 个未知面捕条目名 | 收到了不认识的条目名 |

## 典型用法

**把面捕送到另一台电脑的 Warudo**：本机用 [iFacialMocap 输入]({{< relref "/docs/inputs/ifacialmocap" >}})加 VMB 面捕输出；Warudo 所在的电脑添加 VMB 面捕输入，再用 [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})发给 Warudo 的 VMB Face Tracking 插件，见[Warudo 集成]({{< relref "/docs/integrations/warudo" >}})和教程[将 VRChat 面捕用于 Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})。

## 注意事项

- 协议版本必须一致。
- 跨机器要放行防火墙，见[跨机器转发]({{< relref "/docs/vmb/network" >}})。

## 相关

- [VMB 协议]({{< relref "/docs/vmb/protocol" >}})
- [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})
- [VMC 面捕输入]({{< relref "/docs/inputs/vmc-face" >}})
