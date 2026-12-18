---
title: "VMB Face Tracking"
linkTitle: "Face Tracking"
description: "在 Warudo 中接收 VMB 发来的面捕数据，按 Face Profile 驱动角色表情和视线。"
weight: 10
---

VMB Face Tracking 是 Warudo 的插件，提供一个叫 **VMB Face Tracking** 的资源（在 Warudo 中文界面里显示为“VMB 面部追踪”）。它在本机监听 UDP 端口，接收 VMB 发来的面捕数据，按角色上的 Face Profile 把表情写到角色的 Animator、形态键和眼骨上。不需要建 VMC 蓝图。

插件文件是 `VmbFaceTracking.warudo`，手动安装时放在 Warudo 数据目录下的 `Plugins` 文件夹里，提供的资源在 **VMB** 分类下。它接收 VMB 协议 v1 的面捕帧，默认监听 UDP 39590，在 VMB 里用 [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})发给它。Face Profile 可以嵌在角色里，也可以从外部 JSON 读取。

在 [Steam 创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3857134932)订阅，或在 [Releases 页面](https://github.com/SteelDrEgg/VrMocapBox/releases/latest)下载。0.2.0 支持 Native 和 VRCFT 的 Face Profile v2，也兼容旧版 v1 角色与 JSON。


> [!NOTE]
> 完整的一步步操作见教程 [将 VRChat 面捕用于 Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})。本页是资源各个字段的说明。

## 安装、升级与卸载

**安装。** 推荐在 [Steam 创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3857134932)订阅。想手动装的话，先退出 Warudo，把 Releases 里下载的 `VmbFaceTracking.warudo` 放进 Warudo 数据目录下的 `Plugins` 文件夹，再启动 Warudo。

> [!WARNING]
> 插件只装一份。订阅了创意工坊，就不要再手动放文件；手动装了，也不要再订阅。两份使用同一个 ID，不能同时存在。

**创意工坊版**。升级时保存场景并退出 Warudo，保持订阅，等 Steam 完成下载后再启动 Warudo。卸载时退出 Warudo，在上方创意工坊页面取消订阅。重装时重新订阅，等下载完成后再启动。

**手动安装版**。升级前保存场景并退出 Warudo，将场景和旧插件备份到数据目录外，再用新版替换 `Plugins/VmbFaceTracking.warudo`。卸载时退出 Warudo，将这个文件移出 Plugins。重装时放回该文件。

两种安装方式都建议保留数据目录下的 `VmbFaceTracking/*.json`，以便继续使用外部配置。

重装后打开原场景，核对角色、镜像、眼骨模式和 Face Profile。

> [!WARNING]
> 插件不在期间，不要覆盖保存包含 VMB Face Tracking 资源的场景，否则可能丢失资源配置。

## 资源的字段

添加方式：在 Warudo 里添加资源，在 **VMB** 分类下选择 **VMB Face Tracking**。

![VMB Face Tracking 主面板，接收器等待数据，角色已绑定 82 个 VRCFT 输入](/img/warudo-vmb-ft-properties.png)

上图的 **Profile Status** 显示 `Ready: 82 VRCFT inputs (embedded)`，说明插件已读取角色内嵌的配置并绑定了 82 个输入。数量因角色而异，**Face Profile** 可以留空。顶部的 `Receiver started, waiting for data` 表示接收器仍在等数据。启动 VMB 面捕输出后，确认这里变为 `Receiving face data`。

