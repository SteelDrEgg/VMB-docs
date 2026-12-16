---
title: PaperTracker input
linkTitle: PaperTracker
description: Receives face and eye-tracking data through PaperTracker's "output extension".
weight: 100
---

The PaperTracker input receives the OSC data sent by PaperTracker's (face and eye-tracking software) "output extension" and converts it into Unified Expressions (UE) entries. PaperTracker only sends; VMB never sends anything to it, so there is no matching output.

| Item | Description |
|---|---|
| Receives | OSC data from PaperTracker |
| Sends | [Face]({{< relref "/docs/vmb/data-types#face" >}}) |
| Transport | Built-in (UDP port 9100) |
| Default port | 9100 |
| Config kind | `papertracker` |

## Settings

| Field (UI label) | Default | Description |
|---|---|---|
| **Listen port** | 9100 | The local UDP port VMB listens on. It must match the port entered in PaperTracker |

```json
{ "port": 9100 }
```

## Configuring PaperTracker

1. In PaperTracker's "output extension", set **Host** to the computer running VMB (on the same computer, use `127.0.0.1`), and set the port to the listen port above.
2. For both the face and eye-tracking parameter JSON, select `vmb_papertracker.json` in the VMB program folder. It lists all of PaperTracker's raw parameters; on import, PaperTracker reports "35 face, 16 eye" items.
3. Send mode can be either normal or synchronized.
4. The eye-wide option must be turned on separately in PaperTracker; `EyeWide*` only receives data when it is enabled.

Do not select the VRCFT v2 parameter JSON. VMB only accepts PaperTracker's raw parameters. v2 parameters are not supported, and they are pointless anyway: they are derived from the raw parameters and lose information.

## Entries

VMB identifies a parameter by the last segment of its address. The prefix doesn't matter, and matching is case-sensitive. Recognized names map to UE entries, for example:

- Face: `jawOpen` → `JawOpen`; `mouthSmile*` → `MouthCornerPull*` and `MouthCornerSlant*`; `mouthFunnel` and `mouthPucker` map to the four lip entries; the tongue (`tongueOut`, `tongueUp`, etc.) also has matches.
- Eyes and brows: `EyeLid*` is converted to eye closure (`EyeClosed* = 1 − value`); gaze, `EyeWide*`, `EyeSquint*` and brow parameters are written directly.
- PaperTracker's left and right are your own left and right, not mirrored.
- Parameters that are not received are not written. A missing value does not mean 0.

## Status and diagnostics

| Status text | Meaning |
|---|---|
| Starting... | The input has just started |
| Listening on port N, waiting for data... | No data has arrived yet |
| Receiving N parameters | Working normally. May be followed by "; N not recognized: names…", which means PaperTracker sent parameter names that VMB does not know |
| Cannot listen on UDP port N: … | The port is in use |

If no data arrives, check: the Host and port in PaperTracker, that the parameter JSON is `vmb_papertracker.json`, and Windows Firewall. When no face is being tracked, PaperTracker only sends about 5 times per second.

## Typical usage

To send PaperTracker face tracking to Warudo: add a PaperTracker input, then add a [VMB face output]({{< relref "/docs/outputs/vmb-face" >}}) (see [Warudo integration]({{< relref "/docs/integrations/warudo" >}})) or a [VMC face output]({{< relref "/docs/outputs/vmc-face" >}}), and select all on the input's routing page.

## Notes

- Port 9100 can only be listened on by one program at a time.
- Brow parameters are a test feature in PaperTracker, and in practice have always been 0.
- PaperTracker's gaze follows VRCFT's convention and is not converted.

## Related

- [VRCFT input]({{< relref "/docs/inputs/vrcft" >}})
- [iFacialMocap input]({{< relref "/docs/inputs/ifacialmocap" >}})
- [Data types: Face]({{< relref "/docs/vmb/data-types#face" >}})
