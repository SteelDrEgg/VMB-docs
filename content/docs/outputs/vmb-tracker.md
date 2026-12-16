---
title: VMB tracker output
linkTitle: VMB tracker
description: Sends tracker data (including velocity, device class and display name) to another VMB over the VMB protocol.
weight: 60
---

The VMB tracker output sends tracker data over the VMB protocol to a VMB on another computer (or on the same computer). The receiving side uses a [VMB tracker input]({{< relref "/docs/inputs/vmb-tracker" >}}). Unlike the VMC tracker, the VMB protocol carries velocity, device class, and display name, so when you forward trackers between computers and turn them into SteamVR virtual trackers on the other side, no information is lost.

| Item | Description |
|---|---|
| Receives | [Tracker]({{< relref "/docs/vmb/data-types#trackers" >}}) |
| Sends | Tracker data in the VMB protocol |
| Transport | VMB transmitter |
| Default port | 39590 (the transmitter's target port) |
| Config kind | `vmb-tracker` |

## Settings

The output has no settings of its own. Network settings are in the transmitter (choose one from the **Transmitter** dropdown, or click **New…**):

| Field (UI text) | Default | Description |
|---|---|---|
| **Transmitter** | None | Nothing is sent if no transmitter is selected. |
| **Target address** | `127.0.0.1` | The address of the computer running the receiving VMB. For the same computer, use `127.0.0.1`. |
| **Port** | 39590 | The port the receiver listens on. The VMB protocol default is 39590. |
| **Rate (Hz)** | 60 | How many batches to send per second. |

## Entries

Entries are device serial numbers. Unlike the VMC tracker output, devices in the Lost or Invalid state are also sent, and their state is written in the message so the receiver can decide how to handle it.

The receiver applies a frame only when it gets `End`, so a frame split into several datagrams is fine. For the message format, see the [VMB protocol]({{< relref "/docs/vmb/protocol" >}}).

## Status and diagnostics

- If the receiver's VMB protocol version differs from this one, the **receiver** reports an error and ignores the data: "Protocol version mismatch: the sender uses VMB version …".
- If you see no data, first check the target address and port in the transmitter window, then check the other computer's firewall. See [Network]({{< relref "/docs/vmb/network" >}}).

## Typical use

**Computer 1 captures, computer 2 feeds SteamVR**

1. Computer 1: add a [SteamVR input]({{< relref "/docs/inputs/steamvr" >}}) and a VMB tracker output. Create a new transmitter with the target set to computer 2's IP address and port 39590, then tick devices on the SteamVR input's Routing tab.
2. Computer 2: add a [VMB tracker input]({{< relref "/docs/inputs/vmb-tracker" >}}) and a [SteamVR output]({{< relref "steamvr" >}}), route the devices to it, and click **Send**.

For details, see [Network]({{< relref "/docs/vmb/network" >}}).

## Notes

- The VMB protocol has no sender identification, so multiple machines sending to the same port cannot be told apart.
- On Windows, the receiving computer must allow the receiver's UDP port through the firewall.

## See also

- [VMB tracker input]({{< relref "/docs/inputs/vmb-tracker" >}})
- [VMB protocol]({{< relref "/docs/vmb/protocol" >}})
- [Receivers and transmitters]({{< relref "/docs/vmb/transceivers" >}})
