---
title: PaperTracker 输入
linkTitle: PaperTracker
description: 通过 PaperTracker 的“输出扩展”接收面捕和眼追数据。
weight: 100
---

PaperTracker 输入接收 PaperTracker（面捕和眼追软件）“输出扩展”发出的 OSC 数据，转换成 Unified Expressions（UE）条目。PaperTracker 只负责发送，VMB 不需要向它发任何东西，所以没有对应的输出。

| 项目 | 说明 |
|---|---|
| 接收 | PaperTracker 的 OSC 数据 |
| 发送 | [面捕]({{< relref "/docs/vmb/data-types#面捕" >}}) |
| 收发方式 | 自带（UDP 端口 9100） |
| 默认端口 | 9100 |
| 配置 kind | `papertracker` |

## 设置

| 字段（界面文字） | 默认值 | 说明 |
|---|---|---|
| **监听端口** | 9100 | VMB 监听的本机 UDP 端口，要和 PaperTracker 里填的端口一致 |

```json
{ "port": 9100 }
```

## 在 PaperTracker 里配置

1. 在 PaperTracker 的“输出扩展”里，**Host** 填运行 VMB 的电脑（同一台电脑填 `127.0.0.1`），端口填上面的监听端口。
2. 面捕和眼追两部分的参数 JSON 都选 VMB 程序目录下的 `vmb_papertracker.json`。它列出了 PaperTracker 的全部原始参数，PaperTracker 导入时会提示“面捕 35 项，眼追 16 项”。
3. 发送模式用普通或同步都可以。
4. 眼追里的“瞪眼”要在 PaperTracker 里单独打开，`EyeWide*` 才会有数据。

不要选 VRCFT v2 格式的参数 JSON。VMB 只接 PaperTracker 的原始参数，v2 参数不支持，也没有意义（它们是从原始参数算出来的，还会丢信息）。

## 条目

VMB 按参数地址的最后一段识别参数名，前缀随意，大小写敏感。认识的名字对应到 UE 条目，例如：

- 面捕：`jawOpen` → `JawOpen`；`mouthSmile*` → `MouthCornerPull*` 和 `MouthCornerSlant*`；`mouthFunnel`、`mouthPucker` 对应四个嘴唇条目；舌头（`tongueOut`、`tongueUp` 等）也有对应。
- 眼睛和眉毛：`EyeLid*` 转成闭眼程度（`EyeClosed* = 1 − 值`）；视线、`EyeWide*`、`EyeSquint*` 和眉毛参数直接写入。
- PaperTracker 的左右就是你自己的左右，不是镜像。
- 没收到的参数不写入，缺失不等于 0。

## 状态与诊断

| 状态文字 | 含义 |
|---|---|
| 正在启动... | 输入刚启动 |
| 正在监听端口 N，等待数据... | 还没收到数据 |
| 正在接收 N 个参数 | 正常工作。后面可能跟“；N 个未识别：名字…”，表示 PaperTracker 发来了 VMB 不认识的参数名 |
| 无法监听 UDP 端口 N: … | 端口被占用 |

收不到数据时检查：PaperTracker 里的 Host 和端口、参数 JSON 是不是 `vmb_papertracker.json`、Windows 防火墙。没有追踪到脸时 PaperTracker 约每秒只发 5 次。

## 典型用法

把 PaperTracker 的面捕发给 Warudo：添加 PaperTracker 输入，再添加 [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})（见 [Warudo 集成]({{< relref "/docs/integrations/warudo" >}})）或 [VMC 面捕输出]({{< relref "/docs/outputs/vmc-face" >}})，在输入的转发页里全选。

## 注意事项

- 端口 9100 同一时间只能被一个程序监听。
- 眉毛参数在 PaperTracker 里是测试功能，实测一直是 0。
- PaperTracker 的视线按 VRCFT 的约定使用，不做换算。

## 相关

- [VRCFT 输入]({{< relref "/docs/inputs/vrcft" >}})
- [iFacialMocap 输入]({{< relref "/docs/inputs/ifacialmocap" >}})
- [数据类型：面捕]({{< relref "/docs/vmb/data-types#面捕" >}})
