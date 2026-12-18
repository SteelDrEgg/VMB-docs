---
title: VMB FT Exporter
linkTitle: FT Exporter
description: "Inspect Native or VRCFT tracking in Unity and generate a Face Profile."
weight: 20
---

**VMB FT Exporter** is an optional Unity component. It reads the tracking setup on an avatar and creates a Face Profile that tells the Warudo plugin which targets to drive. Skip the component for a standalone character.

## Enable face tracking on an avatar

1. [Install the Unity plugin]({{< relref "/docs/integrations/unity" >}}). In Unity 2022, open **Tools → VMB → Warudo Exporter** and select the avatar root with the VRC Avatar Descriptor.
2. Click **Add** next to **FT Profile**, or **Edit** if the component already exists. You can also use **Add Component → VMB → VMB FT Exporter** on the root.
3. Enable the component in the Inspector, choose **Mode** and click **Analyze**. Analysis requires VRChat Avatars SDK 3.10.7 or later.
4. Return to [Warudo Exporter]({{< relref "/docs/integrations/unity/warudo-exporter" >}}) and export the character. It embeds the profile automatically. Skip **Export Profile** and **Bake Profile**. See step 4 of the [export tutorial]({{< relref "/tutorials/unity-warudo-exporter" >}}) for screenshots.

Direct export builds a standalone character if the component is absent or disabled. If enabled but no valid targets exist, export stops. Face Profile v2 from exporter 0.2.0 requires Warudo plugin 0.2.0.

## Choose a mode

Choose **Mode** in Unity based on the tracking setup installed on the avatar. Warudo reads the exported profile automatically.

| Mode | When to use it |
|---|---|
| **Auto** | The default. Uses enabled Native tracking first and checks for VRCFT otherwise. Invalid enabled Native rules produce an error. |
| **Native** | Reads tracking rules from the VRC Avatar Descriptor to drive blendshapes and Animator parameters. |
| **VRCFT** | Reads supported inputs from Expression Parameters and lets the FX controller drive expressions. Select this to use VRCFT when both setups are installed. |

The input source in VMB is independent of this choice. For example, connect iFacialMocap to the [VMB face output]({{< relref "/docs/outputs/vmb-face" >}}) to drive a VRCFT avatar without running VRCFaceTracking.

## Read the analysis

**Analyze** does not export the character. With a supported NDMF installation, it builds a temporary copy and shows **NDMF preview**. Otherwise **Source** describes the original avatar. Some parameters appear only during the build. The exported character determines the final bindings.

- **Native** reports Animator floats, shapes, eye bone status and custom expressions. To include inactive meshes, select **Advanced → Include Inactive Meshes**.
- **VRCFT** reports direct inputs, binary inputs, switches and eye bone status. If Expression Parameters are missing or no supported VRCFT v2 inputs are found, check the tracking setup and build dependencies.
- Expand **Warnings** for missing or skipped items and **Details and eye tracking** for mesh and gaze details. Selecting VRCFT hides the Native mesh option.

## Export a separate JSON file

**Export Profile** runs analysis again and saves JSON. You can skip Analyze. No file is written without valid targets. A standalone export cannot verify bindings on the final character, so use a matching file.

Warudo uses the embedded profile first. The external JSON selected in **Face Profile** applies only if the character has no embedded profile. See [Face Tracking]({{< relref "/docs/integrations/warudo/face-tracking" >}}).

## Bake report

**Last Bake · All Avatars** shows the most recent bake across all avatars in the current Unity session. Check the time and prefab path. Embedded means the profile was written and verified. Skipped and Failed include a reason. Expand **Binding details** for more information.

## Automatic baking with Pumkin's Warudo Exporter

