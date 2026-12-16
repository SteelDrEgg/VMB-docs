---
title: Inputs
linkTitle: Inputs
description: "All data sources VrMocapBox can receive: SteamVR, VMC, VMB, iFacialMocap, PaperTracker, VRCFT."
weight: 20
icon: fa-solid fa-right-to-bracket
---

Inputs read external data into VrMocapBox (VMB). Each input produces only one [type]({{< relref "/docs/vmb/data-types" >}}) of data, which is then passed through [routing]({{< relref "/docs/vmb/routing" >}}) to [outputs]({{< relref "/docs/outputs" >}}) of the same type.

Inputs receive data in one of two ways:

- **Built-in transport**: enter a port in the input's own settings (SteamVR reads the local SteamVR directly instead). iFacialMocap, PaperTracker and VRCFT use this.
- **Receiver**: VMC and VMB each carry several types in one protocol, so the port is set on a shared [receiver]({{< relref "/docs/vmb/transceivers" >}}). On the input's parameters page, choose or create a receiver from the drop-down list.

In VMB, click the "+" at the bottom of the input panel to open the add window, then add inputs by category: Face, Motion, or Other. Face types go under Face, trackers and poses go under Motion, and everything else (currently only VMC (raw)) goes under Other.

## Overview

| Name | kind | Type | Receives from | Transport | Default port |
|---|---|---|---|---|---|
| [SteamVR]({{< relref "/docs/inputs/steamvr" >}}) | `steamvr` | Tracker | SteamVR running on this computer | Local SteamVR | None |
| [VMC (raw)]({{< relref "/docs/inputs/vmc" >}}) | `vmc` | VMC (raw) | Any VMC program | VMC receiver | 39540 |
| [VMC tracker]({{< relref "/docs/inputs/vmc-tracker" >}}) | `vmc-tracker` | Tracker | Programs sending VMC | VMC receiver | 39540 |
| [VMC pose]({{< relref "/docs/inputs/vmc-pose" >}}) | `vmc-pose` | Pose | Motion-capture programs sending VMC | VMC receiver | 39540 |
| [VMC face]({{< relref "/docs/inputs/vmc-face" >}}) | `vmc-face` | Face | Programs sending Perfect Sync | VMC receiver | 39540 |
| [VMB tracker]({{< relref "/docs/inputs/vmb-tracker" >}}) | `vmb-tracker` | Tracker | Another VMB | VMB receiver | 39590 |
| [VMB pose]({{< relref "/docs/inputs/vmb-pose" >}}) | `vmb-pose` | Pose | Another VMB | VMB receiver | 39590 |
| [VMB face]({{< relref "/docs/inputs/vmb-face" >}}) | `vmb-face` | Face | Another VMB | VMB receiver | 39590 |
| [iFacialMocap]({{< relref "/docs/inputs/ifacialmocap" >}}) | `ifacialmocap` | Face | iFacialMocap on an iPhone | Built-in (UDP) | 49983 |
| [PaperTracker]({{< relref "/docs/inputs/papertracker" >}}) | `papertracker` | Face | PaperTracker's "output extension" | Built-in (UDP) | 9100 |
| [VRCFT]({{< relref "/docs/inputs/vrcft" >}}) | `vrcft` | Face | VRCFaceTracking | Built-in (UDP) | 9000 |

The port is the default value when you create a receiver or add an input, and you can change it. VMC and VMB inputs both need a receiver selected on the parameters page; an input without one receives no data.

## Related

- [Basic concepts]({{< relref "/docs/vmb/concepts" >}})
- [Receivers and transmitters]({{< relref "/docs/vmb/transceivers" >}})
- [Routing]({{< relref "/docs/vmb/routing" >}})
