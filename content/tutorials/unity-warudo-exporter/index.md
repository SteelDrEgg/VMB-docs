---
title: "Export a Warudo character from Unity with VMB"
linkTitle: "Export from Unity to Warudo"
description: "Export a VRChat avatar as a .warudo file and load it in Warudo, with or without face tracking."
weight: 10
categories: [Tutorial]
---

## Before you start

On Windows, open your avatar’s VRChat project in **Unity 2022**. You’ll need an avatar with a **Humanoid** rig and **VRChat Avatars SDK 3.10.7** or later installed in the project.

| What you need | What it does |
|---|---|
| [Download the VMB Unity plugin](https://github.com/SteelDrEgg/VrMocapBox/releases) (`.unitypackage`) | Adds **Warudo Exporter** to Unity 2022 so you can export your avatar. |
| [Install Unity 2021.3.45f2](https://unity.com/releases/editor/whats-new/2021.3.45f2) | Runs the Warudo SDK in the background while you work in Unity 2022. |
| [Download Warudo SDK 0.14.5.1 (ZIP)](https://files.warudo.app/modsdk/Warudo%20SDK%200.14.5.1%20Modding%20Project.zip) | Provides the official project template for building `.warudo` files. |

## 1. Import the VMB installer {#import}

In **Unity 2022**, choose **Assets → Import Package → Custom Package...** and open `io.dregg.vmb.face-0.2.0.unitypackage`.

![Custom Package in the Assets menu](import-menu.png)

Leave the default selection in place and click **Import**.

![Import FaceInstaller.cs in the Import Unity Package window](import-package.png)

## 2. Install and open Warudo Exporter

After Unity finishes compiling, click **Install** in the **Install FT Exporter 0.2.0?** dialog. This package includes **Warudo Exporter**.

![Click Install to install the plugin](confirm.png)

<details>
<summary>Didn’t get the install prompt?</summary>

Choose **Tools → VMB → Install FT Exporter**. If you have an older version, click **Upgrade**.

![Open the installer from the Tools menu](install.png)

</details>

When installation finishes, choose **Tools → VMB → Warudo Exporter**.

![Warudo Exporter appears in the menu after installation](exporter.png)

## 3. Set up the build project once

VMB uses the Warudo SDK to create a separate project for building your characters. To set it up, open **Settings** in **Warudo Exporter**.

1. Check that the path points to `Editor\Unity.exe` in your Unity **2021.3.45f2** installation. If it’s empty or the version is wrong, click **Select Unity.exe** to locate it.
2. Click **Initialize from SDK ZIP** and choose `Warudo SDK 0.14.5.1 Modding Project.zip`.

![Unity path and Initialize from SDK ZIP in Settings](init.png)

When you see `Build project ready.`, you can select your avatar. You can skip this step on future exports.

## 4. Select the avatar and enter the author’s name

Drag the avatar’s root object from the **Hierarchy** into **Avatar**. To identify the root, select it and look for **VRC Avatar Descriptor** in the **Inspector**.

![Drag the avatar from the Hierarchy to Avatar](select.png)

Fill in **Author**. **Mod name** sets the filename and defaults to the avatar’s name. You can leave **Version** and **Icon** at their defaults.

![Salt_FT_Hash selected, with the Author field still empty](vmb-warudo-exporter.png)

**To export just the model**, check **FT Profile** (face tracking profile). If it says `None` or `Disabled`, [continue to step 5](#export). For any other value, click **Edit** and uncheck **VMB FT Exporter** in the Inspector.

### Include face tracking (optional) {#face-tracking}

A face tracking profile tells Warudo how to control the character’s expressions and gaze. First, follow the avatar creator’s instructions to install the tracking setup and its dependencies.

1. Click **Add** next to **FT Profile**, or **Edit** if the component is already present.
2. In the **Inspector**, check **VMB FT Exporter**, leave **Mode** on **Auto**, and click **Analyze**.
3. Check the result below the button. It should say **Native** for VRChat’s built-in face tracking or **VRCFT** for a VRCFT setup.

![Analyze shows Native for this avatar](vmb-ft-exporter-0.2.0.png)

Return to **Warudo Exporter**. It will include the profile in the character file when you export.

## 5. Export the character file {#export}

Save the scene. Click **Browse…** next to **Output** to choose a folder, then click **Export Warudo Mod**.

When you see `Unity 2021 startup / import`, Unity 2021 is starting the build in the background. Keep Unity 2022 open until the export finishes.

![Unity 2021 starting and importing the avatar in the background](building.png)

When `Exported` appears with the file path, click **Show last successful export** to open the folder.

![Show last successful export at the bottom right](result-actions.png)

In this example, the character file is **`Salt_FT_Hash.warudo`**.

![Salt_FT_Hash.warudo selected in the output folder](file.png)

## Load the character in Warudo {#load-character}

1. In Warudo, choose **Menu → Open Data Folder**. Copy the exported `.warudo` file into the `Characters` folder.
2. Select the [character asset](https://docs.warudo.app/docs/assets/character) on the left and choose your model under **Source**.

Once the character appears in the scene, the import is complete. If you included a face tracking profile, [connect face tracking in Warudo]({{< relref "/tutorials/vrchat-face-warudo" >}}) to make the character follow your expressions.

## Troubleshooting

| What you see | What to do |
|---|---|
| `Missing SDK file` during setup | Select the Warudo SDK 0.14.5.1 ZIP from the downloads above. If you’ve extracted it, follow the [setup instructions]({{< relref "/docs/integrations/unity/warudo-exporter#first-time-setup" >}}) to select the complete project. |
| The avatar is missing from the scene | Drag the prefab from **Project** to the **Hierarchy**, then select the root with **VRC Avatar Descriptor**. |
| **Analyze** doesn’t find the expected setup | **Auto** prefers native tracking when both are present. To use VRCFT, set **Mode** to **VRCFT** and click **Analyze** again. If there’s still no result, expand **Warnings** and [check the dependencies]({{< relref "/docs/integrations/unity/ft-exporter" >}}). |
| **Export Warudo Mod** is disabled | Check the message above the button. For example, `Enter an author.` means **Author** is empty. |
| The build fails | Click **View Unity 2021 log** or follow the [export troubleshooting guide]({{< relref "/docs/integrations/unity/warudo-exporter#troubleshooting" >}}). |

## Other export methods {#other-exporters}

### Using Pumkin’s Warudo Exporter {#pumkin}

[Pumkin](https://www.patreon.com/notPumkin/posts/warudo-exporter-131719177) can automatically embed native face tracking profiles only. For VRCFT avatars, [use VMB to export](#import).

1. Install the VMB Unity plugin as shown in steps 1 and 2. Select the avatar’s root in the **Hierarchy**, click **Add Component**, search for `vmb`, and add **VMB FT Exporter**.
2. Click **Analyze** and check that the result says **Native**.

![Add VMB FT Exporter from Add Component](unity-component-vmb.png)

In Pumkin, check **Assign FX Controller to Avatar Animator** so the avatar’s animation controller can drive expressions. Click **Export Warudo Mod**.

![Check Assign FX Controller to Avatar Animator](pumkin-check-assign-fx.png)

After export, check **Last Bake** on the component. If it says `Embedded`, the file includes your profile and you can [load the character in Warudo](#load-character).

### Embed a profile manually with the Warudo SDK (experimental) {#manual-bake}

1. Install the plugin in the VRChat project as shown in steps 1 and 2. Add **VMB FT Exporter** to the avatar’s root and click **Export Profile** to save the face tracking settings as JSON.
2. In the Warudo SDK project, [install the VMB Unity plugin]({{< relref "/docs/integrations/unity" >}}). Use the SDK to prepare `Character.prefab` in the mod folder. Save and exit Prefab Mode.
3. Add **VMB FT Exporter** to the avatar in the scene and click **Bake Profile**. If the VRChat SDK is installed, the button is under **Advanced**.
4. Select the folder directly containing `Character.prefab`. If a file picker opens, select the JSON from step 1. If the component reads native tracking settings directly, review the result and click **Bake**.

![Bake Profile under Advanced](unity-vmb-exporter-bake-profile.png)

When the Console shows `[VMB] Baked profile into`, build the mod with the official SDK and [load the character in Warudo](#load-character). Include the generated `VmbProfile_<GUID>.cs` and its `.meta` file in the build.
