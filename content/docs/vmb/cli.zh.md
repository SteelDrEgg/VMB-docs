---
title: 命令行与配置文件
linkTitle: 命令行
description: 用 vrmocapbox-cli 在没有界面的机器上运行 VMB 配置，以及配置文件（JSON）的完整格式和示例配置。
weight: 80
---

安装包里除了图形界面 `VrMocapBox.exe`，还有命令行程序 `vrmocapbox-cli.exe`。它运行的是和界面同一套引擎，读同样的配置文件。适合没有显示器的机器、开机自启，或者想用脚本管理配置。

配置文件可以在界面里用 **文件 → 保存** 生成，也可以手写，或者用 `example` 命令生成示例再改。

## 命令一览

```powershell
vrmocapbox-cli run <profile.json> [--route-all] [--duration <秒>]
vrmocapbox-cli example <passthrough|merge|steamvr-to-vmc|vmc-to-vmt|vmb-bridge|all> [输出路径或目录]
vrmocapbox-cli vrsettings <status|no-hmd|null-hmd|restore>
vrmocapbox-cli driver <status|install|uninstall|roommatrix>
```

不带参数运行会显示用法，并以退出码 1 结束。`-h`、`--help`、`help` 显示用法，退出码 0。出错时退出码为 1。

### 全局选项 `--lang`

```powershell
vrmocapbox-cli --lang en-US run my-profile.json
```

`--lang <代码>` 指定输出语言，可选 `zh-CN` 和 `en-US`，可以放在命令行的任意位置。不给时，中文系统用 `zh-CN`，其他系统用 `en-US`。

### run

读取配置并启动，之后每秒打印一次状态表，按 Ctrl+C 停止。

```powershell
vrmocapbox-cli run my-profile.json --route-all
```

| 参数 | 说明 |
|---|---|
| `<profile.json>` | 配置文件路径（必填） |
| `--route-all` | 自动路由，见下文 |
| `--duration <秒>` | 运行这么多秒后自动退出。必须是非负数；不给或给 0 表示一直运行 |

启动时先打印一行汇总（几个输入、几个输出、几个接收器、几个发射器），配置里有问题的地方（例如未知的 `kind`、类型不同的路由）以“警告:”开头打印出来，其余部分照常加载。运行中某个端点出故障，打印一行“故障”。

状态表分四段，每段一个表头，列出名称、状态和速率等：

| 段 | 内容 |
|---|---|
| 接收器 | 别名、状态、每秒包数、“未识别消息 N 条: 地址…”、使用者数量 |
| 源（输入） | 名称、状态、速率、消息、条目数、经哪个接收器 |
| 发射器 | 别名、状态、帧率、使用者数量，以及条目冲突 |
| 输出 | 名称、状态、帧率、条目数、消息、经哪个发射器 |

表头第一行还有当前路由总数。

#### --route-all

把每个输入已有的每个条目，自动路由到所有同类型、并且这个条目还没有路由的输出。之后出现的新条目（例如新开的追踪器、VMC 新来的表情）也会继续自动路由。

- 配置里没写路由时需要它（追踪器的设备序列号事先不知道，所以示例配置不写路由）。
- 配置里已经写好的路由不会被改。要用某个输入**替换**另一个输入的一部分条目时，把路由写进配置，不要依赖 `--route-all`。

### example

写出示例配置：

```powershell
vrmocapbox-cli example merge             # 写到当前目录的 merge.json
vrmocapbox-cli example merge my.json     # 指定文件
vrmocapbox-cli example merge configs     # 指定目录（已存在时写到 configs\merge.json）
vrmocapbox-cli example all samples       # 一次写出全部，放进 samples 目录
```

### vrsettings

修改 SteamVR 的 `steamvr.vrsettings`，用于让没有头显的电脑运行 SteamVR。

| 子命令 | 作用 |
|---|---|
| `status` | 显示文件位置、SteamVR 是否在运行、备份、以及 `steamvr.requireHmd`、`steamvr.forcedDriver`、`steamvr.activateMultipleDrivers`、`driver_null.enable` 当前的值 |
| `no-hmd` | 无头显运行 |
| `null-hmd` | 静态虚拟头显（null 驱动） |
| `restore` | 还原 VMB 改过的键 |

`status` 随时可用。其他子命令在 SteamVR 运行时拒绝执行，修改前自动备份。具体写入哪些键见[无头显机器的 SteamVR 设置]({{< relref "/docs/vmb/network#无头显机器的-steamvr-设置" >}})。

### driver

管理附带的 VMB 驱动（SteamVR 输出需要它）。

