---
title: Command line and configuration file
linkTitle: Command line
description: "Running VMB configurations without a GUI using vrmocapbox-cli, and the full format of the configuration file (JSON) with sample configurations."
weight: 80
---

The installation package contains the graphical program `VrMocapBox.exe` and the command-line program `vrmocapbox-cli.exe`. The command-line program runs the same engine as the GUI and reads the same configuration files. It suits machines without a display, auto-start at boot, and managing configurations with scripts.

You can create a configuration file in the GUI with **File → Save**, write one by hand, or generate a sample with the `example` command and edit it.

## Command overview

```powershell
vrmocapbox-cli run <profile.json> [--route-all] [--duration <seconds>]
vrmocapbox-cli example <passthrough|merge|steamvr-to-vmc|vmc-to-vmt|vmb-bridge|all> [output file or folder]
vrmocapbox-cli vrsettings <status|no-hmd|null-hmd|restore>
vrmocapbox-cli driver <status|install|uninstall|roommatrix>
```

Running it without arguments shows the usage and exits with code 1. `-h`, `--help`, and `help` show the usage and exit with code 0. Errors exit with code 1.

### Global option `--lang`

```powershell
vrmocapbox-cli --lang en-US run my-profile.json
```

`--lang <code>` sets the output language. The options are `zh-CN` and `en-US`, and the flag can appear anywhere on the command line. If it is not given, Chinese systems use `zh-CN` and other systems use `en-US`.

### run

Reads the configuration and starts it. After that, it prints a status table every second. Press Ctrl+C to stop.

```powershell
vrmocapbox-cli run my-profile.json --route-all
```

| Argument | Description |
|---|---|
| `<profile.json>` | Path to the configuration file (required) |
| `--route-all` | Automatic routing. See below |
| `--duration <seconds>` | Exit automatically after this many seconds. Must be non-negative. If omitted or 0, it runs until stopped |

At startup, it prints one summary line (the number of inputs, outputs, receivers, and transmitters). Problems in the configuration, such as an unknown `kind` or a route between different types, are printed starting with `Warning:`, and the rest loads normally. If an endpoint faults while running, a line `[name] fault: message` is printed.

The status table has four sections, each with a header that lists the name, status, and rate:

| Section | Contents |
|---|---|
| Receivers | Alias, status, packets per second, "unrecognized messages N: addresses…", number of users |
| Sources (inputs) | Name, status, rate, messages, entry count, which receiver it goes through |
| Transmitters | Alias, status, frame rate, number of users, and entry conflicts |
| Outputs | Name, status, frame rate, entry count, messages, which transmitter it goes through |

The first line of the header also shows the total number of routes.

#### --route-all

Automatically routes each entry that each input already has to every output of the same type that does not yet have a route for that entry. New entries that appear later (for example, a newly started tracker, or an expression newly received from VMC) are routed automatically as well.

- It is needed when the configuration has no routes. Tracker serial numbers are not known in advance, so the sample configurations do not include routes.
- Routes already written in the configuration are not changed. To have one input **replace** some entries of another input, write the routes into the configuration instead of relying on `--route-all`.

### example

Writes a sample configuration:

```powershell
vrmocapbox-cli example merge             # writes merge.json to the current folder
vrmocapbox-cli example merge my.json     # to a given file
vrmocapbox-cli example merge configs     # to a folder (writes configs\merge.json if it exists)
vrmocapbox-cli example all samples       # writes all of them into the samples folder
```

### vrsettings

Modifies SteamVR's `steamvr.vrsettings`, so that a computer without a headset can run SteamVR.

| Subcommand | Action |
|---|---|
| `status` | Shows the file location, whether SteamVR is running, the backup, and the current values of `steamvr.requireHmd`, `steamvr.forcedDriver`, `steamvr.activateMultipleDrivers`, and `driver_null.enable` |
| `no-hmd` | Headless mode |
| `null-hmd` | Static virtual headset (null driver) |
| `restore` | Restores the keys VMB changed |

`status` is always available. The other subcommands refuse to run while SteamVR is running, and they back up the file automatically before changing it. For which keys are written, see [SteamVR settings for headless machines]({{< relref "/docs/vmb/network#steamvr-settings-for-headless-machines" >}}).

### driver

Manages the bundled VMB driver, which the SteamVR output requires.

