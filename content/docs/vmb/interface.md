---
title: Interface
linkTitle: Interface
description: "Each part of the VMB main window: the title bar and menus, the input and output panels, the detail pages, the add window, and language and theme."
weight: 60
---

The VMB main window has three parts. The title bar is at the top. Below it are two panels side by side: **Sources** on the left and **Outputs** on the right. The details of the selected endpoint appear above the panels.

<!-- TODO: screenshot: full main window, labeling the title bar, both panels, and the detail area -->

## Title bar

From left to right, the title bar contains:

- Menus: **File**, **Tools**, **Options**.
- The name of the current profile. When there are unsaved changes, an `*` follows the name.
- The most recent status message. If the message is long, hover over it to see the full text.
- **Start** / **Stop** button. Click **Start** to run all inputs and outputs. While running, the button changes to **Stop**.

Drag any empty area of the title bar to move the window, and double-click it to maximize. The standard minimize, maximize, and close buttons remain in the top-right corner.

> [!NOTE]
> When the program starts, it automatically loads the last profile and starts it. Each change is saved automatically to `%APPDATA%\VrMocapBox\last.json` about 1.5 seconds later, so you don't lose anything if you don't click Save. **File → Save** saves the profile to a file you manage yourself.

### File menu

| Item | Shortcut | Action |
|---|---|---|
| **New** | Ctrl+N | Clears everything and starts a new profile |
| **Open…** | Ctrl+O | Opens a profile file (JSON) |
| **Save** | Ctrl+S | Saves the current profile |
| **Save As…** | Ctrl+Shift+S | Saves under a different file name |
| **Exit** | | Exits the program |

If the current profile has unsaved changes, **New** and **Open** first show a prompt: **Unsaved changes**.

### Tools menu

- **SteamVR Settings…**: manages the VMB driver and lets SteamVR run without a headset. In this window you can **Install**, **Update**, or **Uninstall** the VMB driver, and use **Headless mode (No-HMD)**, **Null virtual headset**, or **Restore backup**. For what these actually change, see [SteamVR settings for headless machines]({{< relref "/docs/vmb/network#steamvr-settings-for-headless-machines" >}}).
- **Windows Firewall…**: check at any time whether VMB can receive data from other computers through Windows Firewall, and allow it with one click if needed. Shown on Windows only. See [Windows Firewall]({{< relref "/docs/vmb/network#windows-firewall" >}}).

### Options menu

