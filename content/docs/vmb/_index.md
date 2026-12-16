---
title: VMB
linkTitle: VMB
description: "What VrMocapBox (VMB) is, what it can do, and the reading order for this section."
weight: 10
icon: fa-solid fa-box-open
---

VrMocapBox (VMB) is a lightweight Windows desktop program that connects VR ecosystems (SteamVR, VRChat face tracking) with motion capture ecosystems (the VMC protocol, face tracking apps, Warudo, and others). It combines data from multiple sources by type and by entry, then forwards it to one or more outputs.

## What it can do

- **Merge**: body data from full-body tracking (VMC) and finger data from a mocap glove (VMC) are combined into one VMC stream sent to Warudo.
- **Cross-machine forwarding**: headsets, controllers, and trackers on machine 1 are sent over the network to machine 2, where they become virtual trackers in SteamVR.
- **Pass-through and replace**: forward a VMC stream unchanged, replacing only a few bones with data from another input.
- **Forward face data**: send face tracking data from PaperTracker, VRCFT, or iFacialMocap to Warudo and other programs.

VMB does not do IK, filtering, or smoothing. Data is forwarded as-is, with only coordinate system and format conversion at the boundaries.

## Data flow

```
Inputs                       Routing                  Outputs
┌─────────────────┐                              ┌──────────────┐
│ SteamVR         │──[tracker]─┐              ┌──│ VMB tracker  │──► transmitter ──► another PC
├─────────────────┤            │              │  ├──────────────┤
│ VMC pose        │──[pose]────┼──► pick by ──┼──│ VMC pose     │──► transmitter ──► Warudo
│ (receiver:39540)│            │    entry     │  ├──────────────┤
├─────────────────┤            │              ├──│ SteamVR      │──► virtual trackers on this PC
│ iFacialMocap    │──[face]────┘              │  ├──────────────┤
└─────────────────┘                           └──│ VMB face     │──► transmitter ──► Warudo plugin
                                                 └──────────────┘
```

Each input produces one type of data, and each output receives one type of data. Routing decides which input each entry of an output comes from.

## Section navigation

| Page | Contents |
|---|---|
| [Installation]({{< relref "/docs/vmb/install" >}}) | System requirements, download, first launch, file locations, updating and uninstalling |
| [Core concepts]({{< relref "/docs/vmb/concepts" >}}) | Inputs, outputs, types, entries, routing, receivers, transmitters |
| [Data types]({{< relref "/docs/vmb/data-types" >}}) | Entries and coordinate systems for trackers, pose, face, and VMC (raw) |
| [Routing]({{< relref "/docs/vmb/routing" >}}) | The Routing page, conflicts, timeouts, and examples of merging and pass-through replacement |
| [Receivers and transmitters]({{< relref "/docs/vmb/transceivers" >}}) | Network settings for VMC and VMB |
| [Interface]({{< relref "/docs/vmb/interface" >}}) | Title bar, menus, panels, and detail pages |
| [Network and firewall]({{< relref "/docs/vmb/network" >}}) | Cross-machine forwarding, Windows Firewall, SteamVR setup for machines without a headset |
| [Command line and configuration file]({{< relref "/docs/vmb/cli" >}}) | `vrmocapbox-cli` and the configuration file format |
| [VMB protocol]({{< relref "/docs/vmb/protocol" >}}) | Protocol reference for communication between two VMBs |

For the specific inputs and outputs, see [Inputs]({{< relref "/docs/inputs" >}}) and [Outputs]({{< relref "/docs/outputs" >}}).

> [!TIP]
> On first use, read [Installation]({{< relref "/docs/vmb/install" >}}) and [Core concepts]({{< relref "/docs/vmb/concepts" >}}), then look at the two examples in [Routing]({{< relref "/docs/vmb/routing" >}}).
