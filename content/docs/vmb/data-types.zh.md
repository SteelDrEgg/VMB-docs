---
title: 数据类型
linkTitle: 数据类型
description: 追踪器、姿态、面捕、VMC（原始）四种类型的条目、取值和坐标系。
weight: 30
---

类型决定数据的含义、有哪些条目、单位和坐标。只有类型相同的输入和输出才能连接，见[基本概念]({{< relref "/docs/vmb/concepts" >}})。

| 类型 | 一帧里有什么 | 条目 | 条目集合 |
|---|---|---|---|
| [追踪器](#追踪器) | 设备位姿，可带速度；设备类别、显示名 | 一个设备 | 开放（有多少设备就有多少条目） |
| [姿态](#姿态) | 根节点位姿 + 每根骨骼的局部位姿 | `Root` 和 55 根骨骼 | 固定 |
| [面捕](#面捕) | 面部表情、眼睛，可选的头部位姿 | 一个数值或 `Head` | 固定 |
| [VMC（原始）](#vmc原始) | 最新的一条原始 VMC 消息 | 一条消息 | 开放 |

两条通用规则：

- **缺失不等于 0。** 输入只提供它真正有的条目；输出跳过不存在的条目，不会把它们当成 0 发出去。
- **条目超时。** 条目超过 1 秒没有更新就不再发送，见[路由]({{< relref "/docs/vmb/routing#超时" >}})。

## 追踪器

追踪器类型表示空间里被追踪的设备：头显、手柄、追踪器。每个设备一个条目，条目名是设备的序列号。

每个条目包含：

| 内容 | 说明 |
|---|---|
| 位置和旋转 | 绝对位姿，Unity 左手系，单位米 |
| 速度、角速度 | 可选。输入没有速度时，VMB 不会用相邻两帧去推算 |
| 追踪状态 | `Ok`、`Lost`、`Invalid` |
| 设备类别 | `Unknown`、`Hmd`、`Controller`、`Tracker`、`TrackingReference` |
| 显示名 | 可选，界面上显示成“序列号 - 显示名 [类别]” |

要点：

- 一个输入最多 256 个设备，超出的丢弃。
- 两个输入里序列号相同的设备，在界面上显示相同的名字，路由按输入区分。
- VMC 追踪器没有速度、显示名这些信息；需要的话用 VMB 协议。
- SteamVR 输出（虚拟追踪器）不上报速度。

## 姿态

姿态类型表示一个人形模型的动作：一个根节点和一组骨骼。

- **`Root`**：模型根节点，绝对位姿，决定模型站在空间的什么位置。
- **骨骼**：每根骨骼的位姿是**相对父骨骼的局部位姿**（局部旋转为主），名字与 Unity 的 `HumanBodyBones` 一致，也是 VMC 里用的名字。

条目共 56 个，界面里按身体部位分组（分组名在界面里是英文）：

| 分组 | 骨骼 |
|---|---|
| 躯干和头 | `Hips`、`Spine`、`Chest`、`UpperChest`、`Neck`、`Head`、`LeftEye`、`RightEye`、`Jaw` |
| `LeftArm` / `RightArm` | `LeftShoulder`、`LeftUpperArm`、`LeftLowerArm`、`LeftHand`（右侧同理） |
| `LeftArm` → `Fingers` → 手指名 | 每根手指三节：`LeftThumbProximal`、`LeftThumbIntermediate`、`LeftThumbDistal`；`Index`、`Middle`、`Ring`、`Little` 同理（右侧同理） |
| `LeftLeg` / `RightLeg` | `LeftUpperLeg`、`LeftLowerLeg`、`LeftFoot`、`LeftToes`（右侧同理） |

即：`Root` 1 个，躯干和头 9 根，每侧手臂 4 根、手指 15 根、腿 4 根。

> [!NOTE]
> 合并多个姿态输入时，假设它们都基于 VRM 规范化骨骼，也就是 T-Pose 时局部旋转是单位旋转。否则合并出来的姿势会错。

姿态输出上，`Root` 和 `Hips` 最好来自同一个输入，否则身体会跳动，见[路由]({{< relref "/docs/vmb/routing" >}})。

## 面捕

面捕类型表示一张脸的表情、眼睛和头部。它以 VRCFaceTracking 的 Unified Expressions（UE）为基础：表情条目沿用 UE 的名字（PascalCase，如 `JawOpen`），眼睛和头部按下文的约定存放。各个面捕输入把自己的格式转换成面捕类型，面捕输出再从面捕类型转换成目标格式。

### 条目

条目分三类：表情、眼睛数值，以及可选的头部位姿。界面里条目按区域分组（分组名在界面里是英文）。

**表情（88 个）**，取值 0..1，0 为自然状态，名字和 UE 枚举一致。按区域分组，点击展开：

<details>
<summary>Brows（8 个）</summary>

- `BrowPinchRight`
- `BrowPinchLeft`
- `BrowLowererRight`
- `BrowLowererLeft`
- `BrowInnerUpRight`
- `BrowInnerUpLeft`
- `BrowOuterUpRight`
- `BrowOuterUpLeft`

</details>

<details>
<summary>Eyes（表情部分）（4 个）</summary>

- `EyeSquintRight`
- `EyeSquintLeft`
- `EyeWideRight`
- `EyeWideLeft`

</details>

<details>
<summary>Nose（6 个）</summary>

- `NasalDilationRight`
- `NasalDilationLeft`
- `NasalConstrictRight`
- `NasalConstrictLeft`
- `NoseSneerRight`
- `NoseSneerLeft`

</details>

<details>
<summary>Cheeks（6 个）</summary>

- `CheekSquintRight`
- `CheekSquintLeft`
- `CheekPuffRight`
- `CheekPuffLeft`
- `CheekSuckRight`
- `CheekSuckLeft`

</details>

<details>
<summary>Jaw（7 个）</summary>

- `JawOpen`
- `JawRight`
- `JawLeft`
- `JawForward`
- `JawBackward`
- `JawClench`
- `JawMandibleRaise`

</details>

<details>
<summary>Mouth（41 个）</summary>

- `MouthClosed`
- `LipSuckUpperRight`
- `LipSuckUpperLeft`
- `LipSuckLowerRight`
- `LipSuckLowerLeft`
- `LipSuckCornerRight`
- `LipSuckCornerLeft`
- `LipFunnelUpperRight`
- `LipFunnelUpperLeft`
- `LipFunnelLowerRight`
- `LipFunnelLowerLeft`
- `LipPuckerUpperRight`
- `LipPuckerUpperLeft`
- `LipPuckerLowerRight`
- `LipPuckerLowerLeft`
- `MouthUpperUpRight`
- `MouthUpperUpLeft`
- `MouthUpperDeepenRight`
- `MouthUpperDeepenLeft`
- `MouthLowerDownRight`
- `MouthLowerDownLeft`
- `MouthUpperRight`
- `MouthUpperLeft`
- `MouthLowerRight`
- `MouthLowerLeft`
- `MouthCornerPullRight`
- `MouthCornerPullLeft`
- `MouthCornerSlantRight`
- `MouthCornerSlantLeft`
- `MouthFrownRight`
- `MouthFrownLeft`
- `MouthStretchRight`
- `MouthStretchLeft`
- `MouthDimpleRight`
- `MouthDimpleLeft`
- `MouthRaiserUpper`
- `MouthRaiserLower`
- `MouthPressRight`
- `MouthPressLeft`
- `MouthTightenerRight`
- `MouthTightenerLeft`

</details>

<details>
<summary>Tongue（12 个）</summary>

- `TongueOut`
- `TongueUp`
- `TongueDown`
- `TongueRight`
- `TongueLeft`
- `TongueRoll`
- `TongueBendDown`
- `TongueCurlUp`
- `TongueSquish`
- `TongueFlat`
- `TongueTwistRight`
- `TongueTwistLeft`

</details>

<details>
<summary>Throat（2 个）</summary>

- `SoftPalateClose`
- `ThroatSwallow`

</details>

<details>
<summary>Neck（2 个）</summary>

- `NeckFlexRight`
- `NeckFlexLeft`

</details>

**眼睛数值**（分在 Eyes 分组里）：

| 条目 | 取值 | 说明 |
|---|---|---|
| `EyeLeftX`、`EyeLeftY`、`EyeRightX`、`EyeRightY` | 角度的正切，不限于 ±1 | 视线方向，见下文 |
| `EyeClosedLeft`、`EyeClosedRight` | 0..1，0 为睁开 | 闭眼程度 |
| `PupilLeft`、`PupilRight` | −1..1，0 为正常大小 | 归一化的瞳孔大小，正数为放大 |
| `PupilDiameterLeft`、`PupilDiameterRight` | 毫米 | 可选。输入只有归一化值时不存在 |

**头部**（`Head` 分组）：

| 条目 | 取值 | 说明 |
|---|---|---|
| `Head` | 位姿（位置 + 旋转） | 可选。头部相对追踪中立位置的偏移，Unity 左手系，单位米 |

### 眼睛视线：tan 约定

`EyeLeftX/Y`、`EyeRightX/Y` 存的是视线角度的**正切值**（和 VRCFT 的 `Gaze` 一致）：

- `X = tan(偏航角)`，向右为正。
- `Y = tan(俯仰角)`，向上为正。
- ±1 对应 ±45°，数值不限于 ±1。比如 `X = 0.5` 约等于向右 26.6°。

### EyeClosed

`EyeClosedLeft/Right` 等于 1 − VRCFT 的 `Openness`，这样 0 总是自然状态（睁开）。

### Pupil

`PupilLeft/Right` 是归一化的瞳孔大小，0 为正常，−1..1。`PupilDiameterLeft/Right` 是毫米值，只有输入真的提供了直径时才存在。

### Head

`Head` 是摄像头面捕给出的头部位姿，和表情来自同一次追踪，所以放在面捕类型里。它是头部相对追踪中立位置的偏移，和头显在房间里的绝对位姿（追踪器类型）含义不同，不要混用。

不是所有面捕输出都接收 `Head`。例如 VMC 面捕不收：在 VMC 里，头部是姿态的 `Head` 骨骼。输出不接收的条目，在转发页里那一格不能勾。

### 不存的数值

下列数值可以由已有条目推导，所以 VMB 不单独存，由需要它们的输出自己计算：`EyeLook*` 单向权重、`EyeDilation*`、`EyeConstrict*`，以及 `UnifiedSimpleExpressions` 的简化表情。

输出把几个 UE 表情合成一个目标值时，只用存在的那些；全部缺失就不输出这个值。

## VMC（原始）

VMC（原始）类型保存的是**原始的 VMC 消息**。它用于 VMC 之间的透传：连 VMB 不认识的消息（例如相机消息）也能原样转发。

- 条目名是 `地址|第一个字符串参数`，例如 `/VMC/Ext/Bone/Pos|Hips`。第一个参数不是字符串时，只有地址。
- 界面里按地址分组（去掉 `/VMC/Ext/` 前缀）。
- 每个键只保存最新的一条，最多 2048 个键。
- 每帧都有的控制消息（`OK`、`T`、`Blend/Apply`）不保存，由发射器统一生成。

它可以和 VMC 姿态输出挂在同一个发射器上，实现“透传并替换几根骨骼”，见[路由]({{< relref "/docs/vmb/routing#示例透传并替换几根骨骼" >}})。

## 坐标系

| 系统 | 手性 | 上 | 前 | 单位 |
|---|---|---|---|---|
| OpenVR / SteamVR | 右手系 | +Y | −Z | 米 |
| VMC / VMB（Unity） | 左手系 | +Y | +Z | 米 |

- VMB 内部统一使用 **Unity 左手系**，因为大部分数据来自 VMC。
- 坐标转换只发生在输入和输出的边界：SteamVR 输入把 OpenVR 的位置、旋转、速度转成 Unity 左手系。
- 旋转是四元数，在 VMB 协议里的参数顺序是 `x y z w`。
- 界面里的当前值，姿态显示骨骼的欧拉角（度），追踪器和 `Root` 显示位置（米）。
- 协议里没有“空间”的概念。多个来源的追踪器怎样对齐到同一个空间，目前没有校准功能。
