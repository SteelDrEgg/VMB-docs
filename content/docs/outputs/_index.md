---
title: Outputs
linkTitle: Outputs
description: "All outputs of VrMocapBox: send routed data to SteamVR, Warudo, another VMB on another computer, or a face-tracking receiver program."
weight: 30
icon: fa-solid fa-right-from-bracket
---

Outputs send data out of VrMocapBox (VMB): to SteamVR as virtual trackers, to receiver programs such as Warudo, or to another VMB on another computer. Each output accepts only one [type]({{< relref "/docs/vmb/data-types" >}}) of data. Data comes in from inputs through [routing]({{< relref "/docs/vmb/routing" >}}), and you pick which entries to send on the output's Routing tab.

Click **+** in the outputs panel of the main window, then choose the output to add in the add window. The add window groups types into **Face**, **Motion**, and **Other**: face types are under **Face**, trackers and poses are under **Motion**, and VMC (raw) is under **Other**.

The VMC and VMB protocols each have several types, so their outputs don't carry their own network settings. Instead, they attach to a shared [transmitter]({{< relref "/docs/vmb/transceivers" >}}). The SteamVR and iFacialMocap outputs have their own transport, and their network settings are written directly in the output.

| Name | kind | Type | Sends to | Transport | Default port |
|---|---|---|---|---|---|
| [SteamVR output]({{< relref "steamvr" >}}) | `vmt` | Tracker | Virtual trackers in local SteamVR | Local SteamVR (via the VMB driver) | 39580 (driver, local) |
| [VMC (raw)]({{< relref "vmc" >}}) | `vmc` | VMC (raw) | VMC receivers such as Warudo | VMC transmitter | 39539 |
| [VMC tracker]({{< relref "vmc-tracker" >}}) | `vmc-tracker` | Tracker | VMC receivers | VMC transmitter | 39539 |
| [VMC pose]({{< relref "vmc-pose" >}}) | `vmc-pose` | Pose | VMC receivers | VMC transmitter | 39539 |
| [VMC face]({{< relref "vmc-face" >}}) | `vmc-face` | Face | VMC receivers (Perfect Sync) | VMC transmitter | 39539 |
| [VMB tracker]({{< relref "vmb-tracker" >}}) | `vmb-tracker` | Tracker | Another VMB | VMB transmitter | 39590 |
| [VMB pose]({{< relref "vmb-pose" >}}) | `vmb-pose` | Pose | Another VMB | VMB transmitter | 39590 |
| [VMB face]({{< relref "vmb-face" >}}) | `vmb-face` | Face | Another VMB, Warudo's VMB Face Tracking plugin | VMB transmitter | 39590 |
| [iFacialMocap output]({{< relref "ifacialmocap" >}}) | `ifacialmocap` | Face | VSeeFace, Warudo and other iFacialMocap receivers | Built-in (UDP) | 49983 |

> [!NOTE]
> The ports in the table are the defaults for new outputs and can be changed. "Default port" is the transmitter's target port for VMC and VMB, and the receiver's port for iFacialMocap.

For inputs, see [Inputs]({{< relref "/docs/inputs" >}}).
