---
title: Cross-machine forwarding and firewall
linkTitle: Cross-machine and firewall
description: "Forwarding trackers between two computers, handling Windows Firewall, and running SteamVR on a computer without a headset."
weight: 70
---

This page covers three things: forwarding tracking data from one computer to another, letting Windows Firewall allow the data you receive, and running SteamVR on a computer that has no headset.

## Forwarding trackers between two computers

A common scenario: computer A has a headset and trackers, and computer B wants the same tracker data so it can create virtual trackers in its own SteamVR. Run VMB on both computers and transfer data between them using the [VMB protocol]({{< relref "/docs/vmb/protocol" >}}). The VMB protocol carries speed, device class, and display name, which VMC does not.

Before you start:

- Both computers are on the same LAN and can reach each other.
- Note computer B's LAN IP address (run `ipconfig` in a command prompt and look at the IPv4 address).
- Both computers run the same VMB version. If the versions differ and the protocol versions don't match, computer B's input shows an error and ignores the data.
- Both computers' network type is set to "Private" in Windows. See [Windows Firewall](#windows-firewall) below.

### Computer A: sending

1. Add a **SteamVR input** (Add window → Motion). See [SteamVR input]({{< relref "/docs/inputs/steamvr" >}}).
2. Add a **VMB tracker output** (Add window → Motion). On its Settings page, choose **New…** in the **Transmitter** dropdown, set **Target address** to computer B's IP, and set **Port** to `39590`.
3. Select the SteamVR input. On its **Routing** page, select all devices and check the column of the VMB tracker output.
4. Click **Start** on the title bar.

### Computer B: receiving

