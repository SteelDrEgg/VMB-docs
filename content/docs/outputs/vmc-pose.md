---
title: VMC pose output
linkTitle: VMC pose
description: Sends body skeleton pose over the VMC protocol to VMC receivers such as Warudo.
weight: 40
---

The VMC pose output sends pose-type data (the root and human body bones) over the VMC protocol. It is often used to drive a character in Warudo. The default target `127.0.0.1:39539` is Warudo's VMC receiving port on the same computer.

| Item | Description |
|---|---|
| Receives | [Pose]({{< relref "/docs/vmb/data-types#pose" >}}) |
| Sends | Skeleton data in the VMC protocol |
| Transport | VMC transmitter |
| Default port | 39539 (the transmitter's target port) |
| Config kind | `vmc-pose` |

## Settings

The output has no settings of its own. Network settings are in the transmitter (choose one from the **Transmitter** dropdown, or click **New…**):

| Field (UI text) | Default | Description |
|---|---|---|
| **Transmitter** | None | Nothing is sent if no transmitter is selected. |
| **Target address** | `127.0.0.1` | The computer running the receiver. |
| **Port** | 39539 | The port the receiver listens on. |
| **Rate (Hz)** | 60 | How many batches to send per second. |

## Entries

Entries are `Root` and the Unity `HumanBodyBones` bone names (for example `Hips` and `LeftHand`). Whichever entries are routed in are sent.

`Root` maps to `Root/Pos`, and `Hips` maps to a `Bone/Pos`. These mean different things. The routing page shows a hint for the Root / Hips combination. See [Routing]({{< relref "/docs/vmb/routing" >}}) for details.

The transmitter appends the `T` and `OK` control messages at the end of each frame.

## Typical use

To forward a VMC pose input (for example, data from motion capture software) to Warudo: add a [VMC pose input]({{< relref "/docs/inputs/vmc-pose" >}}), then add a VMC pose output and create a new transmitter (target: Warudo's address and port, default `127.0.0.1:39539`). Then tick all bones on the input's Routing tab.

## Notes

- If the same transmitter also has a [VMC (raw)]({{< relref "vmc" >}}) output, sending the same bone from both raises an **Entry conflict**. Untick it on one side.
- The messages sent are the same as the corresponding messages in VMC (raw) (such as `Bone/Pos|Hips`), so the pose output can replace those bones in a pass-through.

## See also

- [VMC pose input]({{< relref "/docs/inputs/vmc-pose" >}})
- [VMB pose output]({{< relref "vmb-pose" >}})
- [Receivers and transmitters]({{< relref "/docs/vmb/transceivers" >}})
- [Warudo integration]({{< relref "/docs/integrations/warudo" >}})
