---
title: "Warudo plugin (VMB Face Tracking)"
linkTitle: "Warudo plugin"
description: "Receives face tracking data sent by VMB in Warudo and drives a character's expressions and gaze according to a Face Profile."
weight: 20
---

VMB Face Tracking is a Warudo plugin that provides an asset named **VMB Face Tracking**. It listens on a UDP port on the local machine, receives face tracking data sent by VMB, and writes the expressions to the character's Animator, blendshapes, and eye bones according to the Face Profile on that character. No VMC blueprint is needed.

The plugin file is `VmbFaceTracking.warudo`. Install it in the `Plugins` folder inside the Warudo data directory. The asset is available under the **VMB** category. It receives face tracking frames from VMB protocol v1, listens on UDP 39590 by default, and is the target of the [VMB face output]({{< relref "/docs/outputs/vmb-face" >}}) in VMB. A Face Profile can be embedded in the character or read from an external JSON file.

Subscribe to it on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3857134932), or download it from the [Releases page](https://github.com/SteelDrEgg/VrMocapBox/releases/latest). The current version is 0.1.0, Face Profile v1, built with Warudo SDK 0.12.0 (Unity 2021.3.45f2).


> [!NOTE]
> For the full step-by-step procedure, see the tutorial [Using VRChat face tracking in Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}}). This page describes each field of the asset.

## Installing, upgrading, and uninstalling

**Installing.** The recommended way is to subscribe on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3857134932). To install manually, first exit Warudo, place the `VmbFaceTracking.warudo` downloaded from Releases into the `Plugins` folder inside the Warudo data directory, then start Warudo.

> [!WARNING]
> Keep only one copy of the plugin. If you are subscribed on the Workshop, do not also copy the file manually. If you installed it manually, do not also subscribe. Both use the same ID and cannot coexist.

**Upgrading.** Save the scene and exit Warudo. Back up the scene and the old plugin outside the data directory, then replace `Plugins/VmbFaceTracking.warudo` with the new version.

**Uninstalling.** Exit Warudo and move `Plugins/VmbFaceTracking.warudo` out of the Plugins folder. It is recommended to keep the `VmbFaceTracking/*.json` files (external profiles) in the data directory.

**Reinstalling.** Put the plugin back, start Warudo, open the original scene, and verify the character, mirroring, eye bone mode, and Face Profile.

> [!WARNING]
> While the plugin is not installed, do not save over a scene that contains the VMB Face Tracking asset, or its asset configuration may be lost.

## Asset fields

To add it, add an asset in Warudo and select **VMB Face Tracking** under the **VMB** category.

<!-- TODO: screenshot: full panel of the VMB Face Tracking asset -->

