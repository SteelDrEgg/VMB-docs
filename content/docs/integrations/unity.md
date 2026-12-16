---
title: "Unity plugin (VMB FT Exporter)"
linkTitle: "Unity plugin"
description: "Extracts a model's VRChat native face tracking settings in Unity, generates a Face Profile, and embeds it in a Warudo model."
weight: 10
---

VMB FT Exporter is an editor plugin installed in a Unity project. A VRChat model's native face tracking settings are stored in its VRC Avatar Descriptor. Warudo cannot read them, so they are lost when the model is exported as `.warudo`. This plugin organizes those settings into a Face Profile before export and embeds it in the exported model. The [Warudo plugin]({{< relref "/docs/integrations/warudo" >}}) then reads it to drive expressions.

The package ID is `io.dregg.vmb.face`. Install it in the Unity project that builds the model (`Packages/io.dregg.vmb.face`). In Unity it appears as the **VMB FT Exporter** component and the **Tools → VMB** menu. It reads the native face tracking settings in the VRC Avatar Descriptor on the model root and does not support legacy VRCFT parameters. The plugin does not communicate with VMB itself. The exported model is used in Warudo together with the [VMB face output]({{< relref "/docs/outputs/vmb-face" >}}).

Download the `.unitypackage` (installer) or the UPM ZIP from the [Releases page](https://github.com/SteelDrEgg/VrMocapBox/releases/latest). The current version is 0.1.0, Face Profile v1. It has been tested with Unity 2022.3.22f1, VRChat Avatars SDK 3.10.7, NDMF 1.15.3, and Pumkin's Warudo Exporter 1.6.2. The official Warudo SDK path has been tested with Warudo SDK 0.12.0 and Unity 2021.3.45f2.


> [!NOTE]
> If you already have a `.warudo` model with a Profile, you do not need this plugin. For the full procedure, see the tutorial [Using VRChat face tracking in Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}}).

## What a Face Profile is

A Face Profile is a mapping table. It records which face tracking values (mouth open, blink, eye direction, and so on) should drive which blendshapes or Animator parameters, and how to calculate them. The current format is Profile v1, with a maximum of 2048 rules and 1 MiB per profile.

A profile can be stored in two ways:

- **Embedded in the model.** After baking, the profile is stored in the exported model, and Warudo reads it when the model loads. This is the main usage.
- **External JSON.** Save it as a `.json` file with **Export Profile**, then select it manually in Warudo.

## Installation

Use only one of the two installation methods.

### Using the .unitypackage installer (recommended)

1. Double-click the downloaded `.unitypackage`, or import it with **Assets → Import Package → Custom Package...**, then click **Import**.
2. Wait for Unity to finish compiling. When the installation prompt appears, choose **Install**. If no prompt appears, open **Tools → VMB → Install FT Exporter**.
3. The installer extracts the ZIP of the same version into `Packages/io.dregg.vmb.face`.

<!-- TODO: screenshot: Tools → VMB menu -->

### Manual installation from the ZIP

Extract the UPM ZIP into `Packages/io.dregg.vmb.face/` in the Unity project. Make sure `package.json` is located directly in that directory.

> [!WARNING]
> Pumkin's Warudo Exporter 1.6.2 reads scripts under `Packages/io.dregg.vmb.face` directly when it packages. Pointing **Add package from disk** at an external directory causes a CS2001 error, and installing under `Assets` may cause the scripts to be skipped during packaging. To use it with Pumkin, keep the plugin installed in the project's `Packages` directory. If you only want to analyze or export JSON, **Add package from disk** is fine.

### Upgrading

Import the new `.unitypackage`, allow the installer scripts to update, and choose **Upgrade**. You do not need to remove the component from the model. An installed package of the same or a newer version is left unchanged.

If the old test project contains `Assets/VmbFaceInstaller`, Unity may update the scripts in the old location by GUID. To move to the new directory, first remove the old installer folder in Unity, wait for compilation to finish, then import the new version. This does not affect the plugin already installed in `Packages/io.dregg.vmb.face`.

### Uninstalling

1. First remove all **VMB FT Exporter** components from scenes and prefabs, then save, to avoid Missing Script errors.
2. Choose **Tools → VMB → Uninstall FT Exporter**, confirm, and wait for Unity to finish compiling.
3. You can delete `Assets/VMB/FTInstaller`. If this menu item is missing, re-import the installer instead.

Upgrading and uninstalling move the original package in full to the `VmbFaceBackups/` folder at the project root. The exact path is shown in the Console. The installer does not modify scenes, prefabs, or external profiles. Once you no longer need the old package, you can delete the backup yourself.

