---
title: VMB protocol reference
linkTitle: VMB protocol
description: "The VMB protocol (version 1): transport, coordinate conventions, frame boundaries, message table, and bandwidth, for developers who send and receive VMB data themselves."
weight: 90
---

The VMB protocol is VrMocapBox's own protocol. It carries data between two VMB instances, for example when forwarding trackers between computers. It is separate from VMC because VMC cannot carry speed, device class, or display name.

This page is for people who want to implement sending or receiving themselves, for example writing their own program that sends tracking data into VMB. If you only want to use VMB to forward data between two computers, you don't need to read this page. See [Cross-machine forwarding and firewall]({{< relref "/docs/vmb/network" >}}).

The current protocol version is `"1"`.

## Conventions

| Item | Details |
|---|---|
| Transport | OSC 1.0 over UDP. Default port: 39590 for both sending and receiving. Can be debugged with any OSC capture tool |
| Coordinates | Positions and rotations both use Unity left-handed coordinates, in meters. Rotations are quaternions, in parameter order `x y z w` |
| Data organization | One message per entry. Only entries that exist are sent. Missing entries are not sent |
| Frame boundaries | Each type's frame ends with an `End` message of that type |
| Packing | The sender packs messages into OSC bundles of at most 1400 bytes to avoid IP fragmentation |
| Values | All floating-point parameters must be finite numbers |
| Version | The sender periodically sends `/VMB/Hello` |

Also note:

- The protocol has no concept of "space" and no sender identifier. If several machines send to the same port, the receiver cannot tell them apart, and their data will be mixed together.
- Ports 39580 and 39581 are used locally by the VMB driver. They are not the same as the VMB protocol's 39590.

### Frame boundaries

Each data category (trackers, pose, face) produces a group of messages in one tick, followed by one `End` message of that type.

The receiver writes received messages into a working frame, and the frame takes effect only when `End` arrives. So if a frame is split across several UDP datagrams, they still take effect together. If a packet is lost, at most one frame is lost.

The sender sends `End` only when at least one entry was sent in that tick. The frame number in `End` increments independently for each output. It starts at 0, restarts from 0 each time the program starts, is a 32-bit integer, and wraps around on overflow. The receiver only checks that it is an integer. It does not use it for ordering or loss detection.

Each of the three types has its own `End`, independent of the others: `/VMB/Tra/End`, `/VMB/Pose/End`, and `/VMB/Face/End`.

### Malformed messages

In the following cases, the receiver treats the message as malformed, ignores it, and counts it in the status. The UI then shows "Ignored N malformed messages."

- The number of parameters is wrong.
- A parameter has the wrong type.
- A floating-point parameter is not a finite number (NaN or infinity).
- An enum value (state or device class) is outside the defined range.
- A serial number is an empty string.

### Version check

The sender sends `/VMB/Hello` once, when it sends its first frame, and then at least once per second.

The receiver:

- Parses all messages normally until the first Hello is received.
- After receiving a Hello whose version differs from its own, reports an error (the UI shows "Protocol version mismatch: the sender uses VMB version X, this program uses version Y. Data is ignored.") and ignores data messages until a Hello with the same version arrives.
- Requires `/VMB/Hello` to have exactly one string parameter. Otherwise, the message counts as malformed.

## Messages

In the table below, `s` is a string, `i` is a 32-bit integer, and `f` is a 32-bit float. "Pose" means `f f f` (position xyz) plus `f f f f` (rotation xyzw), 7 floats in total.

| Address | Parameters | Description |
|---|---|---|
| `/VMB/Hello` | `s` version | Sent once on the first tick, then at least once per second. The current version is `"1"` |
| `/VMB/Tra/Pos` | `s` serial, pose (7 `f`), `i` state, optional: `f f f` velocity, `f f f` angular velocity | Pose of one device. State: 0 Ok, 1 Lost, 2 Invalid. The parameter count must be 9 (no velocity) or 15 (with velocity). If velocity is present, angular velocity must be present too; if the source has no angular velocity, send 0 |
| `/VMB/Tra/Info` | `s` serial, `i` device class, `s` display name | Device class: 0 Unknown, 1 Hmd, 2 Controller, 3 Tracker, 4 TrackingReference. An empty display name means there is no display name. Sent immediately the first time a serial appears, then about once per second for each serial |
| `/VMB/Tra/End` | `i` frame number | End of this tracker frame |
| `/VMB/Pose/Root` | pose (7 `f`) | Pose of the model's root node |
| `/VMB/Pose/Bone` | `s` bone name, pose (7 `f`) | Local pose of one bone (relative to its parent bone). Bone names are the Unity `HumanBodyBones` names, for example `Hips` and `LeftHand` |
| `/VMB/Pose/End` | `i` frame number | End of this pose frame |
| `/VMB/Face/Val` | `s` entry name, `f` value | One message for each face scalar present. Entry names are Unified Expressions names, or eye entries (from `EyeLeftX` to `PupilDiameterRight`). Values are passed through unclamped |
| `/VMB/Face/Head` | pose (7 `f`) | Head pose (offset from the tracking neutral position). Sent only when head data is present |
| `/VMB/Face/End` | `i` frame number | End of this face frame |

Entry names match those on the [data types]({{< relref "/docs/vmb/data-types" >}}) page.

### Receiver fault tolerance

- Unknown bone names or face entry names: the single message is dropped and counted. It is not counted as malformed. The UI shows "Ignored N unknown bone names" or "Ignored N unknown face entry names."
- A tracker input accepts at most 256 devices. Poses and device information beyond that limit are dropped and counted as "Ignored N poses of devices beyond the device limit."
- Unknown addresses (for example, messages from other protocols) are not part of VMB and are not processed.

### Sender example sequence

One tracker tick:

```text
/VMB/Hello       "1"                         (first tick, then at least once per second)
/VMB/Tra/Info    "LHR-AAAA" 3 "Waist tracker"   (serial first seen, then about once per second)
/VMB/Tra/Pos     "LHR-AAAA" x y z qx qy qz qw 0 vx vy vz wx wy wz
/VMB/Tra/Pos     "LHR-BBBB" x y z qx qy qz qw 0
/VMB/Tra/End     0
```

These messages are normally packed into the same bundle. If the bundle is too large, the remainder goes into the next datagram, and the receiver uses `End` to assemble them into one frame.

## Bandwidth

A pose message for each device is about 100 bytes, or about 150 bytes with velocity. Ten devices per frame come to about 1–1.5 KB, or about 180 KB/s at 120 Hz, which is negligible on a LAN. All the scalars of one face frame come to about 4 KB and are split across several datagrams.

## Related

- [Cross-machine forwarding and firewall]({{< relref "/docs/vmb/network" >}}): the full steps for forwarding trackers between two computers with the VMB protocol.
- [VMB tracker input]({{< relref "/docs/inputs/vmb-tracker" >}}), [VMB pose input]({{< relref "/docs/inputs/vmb-pose" >}}), [VMB face input]({{< relref "/docs/inputs/vmb-face" >}})
- [VMB tracker output]({{< relref "/docs/outputs/vmb-tracker" >}}), [VMB pose output]({{< relref "/docs/outputs/vmb-pose" >}}), [VMB face output]({{< relref "/docs/outputs/vmb-face" >}})