| 字段 | 默认值 | 说明 |
|---|---|---|
| 顶部状态框 | | 当前接收状态，见[状态](#状态)。 |
| **Enable Receiver** | 关 | 开启后开始监听端口。关闭或删除资源会释放端口。 |
| **Port** | 39590 | 监听的 UDP 端口（1–65535）。要和 VMB 里面捕输出的目标端口一致。 |
| **Target Character** | 空 | 要驱动的角色。 |
| **Mirror Tracking**（镜像追踪） | 关 | 开启后左右表情、下颌、舌头和双眼互换，水平视线反向。对内嵌和外部 Profile 都生效。设置随资源保存。 |
| **Eye Bone Tracking** | **Profile** | 眼骨驱动方式，见[眼骨追踪](#眼骨追踪)。可随时切换，设置随资源保存，换角色后仍然有效。 |
| **Profile Status** | | 只读。显示 Profile 的绑定状态，见[Profile Status](#profile-status)。 |
| **Face Profile** | 空 | 选择外部 Profile（`VmbFaceTracking` 目录里的 JSON）。只在角色没有内嵌 Profile 时使用。 |
| **Reload Profile** | | 按钮。重新读取 Profile。编辑了外部 JSON 后点它。换角色、Animator 或 Face Profile 选择时会自动重载。 |
| **Open Profile Folder**（打开配置文件夹） | | 按钮。打开存放外部 Profile 的 `VmbFaceTracking` 目录，目录不存在时自动创建。 |



### 状态

顶部状态框每 200 ms 刷新：

| 显示 | 含义 |
|---|---|
| `Receiver stopped` | **Enable Receiver** 没开。 |
| `Receiver started, waiting for data` | 端口已监听，还没收到过数据。 |
| `Receiving face data` | 正在收到数据。 |
| `Stream lost` | 收到过数据，但数据中断了。500 ms 没有有效帧就算中断，此时已驱动的目标复位，数据恢复后自动继续。 |
| `Incompatible VMB version` | 对方发来的协议版本不是 1。 |
| `Invalid port` | **Port** 不在 1–65535。 |
| 其他（如 `AddressAlreadyInUse`） | 端口打开失败，通常是被其他程序占用。 |

### Profile Status

| 显示 | 含义 |
|---|---|
| `Select a profile` | 角色没有内嵌 Profile，也没选外部 Profile。 |
| `Waiting for character` | 还没选角色，或角色还没加载好。 |
| `Ready: N targets` / `Ready: N VRCFT inputs` | 已绑定 N 个 Native 目标或 VRCFT 输入。末尾的 `(embedded)` 表示用的是内嵌 Profile。 |
| 错误信息 | Profile 有错或缺少目标。这时整份 Profile 暂停驱动，接收和监视仍然可用。绑定失败时每秒重试。 |
| 末尾 `Eye bones: default limits` | 眼骨用了默认限位（水平 30°、垂直 25°），旧 Profile 没有眼骨限位时出现。 |
| 末尾 `Eye bones unavailable` | 角色缺少 Humanoid 双眼，只跳过眼骨，其他表情照常。 |

## 输入映射（Input Mapping） {#input-mapping}

输入映射允许你为每个面捕参数单独设置输入和输出范围，在数据驱动角色之前转换数值。你可以增强或减弱表情、限制动作幅度，或调整视线的响应范围。映射在 **Mirror Tracking** 之前生效，Native、VRCFT 和眼骨追踪共用映射结果。

### 预览与调整

1. 展开 **Input Mapping**，先将 **Enable Input Mapping** 设为 **No**。点击 **Input Mappings** 下方的 **+**，在 **Parameter** 中选择要调整的参数，保持该项的 **Enabled** 为 **Yes**。
2. 做出对应动作，观察 **Raw → Mapped**。箭头左侧是原始值，右侧是映射后的预览值。预览每 200 ms 刷新，缺少输入时显示「—」。
3. 把想要映射的输入范围填入 **Source Min** 和 **Source Max**，用 **Target Min** 和 **Target Max** 指定角色的输出范围。普通表情在两个端点间按比例换算，超出范围时取最近的端点。观察箭头右侧的预览值，确认动作幅度合适。
4. 将 **Enable Input Mapping** 设为 **Yes**，检查角色动作并保存场景。只有启用的条目生效。只需监看数值时，保持全局开关关闭即可。

### 视线与瞳孔

视线和归一化瞳孔可以分别调整中心两侧的范围。以视线为例，正视时将原始读数填入 **Source Center**，**Target Center** 保持 0。确保 **Source Min < Source Center < Source Max**。以毫米为单位的瞳孔直径不参与映射。

如果同一参数有多个启用的条目，或输入范围无效，插件会保留原值。检查预览栏里的提示，停用重复条目或修正范围。

### 换算示例

![JawOpen 条目已启用，全局映射关闭，默认范围下预览为 0.13 → 0.13](/img/input-mapping-jawopen.png)

图中 `JawOpen` 的输入和输出范围都是 0 到 1，所以预览为 `0.13 → 0.13`。要让角色用更小的动作就能张大嘴，把 **Source Max** 改为 `0.7`，其余设置保持不变。这样就把输入范围 0–0.7 映射到输出范围 0–1。输入 0.35 时输出 0.5，输入达到或超过 0.7 时输出 1。

## 模型专用动画参数

如果能收到数据且 **Profile Status** 已就绪，但表情仍不动，先查[面捕兼容性表]({{< relref "/docs/integrations/warudo/compatibility" >}})。部分模型用额外的 Float 参数开启面捕。VMB Face Tracking 不会自动设置这些参数。

参照[蓝图示例]({{< relref "/tutorials/vrchat-face-warudo#animator-parameters" >}})，用 **On Enable Blueprint** 连接所需的 **Set Animator Controller Float** 节点。重载场景后请检查眨眼和嘴型，如果参数复位，等角色加载完成再重新启用蓝图。

## 眼骨追踪

**Eye Bone Tracking** 有三种设置：

| 设置 | 效果 |
|---|---|
| **Profile** | 跟随 Profile。Profile 里写了眼骨才驱动。 |
| **On** | 额外驱动 Humanoid 双眼。优先用 Profile 里的眼骨限位，没有时用默认限位（水平 30°、垂直 25°）。 |
| **Off** | 释放接收器对眼骨的控制。 |

三种模式下 Animator 参数和形态键都照常驱动。

## 内嵌 Profile 与外部 Profile

- 角色上有内嵌 Profile（Unity 插件烘焙进去的）时，优先用内嵌的，**Face Profile** 里选的外部 JSON 会被忽略。
- 内嵌数据损坏会直接报错，不会退回外部 Profile。这时需要重新导出模型。
- 没有内嵌 Profile 时才读 **Face Profile** 选中的 JSON。JSON 放在 Warudo 数据目录下的 `VmbFaceTracking` 文件夹，用 **Open Profile Folder** 打开。迁移场景时请一并复制 JSON。
- Profile 单份不超过 1 MiB。

外部 Profile 可以用 Unity 插件的 **Export Profile** 生成，见 [Unity 插件]({{< relref "/docs/integrations/unity/ft-exporter" >}})。

## 与 VMB 连接

1. 在 VMB 里添加 [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})（kind `vmb-face`）。
2. 目标填 Warudo 的地址和端口。同一台电脑填 `127.0.0.1:39590`，跨机填 Warudo 所在电脑的局域网 IPv4 地址。端口要和 **Port** 一致。
3. 在 VMB 里把面捕输入路由到这个输出。Head 不用勾，插件不使用头部数据。

跨机转发时可能还需要放行 Windows 防火墙，见[网络]({{< relref "/docs/vmb/network" >}})；路由的做法见[路由]({{< relref "/docs/vmb/routing" >}})。

## 驱动规则

插件每帧按 Profile 重新计算，缺失的键不沿用旧值，按零处理。VMB 协议里一个完整面捕帧会分成几个数据报，插件在收到帧结束时才提交，未提交的数据 250 ms 后丢弃。

## 安全提示

> [!WARNING]
> 接收器监听所有 IPv4 网卡，协议没有认证。局域网里的任何设备都能向这个端口发数据，请只在可信网络里使用，不要把端口暴露到公网。

一个端口只配一个发送端。不要让多个 VMB 输出（或多个来源）同时发给同一个 Warudo 端口，否则数据会互相混杂。

## 常见问题

| 现象 | 处理方法 |
|---|---|
| 状态一直是 `Receiver stopped` | 打开 **Enable Receiver**。 |
| 状态是 `Receiver started, waiting for data` | 检查 VMB 里输出类型是否为 VMB 面捕、路由是否勾选、地址和端口是否和 **Port** 一致，跨机时防火墙是否放行。 |
| 状态显示端口错误（如 `AddressAlreadyInUse`） | 端口被其他程序占用，换一个端口，或关掉占用它的程序。 |
| `Incompatible VMB version` | VMB 和插件的协议版本不一致，把两边更新到同一发行版。 |
| 数据到达但表情不动 | 看 **Profile Status**，应为 `Ready`。检查模型 FX 控制器里有没有别的蓝图驱动同一个形态键；使用 Pumkin 导出时确认勾选了 **Assign FX Controller to Avatar Animator**。 |
| **Profile Status** 显示 `Select a profile` | 模型没有内嵌 Profile。在 Unity 里重新导出，或在 **Face Profile** 里选一份外部 JSON。 |
| 左右反了 | 切换 **Mirror Tracking**。 |
| 能眨眼但眼球不转 | 把 **Eye Bone Tracking** 从 **Profile** 改为 **On**，并确认模型有 Humanoid 双眼。视线幅度过大或转了两次时，改回 **Profile** 或选 **Off**。 |
| 改了外部 JSON 没生效 | 点 **Reload Profile**。内嵌 Profile 优先，角色有内嵌时外部 JSON 不起作用。 |
| 表情和 VRChat 里不完全一样 | Warudo 不运行 VRChat 的交互校准，部分权重的计算方式也可能不同，属于已知限制。 |

## 相关

- 教程：[将 VRChat 面捕用于 Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})
- [Unity 插件（VMB FT Exporter）]({{< relref "/docs/integrations/unity/ft-exporter" >}})
- [VMB 面捕输出]({{< relref "/docs/outputs/vmb-face" >}})
