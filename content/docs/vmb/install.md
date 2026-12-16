---
title: Installation
linkTitle: Installation
description: "Downloading, first launch, configuration file locations, updating, and uninstalling VrMocapBox."
weight: 10
---

## System requirements

Windows 10 or later, 64-bit (x64).

## Download

Open [GitHub Releases](https://github.com/SteelDrEgg/VrMocapBox/releases/latest) and download `VrMocapBox-<version>-win-x64.zip`.

After extracting, you get a `VrMocapBox` folder containing:

| File | Description |
|---|---|
| `VrMocapBox.exe` | Graphical interface |
| `vrmocapbox-cli.exe` | Command line, for machines without a display or where you don't want the GUI. See [Command line and configuration file]({{< relref "/docs/vmb/cli" >}}) |
| `driver` | VMB driver. Needed only when using the SteamVR output. See [SteamVR output]({{< relref "/docs/outputs/steamvr" >}}) |
| `vmb_papertracker.json` | Parameter template for PaperTracker. See [PaperTracker input]({{< relref "/docs/inputs/papertracker" >}}) |

Keep the whole folder wherever you like. The same Releases page also has the Warudo and Unity plugins. See [Integrations]({{< relref "/docs/integrations" >}}).

> [!NOTE]
> Do not move the exe out of the folder and run it on its own.

## First launch

Double-click `VrMocapBox.exe`. On first launch, the configuration is empty:

1. Click **+** in the **Sources** panel below and add an input.
2. Click **+** in the **Outputs** panel and add an output of the same type.
3. Select the input and check the entries to send to the output on its **Routing** page.
4. Click **Start** on the right side of the title bar.

For a detailed description of the interface, see [Interface]({{< relref "/docs/vmb/interface" >}}). For the concept of routing, see [Routing]({{< relref "/docs/vmb/routing" >}}).

<!-- TODO: screenshot: the empty main window on first launch -->

## Automatic loading and saving

- On launch, the program automatically loads the last profile and starts it.
- Each change is saved automatically to `last.json` about 1.5 seconds later. You don't need to click Save.
- To keep several profiles, use **File → Save As…** to save a JSON file, and **File → Open…** to load one.

> [!NOTE]
> If you opened a named profile file and have unsaved changes, switching profiles shows "The current profile has unsaved changes (it is still autosaved to last.json). Continue?"

## File locations

| File | Description |
|---|---|
| `%APPDATA%\VrMocapBox\last.json` | Current profile, loaded and saved automatically |
| `%APPDATA%\VrMocapBox\settings.json` | Interface preferences: language, theme, and window splitter positions |
| `%LOCALAPPDATA%\VrMocapBox\driver` | The installed VMB driver |
| `locales\` folder next to `VrMocapBox.exe` | Optional. Place `<language>.json` here to change translations or add a language. See [Interface]({{< relref "/docs/vmb/interface" >}}) |

To open the data folder, type `%APPDATA%\VrMocapBox` in the Explorer address bar and press Enter.

## Updating

1. Close VMB. If you run the command-line version, stop it too.
2. Download the new zip, extract it, and overwrite the old `VrMocapBox` folder.
3. Your configuration is in `%APPDATA%\VrMocapBox` and is not affected.
4. If you use the SteamVR output, open **Tools → SteamVR Settings…**, click **Update** under **VMB driver**, and then restart SteamVR.

> [!WARNING]
> VMB is in an early stage, and configurations from older versions are not guaranteed to load in newer versions. Before updating, back up your configuration with **Save As…**.

## Uninstalling

1. If the VMB driver is installed, open **Tools → SteamVR Settings…**, click **Uninstall** under **VMB driver**, and then restart SteamVR. You can also run `vrmocapbox-cli driver uninstall` on the command line.
2. Close VMB and delete the `VrMocapBox` folder.
3. To remove all data, delete `%APPDATA%\VrMocapBox` and `%LOCALAPPDATA%\VrMocapBox`.
4. If you used the one-click firewall allow, delete **VrMocapBox (UDP-In)** from the inbound rules in Windows Firewall. See [Network and firewall]({{< relref "/docs/vmb/network" >}}).
5. If you changed SteamVR's headless settings, click **Restore backup** in **Tools → SteamVR Settings…** first.

> [!WARNING]
> Uninstall the driver before you delete the program folder. Otherwise, SteamVR keeps a driver registration that points to a location that no longer exists.
