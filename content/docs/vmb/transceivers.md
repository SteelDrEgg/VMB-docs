---
title: Receivers and transmitters
linkTitle: Receivers and transmitters
description: "The network ports and targets shared by the VMC and VMB protocols: creating, editing, status, and conflicts."
weight: 50
---

Receivers and transmitters are the network settings specific to the VMC and VMB protocols. People often call the transmitter a "sender," but the interface and this documentation use **transmitter**.

## Why they are needed

VMC and VMB carry several types (pose, trackers, face, and so on) through one port. So that several inputs can share a port, and several outputs can send to the same target, the port, target address, and rate are stored in shared receivers and transmitters rather than in the inputs and outputs:

- A **receiver** listens on a UDP port. Each received packet is passed to all inputs attached to it, and each input handles only the messages it recognizes.
- A **transmitter** sends at a fixed rate. On each tick, it combines the messages from all outputs attached to it into one batch and sends it.

Only the VMC and VMB inputs and outputs use receivers and transmitters. SteamVR, PaperTracker, VRCFT, and iFacialMocap have their own transport, and their port and address are set in their own settings.

## Selecting in an endpoint

For VMC and VMB inputs and outputs, the **Settings** page has a dropdown: inputs use **Receiver**, and outputs use **Transmitter**.

- The list contains only receivers or transmitters of the same protocol.
- The end of the list has two items. **New…** creates one and selects it. **Manage…** opens the management window.
- The selection takes effect **immediately**. You don't need to click **Apply**.
- An input with no receiver selected receives no data. An output with no transmitter selected sends no data.

## Management window

Open it from the menu **Options → Receivers…** or **Options → Transmitters…**, or from **Manage…** in the dropdown.

<!-- TODO: screenshot: receivers window -->
<!-- TODO: screenshot: transmitters window -->

The left side of the window is a list, and the right side shows the settings and status of the selected item. At the bottom, choose a protocol and click **Add** to create one.

Each list item shows its alias, protocol, port (transmitters also show the target and rate), status, and number of users. Items with no users show **Unused**. They are not deleted automatically.

### Receivers

| Field | Default | Description |
|---|---|---|
| Alias | `<protocol> :<port>`, for example `VMC :39540` | Name shown in the list and dropdowns |
| Port | The first free port from the protocol's default | UDP port, 1–65535. VMC defaults to 39540, VMB to 39590 |
| Listen on this computer only | Off | When checked, only data from programs on this computer is received. Data from other computers is ignored |

- When created, the port starts from the protocol's default and automatically picks the first port that no other receiver uses and that this machine can listen on.
- **Only one receiver per port.**
- The status shows "Listening on UDP port N." With local-only listening, it shows "Listening on UDP port N (local only)." If the port cannot be opened, it shows "Cannot listen on UDP port N: reason."
- The details also show the number of packets received per second.

If **Listen on this computer only** is not checked and Windows Firewall blocks data from another computer, the details show a notice with an **Allow** button. See [Network and firewall]({{< relref "/docs/vmb/network" >}}).

#### Unrecognized messages

The **Unrecognized messages** section in the details lists OSC addresses that none of the inputs attached to this receiver recognize. It lists up to 32 distinct addresses and shows "N messages, M distinct addresses." These messages are not forwarded.

If the other side is sending data but some of it does not appear, check this section to see whether the sender is sending messages that VMB does not recognize. If you need to forward those messages, use a VMC (raw) input.

### Transmitters

| Field | Default | Description |
|---|---|---|
| Alias | `<protocol> → 127.0.0.1:<port>`, for example `VMC → 127.0.0.1:39539` | Name shown in the list and dropdowns |
| Target address | `127.0.0.1` | IP address or hostname of the receiving side |
| Port | VMC 39539, VMB 39590 | UDP port of the receiving side, 1–65535 |
| Rate (Hz) | 60 | Frames per second, greater than 0 and at most 1000 |

- The status shows "Sending to address:port." If there is an error, the most recent error follows it.
- The details also show frames per second and the error count. If the target address cannot be resolved, the transmitter cannot start, and the reason is shown.
- The send rate of VMC and VMB outputs is determined by the transmitter. The output itself has no rate setting.

#### Entry conflicts

If two outputs attached to the same transmitter send the same message in the same tick, the transmitter's details show **Entry conflicts**, for example "“Output A” and “Output B” both sent `message`." This happens, for example, when two outputs both send the `Head` bone.

To resolve it, uncheck one side on that output's Routing page. When there is no conflict, the section shows "No conflicts."

### Users

The **Users** section in the details lists the inputs and outputs attached to this receiver or transmitter. Click one to jump to it. With no users, it shows "No input or output is using it."

### Deleting

- A receiver or transmitter that is in use cannot be deleted. The window says "In use and cannot be deleted" and lists the users. Have them switch to something else, or delete them first.
- Unused items are kept until you **Delete** them manually.
- When you change settings (alias, port, target address, rate), the inputs are checked. If the port is already used by another receiver in this program or by another program, you are asked to choose a different port. After a change, the users follow automatically.

## Typical uses

- **Two VMC streams in, one out**: two VMC pose inputs, each attached to its own receiver (39540 and 39541), and one VMC pose output attached to one transmitter. See [Routing]({{< relref "/docs/vmb/routing" >}}).
- **One port, several types**: one receiver can have VMC pose, VMC trackers, and VMC face inputs attached at once, each taking what it needs.
- **One target, several types**: the VMC pose output and the VMC (raw) output attached to the same transmitter, for pass-through with replacement. See [Routing]({{< relref "/docs/vmb/routing#example-pass-through-and-replace-a-few-bones" >}}).

## Related

- [Core concepts]({{< relref "/docs/vmb/concepts" >}})
- [Network and firewall]({{< relref "/docs/vmb/network" >}})
- [VMB protocol]({{< relref "/docs/vmb/protocol" >}})
