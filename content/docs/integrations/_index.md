---
title: "Integrations"
linkTitle: "Integrations"
description: "Plugins that VrMocapBox provides for third-party programs: a Unity exporter and a Warudo receiver plugin."
weight: 40
icon: fa-solid fa-puzzle-piece
---

VrMocapBox (VMB) exchanges data with other programs through [inputs]({{< relref "/docs/inputs" >}}) and [outputs]({{< relref "/docs/outputs" >}}). Some programs cannot be connected through a protocol alone and need a plugin installed on their side. VMB currently provides two plugins for bringing a VRChat model's built-in native face tracking settings into Warudo.

| Plugin | Where it is installed | Purpose |
|---|---|---|
| [Unity plugin (VMB FT Exporter)]({{< relref "/docs/integrations/unity" >}}) | The Unity project that builds the model | Extracts a Face Profile from the model's VRChat face tracking settings and embeds it in the exported `.warudo` model |
| [Warudo plugin (VMB Face Tracking)]({{< relref "/docs/integrations/warudo" >}}) | Warudo | Receives face tracking data sent by VMB and drives the character's expressions and gaze according to the Face Profile |

## How the two plugins fit together

They are the two ends of one pipeline:

1. **Export on the Unity side.** VMB FT Exporter reads the model's VRChat native face tracking settings and generates a Face Profile (which face tracking value drives which blendshape or Animator parameter). It embeds the profile when exporting the `.warudo` model.
2. **Read on the Warudo side.** The VMB Face Tracking asset reads the Face Profile from the model and applies the face tracking data that VMB sends through the [VMB face output]({{< relref "/docs/outputs/vmb-face" >}}) to the character according to the profile.

Only the person who builds the model needs the Unity plugin. If you received a `.warudo` model that someone else exported, you only need to install the Warudo plugin. For the full step-by-step procedure, see the tutorial [Using VRChat face tracking in Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}}).

## Downloads

Both plugins are available from the [Releases page](https://github.com/SteelDrEgg/VrMocapBox/releases/latest). The Warudo plugin can also be subscribed to on the Steam Workshop.