Pumkin auto-bake supports **Native** profiles only. For VRCFT, use the direct VMB Warudo Exporter workflow above. Pumkin is available on [Patreon](https://www.patreon.com/notPumkin/posts/warudo-exporter-131719177).

1. Enable VMB FT Exporter on the avatar root and confirm that Analyze shows Native.
2. If Animator parameters are needed, keep Pumkin's **Assign FX Controller to Avatar Animator** checked. If it is unchecked, click **Enable FX Assignment** on the component. Many models drive face tracking through an FX controller, and expressions will not move without this setting.
3. Export normally with Pumkin's **Export Warudo Mod**. Do not click **Bake Profile**.
4. When `[VMB] Exported` appears in the Console and the component's **Last Bake** shows `Embedded`, the profile has been embedded.

Automatic baking modifies only the exported copy and does not change the original model in the scene. If the model root has no VMB FT Exporter component, the automatic process is skipped. If there is a problem, Pumkin still exports the model but skips the profile. The reason is recorded in the Console and in **Last Bake**.

## Manual baking with the official Warudo SDK (experimental)

If you are not using Pumkin, you can export with the official Warudo SDK and then bake manually. The baking and packaging flow has been verified. A full Humanoid character, and loading multiple manually baked Mods at the same time, are still untested.

1. Use the official SDK to prepare `Character.prefab` in the Mod directory. Save it and exit Prefab edit mode. It is recommended to save the project first, because the first bake triggers script compilation.
2. Click **Bake Profile** on the VMB FT Exporter component (under **Advanced** when the VRChat SDK is present), then select a directory under Assets that directly contains `Character.prefab`.
   - If Native tracking is enabled and Mode is not set to VRCFT, the bake checks against the target prefab whether the parameters and blendshapes exist, matching by the relative mesh path of the source model. Review the skipped items in the Console, then confirm **Bake** in the dialog.
   - Otherwise (for example, an official SDK project without the VRChat SDK), select an existing Profile JSON (v1 / v2) file. This path only validates the format. Whether it matches the target is checked by Warudo. You can export the JSON first with **Export Profile** in the original VRChat project.
3. After `[VMB] Baked profile into` appears in the Console, package with the official SDK.
4. Keep the `VmbProfile_<Prefab GUID>.cs` file and its `.meta` file generated in the Mod directory. The target prefab stores the profile on the generated component. Baking again updates the same component. Removing the component from the source model does not revoke a copy that has already been written.

The official SDK can install this package on its own. The JSON path does not require Pumkin, NDMF, or the VRChat SDK.

## Backups: VmbProfiles/

When Pumkin bakes automatically, it leaves backups in the `VmbProfiles/` folder at the Unity project root:

- `<model object name>.json`: the profile as JSON, which can be used as an external profile in Warudo.
- `<model object name>.txt`: a report of the prefab path and bindings, recording missing or skipped targets.

Exporting again with the same name overwrites the existing files.

## Troubleshooting

| Symptom | What to do |
|---|---|
| No tracking detected | Check Mode, avatar dependencies and parameters after the build. |
| Analyze shows `No valid FT mappings.` | Native face tracking is enabled but there are no bindable targets. Expand **Warnings** to see the missing items. |
| The summary statistics are empty | Some models generate their mappings only at build time. Click **Analyze** (requires NDMF) to inspect the built copy. |
| Last Bake shows `Skipped` | Check the reason, such as a missing root component or no valid mappings. Fix it and export again. |
| Expressions do not move after export | When using Pumkin, confirm that **Assign FX Controller to Avatar Animator** is checked. Then check whether **Profile Status** in Warudo is `Ready`. |
| Some blendshapes on certain meshes are not exported | Those meshes are normally hidden. Check **Include Inactive Meshes** and export again. |
| Packaging reports CS2001 or scripts are skipped | The plugin is not installed in the project's `Packages/io.dregg.vmb.face`. Use the installer or the ZIP method instead. |
| Missing Script after uninstalling | The **VMB FT Exporter** component was not removed from the model before uninstalling. Reinstall the plugin, remove the component, then uninstall. |
| Expressions are not exactly the same as in VRChat | Warudo does not run VRChat's interactive calibration and does not reproduce collection switching triggered by the VRChat menu. VMB face frames do not include Voice and Viseme, so rules that reference these inputs are skipped as a whole. This is a known limitation. |

## Related

- Tutorial: [Using VRChat face tracking in Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}})
- [Warudo plugin (VMB Face Tracking)]({{< relref "/docs/integrations/warudo/face-tracking" >}})
- [VMB face output]({{< relref "/docs/outputs/vmb-face" >}})
