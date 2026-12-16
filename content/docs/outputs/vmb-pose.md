---
title: VMB pose output
linkTitle: VMB pose
description: Sends body skeleton pose to another VMB over the VMB protocol.
weight: 70
---

The VMB pose output sends pose data (the root and human body bones) to another VMB over the VMB protocol. The other VMB receives it with a [VMB pose input]({{< relref "/docs/inputs/vmb-pose" >}}).

| Item | Description |
|---|---|
| Receives | [Pose]({{< relref "/docs/vmb/data-types#pose" >}}) |
| Sends | Pose data in the VMB protocol |
| Transport | VMB transmitter |
| Default port | 39590 (the transmitter's target port) |
| Config kind | `vmb-pose` |

## Settings

The output has no settings of its own. Network settings are in the transmitter (choose one from the **Transmitter** dropdown, or click **New…**):

| Field (UI text) | Default | Description |
|---|---|---|
| **Transmitter** | None | Nothing is sent if no transmitter is selected. |
| **Target address** | `127.0.0.1` | The address of the computer running the receiving VMB. For the same computer, use `127.0.0.1`. |
| **Port** | 39590 | The port the receiver listens on. The VMB protocol default is 39590. |
| **Rate (Hz)** | 60 | How many batches to send per second. |

## Entries

Entries are `Root` and the Unity `HumanBodyBones` bone names. `Root` is sent as `/VMB/Pose/Root`, and each bone is sent as `/VMB/Pose/Bone`. Bone names the receiver does not recognize are dropped and counted.

## Typical use

To forward pose data from computer 1 (for example, a VMC pose input from motion capture software) to a VMB on computer 2: on computer 1, add a VMC pose input and a VMB pose output, and create a new transmitter pointing at computer 2. On computer 2, add a VMB pose input, and connect a [VMC pose output]({{< relref "vmc-pose" >}}) to Warudo.

## See also

- [VMB pose input]({{< relref "/docs/inputs/vmb-pose" >}})
- [VMB protocol]({{< relref "/docs/vmb/protocol" >}})
- [Routing]({{< relref "/docs/vmb/routing" >}})
