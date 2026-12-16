---
title: VMB face input
linkTitle: VMB face
description: Receives face data (Unified Expressions, eyes, head) sent by another VMB over the VMB protocol.
weight: 80
---

The VMB face input receives face data that another VrMocapBox sends over the [VMB protocol]({{< relref "/docs/vmb/protocol" >}}), and uses it as-is with no format conversion. The sending side uses a [VMB face output]({{< relref "/docs/outputs/vmb-face" >}}).

| Item | Description |
|---|---|
| Receives | Face over the VMB protocol |
| Sends | [Face]({{< relref "/docs/vmb/data-types#face" >}}) |
| Transport | VMB receiver |
| Default port | 39590 (the receiver's default port) |
| Config kind | `vmb-face` |

## Settings

| Field (UI label) | Default | Description |
|---|---|---|
| **Receiver** | (none) | Choose a VMB receiver, or select **New…**. When receiving data from another computer, do not tick **Listen on this computer only** |

## Entries

Each `/VMB/Face/Val` message carries an entry name and a value. The entry name is an expression name from Unified Expressions, or an eye entry such as `EyeLeftX` … `PupilDiameterRight`. `/VMB/Face/Head` maps to the head pose `Head`. Unknown entry names are dropped and counted. A frame's full set of expressions is about 4 KB and is split across several datagrams; they take effect together when `/VMB/Face/End` arrives.

## Status and diagnostics

| Status text | Meaning |
|---|---|
| Protocol version mismatch: the sender uses VMB version X, this program uses version Y. Data is ignored. | The protocol versions differ and the data is ignored. Upgrade both sides to the same version |
| Ignored N malformed messages | The address is correct but the parameters are not |
| Ignored N unknown face entry names | An unrecognized entry name was received |

## Typical usage

**Sending face tracking to Warudo on another computer**: on this machine, use an [iFacialMocap input]({{< relref "/docs/inputs/ifacialmocap" >}}) with a VMB face output. On the computer running Warudo, add a VMB face input, then use a [VMB face output]({{< relref "/docs/outputs/vmb-face" >}}) to send to Warudo's VMB Face Tracking plugin. See [Warudo integration]({{< relref "/docs/integrations/warudo" >}}) and the tutorial [Using VRChat face tracking in Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}}).

## Notes

- Protocol versions must match.
- For cross-machine use, open the firewall. See [cross-machine forwarding]({{< relref "/docs/vmb/network" >}}).

## Related

- [VMB protocol]({{< relref "/docs/vmb/protocol" >}})
- [VMB face output]({{< relref "/docs/outputs/vmb-face" >}})
- [VMC face input]({{< relref "/docs/inputs/vmc-face" >}})
