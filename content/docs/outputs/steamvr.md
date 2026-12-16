---
title: SteamVR output
linkTitle: SteamVR output
description: Turns tracker data into virtual trackers in SteamVR, sent through the VMB driver that ships with the app.
weight: 10
---

The SteamVR output turns tracker-type data into virtual trackers in the local SteamVR. The data can come from a VMC tracker input, a VMB tracker input (for example, forwarded from another computer), or a SteamVR input. Each device becomes one virtual tracker, and you can then assign body parts to them in SteamVR.

It works through the **VMB driver** that ships with VMB. You don't need to install VMT separately, and you don't need to calibrate: VMB automatically sends SteamVR's room matrix to the driver.

| Item | Description |
|---|---|
| Receives | [Tracker]({{< relref "/docs/vmb/data-types#trackers" >}}) |
| Sends | SteamVR virtual trackers (via the VMB driver) |
| Transport | Local SteamVR (via the VMB driver); does not use a receiver or transmitter |
| Default port | Driver receives on 39580 (`127.0.0.1`), driver feedback on 39581 (`127.0.0.1`) |
| Config kind | `vmt` |

## Installing the VMB driver

1. Open **Tools → SteamVR Settings…** and look at the **VMB driver** section.
2. Click **Install** and confirm. Wait for it to finish. If an older version is already installed, the button reads **Update**.
3. If SteamVR is running, restart SteamVR for the driver to take effect.

<!-- TODO: screenshot: the VMB driver section in the Tools → SteamVR Settings window (install state, runtime state, room matrix) -->

Installing copies the driver bundled with the app to the local computer and registers it with SteamVR through vrpathreg. This section also shows:

- **Install state**: not installed, installed, update needed, SteamVR not found, etc.
- **Runtime state**: whether the driver is running, and its version. If the driver is too old, it prompts you to update the driver.
- **Room matrix**: from SteamVR. When there is no headset or no room setup, an identity matrix is used (Room and Raw are the same).

> [!NOTE]
> VMB reads the room matrix from SteamVR and sends it to the driver automatically, so you don't need to calibrate as you would with upstream VMT.

## Settings

| Field (UI text) | Default | Description |
|---|---|---|
| **Send rate (Hz)** (`rateHz`) | 60 | How many times per second to send to the driver. |
| **Coordinate space** (`space`) | **Room (auto-calibrated room)** (`room`) | The coordinate system used for position. **Room** is converted by the driver using the SteamVR room matrix; this is the usual choice. **Raw (driver raw coordinates)** (`raw`) does not use the room matrix. |
| **Default device type** (`deviceType`) | 1 - Virtual tracker | The type used when a new virtual tracker row is created. Options: 1 Virtual tracker, 2 Left controller, 3 Right controller, 5 Index left controller, 6 Index right controller, 7 Compatibility tracker. |
| Timeout (`timeoutSeconds`, editable only in the config file) | 1 second | If a sending virtual tracker receives no valid pose for this long, it changes to "No data". |

The `trackers` list in the config also stores each virtual tracker row (index, type, device serial, and whether it sends). The program maintains it, so you normally don't edit it by hand.

## Virtual tracker table

The SteamVR output's Routing tab has a virtual tracker table, with one row per virtual tracker:

**Device → Compatible type, Number, State, Send / Disconnect**

<!-- TODO: screenshot: the virtual tracker table on the SteamVR output's Routing tab (one row sending, one row draft) -->

- **Device**: the dropdown lists **Unassigned** and every device from the tracker inputs (shown as "display name (input name)"). Select a device to route it from that input to this output and place it in this row. If the device was already in another row, the two rows swap. Selecting **Unassigned** removes the device's route. You can also tick a device on the input side directly, and each new device automatically gets a row.
- **Compatible type**: the device type this virtual tracker has in SteamVR (see **Default device type** above).
- **Number**: 0–57. A new row takes the smallest number not already used by any SteamVR output or registered by the driver.
- **New row**: reuses a registered row whose type equals the default device type and has no device (that is, a tracker already present in SteamVR) if one exists. Otherwise it creates a draft row. If all numbers are used up, extra devices are skipped and the message "no free tracker index" is shown.

### States

| State | Meaning |
|---|---|
| **Draft** | Not yet registered in SteamVR and not sending. Type and number can be changed (only free numbers are listed). |
| **Sending** | Data is being sent. |
| **No data** | **Send** was clicked, but no valid data has arrived within the timeout. SteamVR shows the tracker as disconnected and the number is kept. It recovers automatically when data returns. |
| **Disconnected** | Registered in SteamVR before, and not sending now. |
| **Unassigned** | No device, but the tracker still exists in SteamVR and can be reused for a new device. |

