---
title: Core concepts
linkTitle: Core concepts
description: "What inputs, outputs, types, entries, routes, receivers, and transmitters are, and how they connect."
weight: 20
---

The core of VMB is "input → routing → output." Once you understand these terms, you can make sense of everything in the interface.

## Inputs and outputs

- **Input**: a source of data from outside, such as SteamVR, a VMC stream, PaperTracker, or iFacialMocap.
- **Output**: a destination for data, such as a VMC stream, a virtual tracker in SteamVR, or VMB face output.

In the main window, the left panel below is **Sources** and the right panel is **Outputs**. Each card is one input or output. For the full list, see [Inputs]({{< relref "/docs/inputs" >}}) and [Outputs]({{< relref "/docs/outputs" >}}).

## Types

A type defines what the data means. VMB has four types:

| Type | Meaning |
|---|---|
| [Trackers]({{< relref "/docs/vmb/data-types#trackers" >}}) | Devices in space: headsets, controllers, and trackers, identified by serial number |
| [Pose]({{< relref "/docs/vmb/data-types#pose" >}}) | Bones and root node of a humanoid model |
| [Face]({{< relref "/docs/vmb/data-types#face" >}}) | Expressions, eyes, and head |
| [VMC (raw)]({{< relref "/docs/vmb/data-types#vmc-raw" >}}) | Raw VMC messages stored unchanged, used for pass-through |

**Each input produces only one type, each output receives only one type, and only inputs and outputs of the same type can be connected.**

So a protocol that carries several kinds of data is split into several inputs and outputs. For example, VMC has four: VMC pose, VMC trackers, VMC face, and VMC (raw).

## Entries

An entry is one item of data within a type: one bone, one device, or one expression. Routing works at the entry level, which makes it possible to take arm rotation from full-body tracking and finger data from gloves.

## Routing

Routing records which input each entry of an output comes from.

- On a given output, an entry has only one source at a time. When several inputs provide the same entry, you choose whether to replace or skip.
- If an entry has not been updated for more than 1 second, it is no longer sent. The last frame is not held.
- Check entries on an input's **Routing** page. View and change sources on an output's **Routing** page.

For details, see [Routing]({{< relref "/docs/vmb/routing" >}}).

## Receivers and transmitters

The VMC and VMB protocols each carry several types through one port. So that several inputs can share a port, and several outputs can send to the same target, their network settings are not stored in the inputs and outputs. They are stored in shared **receivers** and **transmitters** instead:

- **Receiver**: listens on one UDP port. Several inputs can be attached to the same receiver.
- **Transmitter**: holds the target address, port, and send rate. Several outputs can be attached to the same transmitter, and their messages are sent together in one batch.

Other inputs and outputs (SteamVR, PaperTracker, VRCFT, iFacialMocap) have their own transport. Their port, phone address, and similar settings are entered in their own settings.

For details, see [Receivers and transmitters]({{< relref "/docs/vmb/transceivers" >}}).

## Complete data flow

```
receiver (VMC :39540) ─┬─► VMC pose input ────[pose]────► VMC pose output ──► transmitter (VMC → Warudo :39539, 60 Hz)
                       └─► VMC tracker input ─[tracker]──► SteamVR output ──► virtual trackers in local SteamVR

SteamVR input (own I/O) ──[tracker]──► VMB tracker output ──► transmitter (VMB → another PC :39590)
```

Brackets show the type; routes connect inputs and outputs. VMB itself does not do IK or filtering, and forwards data as-is.

## Glossary

| Term | Meaning |
|---|---|
| Input / output | Source / destination of data. In the interface they are the left and right panels (inputs are called "Sources" in the UI) |
| Type | What the data means: trackers, pose, face, VMC (raw) |
| Entry | One item of data within a type |
| Route | The mapping between an output's entry and an input |
| Routing page | The **Routing** page in an input's or output's details, used to set routes |
| Receiver / transmitter | The network port / target shared by VMC and VMB |
| Own transport | An endpoint that doesn't use receivers or transmitters and sets its port in its own settings |
| Unified Expressions (UE) | The expression names used by the face type, from VRCFaceTracking |
| Perfect Sync | A convention that drives a model with the 52 ARKit expression names; used by VMC face |
| VMB driver | The SteamVR driver bundled with the program, used to create virtual trackers |
| VMB protocol | The protocol for communication between two VMBs. See [VMB protocol]({{< relref "/docs/vmb/protocol" >}}) |
