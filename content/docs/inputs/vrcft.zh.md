---
title: VRCFT 输入
linkTitle: VRCFT
description: 接收 VRCFaceTracking 发给 VRChat 的原生面捕数据。
weight: 110
---

VRCFT 输入接收 VRCFaceTracking（VRCFT）发给 VRChat 的原生面捕数据：表情、视线、闭眼和瞳孔。它读的是 VRCFT 发给 VRChat 的“原生面捕”通道（`/tracking/face/v1`），这条通道里的数据就是 Unified Expressions（UE）本身，不需要换算。另一条给模型参数用的通道（`FT/v2/…`）经过了平均和打包，信息有损，VMB 不读它。

用它可以让 VRCFT 支持的各种面捕硬件（眼追、面部追踪器）驱动 VMB 的面捕输出，例如发给 Warudo。

| 项目 | 说明 |
|---|---|
| 接收 | VRCFT 原生面捕数据 |
| 发送 | [面捕]({{< relref "/docs/vmb/data-types#面捕" >}}) |
| 收发方式 | 自带（UDP 端口 9000） |
| 默认端口 | 9000 |
| 配置 kind | `vrcft` |

## 设置

| 字段（界面文字） | 默认值 | 说明 |
|---|---|---|
| **监听端口** | 9000 | VRCFT 的 OSC 输出端口（VRCFT 默认发到 9000） |
| **表情** | 开 | 提供表情条目。VRCFT 没有表情模块时关掉，否则表情全是 0 |
| **眼睛** | 开 | 提供视线、闭眼、瞳孔、眯眼和瞪眼。VRCFT 没有眼追模块时关掉，否则这些全是 0 |

这个数据格式里没有“缺失”，没有对应模块的那部分会被发成 0。把对应的开关关掉后，VMB 就不写这部分条目，以免盖掉其他输入的数据。

```json
{ "port": 9000, "face": true, "eyes": true }
```

## 使用前提

1. 在 VRCFT 里把 OSC 输出（地址 `127.0.0.1`，端口 9000）设好，VRCFT 和 VMB 在同一台电脑上最简单。
2. **VRChat 不能同时运行。** VRChat 也监听 9000 端口，而且 VRCFT 看到 VRChat 后，会按当前模型决定发什么，常常不再发这条原生数据。
3. VRCFT 这次运行中不能连过 VRChat。如果连过，关掉 VRChat 再重启 VRCFT。

## 条目

- 全部 88 个表情条目。
- 眼部条目：视线（`EyeLeftX`、`EyeLeftY`、`EyeRightX`、`EyeRightY`）、闭眼（`EyeClosedLeft`、`EyeClosedRight`）、瞳孔（`PupilLeft`、`PupilRight`）。其中视线、闭眼、瞳孔、眯眼和瞪眼归 **眼睛**开关，表情归 **表情** 开关。
- 视线就是 VRCFT 的视线定义（角度的正切），不换算；数据格式把它限制在 ±1，即约 ±45 度以内。
- 左右是你自己的左右。
- 不包含头部。

## 状态与诊断

| 状态文字 | 含义 |
|---|---|
| 正在启动... | 输入刚启动 |
| 正在监听端口 N，等待 VRCFT 的数据...（检查 VRCFT 的 OSC 输出端口，以及 VRChat 是否在运行） | 还没收到面捕数据，或超过 2 秒没有数据 |
| VRCFT 在发模型参数，但没有原生面捕数据：它加载过 VRChat 的模型。关掉 VRChat 后重启 VRCFT。 | VRCFT 只在发 `FT/…` 模型参数，需要关掉 VRChat 再重启 VRCFT |
| 正在接收原生面捕数据 | 正常工作 |
| 无法监听 UDP 端口 N: … | 端口被占用，通常是 VRChat 或别的程序占着 9000 |

## 典型用法

**用 VRCFT 的硬件驱动 Warudo 里的模型**

1. 打开 VRCFT，确认 OSC 输出端口是 9000，并且 VRChat 没有运行。
2. 在 VMB 里添加 VRCFT 输入。
3. 添加 [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})发给 Warudo 的 VMB Face Tracking 插件，见 [Warudo 集成]({{< relref "/docs/integrations/warudo" >}})和教程[将 VRChat 面捕用于 Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})。
4. 在输入的转发页里全选。

## 注意事项

- 依赖 VRCFT 的当前行为：VRCFT 启动后会直接发这条原生数据。如果以后的 VRCFT 版本改了，可能需要 VMB 额外实现握手，目前没有。
- VRChat 和 VMB 的 VRCFT 输入不能同时运行。
- 没有模块提供的表情会一直是 0，请用 **表情** / **眼睛** 开关整体控制。

## 相关

- [iFacialMocap 输入]({{< relref "/docs/inputs/ifacialmocap" >}})
- [PaperTracker 输入]({{< relref "/docs/inputs/papertracker" >}})
- [Warudo 集成]({{< relref "/docs/integrations/warudo" >}})
