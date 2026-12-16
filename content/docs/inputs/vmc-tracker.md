---
title: VMC tracker input
linkTitle: VMC tracker
description: Receives headset, controller and tracker poses over the VMC protocol.
weight: 30
---

The VMC tracker input takes headsets, controllers and trackers from the device pose messages of the VMC protocol, and passes them to routing as tracker data. A common source is a program on another computer that sends trackers over VMC, or another VMB's [VMC tracker output]({{< relref "/docs/outputs/vmc-tracker" >}}).

VMC has no velocity or display name. If you need those, use the [VMB tracker input]({{< relref "/docs/inputs/vmb-tracker" >}}) instead.

| Item | Description |
|---|---|
| Receives | Trackers over the VMC protocol |
| Sends | [Tracker]({{< relref "/docs/vmb/data-types#trackers" >}}) |
| Transport | VMC receiver |
| Default port | 39540 (the receiver's default port) |
| Config kind | `vmc-tracker` |

## Settings

| Field (UI label) | Default | Description |
|---|---|---|
| **Receiver** | (none) | Choose a VMC receiver, or select **New…**. Takes effect immediately; no need to click "Apply" |

## Entries

The first argument of each message is the device serial number, followed by a position (3 numbers) and a rotation quaternion (4 numbers). The serial number is the entry name. The message address determines the device category:

| Message address | Device category |
|---|---|
| `/VMC/Ext/Hmd/Pos` | HMD |
| `/VMC/Ext/Con/Pos` | Controller |
| `/VMC/Ext/Tra/Pos` | Tracker |

`/VMC/Ext/Hmd/Pos/Local`, `/VMC/Ext/Con/Pos/Local` and `/VMC/Ext/Tra/Pos/Local` (poses relative to the model) are recognized but ignored.

Up to 256 devices are kept at the same time; any extra are dropped.

## Status and diagnostics

| Status text | Meaning |
|---|---|
| Ignored N malformed messages | The address is correct, but the number of arguments or their values are wrong (including non-finite numbers) |
| Dropped N trackers over the limit (256) | More devices than the limit |

The rate shown on the status page is the number of packets received per second.

## Typical usage

**Turning the other side's trackers into virtual trackers in local SteamVR**: add a VMC tracker input and select a receiver, then add a [SteamVR output]({{< relref "/docs/outputs/steamvr" >}}). On the input's routing page, tick the devices, and finally click "Send" on the SteamVR output's routing page.

## Notes

- VMC has no velocity or display name, and device categories are limited to HMD, controller and tracker.
- Positions and rotations are used as-is. VMB does not do any coordinate conversion.
- One port can have only one receiver. The same receiver can host several VMC inputs at once, such as tracker and pose inputs.

## Related

- [VMC tracker output]({{< relref "/docs/outputs/vmc-tracker" >}})
- [VMB tracker input]({{< relref "/docs/inputs/vmb-tracker" >}})
- [Receivers and transmitters]({{< relref "/docs/vmb/transceivers" >}})
