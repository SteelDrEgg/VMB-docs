---
title: VMC face output
linkTitle: VMC face
description: Sends face data over the VMC protocol as Perfect Sync (ARKit 52).
weight: 50
---

The VMC face output sends face-type data as Perfect Sync: one `Blend/Val` per ARKit expression, named with the 52 ARKit expression names. The receiving model must have these 52 expression clips (a "Perfect Sync" model). Programs such as Warudo and VSeeFace can receive it directly.

The VMC protocol itself only defines `Blend/Val` and `Blend/Apply` and does not specify which names to use, so the output offers two naming styles. They must match the clip names on the receiving model.

| Item | Description |
|---|---|
| Receives | [Face]({{< relref "/docs/vmb/data-types#face" >}}) |
| Sends | Perfect Sync face data in the VMC protocol |
| Transport | VMC transmitter |
| Default port | 39539 (the transmitter's target port) |
| Config kind | `vmc-face` |

## Settings

| Field (UI text) | Default | Description |
|---|---|---|
| **Name style** (`naming`) | **Unity (EyeBlinkLeft)** (`unity`) | How expression names are written. They must match the clip names on the receiving model. Most Perfect Sync models use the Unity style. **Apple (eyeBlinkLeft)** (`apple`) is the Apple original name in lowerCamelCase. |
| **Transmitter** | None | Choose from the dropdown or click **New…**. Nothing is sent if no transmitter is selected. |

Transmitter network settings: **Target address** defaults to `127.0.0.1`, **Port** defaults to 39539, and **Rate (Hz)** defaults to 60.

## Entries

The output accepts UE expression entries and eye entries, and converts them to ARKit 52 when sending. When several UE entries map to the same ARKit expression, their values are averaged, so converting from UE back to ARKit loses no information. Blinking maps to `eyeBlink*`, and gaze is converted from `eyeLook*`. Expressions with no matching entries are not sent.

**Head is rejected**: the head pose is pose data (`Bone/Pos Head`), not Perfect Sync, so the `Head` cell on the Routing tab cannot be ticked. To send the head, use a separate [VMC pose]({{< relref "vmc-pose" >}}) output.

VRM preset expressions (happy, angry, etc.) are not sent, and VMB does not infer them.

## Typical use

To animate a Perfect Sync model in Warudo: add a face input (for example, an [iFacialMocap input]({{< relref "/docs/inputs/ifacialmocap" >}})), add a VMC face output, create a new transmitter (target Warudo, default `127.0.0.1:39539`), and tick expressions on the input's Routing tab. If the expressions don't move, check **Name style** first.

> [!TIP]
> To drive Warudo using only the VRChat model's native face tracking, use the [VMB face output]({{< relref "vmb-face" >}}) with Warudo's VMB Face Tracking plugin. See the [tutorial]({{< relref "/tutorials/vrchat-face-warudo" >}}).

## Notes

- When [VMC pose]({{< relref "vmc-pose" >}}) and other outputs share the same transmitter, they are sent together as one batch. Face and pose do not conflict, because face does not send `Head`.
- Gaze angle conversion assumes that an `eyeLook*` value of 1 maps to 30°. This is VMB's own assumption, because the sender does not specify this value.

## See also

- [VMC face input]({{< relref "/docs/inputs/vmc-face" >}})
- [VMB face output]({{< relref "vmb-face" >}})
- [iFacialMocap output]({{< relref "ifacialmocap" >}})
- [Data types: Face]({{< relref "/docs/vmb/data-types#face" >}})
