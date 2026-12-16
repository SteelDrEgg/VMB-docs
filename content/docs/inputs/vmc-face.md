---
title: VMC face input
linkTitle: VMC face
description: Receives Perfect Sync (ARKit 52) face tracking over VMC and converts it into Unified Expressions.
weight: 50
---

The VMC face input receives face tracking in Perfect Sync form. The sender (for example Waidayo) sends ARKit's 52 expression names as VMC `Blend/Val` messages. VMB converts them into Unified Expressions (UE) entries, which can then be sent to any face output.

Perfect Sync is a convention in the VMC ecosystem, not part of the VMC specification itself. The VMC specification only defines "expression name + value" and does not say which name set is used.

| Item | Description |
|---|---|
| Receives | Perfect Sync face tracking over the VMC protocol |
| Sends | [Face]({{< relref "/docs/vmb/data-types#face" >}}) |
| Transport | VMC receiver |
| Default port | 39540 (the receiver's default port) |
| Config kind | `vmc-face` |

## Settings

| Field (UI label) | Default | Description |
|---|---|---|
| **Receiver** | (none) | Choose a VMC receiver, or select **New…**. Takes effect immediately |

## Entries

- Only the 52 ARKit expression names are accepted, case-insensitively. Both Unity-style (`EyeBlinkLeft`) and Apple-style (`eyeBlinkLeft`) names are received.
- All other names are ignored, including VRM preset expressions (`Joy`, `A`, etc.) and custom clips. If you need those, pass them through with the [VMC (raw) input]({{< relref "/docs/inputs/vmc" >}}).
- One ARKit expression is written to all of its matching UE entries (the mapping follows how VRCFaceTracking handles ARKit sources). `eyeBlink*` maps to `EyeClosed*`. `eyeLook*` is converted to gaze: a value of 1 is treated as a 30-degree turn (the sender does not specify this; it is an assumption made by VMB), then stored as face-type gaze according to the face type's convention.
- Each name keeps its latest value.
- The head is not included. Head pose comes from the `Head` bone in [VMC pose]({{< relref "/docs/inputs/vmc-pose" >}}).

## Status and diagnostics

| Status text | Meaning |
|---|---|
| Ignored N malformed messages | The `Blend/Val` name or value is wrong (including non-finite numbers) |

The status page shows the receive rate and entry count. If the entry count stays at 0, check whether the sender is really sending Perfect Sync (ARKit 52 names), and check "unrecognized addresses" in the receiver's details.

## Typical usage

**Turning Perfect Sync face tracking into iFacialMocap or VMB face for other programs**: add a VMC face input and select a receiver, then add an [iFacialMocap output]({{< relref "/docs/outputs/ifacialmocap" >}}) or a [VMB face output]({{< relref "/docs/outputs/vmb-face" >}}). On the input's routing page, tick the face entries.

## Notes

- Names that are not recognized are silently ignored. If the model does not use the ARKit 52 names, there is no data.
- Expressions that are not received are not written as 0; the entry stays missing.

## Related

- [VMC face output]({{< relref "/docs/outputs/vmc-face" >}})
- [VMC (raw) input]({{< relref "/docs/inputs/vmc" >}})
- [Data types: Face]({{< relref "/docs/vmb/data-types#face" >}})
