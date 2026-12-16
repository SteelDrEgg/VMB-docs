---
title: VMC tracker output
linkTitle: VMC tracker
description: Sends tracker poses to VMC receivers over the VMC protocol.
weight: 30
---

The VMC tracker output sends tracker-type data over the VMC protocol. Receivers can be programs such as Warudo that support VMC trackers. The message depends on the device class: a headset is sent as `Hmd/Pos`, a controller as `Con/Pos`, and other trackers as `Tra/Pos`.

| Item | Description |
|---|---|
| Receives | [Tracker]({{< relref "/docs/vmb/data-types#trackers" >}}) |
| Sends | Tracker data in the VMC protocol |
| Transport | VMC transmitter |
| Default port | 39539 (the transmitter's target port) |
| Config kind | `vmc-tracker` |

## Settings

The output has no settings of its own. Network settings are in the transmitter (choose one from the **Transmitter** dropdown, or click **New…**):

| Field (UI text) | Default | Description |
|---|---|---|
| **Transmitter** | None | Nothing is sent if no transmitter is selected. |
| **Target address** | `127.0.0.1` | The computer running the receiver. |
| **Port** | 39539 | The port the receiver listens on. |
| **Rate (Hz)** | 60 | How many batches to send per second. |

## Entries

Entries are device serial numbers. Only devices with a valid pose state are sent. A device that is lost or invalid is not sent on that tick. The transmitter appends the `T` and `OK` control messages at the end of each frame.

## Typical use

To send a SteamVR tracker to Warudo: add a [SteamVR input]({{< relref "/docs/inputs/steamvr" >}}) and tick devices on its Routing tab. Add a VMC tracker output, choose or create a transmitter (target: Warudo's address and port), and tick devices on the output's Routing tab.

## Notes

- Poses are sent in Unity's left-handed system, in meters, and do not include velocity.
- If another output on the same transmitter also sends the same serial number, an **Entry conflict** is reported. Untick one side on the Routing tab.

## See also

- [VMC tracker input]({{< relref "/docs/inputs/vmc-tracker" >}})
- [Receivers and transmitters]({{< relref "/docs/vmb/transceivers" >}})
- [Routing]({{< relref "/docs/vmb/routing" >}})