- **Receivers…**, **Transmitters…**: open the Receivers and Transmitters windows. See [Receivers and transmitters]({{< relref "/docs/vmb/transceivers" >}}).
- **Language**: switch the interface language. See [Language](#language) below.
- **Theme**: **System**, **Light**, or **Dark**. See [Theme](#theme) below.
- **About**: shows the program name and version number.

## Input and output panels

The left panel is **Sources** and the right panel is **Outputs**. Each panel is a column of cards, and each card is one input or output.

Each card shows:

- A status light. Running, starting, error, and stopped are shown in different colors.
- The name.
- A type badge, for example VMC pose or SteamVR input.
- A summary on the second line. Inputs show the listen address (if any), the number of outputs the input is routed to ("N outputs"), and the number of entries ("N entries"). Outputs show the send target, the send rate (Hz), and the number of entries.

<!-- TODO: screenshot: cards in the input and output panels, labeling the status light, name, badge, and second-line summary -->

Actions:

- Click a card to select it; its details appear above. Both panels share one selection, so selecting in one panel clears the selection in the other.
- Double-click a card to select it and open its **Settings** page directly.
- The **+** button at the bottom of a panel adds an input or output (see [Add window](#add-window) below).
- The trash button at the bottom of a panel deletes the selected endpoint. You are asked to confirm first, and told how many routes it has; those routes are deleted along with it. The trash button is disabled when no card is selected.

## Detail page

When an input or output is selected, its details appear above. Most endpoints have three pages: **Status**, **Settings**, and **Routing**. Some endpoints (for example, the SteamVR output) have their own dedicated page, described on that output's page.

When no card is selected, the detail area shows "Select a source or an output below."

### Status page

Shows the running state and diagnostic information. Common items:

| Item | Meaning |
|---|---|
| **State** | Running / Starting / Error / Stopped |
| **Message** | Additional information, such as the cause of an error |
| **Data type** | The type of this endpoint |
| **Entries** | How many entries are currently present |
| **Receive rate** / **Read rate** | Packets per second received by an input, or frames read per second |
| **Send frame rate** | Frames per second sent by an output |
| **Listen address**, **Target**, **Send rate** | Endpoints with their own transport show the address they listen on or send to |
| **Receiver** / **Transmitter** | Endpoints that use VMC or VMB show which receiver or transmitter they are attached to |
| **Fault** | Exceptions that occurred while the endpoint was running |

When needed, the status page also shows notice boxes, for example "Firewall blocks remote data", "SteamVR was not found.", or "SteamVR is not running.", with a button that takes you directly to the relevant window.

### Settings page

The name is at the top, and the other settings are grouped into sections. The meaning of each field is described on the individual input and output pages.

- **Apply**: changes take effect only after you click **Apply**. The program rebuilds the endpoint with the same id; routes and the selected receiver or transmitter are kept.
- **Revert**: discards unapplied changes.
- Unapplied changes are discarded when you switch to another endpoint or change the language.

Endpoints that use VMC or VMB have a dropdown in their basic settings. For inputs it is called **Receiver**, and for outputs **Transmitter**. The list contains the existing receivers or transmitters of the same protocol, plus **New…** and **Manage…**. The selection takes effect immediately; you don't need to click **Apply**. An input with no receiver selected receives no data, and an output with no transmitter selected sends no data. See [Receivers and transmitters]({{< relref "/docs/vmb/transceivers" >}}).

<!-- TODO: screenshot: Settings page, labeling the name, Apply button, and Receiver dropdown -->

### Routing page

The Routing page is where you set up routes, and it works differently for inputs and outputs. For the full routing rules, see [Routing]({{< relref "/docs/vmb/routing" >}}).

**Input's Routing page**:

- The left side is the entry tree: poses grouped by body part, trackers by device, face data by region, and VMC (raw) by address. Each entry shows its current value, refreshed at about 30 Hz. "(no data)" is shown when there is no data.
- On the right, each output of the **same type** as this input gets a column. Check a box to send that entry to that output. A cell for an entry the output doesn't accept is disabled; hovering over it shows "“…” does not accept this".
- A group checkbox selects all entries. It only selects the entries that exist at that moment; entries that appear later (for example, a tracker powered on afterwards) must be selected again. A half-filled checkbox means only some entries in the group are routed.
- If there is no output of the same type yet, the list says so.
- If an entry is already taken by another input, a **Routing conflict** dialog appears. Taken entries are highlighted in the tree. You can click **Replace all** or **Skip all**, or tick individual entries and click **Apply selection**.

**Output's Routing page**:

- Lists the routed entries and the input each entry currently comes from.
- Use the dropdown to change the source. It only lists inputs of the same type that have this entry.
- Click **Remove route** to delete a route.
- For pose outputs, if `Root` and `Hips` come from different inputs, a warning appears at the top of the page.

## Add window

Click **+** at the bottom of a panel to open the add window. On the left are three categories. On the right are the types in the selected category, one card per type, each showing its name, a type badge, and a one-line description.

| Category | Types included |
|---|---|
| **Face** | Face-type inputs and outputs |
| **Motion** | Pose and tracker types |
| **Other** | The remaining types, currently VMC (raw) |

If a category has nothing to add, the window shows "Nothing to add in this category yet."

<!-- TODO: screenshot: add window, with the three categories and type cards -->

Click a card. The window closes, the program creates an endpoint with that type's default name and settings, selects it, and jumps straight to its **Settings** page. If the name is already in use, a 2, 3, … suffix is added. An input whose port conflicts with another one automatically picks a free port. VMC and VMB endpoints are attached to the first receiver or transmitter of the same protocol; if none exists, one is created.

## Language

**Options → Language**: the list has one entry per language, shown in that language's own name. Select one and the interface switches immediately; the choice is remembered.

VMB includes Simplified Chinese (`zh-CN`) and English (`en-US`). On first launch, Chinese systems use Chinese and other systems use English.

### Custom translations

To change a translation or add a new language, create a `locales` folder next to `VrMocapBox.exe` and place a `<language-code>.json` file in it, for example `ja-JP.json`. The file uses the same format as the built-in language files: a JSON object with one key per interface string, plus a `_language` key whose value is the name shown for that language in the Language menu.

- Keys missing from the file fall back to the en-US and then zh-CN text, so you can write only the lines you want to change.
- If the file name matches a built-in language (for example `zh-CN.json`), it overrides that built-in translation.
- To choose a language from the command line, use the global `--lang` option; see [Command line and configuration file]({{< relref "/docs/vmb/cli" >}}).

## Theme

**Options → Theme**:

| Option | Effect |
|---|---|
| **System** | Follows the Windows light or dark setting (default) |
| **Light** | Always light |
| **Dark** | Always dark |

The choice is remembered and used on the next launch.

## File locations

| File | Description |
|---|---|
| `%APPDATA%\VrMocapBox\last.json` | Current profile, saved automatically |
| `%APPDATA%\VrMocapBox\settings.json` | Interface preferences: language, theme, splitter positions |
| `%LOCALAPPDATA%\VrMocapBox\driver` | The installed VMB driver |

## Related

- [Routing]({{< relref "/docs/vmb/routing" >}})
- [Receivers and transmitters]({{< relref "/docs/vmb/transceivers" >}})
- [Cross-machine forwarding and firewall]({{< relref "/docs/vmb/network" >}})