| 子命令 | 作用 |
|---|---|
| `status` | 显示安装状态（已安装、未安装、需要更新/清理等）、SteamVR 运行时位置、`vrpathreg` 位置、附带驱动目录、安装目录、已注册的 vmb 驱动 |
| `install` | 把驱动复制到 `%LOCALAPPDATA%\VrMocapBox\driver`，并向 SteamVR 注册 |
| `uninstall` | 从 SteamVR 注销并删除 |
| `roommatrix` | 显示从 OpenVR 读到的房间矩阵（需要 SteamVR 正在运行） |

安装和卸载之后要重启 SteamVR。

## 配置文件格式

配置文件是 JSON，字段名用小写开头的驼峰（camelCase）。下面是一份完整的例子：

```json
{
  "receivers": [
    { "id": "vmc-rx-1", "protocol": "vmc", "alias": "VMC :39540", "port": 39540, "loopbackOnly": false }
  ],
  "transmitters": [
    { "id": "vmc-tx-1", "protocol": "vmc", "alias": "Warudo", "host": "127.0.0.1", "port": 39539, "rateHz": 60 }
  ],
  "sources": [
    { "id": "vmc-pose-in-1", "kind": "vmc-pose", "name": "身体", "settings": {}, "transceiver": "vmc-rx-1" },
    { "id": "steamvr-in-1", "kind": "steamvr", "name": "SteamVR", "settings": { "rateHz": 60, "excludeVirtual": true } }
  ],
  "outputs": [
    { "id": "vmc-pose-out-1", "kind": "vmc-pose", "name": "到 Warudo", "settings": {}, "transceiver": "vmc-tx-1" }
  ],
  "routes": [
    { "outputId": "vmc-pose-out-1", "entry": "Hips", "sourceId": "vmc-pose-in-1" }
  ],
  "entryTimeoutSeconds": 1
}
```

顶层有六个字段，缺省的当作空：

| 字段 | 说明 |
|---|---|
| `receivers` | [接收器]({{< relref "/docs/vmb/transceivers" >}})列表 |
| `transmitters` | 发射器列表 |
| `sources` | 输入列表 |
| `outputs` | 输出列表 |
| `routes` | 路由列表 |
| `entryTimeoutSeconds` | 条目超时（秒），默认 1，取值范围 0.05–3600，超出范围的会被截到范围内。路由里的条目超过这个时间没有更新，就不再发出 |

### 接收器

| 字段 | 说明 |
|---|---|
| `id` | 唯一 id，见下文 |
| `protocol` | 协议：`vmc` 或 `vmb` |
| `alias` | 别名，显示用 |
| `port` | 监听的 UDP 端口。VMC 默认 39540，VMB 默认 39590 |
| `loopbackOnly` | 只监听本机，默认 `false` |

### 发射器

| 字段 | 说明 |
|---|---|
| `id` | 唯一 id |
| `protocol` | `vmc` 或 `vmb` |
| `alias` | 别名 |
| `host` | 目标地址，默认 `127.0.0.1` |
| `port` | 目标端口。VMC 默认 39539，VMB 默认 39590 |
| `rateHz` | 发送频率（Hz），默认 60 |

### 输入和输出

输入（`sources`）和输出（`outputs`）的字段相同：

| 字段 | 说明 |
|---|---|
| `id` | 唯一 id |
| `kind` | 种类，见[输入]({{< relref "/docs/inputs" >}})和[输出]({{< relref "/docs/outputs" >}})两张一览表里的“配置 kind” |
| `name` | 显示名 |
| `settings` | 这个种类的设置，见下表。没有设置的写 `{}` |
| `transceiver` | 只用于 VMC 和 VMB 的端点：这个输入使用的接收器 id，或这个输出使用的发射器 id。协议必须相同。不写表示没有选择，输入收不到数据，输出不发数据 |

各种类的 `settings`：

| kind | settings |
|---|---|
| VMC、VMB 的所有输入和输出（`vmc`、`vmc-tracker`、`vmc-pose`、`vmb-tracker`、`vmb-pose`、`vmb-face`，以及 `vmc-face` 输入） | `{}` |
| `vmc-face` 输出 | `{ "naming": "unity" }`。`naming` 是 `unity`（`EyeBlinkLeft`）或 `apple`（`eyeBlinkLeft`），默认 `unity` |
| `steamvr` 输入 | `{ "rateHz": 60, "excludeVirtual": true, "includeTrackingReferences": false, "retryIntervalSeconds": 3 }` |
| `vmt`（SteamVR 输出） | `{ "rateHz": 60, "space": "room", "deviceType": 1, "timeoutSeconds": 1, "trackers": [ { "index": 0, "type": 7, "serial": "LHR-1234", "sending": true } ] }` |
| `ifacialmocap` 输入 | `{ "phoneAddress": "192.168.1.7", "port": 49983 }` |
| `ifacialmocap` 输出 | `{ "address": "127.0.0.1", "port": 49983, "rateHz": 60 }` |
| `papertracker` 输入 | `{ "port": 9100 }` |
| `vrcft` 输入 | `{ "port": 9000, "face": true, "eyes": true }` |

