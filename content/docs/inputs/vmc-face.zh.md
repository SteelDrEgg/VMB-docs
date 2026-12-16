---
title: VMC 面捕输入
linkTitle: VMC 面捕
description: 通过 VMC 协议接收 Perfect Sync（ARKit 52）面捕，并转换成 Unified Expressions。
weight: 50
---

VMC 面捕输入接收 Perfect Sync 形式的面捕：发送端（例如 Waidayo）把 ARKit 的 52 个表情名当作 VMC 的 `Blend/Val` 发过来。VMB 把它们转换成统一的 Unified Expressions（UE）条目，之后就能发给任何面捕输出。

Perfect Sync 是 VMC 生态里的约定，不是 VMC 规范本身的内容。VMC 规范只有“表情名 + 值”，没有说明用的是哪套名字。

| 项目 | 说明 |
|---|---|
| 接收 | VMC 协议的 Perfect Sync 面捕 |
| 发送 | [面捕]({{< relref "/docs/vmb/data-types#面捕" >}}) |
| 收发方式 | VMC 接收器 |
| 默认端口 | 39540（接收器的默认端口） |
| 配置 kind | `vmc-face` |

## 设置

| 字段（界面文字） | 默认值 | 说明 |
|---|---|---|
| **接收器** | （未选择） | 选择一个 VMC 接收器，或选 **新建…**。选择立即生效 |

## 条目

- 只认 ARKit 的 52 个表情名，不区分大小写，所以 Unity 风格（`EyeBlinkLeft`）和苹果风格（`eyeBlinkLeft`）都能收。
- 其他名字一律忽略，包括 VRM 预设表情（`Joy`、`A` 等）和自定义剪辑。需要这些，请用 [VMC（原始）输入]({{< relref "/docs/inputs/vmc" >}})透传。
- 一个 ARKit 表情会写入它对应的所有 UE 条目（对应关系参照 VRCFaceTracking 对 ARKit 来源的做法）。`eyeBlink*` 对应 `EyeClosed*`；`eyeLook*` 换算成视线：`eyeLook*` 为 1 时当作转了 30 度（发送端没有说明这个值，是 VMB 的假设），再按面捕类型的约定存成视线。
- 每个名字保留最新值。
- 不包含头部。头部姿态走 [VMC 姿态]({{< relref "/docs/inputs/vmc-pose" >}})里的 `Head` 骨骼。

## 状态与诊断

| 状态文字 | 含义 |
|---|---|
| 已忽略 N 条参数有误的消息 | `Blend/Val` 的名字或数值不对（包括非有限数字） |

状态页显示接收速率和条目数。条目数一直为 0 时，检查发送端是否真的在发 Perfect Sync（ARKit 52 名字），以及接收器详情里的“未识别的地址”。

## 典型用法

**把 Perfect Sync 面捕转成 iFacialMocap 或 VMB 面捕发给别的程序**：添加 VMC 面捕输入并选择接收器，再添加 [iFacialMocap 输出]({{< relref "/docs/outputs/ifacialmocap" >}})或 [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})，在输入的转发页里勾选面捕条目。

## 注意事项

- 不认识的名字会被静默忽略；模型如果用的不是 ARKit 52 名字，就没有数据。
- 没有收到的表情不会被写成 0，条目保持缺失。

## 相关

- [VMC 面捕输出]({{< relref "/docs/outputs/vmc-face" >}})
- [VMC（原始）输入]({{< relref "/docs/inputs/vmc" >}})
- [数据类型：面捕]({{< relref "/docs/vmb/data-types#面捕" >}})
