---
title: SteamVR 输入
linkTitle: SteamVR
description: 读取本机 SteamVR 里的头显、手柄和追踪器，作为追踪器数据交给路由。
weight: 10
---

SteamVR 输入从本机正在运行的 SteamVR 读取头显、手柄和追踪器的位姿（包括速度），每个设备一个条目。想把自己的追踪器数据转发给 VMC 程序、别的电脑，或者合并进别的数据，就用它。

它以后台应用的身份连接 SteamVR，不会主动启动 SteamVR。SteamVR 没运行时，它会一直等待并按间隔重试，SteamVR 启动后自动连上。

| 项目 | 说明 |
|---|---|
| 接收 | 本机 SteamVR 的设备位姿 |
| 发送 | [追踪器]({{< relref "/docs/vmb/data-types#追踪器" >}}) |
| 收发方式 | 本机 SteamVR |
| 默认端口 | 无 |
| 配置 kind | `steamvr` |

## 设置

| 字段（界面文字） | 默认值 | 说明 |
|---|---|---|
| **采样频率 (Hz)** | 60 | 每秒从 SteamVR 读取多少次位姿，范围 1–1000 |
| **排除虚拟设备 (VMT/VMB)，避免回环** | 开 | 跳过 VMB 驱动和 VMT 创建的虚拟追踪器，防止自己发出去的数据又读回来 |

配置文件里还有两个界面上没有的字段（命令行用户可以直接写）：

| 字段 | 默认值 | 说明 |
|---|---|---|
| `includeTrackingReferences` | `false` | 为 `true` 时也读取追踪参考站（基站） |
| `retryIntervalSeconds` | 3 | SteamVR 没运行或连接断开时的重试间隔，范围 0.01–60 秒 |

```json
{ "rateHz": 60, "excludeVirtual": true, "includeTrackingReferences": false, "retryIntervalSeconds": 3 }
```

## 条目

条目名是设备序列号（拿不到序列号时用 `device<编号>`），显示名是设备型号。条目按设备分组，类型是追踪器。

- 追踪参考站默认不读。
- 设备位姿无效或丢失时，条目状态标为丢失，位置保持上一次有效值。
- 位置和旋转已经转换成 Unity 左手系，单位米。

## 状态与诊断

| 状态文字 | 含义 |
|---|---|
| 正在等待 SteamVR... | SteamVR 没有运行，会按重试间隔持续尝试 |
| 已连接 SteamVR，N 个设备 | 正常工作 |
| 未安装 SteamVR 运行时 | 这台电脑上没有 SteamVR |
| OpenVR 库不可用: … | 程序目录里缺少 OpenVR 的库文件 |
| SteamVR 初始化失败: … | 连接 SteamVR 失败，会自动重试 |
| SteamVR 正在退出；等待 SteamVR... | 你关闭了 SteamVR，重新打开后会自动重连 |
| 与 SteamVR 的连接已断开 (…)；等待 SteamVR... | 连接中断，会自动重连 |
| 只能有一个 SteamVR 源（“…”已在运行） | 已经有另一个 SteamVR 输入在运行 |
| SteamVR 源出错: …；正在重试... | 出现意外错误，会自动重试 |

## 典型用法

**把追踪器发给 Warudo 等 VMC 程序**

1. 添加 SteamVR 输入。
2. 添加 [VMC 追踪器输出]({{< relref "/docs/outputs/vmc-tracker" >}})，新建发射器指向目标程序。
3. 在 SteamVR 输入的转发页里勾选要转发的设备。

**两台电脑之间转发追踪器**：机器 1 用 SteamVR 输入加 [VMB 追踪器输出]({{< relref "/docs/outputs/vmb-tracker" >}})，机器 2 用 [VMB 追踪器输入]({{< relref "/docs/inputs/vmb-tracker" >}})。详见[跨机器转发]({{< relref "/docs/vmb/network" >}})。

## 注意事项

- 一个 VMB 里只能有一个 SteamVR 输入在运行。
- 它不会启动 SteamVR，请先自己打开。
- 同时使用 [SteamVR 输出]({{< relref "/docs/outputs/steamvr" >}})时，务必保持“排除虚拟设备”开启，否则输出创建的虚拟追踪器会被读回来形成回环。

## 相关

- [数据类型]({{< relref "/docs/vmb/data-types" >}})
- [路由]({{< relref "/docs/vmb/routing" >}})
- [SteamVR 输出]({{< relref "/docs/outputs/steamvr" >}})