`vmt` 的 `space` 是 `room`（自动校准房间）或 `raw`（驱动原始坐标）；`deviceType` 是 1（虚拟追踪器）、2（左手柄）、3（右手柄）、5（Index 左手柄）、6（Index 右手柄）、7（兼容追踪器）；`trackers` 里每项是一个虚拟追踪器：`index` 编号，`type` 类型，`serial` 绑定的设备序列号，`sending` 为 `true` 时启动后自动继续发送。命令行只发送 `"sending": true` 的行。每个字段的含义和取值范围见对应的[输入]({{< relref "/docs/inputs" >}})和[输出]({{< relref "/docs/outputs" >}})页面。

### id 的规则

- id 在整份配置的所有节点（接收器、发射器、输入、输出）之间必须唯一。
- 约定的写法：输入 `<kind>-in-N`，输出 `<kind>-out-N`，接收器 `<协议>-rx-N`，发射器 `<协议>-tx-N`。例如 `vmc-pose-in-1`、`vmb-tracker-out-2`、`vmc-rx-1`、`vmb-tx-1`。界面生成的配置按这个规则命名，手写时跟着写，方便和界面保持一致。

### 路由

每条路由是：输出 `outputId` 的条目 `entry`，来自输入 `sourceId`。

```json
{ "outputId": "vmc-pose-out-1", "entry": "Hips", "sourceId": "vmc-pose-in-1" }
```

条目名按类型：

| 类型 | 条目名 |
|---|---|
| 姿态 | `Root`，以及 Unity `HumanBodyBones` 的骨骼名，例如 `Hips`、`LeftHand` |
| 面捕 | Unified Expressions 表情名（例如 `JawOpen`）、`EyeLeftX` 等眼睛条目、`Head` |
| 追踪器 | 设备序列号 |
| VMC（原始） | 地址、竖线、第一个字符串参数连起来，例如 `/VMC/Ext/Bone/Pos\|Hips`；没有字符串参数时只有地址 |

加载时，指向不存在的输入或输出、两端类型不同、条目名未知、输出不接收这个条目的路由，都会被跳过并打印警告。同一个输出的同一个条目只有一个来源。

## 示例配置

用 `vrmocapbox-cli example` 生成，仓库的 `samples` 目录里也有同样的文件。

| 名称 | 说明 |
|---|---|
| `passthrough` | VMC（原始）监听 39540，原样转发到 VMC `127.0.0.1:39539`。预先路由了 `Root` 和全部 55 根人形骨骼；表情等其他消息要加 `--route-all` 才一起转发 |
| `merge` | 身体 VMC 姿态（39540）和手套 VMC 姿态（39541）合成一个 VMC 姿态输出：手指来自手套，其余来自身体 |
| `steamvr-to-vmc` | 电脑 A：SteamVR 输入 → VMC 追踪器输出，目标是占位地址 `192.168.1.2:39540`，90 Hz。走 VMC，没有速度和显示名 |
| `vmc-to-vmt` | 电脑 B：VMC 追踪器输入（39540）→ SteamVR 输出 |
| `vmb-bridge` | 电脑 A：SteamVR 输入 → VMB 追踪器输出，目标是占位地址 `192.168.1.2:39590`，90 Hz。带速度和显示名 |

追踪器的示例没有写路由，命令行运行时请加 `--route-all`；在图形界面里打开时，在输入的转发页全选。使用前把占位地址 `192.168.1.2` 改成对方电脑的 IP。

## 防火墙

命令行没有一键放行。接收其他电脑发来的数据时，手动给 `vrmocapbox-cli.exe` 或对应的 UDP 端口添加入站规则，见[Windows 防火墙]({{< relref "/docs/vmb/network#windows-防火墙" >}})。

## 相关

- [界面]({{< relref "/docs/vmb/interface" >}})
- [跨机器转发与防火墙]({{< relref "/docs/vmb/network" >}})
- [路由]({{< relref "/docs/vmb/routing" >}})
