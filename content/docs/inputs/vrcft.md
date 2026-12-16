---
title: VRCFT input
linkTitle: VRCFT
description: Receives the native face tracking data that VRCFaceTracking sends to VRChat.
weight: 110
---

The VRCFT input receives the native face tracking data that VRCFaceTracking (VRCFT) sends to VRChat: expressions, gaze, eye closure and pupils. It reads VRCFT's "native face tracking" channel to VRChat (`/tracking/face/v1`). The data on this channel is already Unified Expressions (UE), so no conversion is needed. VRCFT's other channel (`FT/v2/…`), which is meant for model parameters, is averaged and packed, so information is lost. VMB does not read it.

With this input, any face hardware that VRCFT supports (eye tracking, face trackers) can drive VMB's face outputs, for example to send to Warudo.

| Item | Description |
|---|---|
| Receives | VRCFT native face tracking data |
| Sends | [Face]({{< relref "/docs/vmb/data-types#face" >}}) |
| Transport | Built-in (UDP port 9000) |
| Default port | 9000 |
| Config kind | `vrcft` |

## Settings

| Field (UI label) | Default | Description |
|---|---|---|
| **Listen port** | 9000 | VRCFT's OSC output port (VRCFT sends to 9000 by default) |
| **Expressions** | On | Provides the expression entries. Turn off when VRCFT has no expression module, otherwise all expressions are 0 |
| **Eyes** | On | Provides gaze, eye closure, pupils, eye squint and eye wide. Turn off when VRCFT has no eye-tracking module, otherwise these are all 0 |

This data format has no concept of "missing": parts without a corresponding module are sent as 0. When the matching toggle is off, VMB does not write those entries, so they do not overwrite data from other inputs.

```json
{ "port": 9000, "face": true, "eyes": true }
```

## Prerequisites

1. In VRCFT, set the OSC output to address `127.0.0.1`, port 9000. The simplest setup is to run VRCFT and VMB on the same computer.
2. **VRChat must not be running.** VRChat also listens on port 9000. Once VRCFT sees VRChat, it decides what to send based on the current avatar, and it often stops sending this native data.
3. VRCFT must not have connected to VRChat during the current run. If it has, close VRChat and restart VRCFT.

## Entries

- All 88 expression entries.
- Eye entries: gaze (`EyeLeftX`, `EyeLeftY`, `EyeRightX`, `EyeRightY`), eye closure (`EyeClosedLeft`, `EyeClosedRight`) and pupils (`PupilLeft`, `PupilRight`). Gaze, eye closure, pupils, eye squint and eye wide belong to the **Eyes** toggle; expressions belong to the **Expressions** toggle.
- Gaze uses VRCFT's own gaze definition (the tangent of the angle) and is not converted. The data format limits it to ±1, which is roughly ±45 degrees.
- Left and right are your own left and right.
- The head is not included.

## Status and diagnostics

| Status text | Meaning |
|---|---|
| Starting... | The input has just started |
| Listening on port N, waiting for VRCFT... (check VRCFT's OSC output port, and that VRChat is not running) | No face data has arrived yet, or no data has arrived for more than 2 seconds |
| VRCFT sends avatar parameters but no native face tracking: it has loaded a VRChat avatar. Close VRChat and restart VRCFT. | VRCFT is only sending `FT/…` model parameters. Close VRChat and restart VRCFT |
| Receiving native face tracking | Working normally |
| Cannot listen on UDP port N: … | The port is in use, usually by VRChat or another program holding 9000 |

## Typical usage

**Driving a model in Warudo with VRCFT hardware**

1. Open VRCFT, confirm that the OSC output port is 9000, and make sure VRChat is not running.
2. Add a VRCFT input in VMB.
3. Add a [VMB face output]({{< relref "/docs/outputs/vmb-face" >}}) to send to Warudo's VMB Face Tracking plugin. See [Warudo integration]({{< relref "/docs/integrations/warudo" >}}) and the tutorial [Using VRChat face tracking in Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}}).
4. On the input's routing page, select all.

## Notes

- This depends on VRCFT's current behavior: VRCFT sends this native data directly after it starts. If a future VRCFT version changes this, VMB may need an extra handshake, which is not implemented yet.
- VRChat and VMB's VRCFT input cannot run at the same time.
- Expressions that no module provides stay at 0. Control them with the **Expressions** and **Eyes** toggles.

## Related

- [iFacialMocap input]({{< relref "/docs/inputs/ifacialmocap" >}})
- [PaperTracker input]({{< relref "/docs/inputs/papertracker" >}})
- [Warudo integration]({{< relref "/docs/integrations/warudo" >}})
