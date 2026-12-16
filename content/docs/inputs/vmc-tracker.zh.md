---
title: VMC 追踪器输入
linkTitle: VMC 追踪器
description: 通过 VMC 协议接收头显、手柄和追踪器的位姿。
weight: 30
---

VMC 追踪器输入从 VMC 协议的设备位姿消息里取出头显、手柄和追踪器，当作追踪器数据交给路由。常见来源是另一台电脑上用 VMC 发送追踪器的程序，也可以是另一个 VMB 的 [VMC 追踪器输出]({{< relref "/docs/outputs/vmc-tracker" >}})。

VMC 里没有速度和显示名，需要这些信息时改用 [VMB 追踪器输入]({{< relref "/docs/inputs/vmb-tracker" >}})。

| 项目 | 说明 |
|---|---|
| 接收 | VMC 协议的追踪器 |
| 发送 | [追踪器]({{< relref "/docs/vmb/data-types#追踪器" >}}) |
| 收发方式 | VMC 接收器 |
| 默认端口 | 39540（接收器的默认端口） |
| 配置 kind | `vmc-tracker` |

## 设置

| 字段（界面文字） | 默认值 | 说明 |
|---|---|---|
| **接收器** | （未选择） | 选择一个 VMC 接收器，或选 **新建…**。选择立即生效，不需要点“应用” |

## 条目

每条消息的第一个参数是设备序列号，后面是位置（3 个数）和旋转四元数（4 个数）。序列号就是条目名。消息地址决定设备类别：

| 消息地址 | 设备类别 |
|---|---|
| `/VMC/Ext/Hmd/Pos` | 头显 |
| `/VMC/Ext/Con/Pos` | 手柄 |
| `/VMC/Ext/Tra/Pos` | 追踪器 |

`/VMC/Ext/Hmd/Pos/Local`、`/VMC/Ext/Con/Pos/Local`、`/VMC/Ext/Tra/Pos/Local`（相对于模型的局部位姿）能识别，但会被忽略。

最多同时保留 256 个设备，多出来的被丢弃。

## 状态与诊断

| 状态文字 | 含义 |
|---|---|
| 已忽略 N 条参数有误的消息 | 收到了地址正确、但参数个数或数值不对（包括非有限数字）的消息 |
| 已丢弃 N 个超出上限（256 个）的追踪器 | 设备超过上限 |

状态页的速率是每秒收到的包数。

## 典型用法

**把对方的追踪器变成本机 SteamVR 里的虚拟追踪器**：添加 VMC 追踪器输入并选择接收器，再添加 [SteamVR 输出]({{< relref "/docs/outputs/steamvr" >}})，在输入的转发页里勾选设备，最后到 SteamVR 输出的转发页点“发送”。

## 注意事项

- VMC 没有速度、显示名，设备类别只有头显、手柄、追踪器三种。
- 位置和旋转原样使用，VMB 不做坐标转换。
- 一个端口只能有一个接收器；同一个接收器可以同时挂 VMC 追踪器、姿态等多个输入。

## 相关

- [VMC 追踪器输出]({{< relref "/docs/outputs/vmc-tracker" >}})
- [VMB 追踪器输入]({{< relref "/docs/inputs/vmb-tracker" >}})
- [接收器与发射器]({{< relref "/docs/vmb/transceivers" >}})