| Field | Default | Description |
|---|---|---|
| Top status box | | Current receiving status. See [Status](#status). |
| **Enable Receiver** | Off | When on, starts listening on the port. Turning it off or deleting the asset releases the port. |
| **Port** | 39590 | The UDP port to listen on (1–65535). Must match the target port of the face output in VMB. |
| **Target Character** | Empty | The character to drive. |
| **Mirror Tracking** | Off | When on, swaps left and right expressions, jaw, tongue, and both eyes, and reverses horizontal gaze. Applies to both embedded and external profiles. **Monitor UE Values** still shows the raw inputs. The setting is saved with the asset. |
| **Eye Bone Tracking** | **Profile** | How the eye bones are driven. See [Eye bone tracking](#eye-bone-tracking). Can be changed at any time. The setting is saved with the asset and remains in effect after switching characters. |
| **Face Profile** | Empty | Selects an external profile (a JSON file in the `VmbFaceTracking` directory). Used only when the character has no embedded profile. |
| **Open Profile Folder** | | Button. Opens the `VmbFaceTracking` directory where external profiles are stored. The directory is created automatically if it does not exist. |
| **Reload Profile** | | Button. Reloads the profile. Click it after editing an external JSON. It reloads automatically when the character, Animator, or Face Profile selection changes. |
| **Mapping** | | Read-only. Shows the binding status of the profile. See [Mapping status](#mapping-status). |
| **Monitor UE Values** | Off | When on, shows the raw values received in **UE Values** below. |
| **UE Values** | | Read-only. Refreshes every 200 ms. The format is described in [Monitored values](#monitored-values). |

### Status

The status box at the top refreshes every 200 ms:

| Display | Meaning |
|---|---|
| `Receiver stopped` | **Enable Receiver** is off. |
| `Receiver started, waiting for data` | The port is listening, but no data has been received yet. |
| `Receiving face data` | Data is being received. |
| `Stream lost` | Data was received, but has been interrupted. If no valid frame arrives for 500 ms, the interrupted state is considered lost, the driven targets are reset, and processing resumes automatically when data returns. |
| `Incompatible VMB version` | The protocol version sent by the other side is not 1. |
| `Invalid port` | **Port** is not in the range 1–65535. |
| Other (such as `AddressAlreadyInUse`) | Failed to open the port, usually because another program is using it. |

### Mapping status

| Display | Meaning |
|---|---|
| `Select a profile` | The character has no embedded profile, and no external profile is selected. |
| `Waiting for character` | No character is selected yet, or the character has not finished loading. |
| `Ready: N targets` | Binding succeeded, with N targets in total. A trailing `(embedded)` means the embedded profile is in use. |
| Error message | The profile has an error or is missing targets. In this case the whole profile pauses driving. Receiving and monitoring still work. If binding fails, it is retried every second. |
| Trailing `Eye bones: default limits` | The eye bones use the default limits (30° horizontal, 25° vertical). This appears for older profiles that do not have eye bone limits. |
| Trailing `Eye bones unavailable` | The character lacks Humanoid eyes. Only the eye bones are skipped; other expressions continue normally. |

### Monitored values

When **Monitor UE Values** is on, the first line of **UE Values** is `#seq | N values | gaps M`: the sequence number of the latest frame, the number of values in this frame, and the number of sequence jumps (possible dropped frames). Below it, each UE key present in this frame and its value are listed, including zero and negative values, sorted by name.

## Eye bone tracking

**Eye Bone Tracking** has three settings:

| Setting | Effect |
|---|---|
| **Profile** | Follows the profile. Eye bones are driven only if the profile defines them. |
| **On** | Additionally drives the Humanoid eyes. Uses the eye bone limits from the profile if present; otherwise uses the default limits (30° horizontal, 25° vertical). |
| **Off** | Releases the receiver's control of the eye bones. |

In all three modes, Animator parameters and blendshapes are driven as usual.

## Embedded and external profiles

- If the character has an embedded profile (baked in by the Unity plugin), the embedded one is used first, and the external JSON selected in **Face Profile** is ignored.
- If the embedded data is corrupted, an error is reported directly and the external profile is not used as a fallback. In that case, re-export the model.
- The external JSON selected in **Face Profile** is read only when there is no embedded profile. Place JSON files in the `VmbFaceTracking` folder in the Warudo data directory. Open it with **Open Profile Folder**. When migrating a scene, copy the JSON files along with it.
- A single profile may not exceed 1 MiB.

External profiles can be generated with **Export Profile** in the Unity plugin. See [Unity plugin]({{< relref "/docs/integrations/unity" >}}).

## Connecting to VMB

1. Add a [VMB face output]({{< relref "/docs/outputs/vmb-face" >}}) (kind `vmb-face`) in VMB.
2. Set the target to Warudo's address and port. On the same computer, use `127.0.0.1:39590`. For a different machine, use the LAN IPv4 address of the computer running Warudo. The port must match **Port**.
3. In VMB, route the face input to this output. You do not need to check Head, because the plugin does not use head data.

When forwarding across machines, you may also need to allow the program through the Windows firewall. See [Network]({{< relref "/docs/vmb/network" >}}). For how to set up routing, see [Routing]({{< relref "/docs/vmb/routing" >}}).

## Driving rules

The plugin recalculates from the profile every frame. Missing keys do not keep their previous values and are treated as zero. In the VMB protocol, one complete face tracking frame is split into several datagrams. The plugin commits data only when it receives the end of a frame. Uncommitted data is discarded after 250 ms.

## Security note

> [!WARNING]
> The receiver listens on all IPv4 network interfaces, and the protocol has no authentication. Any device on the LAN can send data to this port. Use it only on trusted networks, and do not expose the port to the public internet.

Only one sender should target a port. Do not let multiple VMB outputs (or multiple sources) send to the same Warudo port at the same time, or their data will mix together.

## Troubleshooting

| Symptom | What to do |
|---|---|
| Status stays at `Receiver stopped` | Turn on **Enable Receiver**. |
| Status is `Receiver started, waiting for data` | Check that the output type in VMB is VMB face, that the route is checked, and that the address and port match **Port**. When crossing machines, check that the firewall allows it. Turn on **Monitor UE Values** to see whether data is arriving. |
| Status shows a port error (such as `AddressAlreadyInUse`) | Another program is using the port. Change the port or close the program using it. |
| `Incompatible VMB version` | The protocol versions of VMB and the plugin do not match. Update both to the same release. |
| Data arrives but expressions do not move | Check **Mapping**, which should be `Ready`. Check whether another blueprint in the model's FX controller drives the same blendshape. When using Pumkin to export, confirm that **Assign FX Controller to Avatar Animator** is checked. |
| **Mapping** shows `Select a profile` | The model has no embedded profile. Re-export it in Unity, or select an external JSON in **Face Profile**. |
| Left and right are reversed | Toggle **Mirror Tracking**. |
| Eyes blink but eyeballs do not turn | Change **Eye Bone Tracking** from **Profile** to **On**, and confirm that the model has Humanoid eyes. If the gaze range is too large or it turns twice, change it back to **Profile** or select **Off**. |
| Changes to the external JSON do not take effect | Click **Reload Profile**. The embedded profile takes priority, so if the character has one, the external JSON has no effect. |
| Expressions are not exactly the same as in VRChat | Warudo does not run VRChat's interactive calibration, and some weights may be calculated differently. This is a known limitation. |

## Related

- Tutorial: [Using VRChat face tracking in Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})
- [Unity plugin (VMB FT Exporter)]({{< relref "/docs/integrations/unity" >}})
- [VMB face output]({{< relref "/docs/outputs/vmb-face" >}})
