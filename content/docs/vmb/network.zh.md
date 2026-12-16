---
title: 跨机器转发与防火墙
linkTitle: 跨机器与防火墙
description: 在两台电脑之间转发追踪器，处理 Windows 防火墙，以及让没有头显的电脑运行 SteamVR。
weight: 70
---

这一页讲三件事：把一台电脑上的追踪数据转发到另一台电脑；让 Windows 防火墙放行收到的数据；让没有头显的电脑也能运行 SteamVR。

## 两台电脑之间转发追踪器

常见场景：电脑 A 有头显和追踪器，电脑 B 想用同一批追踪器的数据，在 B 的 SteamVR 里生成虚拟追踪器。两台电脑上都运行 VMB，中间用 [VMB 协议]({{< relref "/docs/vmb/protocol" >}})传输。VMB 协议带速度、设备类别和显示名，比 VMC 带的信息多。

开始之前：

- 两台电脑在同一个局域网里，互相能连通。
- 记下电脑 B 的局域网 IP 地址（在命令提示符里运行 `ipconfig`，看 IPv4 地址）。
- 两台电脑上的 VMB 版本一致。版本不同、协议版本不一致时，电脑 B 的输入会显示错误并忽略数据。
- 两台电脑的网络类型在 Windows 里都是“专用网络”，见下文 [Windows 防火墙](#windows-防火墙)。

### 电脑 A：发送

1. 添加 **SteamVR 输入**（添加窗口 → 动捕）。详见 [SteamVR 输入]({{< relref "/docs/inputs/steamvr" >}})。
2. 添加 **VMB 追踪器输出**（添加窗口 → 动捕）。在它的参数页，**发射器** 下拉列表里选 **新建…**，**目标地址** 填电脑 B 的 IP，**端口** 填 `39590`。
3. 选中 SteamVR 输入，在 **转发** 页里把设备全选，勾在 VMB 追踪器输出那一列。
4. 点标题栏的 **启动**。

### 电脑 B：接收

1. 添加 **VMB 追踪器输入**。在参数页的 **接收器** 下拉列表里选 **新建…**，**端口** 填 `39590`，**不要**勾 **只监听本机**。
2. 添加 **SteamVR 输出**，在 VMB 追踪器输入的 **转发** 页里把设备全选，勾在 SteamVR 输出那一列。
3. 在 SteamVR 输出的 **转发** 页，点每个虚拟追踪器那一行的 **发送**。详见 [SteamVR 输出]({{< relref "/docs/outputs/steamvr" >}})。
4. 第一次使用时，先在 **工具 → SteamVR 设置…** 里 **安装** VMB 驱动，然后重启 SteamVR。
5. 电脑 B 没有头显的话，先看下文[无头显机器的 SteamVR 设置](#无头显机器的-steamvr-设置)。
6. 点 **启动**。如果接收器的详情里提示防火墙拦截，按提示点 **放行**。

<!-- TODO: 截图：电脑 B 的接收器窗口，端口 39590，未勾选“只监听本机” -->

在 SteamVR 里给这些虚拟追踪器分配身体部位即可。

> [!TIP]
> 想从 VMC 发送端接数据（例如另一台电脑上的 VMC 兼容软件），把 VMB 追踪器换成 VMC 追踪器，端口用 VMC 的 39540。VMC 没有速度、设备类别和显示名这些信息。

> [!NOTE]
> 新建的发射器默认目标是 `127.0.0.1`，数据只发给本机。要发给另一台电脑，目标地址必须改成那台电脑的局域网 IP。

## 只监听本机

接收器的 **只监听本机** 选项：勾选后，这个接收器只接收本机程序发来的数据，其他电脑发来的会被忽略。

- 数据全部来自本机（例如本机的 VMC 发送端）时，勾上更安全，也不用处理防火墙。
- 要接收另一台电脑的数据，**必须不勾**。

在[接收器窗口]({{< relref "/docs/vmb/transceivers" >}})里设置，配置文件里对应 `loopbackOnly`。

## Windows 防火墙

没有勾 **只监听本机** 的接收器，接收另一台电脑发来的数据时，要经过 Windows 防火墙。本机程序发来的数据不受影响。

### 检查

- 没勾 **只监听本机** 的接收器，它的详情里会在后台检查自己的端口。被拦截时显示提示：
  - “防火墙未放行，无法接收远程数据”
  - “当前网络：专用 / 公用”
  - “防火墙放行：是 / 否 / 仅专用网络”
- **工具 → Windows 防火墙…** 可以随时检查，显示完整状态。
- 自带收发的输入（例如 PaperTracker、VRCFT）也有 UDP 端口，它们在自己的状态页里显示同样的提示。

### 一键放行

当前网络是**专用网络**时，提示旁边有 **放行** 按钮：

1. 点 **放行**，先看到说明和确认：“允许 VMB 通过 Windows 防火墙？”
2. 确认后 Windows 弹出管理员权限（UAC）提示，同意。
3. VMB 添加一条入站规则 **VrMocapBox (UDP-In)**：只允许本程序（当前 exe 的完整路径）、UDP、所有本地端口、**仅专用网络**。
4. 之前如果在 Windows 弹窗里点过“取消”，留下了阻止本程序的规则，这些规则不再作用于专用网络（公用网络上仍然阻止）。

一键放行不会放行公用网络，也不会改其他程序的规则。

> [!NOTE]
> 一键放行只针对专用网络。想在公用网络上接收数据，要自己手动设置，VMB 不提供一键放行公用网络的功能。

### 公用网络：手动处理

当前是**公用网络**时，**放行** 不起作用。提示里会多一行“当前是公用网络，请手动编辑防火墙规则”，按钮变成 **打开防火墙设置**。两种办法，选一种：

- 在 Windows 网络设置里把这个网络改成“专用”，再点 **放行**（推荐，因为公用网络默认更严格）。
- 在 Windows Defender 防火墙的高级设置里，自己添加一条允许 VMB 或 UDP 端口的入站规则。

### 其他情况

- 以下情况只能手动处理：Windows 的“阻止所有传入连接”，组策略管理的防火墙，以及适用于所有程序的阻止规则。检查结果会提示“需要在「高级安全 Windows Defender 防火墙」中手动检查”。
- 已经手动按端口放行的规则（例如“允许 UDP 39540”）也算数。
- 装了第三方安全软件时，请在它里面放行。
- 程序换了位置（exe 路径变了），要重新放行。
- 如果用 `dotnet` 命令运行，无法确定程序文件，一键放行不可用，请直接运行 `VrMocapBox.exe`。
- 用[命令行]({{< relref "/docs/vmb/cli" >}})接收数据时，命令行没有一键放行，需要手动给 `vrmocapbox-cli.exe` 或对应的 UDP 端口添加入站规则。

## 无头显机器的 SteamVR 设置

SteamVR 默认没有头显就不能启动。如果电脑 B 只是用来生成虚拟追踪器，没有头显，可以让 SteamVR 在没有头显的情况下运行。在 **工具 → SteamVR 设置…** 里操作，命令行里用 `vrmocapbox-cli vrsettings`。

操作改的是 Steam 目录下的 `config\steamvr.vrsettings`（位置从注册表 `HKCU\Software\Valve\Steam\SteamPath` 读取）。

> [!WARNING]
> 修改前必须**完全退出 SteamVR**（包括 vrserver、vrmonitor 等进程）。SteamVR 运行时会覆盖这个文件，所以 VMB 在检测到 SteamVR 运行时拒绝修改。

### 两种方式

| 方式 | 按钮 | 写入的设置 |
|---|---|---|
| 无头显运行 | **无头显模式 (No-HMD)** | `steamvr.requireHmd = false`、`steamvr.activateMultipleDrivers = true` |
| 静态虚拟头显 | **Null 虚拟头显** | `steamvr.forcedDriver = "null"`、`steamvr.activateMultipleDrivers = true`、`driver_null.enable = true`，另外在缺失时写入 `driver_null` 里的默认值（序列号、型号、窗口和渲染尺寸 1280×720、刷新率 60 等）。已有的值不会被改 |

- **无头显运行**：告诉 SteamVR 不要求头显。一般先试这个。
- **静态虚拟头显**：让 SteamVR 用自带的 null 驱动，假装有一个不动的头显。无头显运行不行时再试这个。

> [!NOTE]
> 这些键来自社区资料，项目目前还没有在真机上完整确认过。如果某种方式没有效果，换另一种，或者先还原。

点按钮时，VMB 会先说明要修改哪个文件，确认后再改。

### 还原

**还原备份** 把 VMB 改过的键放回原来的值（原来不存在的键会被删掉），其他设置不动。所以修改之后你或 SteamVR 对别的设置做的改动，还原时会保留。

- 第一次修改前，VMB 会把整个文件备份为 `steamvr.vrsettings.vrmocapbox.bak`，并把被改键的原始值记在 `steamvr.vrsettings.vrmocapbox.orig.json` 里。还原使用后者。
- 还原成功后，这两个文件都会删除。
- 没有可还原的备份时，窗口提示“没有可还原的备份。”

### 命令行

```powershell
vrmocapbox-cli vrsettings status     # 查看当前相关设置和备份
vrmocapbox-cli vrsettings no-hmd     # 无头显运行
vrmocapbox-cli vrsettings null-hmd   # 静态虚拟头显
vrmocapbox-cli vrsettings restore    # 还原
```

`status` 随时可用，其他三个在 SteamVR 运行时拒绝执行。详见[命令行]({{< relref "/docs/vmb/cli" >}})。

## 相关

- [接收器与发射器]({{< relref "/docs/vmb/transceivers" >}})
- [VMB 协议]({{< relref "/docs/vmb/protocol" >}})
- [VMB 追踪器输入]({{< relref "/docs/inputs/vmb-tracker" >}})、[VMB 追踪器输出]({{< relref "/docs/outputs/vmb-tracker" >}})
