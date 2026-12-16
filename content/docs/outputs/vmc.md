---
title: VMC (raw) output
linkTitle: VMC (raw)
description: Passes VMC messages through unchanged to VMC receivers, including messages VMB does not recognize.
weight: 20
---

The VMC (raw) output sends VMC (raw) type messages unchanged to VMC receivers (Warudo, VSeeFace, etc.). It is usually paired with a [VMC (raw) input]({{< relref "/docs/inputs/vmc" >}}): whatever the input receives, the output sends, including messages VMB does not recognize. This suits the case where you only want to forward one stream of VMC data.

It can share a transmitter with outputs such as [VMC pose]({{< relref "vmc-pose" >}}), so a pose output can replace specific bones in the pass-through.

| Item | Description |
|---|---|
| Receives | [VMC (raw)]({{< relref "/docs/vmb/data-types#vmc-raw" >}}) |
| Sends | VMC protocol messages |
| Transport | VMC transmitter |
| Default port | 39539 (the transmitter's target port) |
| Config kind | `vmc` |

## Settings

The output has no settings of its own. Network settings are in the transmitter:

| Field (UI text) | Default | Description |
|---|---|---|
| **Transmitter** | None | Choose from the dropdown or click **New…**. Nothing is sent if no transmitter is selected. |
| **Target address** | `127.0.0.1` | The computer running the receiver. |
| **Port** | 39539 | The port the receiver listens on (Warudo and others default to 39539). |
| **Rate (Hz)** | 60 | How many batches to send per second. |

## Entries

An entry's name is "message address | first string argument" (just the address when there is no string argument), grouped by address. Each routed entry is sent unchanged.

Control messages (`OK`, `T`, `Blend/Apply`) are not passed through: the transmitter generates them at the end of each frame.

## Typical use

To forward VMC data to Warudo while replacing some of its bones with VMB pose data, see the pass-through replacement example in [Routing]({{< relref "/docs/vmb/routing" >}}).

## Notes

- When several outputs share a transmitter, their messages are combined into one batch. If two outputs send the same message in the same tick (for example, both the pass-through and a VMC pose output send `Hips`), the transmitter window reports an **Entry conflict**. Untick one side on the output's Routing tab.
- The default target 127.0.0.1:39539 suits Warudo on the same computer. If the target is on another computer, change the transmitter's **Target address**.

## See also

- [VMC (raw) input]({{< relref "/docs/inputs/vmc" >}})
- [Receivers and transmitters]({{< relref "/docs/vmb/transceivers" >}})
- [Routing]({{< relref "/docs/vmb/routing" >}})
