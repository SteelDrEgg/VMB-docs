---
title: VMB face output
linkTitle: VMB face
description: Sends Unified Expressions face data and head over the VMB protocol, usable directly with Warudo's VMB Face Tracking plugin.
weight: 80
---

The VMB face output sends face data over the VMB protocol: one message per Unified Expressions (UE) expression, plus eyes and head. It can send to another VMB, and it is also how you drive Warudo's **VMB Face Tracking** plugin. The plugin receives this data and drives the expressions according to the model's face tracking configuration, so you can reuse the native face tracking setup that the VRChat model already has.

For the full step-by-step process, see the tutorial [Using VRChat face tracking with Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}}). For the plugin, see [Warudo integration]({{< relref "/docs/integrations/warudo" >}}).

| Item | Description |
|---|---|
| Receives | [Face]({{< relref "/docs/vmb/data-types#face" >}}) |
| Sends | Face data in the VMB protocol |
| Transport | VMB transmitter |
| Default port | 39590 (the transmitter's target port) |
| Config kind | `vmb-face` |

## Settings

The output has no settings of its own. Network settings are in the transmitter (choose one from the **Transmitter** dropdown, or click **New…**):

| Field (UI text) | Default | Description |
|---|---|---|
| **Transmitter** | None | Nothing is sent if no transmitter is selected. |
| **Target address** | `127.0.0.1` | The address of the computer running the receiving VMB. For the same computer, use `127.0.0.1`. |
| **Port** | 39590 | The port the receiver listens on. The VMB protocol default is 39590. |
| **Rate (Hz)** | 60 | How many batches to send per second. |

For Warudo on the same computer, the target is the default `127.0.0.1:39590`. If Warudo runs on another computer, enter that computer's LAN address as the target.

## Entries

Entries are Unified Expressions expression names, eye entries (such as `EyeLeftX`), and `Head`. Unlike the [VMC face output]({{< relref "vmc-face" >}}), the VMB face output **accepts Head**, and the head pose is sent along with the rest. All the scalars in one frame come to about 4 KB, so they are split into several datagrams. The receiver applies them together when it gets the trailing `End`.

## Typical use

1. Add a face input (for example, an [iFacialMocap input]({{< relref "/docs/inputs/ifacialmocap" >}}) or a [VRCFT input]({{< relref "/docs/inputs/vrcft" >}})).
2. Add a **VMB face** output, create a new transmitter with the target set to the computer running Warudo, and port 39590.
3. On the input's Routing tab, select all entries and route them to this output.
4. In Warudo, add the VMB Face Tracking resource and turn on **Enable Receiver**.

For the detailed steps and screenshots, see the [tutorial]({{< relref "/tutorials/vrchat-face-warudo" >}}).

> [!WARNING]
> The VMB Face Tracking receiver in Warudo listens on all IPv4 network adapters. Use it only on a trusted network.

## See also

- [VMB face input]({{< relref "/docs/inputs/vmb-face" >}})
- [Warudo integration]({{< relref "/docs/integrations/warudo" >}})
- [Tutorial: Using VRChat face tracking with Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})
- [VMB protocol]({{< relref "/docs/vmb/protocol" >}})
