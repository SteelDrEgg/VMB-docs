---
title: VMC (raw) input
linkTitle: VMC (raw)
description: Receives every VMC message and stores it unchanged for pass-through, including messages VMB does not recognize.
weight: 20
---

The VMC (raw) input receives every message of the VMC protocol, stores all of them without loss, and does not interpret any of them. It is used with the [VMC (raw) output]({{< relref "/docs/outputs/vmc" >}}) to pass one VMC stream through unchanged to other programs, including expressions, VRM presets and other messages that VMB itself does not handle.

If you only want to replace part of the stream (for example swap out a few bones), pair it with a [VMC pose input]({{< relref "/docs/inputs/vmc-pose" >}}). The raw input passes everything through, and the pose input's data replaces the specified bones.

| Item | Description |
|---|---|
| Receives | VMC protocol messages |
| Sends | [VMC (raw)]({{< relref "/docs/vmb/data-types#vmc-raw" >}}) |
| Transport | VMC receiver |
| Default port | 39540 (the receiver's default port) |
| Config kind | `vmc` |

## Settings

This input has no settings of its own. The port is set on the receiver.

| Field (UI label) | Default | Description |
|---|---|---|
| **Receiver** | (none) | Choose a VMC receiver from the drop-down list, or select **New…** to create one (an unused port is chosen automatically). Takes effect immediately |

An input without a receiver selected receives no data. Receiver settings such as the port and **Listen on this computer only** are described in [receivers and transmitters]({{< relref "/docs/vmb/transceivers" >}}).

## Entries

The entry name is `address|first string argument`. If the first argument is not a string, the entry name is just the address. For example:

- `/VMC/Ext/Bone/Pos|Hips`: the pose of the Hips bone
- `/VMC/Ext/Root/Pos|root`: the root
- `/VMC/Ext/Blend/Val|Joy`: the value of the expression `Joy`
- `/VMC/Ext/Hmd/Pos|HMD`: the headset

Each entry keeps only the latest message. On the routing page, entries are grouped by address (with the `/VMC/Ext/` prefix removed, such as `Bone/Pos`), and each entry shows its first string argument.

Messages that are not stored: the protocol control messages `/VMC/Ext/OK`, `/VMC/Ext/T` and `/VMC/Ext/Blend/Apply`. Outputs send these on their own schedule.

## Status and diagnostics

| Status text | Meaning |
|---|---|
| Dropped N messages over the limit (2048 keys) | There are more than 2048 entry kinds; extra messages are dropped |

The status page also shows the receive rate (packets per second) and the entry count. The receiver's details show whether binding succeeded, as well as addresses that none of the inputs on the receiver recognize.

## Typical usage

**Passing one VMC stream through to Warudo unchanged**

1. Add a VMC (raw) input and create a new receiver (port 39540).
2. Add a [VMC (raw) output]({{< relref "/docs/outputs/vmc" >}}), creating a new transmitter that points to Warudo.
3. On the input's routing page, select all.

**Pass-through, replacing only the fingers**: also add a VMC pose input (gloves) and a VMC pose output, and choose the same transmitter for the output. On the raw input, select all, then untick the finger entries to be replaced (`/VMC/Ext/Bone/Pos|<bone name>`). On the glove pose input, tick only those fingers. See [routing]({{< relref "/docs/vmb/routing" >}}) for the full steps.

## Notes

- The raw input does not convert or check message content; it only stores and forwards. To merge data with other sources, use the corresponding tracker, pose or face input.
- When a VMC pose output is on the same transmitter and sends the same bone, the transmitter reports an entry conflict.
- One port can have only one receiver. Several VMC inputs can share the same receiver.

## Related

- [VMC pose input]({{< relref "/docs/inputs/vmc-pose" >}}), [VMC tracker input]({{< relref "/docs/inputs/vmc-tracker" >}}), [VMC face input]({{< relref "/docs/inputs/vmc-face" >}})
- [VMC (raw) output]({{< relref "/docs/outputs/vmc" >}})
- [Receivers and transmitters]({{< relref "/docs/vmb/transceivers" >}})
