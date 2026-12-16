---
title: SteamVR input
linkTitle: SteamVR
description: Reads headsets, controllers and trackers from the local SteamVR, and passes them to routing as tracker data.
weight: 10
---

The SteamVR input reads the pose (including velocity) of headsets, controllers and trackers from the SteamVR running on this computer, one entry per device. Use it when you want to forward your own tracker data to VMC programs or another computer, or merge it with other data.

It connects to SteamVR as a background app and does not start SteamVR itself. If SteamVR is not running, it keeps waiting and retrying at an interval, and connects automatically once SteamVR starts.

| Item | Description |
|---|---|
| Receives | Device poses from local SteamVR |
| Sends | [Tracker]({{< relref "/docs/vmb/data-types#trackers" >}}) |
| Transport | Local SteamVR |
| Default port | None |
| Config kind | `steamvr` |

## Settings

| Field (UI label) | Default | Description |
|---|---|---|
| **Sample rate (Hz)** | 60 | How many times per second device poses are read from SteamVR. Range 1–1000 |
| **Exclude virtual devices (VMT/VMB) to avoid feedback loops** | On | Skips the virtual trackers created by the VMB driver and VMT, so data this app sends out is not read back in |

The config file has two more fields that are not shown in the UI (command-line users can write them directly):

| Field | Default | Description |
|---|---|---|
| `includeTrackingReferences` | `false` | If `true`, tracking reference stations (base stations) are also read |
| `retryIntervalSeconds` | 3 | Retry interval when SteamVR is not running or the connection drops. Range 0.01–60 seconds |

```json
{ "rateHz": 60, "excludeVirtual": true, "includeTrackingReferences": false, "retryIntervalSeconds": 3 }
```

## Entries

The entry name is the device serial number (or `device<number>` if no serial number is available), and the display name is the device model. Entries are grouped by device, and their type is tracker.

- Tracking reference stations are not read by default.
- When a device pose is invalid or lost, the entry is marked as lost, and its position keeps the last valid value.
- Position and rotation are converted to Unity's left-handed coordinate system, in meters.

## Status and diagnostics

| Status text | Meaning |
|---|---|
| Waiting for SteamVR... | SteamVR is not running; retries at the retry interval |
| Connected to SteamVR, N devices | Working normally |
| SteamVR runtime is not installed | SteamVR is not installed on this computer |
| OpenVR library unavailable: … | The OpenVR library file is missing from the program folder |
| SteamVR init failed: … | Connecting to SteamVR failed; retries automatically |
| SteamVR is quitting; waiting for SteamVR... | SteamVR was closed; reconnects automatically when it is reopened |
| Lost connection to SteamVR (…); waiting for SteamVR... | The connection was interrupted; reconnects automatically |
| Only one SteamVR source can run at a time ("…" is already running) | Another SteamVR input is already running |
| SteamVR source error: …; retrying... | An unexpected error occurred; retries automatically |

## Typical usage

**Sending trackers to Warudo or other VMC programs**

1. Add a SteamVR input.
2. Add a [VMC tracker output]({{< relref "/docs/outputs/vmc-tracker" >}}), creating a new transmitter that points to the target program.
3. On the SteamVR input's routing page, tick the devices to forward.

**Forwarding trackers between two computers**: on machine 1, use a SteamVR input with a [VMB tracker output]({{< relref "/docs/outputs/vmb-tracker" >}}). On machine 2, use a [VMB tracker input]({{< relref "/docs/inputs/vmb-tracker" >}}). See [cross-machine forwarding]({{< relref "/docs/vmb/network" >}}) for details.

## Notes

- Only one SteamVR input can run in a VMB at a time.
- It does not start SteamVR. Open SteamVR yourself first.
- When also using the [SteamVR output]({{< relref "/docs/outputs/steamvr" >}}), keep "Exclude virtual devices" turned on. Otherwise the virtual trackers created by the output are read back in and form a feedback loop.

## Related

- [Data types]({{< relref "/docs/vmb/data-types" >}})
- [Routing]({{< relref "/docs/vmb/routing" >}})
- [SteamVR output]({{< relref "/docs/outputs/steamvr" >}})
