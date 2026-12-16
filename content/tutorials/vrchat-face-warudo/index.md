---
title: "Use VRChat Face Tracking in Warudo"
linkTitle: "VRChat Face Tracking in Warudo"
description: "Bring a VRChat avatar's native face tracking setup into Warudo and drive its expressions with VMB."
weight: 20
categories: [Tutorial]
---

Many VRChat avatars already have native face tracking set up: which tracking value drives which blendshape is defined in the avatar itself. This tutorial carries that setup over into Warudo as-is. VMB then sends the face tracking data to Warudo, so the avatar's expressions in Warudo match what you see in VRChat.

The process has three parts:

1. Install the VMB FT Exporter on the avatar in Unity and export a `.warudo` model with a Profile.
2. Add the VMB Face Tracking asset in Warudo and bind it to the character.
3. Add a VMB face output in VMB to send the face tracking data to Warudo.

## Prerequisites

- A Unity project for an avatar that has VRChat native face tracking enabled on its VRC Avatar Descriptor. Avatars that use legacy VRCFT parameters are not supported.
- A tool that can export the avatar to `.warudo`: Pumkin's Warudo Exporter (recommended, see [Step 4](#4-bake-the-profile)), or the official Warudo SDK (experimental).
- Warudo and VMB installed, with a face tracking input already set up in VMB (this tutorial uses iFacialMocap as an example).

Tested versions: Unity 2022.3.22f1, VRChat Avatars SDK 3.10.7, NDMF 1.15.3, and Pumkin's Warudo Exporter 1.6.2. The official SDK path was tested with Warudo SDK 0.12.0 and Unity 2021.3.45f2.

