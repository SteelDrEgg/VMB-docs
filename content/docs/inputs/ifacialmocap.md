---
title: iFacialMocap input
linkTitle: iFacialMocap
description: Receives face-tracking data from the iFacialMocap app on an iPhone, and automatically makes the phone start sending.
weight: 90
---

The iFacialMocap input receives face-tracking data (ARKit's 52 expressions plus head) sent by the iFacialMocap app on an iPhone, and converts it into Unified Expressions (UE) entries. VMB sends the start message to the phone itself, so you usually don't need to pick the target computer on the phone manually.

Both the V1 and V2 data formats can be parsed.

| Item | Description |
|---|---|
| Receives | iFacialMocap data |
| Sends | [Face]({{< relref "/docs/vmb/data-types#face" >}}) |
| Transport | Built-in (UDP port 49983) |
| Default port | 49983 |
| Config kind | `ifacialmocap` |

## Settings

| Field (UI label) | Default | Description |
|---|---|---|
| **Phone IP address** | Empty | The address shown at the top of the iFacialMocap app. VMB sends the start message to it. Leave empty to only listen, which suits the case where another program has already made the phone start sending |
| **Listen port** | 49983 | The local UDP port VMB listens on. The phone always sends to 49983; change this only if another program forwards the data to a different port |

Config file:

```json
{ "phoneAddress": "192.168.1.7", "port": 49983 }
```

## Entries

- Each ARKit expression is written to all of its matching UE entries (the mapping follows VRCFaceTracking). `eyeBlink` maps to `EyeClosed*`.
- Gaze comes from `eyeLook*`: the weights are converted using 30 degrees, then stored as face-type gaze (`EyeLeftX`, etc.). The eye angles sent by the app are not used.
- The head (position and Euler angles) is written to `Head`.
- The app sends mirrored data (`_L` in the app means your right side). VMB has already swapped it, so left and right in entries are your own left and right.

## Status and diagnostics

| Status text | Meaning |
|---|---|
| Starting... | The input has just started |
| Listening on port N, waiting for data... | Phone IP is empty; only listening |
| Waiting for data from the phone (address)... | The start message has been sent to the phone, but no data has arrived yet. It is resent every 2 seconds |
| Receiving | Working normally |
| Cannot listen on UDP port N: … | The port is in use, usually by another program on the same computer (or by VMB's iFacialMocap output) that holds 49983 |
| Cannot resolve the address "…" | The phone IP address is mistyped |

If no data arrives, check in order: the phone and computer are on the same LAN, the phone IP is correct, the iFacialMocap app is open, and Windows Firewall allows UDP 49983 (the input details show a firewall hint).

## Typical usage

**Sending iPhone face tracking to Warudo**

1. Add an iFacialMocap input and enter the phone IP.
2. Add a [VMB face output]({{< relref "/docs/outputs/vmb-face" >}}) (used with the Warudo plugin; see [Warudo integration]({{< relref "/docs/integrations/warudo" >}}) and the tutorial [Using VRChat face tracking in Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})), or a [VMC face output]({{< relref "/docs/outputs/vmc-face" >}}).
3. On the input's routing page, select all.

## Notes

- On the same computer, the VMB iFacialMocap input and the [iFacialMocap output]({{< relref "/docs/outputs/ifacialmocap" >}}) both default to 49983, so they cannot be used at the same time.
- The input only supports UDP mode. TCP and recording playback are not supported.
- If the phone IP is empty, VMB does not make the phone start sending; another program or a manual start is needed.

## Related

- [iFacialMocap output]({{< relref "/docs/outputs/ifacialmocap" >}})
- [VRCFT input]({{< relref "/docs/inputs/vrcft" >}})
- [Data types: Face]({{< relref "/docs/vmb/data-types#face" >}})
