---
title: iFacialMocap output
linkTitle: iFacialMocap output
description: Like iFacialMocap on an iPhone, sends face data as ARKit 52 to VSeeFace, Warudo and other receivers.
weight: 90
---

The iFacialMocap output acts like the iFacialMocap app on a phone: it converts face-type data into the 52 ARKit expressions plus head and eyes, and sends it over UDP to the receiver program using iFacialMocap's text format (V1). It suits cases where the receiver only accepts iFacialMocap data and your face tracking comes from somewhere else, such as VRCFT or PaperTracker.

Like a phone, it sends directly and does not wait for a start message from the receiver. In the receiver (VSeeFace, Warudo, etc.), set the iPhone address to the computer running VMB.

| Item | Description |
|---|---|
| Receives | [Face]({{< relref "/docs/vmb/data-types#face" >}}) |
| Sends | iFacialMocap data |
| Transport | Built-in (UDP, sent directly to the configured address and port) |
| Default port | 49983 (the receiver's port) |
| Config kind | `ifacialmocap` |

## Settings

| Field (UI text) | Default | Description |
|---|---|---|
| **Receiver IP address** (`address`) | `127.0.0.1` | The computer running the receiver (VSeeFace, Warudo, etc.). For the same computer, use `127.0.0.1`. In the receiver, set the iPhone address to the computer running VMB. |
| **Receiver port** (`port`) | 49983 | The port the receiver listens on. |
| **Send rate (Hz)** (`rateHz`) | 60 | How many times per second to send, from 1 to 1000. |

## Entries

Entries are UE expression names, eye entries, and `Head`. When several UE entries map to one ARKit expression, their values are averaged. An ARKit expression whose UE entries are all missing is not written. The head and eye sections are always written (as 0 when there is no data), because the receiver parses them as fixed sections. A frame with no entries at all is not sent.

> [!NOTE]
> Data sent by the iFacialMocap app is mirrored (`_L` is the user's right side). The output uses the same convention, so to the receiver it behaves exactly like a real phone.

## Status and diagnostics

| Status text | Meaning |
|---|---|
| Sending to {address} | Sending has started. |
| Cannot resolve the address "…" | The receiver IP address is wrong, or the host name cannot be resolved. |

## Typical use

To send VRCFT face data to VSeeFace, which only supports iFacialMocap: add a [VRCFT input]({{< relref "/docs/inputs/vrcft" >}}), add an iFacialMocap output (receiver IP `127.0.0.1`, port 49983), and select entries on the input's Routing tab. Then, in VSeeFace, set the iPhone address to this computer's address and start receiving.

## Notes

- When the receiver and VMB run on the same computer, the receiver must listen on port 49983, but VMB's [iFacialMocap input]({{< relref "/docs/inputs/ifacialmocap" >}}) also listens on 49983 by default. The two conflict and cannot be used at the same time. To use both, change the port on one of them.
- The output does not listen, and does not respond to start messages from the receiver.
- A higher send rate uses more network and receiver resources. 60 Hz is usually enough.

## See also

- [iFacialMocap input]({{< relref "/docs/inputs/ifacialmocap" >}})
- [VMC face output]({{< relref "vmc-face" >}})
- [VMB face output]({{< relref "vmb-face" >}})
