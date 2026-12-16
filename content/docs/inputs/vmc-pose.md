---
title: VMC pose input
linkTitle: VMC pose
description: Receives motion-capture root and humanoid bone poses over the VMC protocol.
weight: 40
---

The VMC pose input receives humanoid bone poses sent over the VMC protocol by motion-capture programs (for example various full-body mocap and glove software), and passes them to routing as pose data. Several pose streams can be merged into one, for example body from one program and fingers from another (gloves).

| Item | Description |
|---|---|
| Receives | Bones over the VMC protocol |
| Sends | [Pose]({{< relref "/docs/vmb/data-types#pose" >}}) |
| Transport | VMC receiver |
| Default port | 39540 (the receiver's default port) |
| Config kind | `vmc-pose` |

## Settings

| Field (UI label) | Default | Description |
|---|---|---|
| **Receiver** | (none) | Choose a VMC receiver, or select **New…**. Takes effect immediately |

## Entries

| Message | Entry |
|---|---|
| `/VMC/Ext/Root/Pos` | `Root` |
| `/VMC/Ext/Bone/Pos` | A bone, named with Unity `HumanBodyBones` names such as `Hips` and `LeftHand` |

On the routing page, pose entries are grouped by body part. Bone rotations are local rotations, so fingers follow the hand as the body moves. If a bone name is not a Unity humanoid bone name, that message is dropped and counted. (VRM expressions and other messages are handled by [VMC (raw)]({{< relref "/docs/inputs/vmc" >}}).)

## Status and diagnostics

| Status text | Meaning |
|---|---|
| Ignored N malformed messages | The address is correct but the parameters are not |
| Ignored N unknown bone names | An unrecognized bone name was received |

## Typical usage

**Merging body and gloves**: add two VMC pose inputs, each with its own receiver (for example ports 39540 and 39541), then add a [VMC pose output]({{< relref "/docs/outputs/vmc-pose" >}}). Select all on the body input. On the glove input, tick only the fingers. If a conflict occurs, choose to replace. See [routing]({{< relref "/docs/vmb/routing" >}}) for the steps.

## Notes

- `Root` and `Hips` should come from the same input. Otherwise, the output's routing page shows a warning.
- Only one receiver can be created per port. For two VMC streams, use different ports, or have their senders send to different ports.

## Related

- [VMC pose output]({{< relref "/docs/outputs/vmc-pose" >}})
- [VMC (raw) input]({{< relref "/docs/inputs/vmc" >}})
- [VMB pose input]({{< relref "/docs/inputs/vmb-pose" >}})
