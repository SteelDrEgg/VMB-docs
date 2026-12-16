---
title: Routing
linkTitle: Routing
description: "How to select entries on the Routing page, how conflicts and timeouts are handled, and examples of merging and pass-through replacement."
weight: 40
---

Routing records, for each **entry**, which input that entry of an output comes from. It can only be set up between inputs and outputs of the same type. The Routing page of an input and the Routing page of an output are two views of the same routing table.

## Routing page

Select an input or output, then switch to the **Routing** page in the detail area.

### Input's Routing page

- The left side is the entry tree: poses grouped by body part, trackers by device, face data by region, and VMC (raw) by address. Each entry shows its current value on the right, refreshed at about 30 Hz.
- On the right, each output of the **same type** gets a column. Check a box to send that entry to that output.
- A group checkbox is **select all**: it selects only the entries that exist at that moment. Entries that appear later (for example, a tracker powered on afterwards) must be selected again. A half-filled checkbox means only part of the group is routed.
- A cell for an entry that an output does not accept is disabled, and the UI shows "“Output name” does not accept this." For example, the VMC face output does not accept `Head`.
- If an entry is already taken by another input, the UI shows "N entries are already taken by another source (e.g. "…")"
- If there is no output of the same type yet, this area says "There is no output of the same type yet." Add one first.

<!-- TODO: screenshot: input's Routing page with two output columns -->

### Output's Routing page

- Lists the routed entries and the **current source** of each entry.
- Use the dropdown to change the source. The dropdown only lists inputs of the same type that have this entry.
- Click ✕ at the end of a row to delete that route.

> [!NOTE]
> The SteamVR output's Routing page is a table of virtual trackers, unlike other outputs. See [SteamVR output]({{< relref "/docs/outputs/steamvr" >}}).

## Conflicts

An entry can have only one source on a given output. When you route a group of entries to an output and some of them are already taken by another input, the **Routing conflict** dialog appears:

- In the entry tree, taken entries are highlighted with "Current source: …" beside them.
- **Replace all**: the new input takes over all conflicting entries.
- **Skip all**: keeps the original sources and adds only the entries that do not conflict.
- You can also tick individual entries in the tree to replace, then click **Apply selection**.

<!-- TODO: screenshot: routing conflict dialog -->

Two outputs on the same transmitter sending the same message is a different kind of conflict. See [Receivers and transmitters]({{< relref "/docs/vmb/transceivers#entry-conflicts" >}}).

### Root and Hips warning

On a pose output, if `Root` and `Hips` come from different inputs, a warning appears at the top of the output's Routing page. Both should come from the same input, otherwise the body will jitter.

VMC bones are local rotations. Only when `Root` and `Hips` come from the same input can other bones be replaced with data from another source (such as fingers) without problems.

## Timeout

Each entry has its own timeout:

- The default is 1 second. An entry that has not been updated within this time is no longer sent. VMB does not hold the last frame.
- Timeouts are judged per entry. If one tracker is lost, other devices are not affected. If an input stops sending, the entries it provides time out and stop being sent.
- Each output skips expired entries on every tick, so data resumes automatically when the input comes back.

The timeout has no option in the interface. It is set in the configuration file as `entryTimeoutSeconds` (default `1`, range 0.05–3600 seconds). See [Command line and configuration file]({{< relref "/docs/vmb/cli" >}}).

## Example: merging body and gloves

Two programs each send a VMC stream: one carries full-body tracking, and the other comes from mocap gloves. Merge them into one stream sent to Warudo, using the glove data for the fingers and the body data for everything else.

1. Add a **VMC pose** input. On its **Settings** page, choose **New…** in the **Receiver** dropdown, and set the port to the body stream (for example, 39540).
2. Add another **VMC pose** input, create a new receiver, and set its port to the glove stream (for example, 39541).
3. Add a **VMC pose** output, create a new transmitter, and set its target to Warudo's address and port (default `127.0.0.1:39539`).
4. Select the body input and check all its bones on the **Routing** page. Then select the glove input and check only the fingers. When the conflict dialog appears, choose **Replace all** for the fingers.

Result: the fingers come from the gloves, and the other bones and `Root` come from the body. VMC bones are local rotations, so the fingers follow the body's hand. `Root` and `Hips` must come from the same input.

<!-- TODO: screenshot: merged output's Routing page, with the finger sources set to the gloves -->

## Example: pass-through and replace a few bones

Forward one VMC stream to Warudo unchanged, including expressions and all other messages, but replace the fingers with glove data.

1. Add a **VMC (raw)** input and create a receiver (39540). Add a **VMC pose** input and create another receiver for the gloves (39541).
2. Add a **VMC (raw)** output and create a transmitter (target Warudo). Then add a **VMC pose** output and choose the **same transmitter** in its dropdown.
3. Raw input → raw output: select all, then uncheck the fingers to be replaced. On the raw output, these appear as `/VMC/Ext/Bone/Pos|<bone name>` entries, for example `/VMC/Ext/Bone/Pos|LeftIndexProximal`.
4. Glove pose input → pose output: check only those fingers.

The transmitter combines the messages from the two outputs into one batch. If both outputs select the same bone, the transmitter window shows an entry conflict.

<!-- TODO: screenshot: raw output's Routing page (fingers unchecked) and the two users in the transmitter window -->

> [!TIP]
> After you select all VMC (raw) entries, new messages (such as expressions) that appear later are not routed automatically. To keep following new entries, use the command-line option `--route-all`. See [Command line and configuration file]({{< relref "/docs/vmb/cli" >}}).

## Related

- [Data types]({{< relref "/docs/vmb/data-types" >}})
- [Receivers and transmitters]({{< relref "/docs/vmb/transceivers" >}})
- [Interface]({{< relref "/docs/vmb/interface" >}})