## VMB FT Exporter component

Select the model root (the object with the VRC Avatar Descriptor) in the Hierarchy. Click **Add Component** at the bottom of the Inspector, search for `vmb`, and add **VMB FT Exporter**. You can also use **Add Component → VMB → VMB FT Exporter**. The component only stores data and does not affect runtime.

Among the controls below, **Analyze**, **Export Profile**, **Advanced**, and **Include Inactive Meshes** require VRChat Avatars SDK 3.10.7 or later in the project. Without the VRChat SDK, the component shows only **Last Bake** and **Bake Profile**.

<!-- TODO: screenshot: full Inspector of the VMB FT Exporter component -->

| Control | Description |
|---|---|
| **Analyze** | Analyzes the model's face tracking settings. When NDMF 1.15.3 or later is installed, it runs a build on a temporary copy and reads the post-build result. If no usable NDMF is available, it only refreshes the source configuration. Analysis does not export the model and does not affect Bake. Unavailable during compilation or play mode. |
| Summary box | The info box below **Analyze**. The first line `Source` means the statistics are for the source model, and `NDMF preview` means they are for the built copy. Below it are the Animator target count (`Animator targets`), direct blendshape count (`Direct blendshapes`), custom expression count (`Custom expressions`), and eye bone state (`Eye bones`: `On`, `Optional in Warudo`, or `Off`). The corresponding reason is shown when no usable mapping is available. |
| **Warnings** | A foldout that appears when there are warnings. It lists missing inputs or targets. |
| **Details and eye tracking** | A foldout that lists details such as skipped inactive meshes and eye tracking state. |
| **Enable FX Assignment** | Appears only when Pumkin's Warudo Exporter is installed and its **Assign FX Controller to Avatar Animator** option is unchecked, with the hint `Pumkin FX assignment is off.` Clicking it checks that option automatically and turns off expression renaming. |
| **Export Profile** | Re-analyzes and saves the profile as a JSON file. The default file name comes from the model name. You do not need to click **Analyze** first. No file is written if there are no valid targets. |
| **Last Bake · All Avatars** | The report of the most recent bake in this Unity session, shared by all models. Check the time and prefab path. Three states are possible: `Embedded` (embedded and verified by reading back), `Skipped` (skipped, with a reason), and `Failed` (failed, with a reason). The **Binding details** foldout shows the detailed bindings. |
| **Advanced** | A foldout containing the three items below. It appears only when the VRChat SDK is present. Without the SDK, **Bake Profile** is shown directly. |
| **Include Inactive Meshes** | By default, export skips inactive meshes. Check this if some meshes of the model are normally hidden and only enabled at runtime. The analysis results refresh after you change it. |
| *Pumkin bakes automatically.* | A hint shown when Pumkin is installed: when exporting with Pumkin, baking happens automatically and you do not need to click **Bake Profile** manually. |
| **Bake Profile** | Manual baking, used only for the official Warudo SDK path. See [below](#manual-baking-with-the-official-warudo-sdk-experimental). |

### Recognition results and errors

**Analyze** and Pumkin's automatic export read native face tracking first.

| Message | Meaning |
|---|---|
| `No valid FT mappings.` | Native face tracking is enabled, but no valid targets were found. |
| `Legacy VRCFT detected. Unsupported.` | Native face tracking is not enabled, and at least two different `FT/v2/` parameters were found in Expression Parameters, FX, or the root Animator. These are legacy VRCFT parameters, which are not supported. |
| `No face tracking detected.` | Native face tracking is not enabled, and no VRCFT parameters were found. |

> [!NOTE]
> Legacy VRCFT detection looks only at parameter names, so parameters with custom names may not be recognized.

### Legacy VRCFT parameters are not supported

This plugin handles only VRChat native face tracking. It does not support models that use legacy VRCFT parameters (`FT/v2/...`). Check whether the model author provides a native face tracking version. VRCFT itself can still be used as a face tracking input for VMB. See [VRCFT input]({{< relref "/docs/inputs/vrcft" >}}).

## Automatic baking with Pumkin's Warudo Exporter

Pumkin's Warudo Exporter can export `.warudo` directly from the Unity 2022 project where the VRChat model lives, and it is the recommended option. For how to get it, see the author's [Patreon page](https://www.patreon.com/notPumkin/posts/warudo-exporter-131719177).

1. Enable native face tracking on the model's VRC Avatar Descriptor, and attach VMB FT Exporter to the model root.
2. If Animator parameters are needed, keep Pumkin's **Assign FX Controller to Avatar Animator** checked. If it is unchecked, click **Enable FX Assignment** on the component. Many models drive face tracking through an FX controller, and expressions will not move without this setting.
3. Export normally with Pumkin's **Export Warudo Mod**. Do not click **Bake Profile**.
4. When `[VMB] Exported` appears in the Console and the component's **Last Bake** shows `Embedded`, the profile has been embedded.

Automatic baking modifies only the exported copy and does not change the original model in the scene. If the model root has no VMB FT Exporter component, the automatic process is skipped. If there is a problem, Pumkin still exports the model but skips the profile. The reason is recorded in the Console and in **Last Bake**.

## Manual baking with the official Warudo SDK (experimental)

If you are not using Pumkin, you can export with the official Warudo SDK and then bake manually. The baking and packaging flow has been verified. A full Humanoid character, and loading multiple manually baked Mods at the same time, are still untested.

1. Use the official SDK to prepare `Character.prefab` in the Mod directory. Save it and exit Prefab edit mode. It is recommended to save the project first, because the first bake triggers script compilation.
2. Click **Bake Profile** on the VMB FT Exporter component (under **Advanced** when the VRChat SDK is present), then select a directory under Assets that directly contains `Character.prefab`.
   - If the project has a native Descriptor, the bake checks against the target prefab whether the parameters and blendshapes exist, matching by the relative mesh path of the source model. Review the skipped items in the Console, then confirm **Bake** in the dialog.
   - If the project has no usable Descriptor (for example, an official SDK project without the VRChat SDK), select an existing Profile v1 JSON file. This path only validates the format. Whether it matches the target is checked by Warudo. You can export the JSON first with **Export Profile** in the original VRChat project.
3. After `[VMB] Baked profile into` appears in the Console, package with the official SDK.
4. Keep the `VmbProfile_<Prefab GUID>.cs` file and its `.meta` file generated in the Mod directory. The profile is stored in them. Baking again updates the same component. Removing the component from the source model does not revoke a copy that has already been written.

The official SDK can install this package on its own. The JSON path does not require Pumkin, NDMF, or the VRChat SDK.

## Backups: VmbProfiles/

When Pumkin bakes automatically, it leaves backups in the `VmbProfiles/` folder at the Unity project root:

- `<model object name>.json`: the profile as JSON, which can be used as an external profile in Warudo.
- `<model object name>.txt`: a report of the prefab path and bindings, recording missing or skipped targets.

Exporting again with the same name overwrites the existing files.

## Troubleshooting

| Symptom | What to do |
|---|---|
| Analyze shows `Legacy VRCFT detected. Unsupported.` | The model uses legacy VRCFT parameters, which are not supported. Check whether a native face tracking version is available. |
| Analyze shows `No face tracking detected.` | Confirm that native face tracking is enabled on the VRC Avatar Descriptor. |
| Analyze shows `No valid FT mappings.` | Native face tracking is enabled but there are no bindable targets. Expand **Warnings** to see the missing items. |
| The summary statistics are empty | Some models generate their mappings only at build time. Click **Analyze** (requires NDMF) to inspect the built copy. |
| Last Bake shows `Skipped` | Check the reason, such as a missing root component or no valid mappings. Fix it and export again. |
| Expressions do not move after export | When using Pumkin, confirm that **Assign FX Controller to Avatar Animator** is checked. Then check whether **Mapping** in Warudo is `Ready`. |
| Some blendshapes on certain meshes are not exported | Those meshes are normally hidden. Check **Include Inactive Meshes** and export again. |
| Packaging reports CS2001 or scripts are skipped | The plugin is not installed in the project's `Packages/io.dregg.vmb.face`. Use the installer or the ZIP method instead. |
| Missing Script after uninstalling | The **VMB FT Exporter** component was not removed from the model before uninstalling. Reinstall the plugin, remove the component, then uninstall. |
| Expressions are not exactly the same as in VRChat | Warudo does not run VRChat's interactive calibration and does not reproduce collection switching triggered by the VRChat menu. VMB face frames do not include Voice and Viseme, so rules that reference these inputs are skipped as a whole. This is a known limitation. |

## Related

- Tutorial: [Using VRChat face tracking in Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})
- [Warudo plugin (VMB Face Tracking)]({{< relref "/docs/integrations/warudo" >}})
- [VMB face output]({{< relref "/docs/outputs/vmb-face" >}})