1. Add a **VMB tracker input**. In the **Receiver** dropdown on its Settings page, choose **New…**, set **Port** to `39590`, and do **not** check **Listen on this computer only**.
2. Add a **SteamVR output**. On the **Routing** page of the VMB tracker input, select all devices and check the column of the SteamVR output.
3. On the **Routing** page of the SteamVR output, click **Send** on each virtual tracker's row. See [SteamVR output]({{< relref "/docs/outputs/steamvr" >}}).
4. On first use, click **Install** for the VMB driver in **Tools → SteamVR Settings…**, then restart SteamVR.
5. If computer B has no headset, see [SteamVR settings for headless machines](#steamvr-settings-for-headless-machines) below.
6. Click **Start**. If the receiver's details show that the firewall is blocking it, click **Allow** as prompted.

<!-- TODO: screenshot: computer B's receiver window, port 39590, "Listen on this computer only" unchecked -->

Then assign body parts to these virtual trackers in SteamVR.

> [!TIP]
> To receive data from a VMC sender (for example, VMC-compatible software on another computer), replace the VMB tracker with a VMC tracker and use port 39540 for VMC. VMC does not carry speed, device class, or display name.

> [!NOTE]
> A newly created transmitter's target defaults to `127.0.0.1`, which sends data only to this computer. To send to another computer, change the target address to that computer's LAN IP.

## Listen on this computer only

The receiver's **Listen on this computer only** option: when checked, the receiver accepts data only from programs on this computer, and data from other computers is ignored.

- If all data comes from this computer (for example, a local VMC sender), checking it is safer, and you don't need to deal with the firewall.
- To receive data from another computer, you **must not** check it.

Set this in the [receiver window]({{< relref "/docs/vmb/transceivers" >}}). In the configuration file, it corresponds to `loopbackOnly`.

## Windows Firewall

A receiver without **Listen on this computer only** checked goes through Windows Firewall when it receives data from another computer. Data from programs on this computer is not affected.

### Checking

- For a receiver without **Listen on this computer only** checked, its details check its port in the background. When the port is blocked, a notice shows:
  - "Firewall blocks remote data"
  - "Current network: Private / Public"
  - "Allowed in firewall: yes / no / private networks only"
- **Tools → Windows Firewall…** lets you check at any time and shows the full status.
- Inputs with their own transport (for example, PaperTracker and VRCFT) also have UDP ports, and their status pages show the same notices.

### One-click allow

When the current network is a **private network**, the notice has an **Allow** button next to it:

1. Click **Allow**. You first see an explanation and a confirmation: "Allow VMB through Windows Firewall?"
2. After you confirm, Windows shows an administrator (UAC) prompt. Approve it.
3. VMB adds an inbound rule named **VrMocapBox (UDP-In)** that allows only this program (the full path of the current exe), UDP, all local ports, on **private networks only**.
4. If you previously clicked "Cancel" in a Windows prompt and that left a rule blocking this program, those rules no longer apply to private networks (they still block on public networks).

One-click allow does not open public networks and does not change other programs' rules.

> [!NOTE]
> One-click allow covers only private networks. To receive data on a public network, make the change manually. VMB does not offer one-click allow for public networks.

### Public network: manual steps

When the current network is **public**, **Allow** does not work. The notice adds a line saying "The current network is public: edit the firewall rules manually," and the button changes to **Open firewall settings**. Choose one of these two approaches:

- In Windows network settings, change this network to "Private," then click **Allow**. This is the recommended option, because public networks are stricter by default.
- In the advanced settings of Windows Defender Firewall, add an inbound rule yourself that allows VMB or its UDP port.

### Other cases

- The following can only be handled manually: Windows "Block all incoming connections," firewalls managed by Group Policy, and block rules that apply to all programs. The check result lists them and says they "must be checked by hand in \"Windows Defender Firewall with Advanced Security\"."
- A rule you already added manually for a port (for example, "Allow UDP 39540") also works.
- If you use third-party security software, allow VMB in that software.
- If the program is moved (the exe path changes), allow it again.
- If you run the program with the `dotnet` command, the program file cannot be identified, so one-click allow is unavailable. Run `VrMocapBox.exe` directly instead.
- When receiving data with the [command line]({{< relref "/docs/vmb/cli" >}}), there is no one-click allow. Add an inbound rule manually for `vrmocapbox-cli.exe` or the corresponding UDP port.

## SteamVR settings for headless machines

By default, SteamVR does not start without a headset. If computer B is only used to create virtual trackers and has no headset, you can let SteamVR run without one. Do this in **Tools → SteamVR Settings…**, or with `vrmocapbox-cli vrsettings` on the command line.

The operation modifies `config\steamvr.vrsettings` in the Steam directory. The Steam location is read from the registry key `HKCU\Software\Valve\Steam\SteamPath`.

> [!WARNING]
> Before making changes, you must **fully quit SteamVR** (including the vrserver, vrmonitor, and other processes). SteamVR overwrites this file while it is running, so VMB refuses to change it when SteamVR is running.

### Two methods

| Method | Button | Settings written |
|---|---|---|
| Headless mode | **Headless mode (No-HMD)** | `steamvr.requireHmd = false`, `steamvr.activateMultipleDrivers = true` |
| Static virtual headset | **Null virtual headset** | `steamvr.forcedDriver = "null"`, `steamvr.activateMultipleDrivers = true`, `driver_null.enable = true`. Missing values in `driver_null` are also filled in with defaults (serial, model, window and render size 1280×720, refresh rate 60, and so on). Existing values are not changed |

- **Headless mode**: tells SteamVR not to require a headset. Try this first.
- **Static virtual headset**: lets SteamVR use its built-in null driver, which pretends a stationary headset is connected. Try this if headless mode does not work.

> [!NOTE]
> These keys come from community sources, and the project has not yet fully verified them on real hardware. If one method has no effect, try the other, or restore the original settings first.

When you click a button, VMB first tells you which file it is going to change, and changes it only after you confirm.

### Restore

**Restore backup** puts back the original values of the keys VMB changed (keys that did not exist before are deleted). Other settings are left alone, so changes you or SteamVR made to other settings after the modification are kept.

- Before the first change, VMB backs up the whole file as `steamvr.vrsettings.vrmocapbox.bak` and records the original values of the changed keys in `steamvr.vrsettings.vrmocapbox.orig.json`. Restore uses the second file.
- After a successful restore, both files are deleted.
- If there is no backup to restore, the window shows "There is no backup to restore."

### Command line

```powershell
vrmocapbox-cli vrsettings status     # show current settings and backup
vrmocapbox-cli vrsettings no-hmd     # run without an HMD
vrmocapbox-cli vrsettings null-hmd   # static virtual HMD
vrmocapbox-cli vrsettings restore    # restore
```

`status` is always available. The other three refuse to run while SteamVR is running. See [Command line and configuration file]({{< relref "/docs/vmb/cli" >}}).

## Related

- [Receivers and transmitters]({{< relref "/docs/vmb/transceivers" >}})
- [VMB protocol]({{< relref "/docs/vmb/protocol" >}})
- [VMB tracker input]({{< relref "/docs/inputs/vmb-tracker" >}}), [VMB tracker output]({{< relref "/docs/outputs/vmb-tracker" >}})