### Sending and disconnecting

- Clicking **Send** starts sending for this row. The first send registers the tracker in SteamVR.
- Clicking **Disconnect** makes the tracker disconnected in SteamVR.
- When a route is deleted, the row becomes **Unassigned**. A draft row that was never registered disappears.
- When VMB exits or stops, all sending rows disconnect their SteamVR trackers. On the next start, rows that were sending before will send again.

### Locking

The driver reports which numbers are already registered in the current SteamVR session, and with which type. Registered rows show a 🔒, and their type and number become read-only, with the hint "Already registered in SteamVR; restart SteamVR to change the type and number". This is because SteamVR registers each number's type only once per session.

A sending row also cannot change its type or number. Disconnect it first (the hint says "Disconnect first to change the type and index").

### After restarting SteamVR

- All **Unassigned** rows disappear.
- All rows unlock.
- Rows that were sending re-register with their type on the next frame, and the others return to **Draft**.

## Entries

Entries are the devices from tracker inputs (identified by serial number). The SteamVR output only sends devices whose pose state is valid. A frame where a device is lost or invalid is not sent.

Velocity is not reported: the VMB driver does not accept velocity, so SteamVR cannot extrapolate using velocity. This is a limitation of the driver itself.

## Status and diagnostics

The SteamVR settings window and the output details show the driver status:

| Message | Meaning |
|---|---|
| SteamVR not found | SteamVR is not installed, or vrpathreg cannot be found. |
| The driver files bundled with this app are missing. Reinstall the app. | The installation package is incomplete. |
| The VMB driver is not installed / The VMB driver needs an update | Go to **Tools → SteamVR Settings…** to install or update it. |
| SteamVR is not running. | Start SteamVR first. |
| The driver is not responding. Restart SteamVR. | The driver is installed, but SteamVR has not received a response from it. |
| SteamVR is running an old driver version. Update it and restart SteamVR. | Update the driver, then restart SteamVR. |
| SteamVR loaded a different driver than the installed one. Restart SteamVR. | The driver registration has changed; it takes effect after restarting SteamVR. |
| Driver feedback port unavailable; cannot check driver status | Feedback port 39581 is used by another program. Close that program, then restart VMB. |
| Driver running; room matrix from SteamVR | Everything is working. |

## Typical use

**Turn VMC tracker data into trackers in SteamVR**

1. Install the VMB driver and restart SteamVR (see above).
2. Add a tracker input, for example a [VMC tracker input]({{< relref "/docs/inputs/vmc-tracker" >}}).
3. Add a **SteamVR output**, and tick devices on the input's Routing tab (or select them in the output's device dropdown). Each device gets a row.
4. On the SteamVR output's Routing tab, click **Send** on each row.
5. In SteamVR, assign body parts to these trackers.

**Two computers: one captures, one feeds SteamVR**

On computer 1, read devices with a [SteamVR input]({{< relref "/docs/inputs/steamvr" >}}), and add a [VMB tracker output]({{< relref "vmb-tracker" >}}) to send them to computer 2. On computer 2, add a [VMB tracker input]({{< relref "/docs/inputs/vmb-tracker" >}}) and a SteamVR output. If computer 2 has no headset, see [Network and headless SteamVR setup]({{< relref "/docs/vmb/network" >}}).

## Notes

- The [SteamVR input]({{< relref "/docs/inputs/steamvr" >}}) on the same computer has **Exclude virtual devices (VMT/VMB) to avoid feedback loops** turned on by default. It filters out the VMB driver's own virtual trackers (identified by tracking system name and serial prefix). Do not turn it off: otherwise the input would read back the trackers it sends out, creating a feedback loop.
- Numbers 0–57 are unique across all SteamVR outputs and trackers registered by the driver.
- Driver ports 39580 and 39581 are used only locally (`127.0.0.1`) and are unrelated to port 39590 of the VMB protocol.
- Room matrix: the **Room** space needs the room matrix. When there is no SteamVR room setup, VMB sends an identity matrix, and the position is the same as **Raw**.

## Uninstalling the driver

Click **Uninstall** in **Tools → SteamVR Settings…**. After confirming, VMB unregisters the VMB driver from SteamVR through vrpathreg and deletes the copied driver files. Restart SteamVR for this to take effect.

## See also

- [VMB driver and SteamVR settings: interface]({{< relref "/docs/vmb/interface" >}})
- [Network and headless SteamVR]({{< relref "/docs/vmb/network" >}})
- [SteamVR input]({{< relref "/docs/inputs/steamvr" >}})
- [Routing]({{< relref "/docs/vmb/routing" >}})