| Subcommand | Action |
|---|---|
| `status` | Shows the installation state (installed, not installed, needs update or cleanup, and so on), the SteamVR runtime location, the location of `vrpathreg`, the bundled driver folder, the install folder, and the registered vmb drivers |
| `install` | Copies the driver to `%LOCALAPPDATA%\VrMocapBox\driver` and registers it with SteamVR |
| `uninstall` | Unregisters it from SteamVR and deletes it |
| `roommatrix` | Shows the room matrix read from OpenVR (requires SteamVR to be running) |

Restart SteamVR after installing or uninstalling.

## Configuration file format

The configuration file is JSON, with camelCase field names. Here is a complete example:

```json
{
  "receivers": [
    { "id": "vmc-rx-1", "protocol": "vmc", "alias": "VMC :39540", "port": 39540, "loopbackOnly": false }
  ],
  "transmitters": [
    { "id": "vmc-tx-1", "protocol": "vmc", "alias": "Warudo", "host": "127.0.0.1", "port": 39539, "rateHz": 60 }
  ],
  "sources": [
    { "id": "vmc-pose-in-1", "kind": "vmc-pose", "name": "Body", "settings": {}, "transceiver": "vmc-rx-1" },
    { "id": "steamvr-in-1", "kind": "steamvr", "name": "SteamVR", "settings": { "rateHz": 60, "excludeVirtual": true } }
  ],
  "outputs": [
    { "id": "vmc-pose-out-1", "kind": "vmc-pose", "name": "To Warudo", "settings": {}, "transceiver": "vmc-tx-1" }
  ],
  "routes": [
    { "outputId": "vmc-pose-out-1", "entry": "Hips", "sourceId": "vmc-pose-in-1" }
  ],
  "entryTimeoutSeconds": 1
}
```

The top level has six fields. Missing fields are treated as empty:

| Field | Description |
|---|---|
| `receivers` | List of [receivers]({{< relref "/docs/vmb/transceivers" >}}) |
| `transmitters` | List of transmitters |
| `sources` | List of inputs |
| `outputs` | List of outputs |
| `routes` | List of routes |
| `entryTimeoutSeconds` | Entry timeout in seconds. Default 1, range 0.05–3600. Values outside the range are clamped to it. A routed entry that has not been updated within this time is no longer sent |

### Receivers

| Field | Description |
|---|---|
| `id` | Unique id. See below |
| `protocol` | Protocol: `vmc` or `vmb` |
| `alias` | Alias, for display |
| `port` | UDP port to listen on. VMC defaults to 39540, VMB to 39590 |
| `loopbackOnly` | Listen on this computer only. Default `false` |

### Transmitters

| Field | Description |
|---|---|
| `id` | Unique id |
| `protocol` | `vmc` or `vmb` |
| `alias` | Alias |
| `host` | Target address. Default `127.0.0.1` |
| `port` | Target port. VMC defaults to 39539, VMB to 39590 |
| `rateHz` | Send rate in Hz. Default 60 |

### Inputs and outputs

Inputs (`sources`) and outputs (`outputs`) have the same fields:

| Field | Description |
|---|---|
| `id` | Unique id |
| `kind` | Kind. See the "Config kind" column in the overview tables on [Inputs]({{< relref "/docs/inputs" >}}) and [Outputs]({{< relref "/docs/outputs" >}}) |
| `name` | Display name |
| `settings` | Settings for this kind, listed in the table below. Write `{}` if there are none |
| `transceiver` | Only for VMC and VMB endpoints: the id of the receiver used by this input, or the id of the transmitter used by this output. The protocols must match. If omitted, nothing is selected: an input receives no data and an output sends no data |

Settings for each kind:

| kind | settings |
|---|---|
| All VMC and VMB inputs and outputs (`vmc`, `vmc-tracker`, `vmc-pose`, `vmb-tracker`, `vmb-pose`, `vmb-face`, and the `vmc-face` input) | `{}` |
| `vmc-face` output | `{ "naming": "unity" }`. `naming` is `unity` (`EyeBlinkLeft`) or `apple` (`eyeBlinkLeft`). Default `unity` |
| `steamvr` input | `{ "rateHz": 60, "excludeVirtual": true, "includeTrackingReferences": false, "retryIntervalSeconds": 3 }` |
| `vmt` (SteamVR output) | `{ "rateHz": 60, "space": "room", "deviceType": 1, "timeoutSeconds": 1, "trackers": [ { "index": 0, "type": 7, "serial": "LHR-1234", "sending": true } ] }` |
| `ifacialmocap` input | `{ "phoneAddress": "192.168.1.7", "port": 49983 }` |
| `ifacialmocap` output | `{ "address": "127.0.0.1", "port": 49983, "rateHz": 60 }` |
| `papertracker` input | `{ "port": 9100 }` |
| `vrcft` input | `{ "port": 9000, "face": true, "eyes": true }` |

