---
title: "Warudo"
linkTitle: "Warudo"
description: "Drive a character’s expressions and gaze in Warudo with VMB."
weight: 20
---

VMB sends face tracking data to Warudo. A character’s Face Profile maps that data to blendshapes, Animator parameters, and gaze settings. The [VMB Face Tracking plugin]({{< relref "/docs/integrations/warudo/face-tracking" >}}) reads the profile and drives the character you select.

> [!NOTE]
> **Upgrading from 0.1.0 to 0.2.0**
>
> Keep VMB at 0.0.2. Existing v1 characters work without re-exporting. Newly exported v2 profiles require **VMB Face Tracking 0.2.0** in Warudo.
>
> In Unity, add and enable **VMB FT Exporter** under **Warudo Exporter → FT Profile** to embed tracking. For a standalone character, leave it at None or disable the component. Warudo can load that character without the face tracking plugin.

## Prepare a character

- **Already have a `.warudo` character with an embedded Face Profile?** Load it in Warudo. You can skip Unity.
- **Starting with a VRChat avatar project?** Use [Warudo Exporter]({{< relref "/docs/integrations/unity/warudo-exporter" >}}) in the Unity package (0.2.0) to export the character and embed the profile.
- **Missing an embedded profile?** If the creator supplied a matching JSON file, select it in **Face Profile**. Use the file for your character version because blendshapes and Animator parameters can vary.

## Connect face tracking

1. Subscribe to VMB Face Tracking on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3857134932) or follow the [manual installation instructions]({{< relref "/docs/integrations/warudo/face-tracking" >}}). Choose only one method.
2. In Warudo, add the **VMB → VMB Face Tracking** asset, select the target character, and turn on **Enable Receiver**.
3. In VMB, connect your face tracking input to the [VMB face output]({{< relref "/docs/outputs/vmb-face" >}}). Match the destination port to the receiver port (default `39590`).
4. Check for `Receiving face data` and a **Profile Status** status of `Ready`. Blink, open your mouth, and look left and right. If only some movements work, check the [face tracking compatibility table]({{< relref "/docs/integrations/warudo/compatibility" >}}) for creator-specific settings.
