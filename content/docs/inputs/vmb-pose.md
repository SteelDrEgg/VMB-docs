---
title: VMB pose input
linkTitle: VMB pose
description: Receives root and humanoid bone poses sent by another VMB over the VMB protocol.
weight: 70
---

The VMB pose input receives pose data that another VrMocapBox sends over the [VMB protocol]({{< relref "/docs/vmb/protocol" >}}), used to forward motion capture between two VMBs. The sending side uses a [VMB pose output]({{< relref "/docs/outputs/vmb-pose" >}}).

| Item | Description |
|---|---|
| Receives | Pose over the VMB protocol |
| Sends | [Pose]({{< relref "/docs/vmb/data-types#pose" >}}) |
| Transport | VMB receiver |
| Default port | 39590 (the receiver's default port) |
| Config kind | `vmb-pose` |

## Settings

| Field (UI label) | Default | Description |
|---|---|---|
| **Receiver** | (none) | Choose a VMB receiver, or select **New…**. When receiving data from another computer, do not tick **Listen on this computer only** |

## Entries

`/VMB/Pose/Root` maps to `Root`, and `/VMB/Pose/Bone` maps to one bone. Bone names are Unity `HumanBodyBones` names (such as `Hips` and `LeftHand`). Unknown bone names (including `Root`) are dropped and counted, but they are not treated as malformed. A frame ends with `/VMB/Pose/End` and takes effect only when that message arrives.

## Status and diagnostics

| Status text | Meaning |
|---|---|
| Protocol version mismatch: the sender uses VMB version X, this program uses version Y. Data is ignored. | The protocol versions differ, so the data is ignored until a `Hello` with a matching version arrives. Upgrade both sides to the same version |
| Ignored N malformed messages | The address is correct but the parameters are not |
| Ignored N unknown bone names | An unrecognized bone name was received |

## Typical usage

To bring motion capture from another computer onto this machine and then send it on to Warudo or other programs through a [VMC pose output]({{< relref "/docs/outputs/vmc-pose" >}}): add a VMB pose input and select a receiver, add a VMC pose output, and select all on the input's routing page.

## Notes

- Protocol versions must match.
- For cross-machine use, open the firewall. See [cross-machine forwarding]({{< relref "/docs/vmb/network" >}}).
- `Root` and `Hips` should come from the same input. Otherwise, the output's routing page shows a warning.

## Related

- [VMB protocol]({{< relref "/docs/vmb/protocol" >}})
- [VMB pose output]({{< relref "/docs/outputs/vmb-pose" >}})
- [VMC pose input]({{< relref "/docs/inputs/vmc-pose" >}})