For `vmt`, `space` is `room` (automatic room calibration) or `raw` (raw driver coordinates). `deviceType` is 1 (virtual tracker), 2 (left controller), 3 (right controller), 5 (Index left controller), 6 (Index right controller), or 7 (compatible tracker). Each item in `trackers` is one virtual tracker: `index` is its number, `type` is its type, `serial` is the bound device serial number, and when `sending` is `true`, it resumes sending automatically after startup. The command line only sends rows with `"sending": true`. For the meaning and valid values of each field, see the corresponding [Inputs]({{< relref "/docs/inputs" >}}) and [Outputs]({{< relref "/docs/outputs" >}}) pages.

### id rules

- Each id must be unique across all nodes in the configuration (receivers, transmitters, inputs, and outputs).
- The recommended naming is: inputs `<kind>-in-N`, outputs `<kind>-out-N`, receivers `<protocol>-rx-N`, and transmitters `<protocol>-tx-N`. For example: `vmc-pose-in-1`, `vmb-tracker-out-2`, `vmc-rx-1`, `vmb-tx-1`. Configurations generated by the GUI follow this rule. When you write one by hand, follow it too, so it matches the GUI.

### Routes

Each route says: the entry `entry` of output `outputId` comes from input `sourceId`.

```json
{ "outputId": "vmc-pose-out-1", "entry": "Hips", "sourceId": "vmc-pose-in-1" }
```

Entry names depend on the type:

| Type | Entry names |
|---|---|
| Pose | `Root`, plus the bone names from Unity `HumanBodyBones`, for example `Hips` and `LeftHand` |
| Face | Unified Expressions names (for example `JawOpen`), eye entries such as `EyeLeftX`, and `Head` |
| Trackers | Device serial number |
| VMC (raw) | The address, a vertical bar, and the first string argument joined together, for example `/VMC/Ext/Bone/Pos\|Hips`. If there is no string argument, only the address |

On load, routes are skipped with a warning if they point to a nonexistent input or output, connect different types, use an unknown entry name, or name an entry the output does not accept. An entry of an output has only one source.

## Sample configurations

Generated with `vrmocapbox-cli example`. The same files are in the `samples` folder of the repository.

| Name | Description |
|---|---|
| `passthrough` | VMC (raw) listens on 39540 and forwards unchanged to VMC at `127.0.0.1:39539`. Routes for `Root` and all 55 humanoid bones are preset. Other messages, such as expressions, require `--route-all` to be forwarded too |
| `merge` | The body VMC pose (39540) and the glove VMC pose (39541) are merged into one VMC pose output: fingers from the gloves, the rest from the body |
| `steamvr-to-vmc` | Computer A: SteamVR input → VMC tracker output, to the placeholder address `192.168.1.2:39540` at 90 Hz. Uses VMC, so there is no speed or display name |
| `vmc-to-vmt` | Computer B: VMC tracker input (39540) → SteamVR output |
| `vmb-bridge` | Computer A: SteamVR input → VMB tracker output, to the placeholder address `192.168.1.2:39590` at 90 Hz. Includes speed and display name |

The tracker samples have no routes. When running on the command line, add `--route-all`. When opening them in the GUI, select all entries on the input's Routing page. Before use, change the placeholder address `192.168.1.2` to the other computer's IP.

## Firewall

The command line has no one-click allow. To receive data from other computers, add an inbound rule manually for `vrmocapbox-cli.exe` or the corresponding UDP port. See [Windows Firewall]({{< relref "/docs/vmb/network#windows-firewall" >}}).

## Related

- [Interface]({{< relref "/docs/vmb/interface" >}})
- [Cross-machine forwarding and firewall]({{< relref "/docs/vmb/network" >}})
- [Routing]({{< relref "/docs/vmb/routing" >}})
