---
title: iFacialMocap 输入
linkTitle: iFacialMocap
description: 接收 iPhone 上 iFacialMocap 应用发来的面捕数据，并自动让手机开始发送。
weight: 90
---

iFacialMocap 输入接收 iPhone 上 iFacialMocap 应用发来的面捕数据（ARKit 52 个表情加头部），转换成统一的 Unified Expressions（UE）条目。VMB 会主动给手机发启动消息，所以通常不需要在手机上手动选择目标电脑。

V1 和 V2 两种数据格式都能解析。

| 项目 | 说明 |
|---|---|
| 接收 | iFacialMocap 数据 |
| 发送 | [面捕]({{< relref "/docs/vmb/data-types#面捕" >}}) |
| 收发方式 | 自带（UDP 端口 49983） |
| 默认端口 | 49983 |
| 配置 kind | `ifacialmocap` |

## 设置

| 字段（界面文字） | 默认值 | 说明 |
|---|---|---|
| **手机 IP 地址** | 空 | iFacialMocap 应用顶部显示的地址。VMB 会向它发送启动消息；留空则只监听，适合别的程序已经让手机开始发送的情况 |
| **监听端口** | 49983 | VMB 监听数据的本机 UDP 端口。手机总是发到 49983，只有别的程序把数据转发到其他端口时才需要改 |

配置文件：

```json
{ "phoneAddress": "192.168.1.7", "port": 49983 }
```

## 条目

- 一个 ARKit 表情写入它对应的所有 UE 条目（对应关系参照 VRCFaceTracking）；`eyeBlink` 对应 `EyeClosed*`。
- 视线从 `eyeLook*` 得到：权重按 30 度换算，再存成面捕类型的视线（`EyeLeftX` 等）。应用发来的眼睛角度不使用。
- 头部（位置和欧拉角）写入 `Head`。
- 应用发来的是镜像数据（应用里的 `_L` 是你的右边），VMB 已经自动对调，条目里的左右是你自己的左右。

## 状态与诊断

| 状态文字 | 含义 |
|---|---|
| 正在启动... | 输入刚启动 |
| 正在监听端口 N，等待数据... | 手机 IP 留空，只在监听 |
| 正在等待手机 (地址) 的数据... | 已经向手机发了启动消息，还没收到数据。每 2 秒会重发一次 |
| 正在接收 | 正常工作 |
| 无法监听 UDP 端口 N: … | 端口被占用，通常是同一台电脑上有别的程序（或 VMB 的 iFacialMocap 输出）占着 49983 |
| 无法解析地址“…” | 手机 IP 地址写错了 |

收不到数据时依次检查：手机和电脑在同一个局域网、手机 IP 填对、iFacialMocap 应用已打开、Windows 防火墙放行了 UDP 49983（输入详情里会有防火墙提示）。

## 典型用法

**把 iPhone 面捕发给 Warudo**

1. 添加 iFacialMocap 输入，填手机 IP。
2. 添加 [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})（配合 Warudo 插件，见 [Warudo 集成]({{< relref "/docs/integrations/warudo" >}})和教程[将 VRChat 面捕用于 Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})），或者 [VMC 面捕输出]({{< relref "/docs/outputs/vmc-face" >}})。
3. 在输入的转发页里全选。

## 注意事项

- 同一台电脑上，VMB 的 iFacialMocap 输入和 [iFacialMocap 输出]({{< relref "/docs/outputs/ifacialmocap" >}})默认都用 49983，不能同时使用。
- 输入只收 UDP 模式，不支持 TCP、录制回放。
- 手机 IP 留空时 VMB 不会让手机开始发送，要由别的程序或手动启动。

## 相关

- [iFacialMocap 输出]({{< relref "/docs/outputs/ifacialmocap" >}})
- [VRCFT 输入]({{< relref "/docs/inputs/vrcft" >}})
- [数据类型：面捕]({{< relref "/docs/vmb/data-types#面捕" >}})