> [!TIP]
> Already have a `.warudo` model with a Profile? For example, if someone else exported it for you, you can skip the entire Unity part and start from [Step 5](#5-add-vmb-face-tracking-in-warudo).

## Download the plugins

| Plugin | Where to get it |
|---|---|
| Unity plugin | [Releases page](https://github.com/SteelDrEgg/VrMocapBox/releases/latest), download the `.unitypackage` file |
| Warudo plugin | Subscribing on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3857134932) is recommended. You can also download it from the same [Releases page](https://github.com/SteelDrEgg/VrMocapBox/releases/latest) |

Install only one copy of the Warudo plugin. If you subscribed through the Workshop, do not also copy files manually. For a manual install, first quit Warudo, then place `VmbFaceTracking.warudo` in the `Plugins` folder inside the Warudo data directory.

## 1. Import the VMB package into Unity

Open the avatar's Unity project, choose **Assets → Import Package → Custom Package...**, and select the downloaded `.unitypackage`.

![Import custom package](unity-import-custom-package.png)

In the window that appears, leave everything checked and click **Import**.

![Import window](import-unity-package.png)

## 2. Install the FT Exporter

The imported package is only an installer. After Unity finishes compiling, open **Tools → VMB → Install FT Exporter** to complete the installation. If an install prompt appears as soon as compilation finishes, clicking **Install** works just as well.

![Install FT Exporter](unity-vmb-tools-install.png)

## 3. Add the VMB FT Exporter to the avatar

In the Hierarchy, select the avatar's root object (the one with the VRC Avatar Descriptor attached). At the bottom of the Inspector, click **Add Component**, search for `vmb`, and add **VMB FT Exporter**.

![Add VMB FT Exporter component](unity-component-vmb.png)

### What this component does

The native face tracking setup of a VRChat avatar is stored in the VRC Avatar Descriptor, and VRChat executes it in-game. Warudo cannot read these settings, so this information is lost when the avatar is exported to `.warudo`.

The VMB FT Exporter saves these settings before export. It does two things:

1. **Extract**: analyzes the avatar's face tracking setup and organizes it into a Profile.
2. **Bake**: embeds the Profile into the exported `.warudo` model.

A Profile is a mapping table. It records which blendshapes or Animator parameters each face tracking value (such as mouth open, blink, or gaze) drives, and how it drives them. When the model is loaded into Warudo, VMB Face Tracking reads the Profile embedded in the model and applies the face tracking data sent by VMB to the model using the same rules as VRChat. The result depends on the avatar's own setup, so there is no need to tune anything in Warudo.

### Check the detection result

Click **Analyze** on the component to confirm that it detected the avatar's face tracking setup. If nothing is detected, it shows `No face tracking detected.` or `Legacy VRCFT detected. Unsupported.`.

By default, export skips inactive meshes. If some of the avatar's meshes are hidden normally and only turned on at runtime, check **Include Inactive Meshes** under **Advanced**.

## 4. Bake the Profile

The baking method depends on the tool you use to export the avatar. Choose one of the two.

Pumkin's Warudo Exporter is recommended and is available from the author's [Patreon page](https://www.patreon.com/notPumkin/posts/warudo-exporter-131719177). The official Warudo SDK is based on Unity 2021, while VRChat avatar projects are usually Unity 2022. With the official SDK, you would have to migrate the avatar into a separate Unity 2021 project before exporting. Pumkin's Warudo Exporter can export the `.warudo` model directly from the Unity 2022 project where the VRChat avatar lives, which is much more convenient.

### Using Pumkin's Warudo Exporter

No extra steps are needed. When Pumkin exports, VMB bakes the Profile automatically, and the component shows *Pumkin bakes automatically.*

The only thing to confirm is that **Assign FX Controller to Avatar Animator** is checked in Pumkin's Warudo Exporter. Many avatars drive their face tracking through an FX controller, and without this option the expressions will not move.

![Check Assign FX Controller to Avatar Animator](pumkin-check-assign-fx.png)

Then click **Export Warudo Mod** as usual. After the export, `[VMB] Exported` appears in the Console, and the **Last Bake** field on the component shows `Embedded`, which means the Profile has been embedded.

Automatic baking only modifies the exported copy and does not change the original avatar in the scene. A JSON backup with the same name is also kept under `VmbProfiles/` in the project root.

### Using the official Warudo SDK

First, use the official SDK to prepare `Character.prefab` in the Mod directory, then save it and exit Prefab editing mode.

Next, expand **Advanced** on the VMB FT Exporter component, click **Bake Profile**, and select the directory that directly contains `Character.prefab`.

![Click Bake Profile under Advanced](unity-vmb-exporter-bake-profile.png)

The first bake triggers script compilation. Once `[VMB] Baked profile into` appears in the Console, use the official SDK to compile the `.warudo` model. Keep the `VmbProfile_<GUID>.cs` file and its matching `.meta` file generated in the Mod directory, because the Profile is stored in them.

If the official SDK project does not contain the VRChat SDK or an Avatar Descriptor, first click **Export Profile** in the avatar's original VRChat project to save a JSON file, then select this JSON when prompted during baking.

## 5. Add VMB Face Tracking in Warudo

In Warudo, load the character you just exported, click to add an asset, and choose **VMB Face Tracking** under the **VMB** category.

![Add VMB Face Tracking asset](warudo-add-vmb-face-asset.png)

In the asset settings, set **Target Character** to the character you just added, which is **Character 1**.

![Set Target Character](warudo-vmb-receiving-data.png)

Make sure **Enable Receiver** is **Yes**, and leave **Port** at the default `39590`.

Once this is set up, the **Mapping** row should show `Ready` and the number of targets. The `(embedded)` suffix at the end means the embedded Profile from the model is in use. Leave **Face Profile** empty. It is only used to select an external JSON when the model has no embedded Profile.

## 6. Add a VMB face output in VMB

Go back to VMB, click the **+** at the bottom left of the output area, and choose **VMB face** under the **Face** category.

![Add VMB face output](vmb-add-vmb-face-out.png)

The new output sends to `127.0.0.1:39590` on this machine by default, which matches the default port of VMB Face Tracking in Warudo. You can rename it to something recognizable, such as `Warudo face`, in **Settings**.

![Output settings](vmb-rename-warudo-face-out.png)

If Warudo runs on another computer, change the send target to that computer's LAN address. The receiving end has no authentication, so use it only on trusted networks. Each port should have only one sender, so do not send multiple outputs to the same Warudo port.

Finally, select the face tracking input, and in **Routing**, check the expression groups you want to send to `Warudo face`. There is no need to check **Head**, because VMB Face Tracking does not use head data.

![Route the face tracking input to Warudo face](vmb-setup-ifacialmocap-forward.png)

## 7. Verify the result

When **Receiving face data** appears at the top of the VMB Face Tracking asset in Warudo, the data has arrived. Try opening your mouth, winking one eye, and looking left and right to confirm the model follows. If left and right are reversed, toggle **Mirror Tracking**. If the eyes do not move, try different settings for **Eye Bone Tracking** (**Profile**, **On**, or **Off**).

After confirming everything works, remember to save your Warudo scene.

![Result in Warudo](warudo-salt-fermate-smile.png)

## Troubleshooting

| Symptom | What to do |
|---|---|
| Analyze shows `Legacy VRCFT detected. Unsupported.` | The avatar uses legacy VRCFT parameters, which are not supported. Check whether the avatar author provides a native face tracking version. |
| Warudo receives no data | Check that **Enable Receiver** is on, that the output type in VMB is VMB face, that routing is checked, and that the ports match. Also check whether another program is using the same port. Turn on **Monitor UE Values** to see the raw values received. |
| Data is received but expressions do not move | Check whether **Mapping** shows `Ready`. If you use Pumkin, make sure **Assign FX Controller to Avatar Animator** is checked. Also check whether another Blueprint is driving the same blendshape. |
| Blinks work but eyeballs do not rotate | Change **Eye Bone Tracking** from **Profile** to **On**, and confirm the avatar has Humanoid eyes. If the gaze range is too large or the eyes rotate twice, switch back to **Profile** or choose **Off**. |
| Expressions are not exactly the same as in VRChat | Warudo does not run VRChat's interactive calibration, and some weights may be calculated differently. This is a known limitation. |
