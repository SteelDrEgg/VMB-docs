---
title: iFacialMocap 输出
linkTitle: iFacialMocap 输出
description: 像 iPhone 上的 iFacialMocap 一样，把面捕以 ARKit 52 发给 VSeeFace、Warudo 等接收程序。
weight: 90
---

iFacialMocap 输出假装自己是手机上的 iFacialMocap：把面捕类型的数据换成 ARKit 52 个表情加头部和眼睛，用 iFacialMocap 的文本格式（V1）通过 UDP 发给接收程序。适合接收程序只会收 iFacialMocap 数据、而你的面捕来自别处（例如 VRCFT 或 PaperTracker）的情况。

它像手机一样直接发送，不等接收程序发来的启动消息。接收程序（VSeeFace、Warudo 等）里要把 iPhone 地址填成运行 VMB 的电脑。

| 项目 | 说明 |
|---|---|
| 接收 | [面捕]({{< relref "/docs/vmb/data-types#面捕" >}}) |
| 发送 | iFacialMocap 数据 |
| 收发方式 | 自带（UDP，直接发往设置的地址和端口） |
| 默认端口 | 49983（接收程序的端口） |
| 配置 kind | `ifacialmocap` |

## 设置

| 字段（界面文字） | 默认值 | 说明 |
|---|---|---|
| **接收端 IP 地址**（`address`） | `127.0.0.1` | 运行接收程序（VSeeFace、Warudo 等）的电脑；本机填 `127.0.0.1`。在接收程序里把 iPhone 地址填成运行 VMB 的电脑。 |
| **接收端端口**（`port`） | 49983 | 接收程序监听的端口。 |
| **发送频率 (Hz)**（`rateHz`） | 60 | 每秒发送多少次，范围 1–1000。 |

## 条目

条目是 UE 表情名、眼睛条目和 `Head`。输出时一个 ARKit 表情对应的几个 UE 条目取平均；全部缺失的 ARKit 表情不写。头部和眼睛段落总是写出（没有数据时写 0），因为接收程序按固定段落解析。帧里一个条目都没有时不发送。

> [!NOTE]
> iFacialMocap 应用发来的数据是镜像的（`_L` 是用户的右边）。输出也按同样的方式收发，对接收程序来说和真的手机一致。

## 状态与诊断

| 状态文字 | 含义 |
|---|---|
| 正在发送到 {地址} | 已开始发送。 |
| 无法解析地址“…” | 接收端 IP 地址填错，或域名无法解析。 |

## 典型用法

把 VRCFT 的面捕送给只支持 iFacialMocap 的 VSeeFace：添加 [VRCFT 输入]({{< relref "/docs/inputs/vrcft" >}})，添加 iFacialMocap 输出（接收端 IP `127.0.0.1`，端口 49983），在输入的转发页里勾选条目；然后在 VSeeFace 里把 iPhone 地址填成这台电脑的地址并开始接收。

## 注意事项

- 接收程序和 VMB 在同一台电脑上时，接收程序要监听 49983 端口，而 VMB 的 [iFacialMocap 输入]({{< relref "/docs/inputs/ifacialmocap" >}})默认也监听 49983，两者冲突，不能同时使用。要同时用的话，改其中一个的端口。
- 输出不监听、不回应接收程序发来的启动消息。
- 发送频率越高占用越多网络和接收程序资源；60 Hz 通常够用。

## 相关

- [iFacialMocap 输入]({{< relref "/docs/inputs/ifacialmocap" >}})
- [VMC 面捕输出]({{< relref "vmc-face" >}})
- [VMB 面捕输出]({{< relref "vmb-face" >}})
