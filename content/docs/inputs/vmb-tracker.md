---
title: VMB tracker input
linkTitle: VMB tracker
description: Receives tracker data sent by another VMB over the VMB protocol, including velocity, device category and display name.
weight: 60
---

The VMB tracker input receives tracker data that another VrMocapBox sends over the [VMB protocol]({{< relref "/docs/vmb/protocol" >}}). The VMB protocol is VMB's own protocol. Compared with VMC, it also carries velocity, device category and display name, which makes it suitable for forwarding headsets, controllers and trackers between two computers.

The sending side uses a [VMB tracker output]({{< relref "/docs/outputs/vmb-tracker" >}}).

| Item | Description |
|---|---|
| Receives | Tracker over the VMB protocol |
| Sends | [Tracker]({{< relref "/docs/vmb/data-types#trackers" >}}) |
| Transport | VMB receiver |
| Default port | 39590 (the receiver's default port) |
| Config kind | `vmb-tracker` |

## Settings

| Field (UI label) | Default | Description |
|---|---|---|
| **Receiver** | (none) | Choose a VMB receiver, or select **New…**. When receiving data from another computer, do not tick **Listen on this computer only** on the receiver |

## Entries

The entry name is the device serial number. Each `/VMB/Tra/Pos` message carries a serial number, position, rotation and status (normal / lost / invalid), and optionally velocity and angular velocity. `/VMB/Tra/Info` carries the device category (unknown / HMD / controller / tracker / tracking reference) and display name. It is kept even if it arrives before `Pos`.

A frame ends with `/VMB/Tra/End`, and the frame takes effect only when that message arrives, so it is fine for a frame to be split across several datagrams. Up to 256 devices are kept; any extra are dropped.

## Status and diagnostics

| Status text | Meaning |
|---|---|
| Protocol version mismatch: the sender uses VMB version X, this program uses version Y. Data is ignored. | The two programs use different protocol versions. The status changes to error and data is ignored until a `Hello` with a matching version arrives. Upgrade the VMB on both sides to the same version |
| Ignored N malformed messages | The address is correct but the parameters are not |
| Ignored N poses of devices beyond the device limit | More than 256 devices |

## Typical usage

**Machine 2 uses machine 1's trackers**: on machine 1, use a [SteamVR input]({{< relref "/docs/inputs/steamvr" >}}) with a VMB tracker output, with the target set to machine 2's IP and port 39590. On machine 2, add a VMB tracker input and create a new receiver (port 39590, with **Listen on this computer only** left unticked). Then add a [SteamVR output]({{< relref "/docs/outputs/steamvr" >}}) and route the devices to it. See [cross-machine forwarding]({{< relref "/docs/vmb/network" >}}) for the full steps and firewall setup.

## Notes

- Both VMB sides must use the same protocol version, or the data is ignored.
- For cross-machine use, Windows Firewall must allow the receiving port, and the network must be set to a Private network.
- The VMB protocol has no sender identifier, so multiple machines sending to the same port cannot be told apart.

## Related

- [VMB protocol]({{< relref "/docs/vmb/protocol" >}})
- [VMB tracker output]({{< relref "/docs/outputs/vmb-tracker" >}})
- [VMC tracker input]({{< relref "/docs/inputs/vmc-tracker" >}})
