---
title: "Export a Warudo character from Unity with VMB"
linkTitle: "Export from Unity to Warudo"
description: "Export a Warudo character with optional Native or VRCFT face tracking."
weight: 10
categories: [Tutorial]
---

Export `Salt_FT_Hash.warudo` from Unity 2022 without Pumkin. For face tracking, add the component in step 4.

## Before you start

Open a Unity 2022 project on Windows with a Humanoid avatar and VRChat Avatars SDK 3.10.7 or later. For face tracking, install the Native or VRCFT setup and dependencies such as NDMF according to the instructions from the creator.

| What you need | How you’ll use it |
|---|---|
| [VMB Unity plugin](https://github.com/SteelDrEgg/VrMocapBox/releases) installer (`.unitypackage`) | Import it into the avatar’s Unity 2022 project. |
| Unity **2021.3.45f2** | Install it separately through Unity Hub. VMB runs it in the background. Keep your VRChat project in Unity 2022. |
| [Warudo SDK 0.14.5.1 Modding Project](https://docs.warudo.app/docs/modding/sdk-installation) | Keep the original ZIP for the exporter’s setup step. |

## 1. Import the installer

In Unity 2022, choose **Assets → Import Package → Custom Package...** and open the downloaded `.unitypackage`.

![Custom Package in the Assets menu](import-menu.png)

Check that the package name starts with `io.dregg.vmb.face`. Leave everything selected and click **Import**. It’s normal to see only the installer script here.

![Import the VMB installer script](import-package.png)

## 2. Install the plugin and open the exporter

Wait for Unity to finish compiling, then choose **Tools → VMB → Install FT Exporter**. If the install prompt opens automatically, click **Install**.

![Install FT Exporter in the Tools menu](install.png)

The **FT Exporter** installer also installs **Warudo Exporter**. If you already have an older version, choose **Upgrade**.

![Confirm installation of FT Exporter](confirm.png)

Once Unity finishes importing packages and compiling scripts, open **Tools → VMB** again and choose **Warudo Exporter**.

![Warudo Exporter appears in the menu after installation](exporter.png)

## 3. Initialize the Warudo SDK once

Expand **Settings**. Check that the path points to `Editor\Unity.exe` in your Unity **2021.3.45f2** installation. If it’s empty or points to a different version, click **Select Unity.exe**.

Click **Initialize from SDK ZIP** and select `Warudo SDK 0.14.5.1 Modding Project.zip`.

![Select Unity 2021 and initialize from the Warudo SDK ZIP](init.png)

When **Settings** collapses and the window shows `Build project ready.`, you can select your avatar. VMB reuses this build project for future exports. Leave it closed.

> [!TIP]
> If you see `Missing SDK file`, check the SDK version and filename. If you already extracted the entire project, you can use **Initialize from SDK project** and select its root folder as long as `Library/PackageCache` is intact.

## 4. Select the avatar and fill in the details

Save your scene. Drag the avatar’s root object with the **VRC Avatar Descriptor** from the **Hierarchy** into **Avatar**. This example uses `Salt_FT_Hash`.

![Drag the scene avatar from the Hierarchy into Avatar](select.png)

If you see `Select a scene avatar with a VRChat descriptor.`, check your selection. If you only have a prefab in the Project window, drag it into the scene first, then select the root with the descriptor in the Hierarchy.

- **Mod name** determines the filename. Here we keep `Salt_FT_Hash` without an extension.
- Enter the creator’s name under **Author**. You can leave **Version** at `1.0.0`.
- Leave **Icon** empty or drag in a PNG or JPEG from the Project window.

![FT Profile shows Auto and Edit for Salt_FT_Hash, with a warning about the missing author](vmb-warudo-exporter.png)

### Include face tracking?

In the screenshot, **FT Profile** shows **Auto** because the component is already enabled. Click **Edit** to inspect it. The `Enter an author.` warning means you need to fill in **Author** before exporting.

- **Character only**. Leave it at `None` and continue to step 5. If a component is present, click **Edit** and clear its checkbox in the Inspector. The character loads without the Warudo face tracking plugin.
- **With face tracking**. Click **Add**, or **Edit** for an existing component. Make sure **VMB FT Exporter** is enabled in the Inspector, even if the avatar already has a tracking setup.

![Auto detects Native with 28 Animator floats and 26 shapes on this avatar](vmb-ft-exporter-0.2.0.png)

Leave **Mode** on **Auto** and click **Analyze**. This example shows Native. Counts vary by avatar. For a VRCFT setup such as Triturbo, check that the result says VRCFT. Auto prefers enabled Native tracking. If both setups exist, select the one you want under **Mode**.

If no targets are valid, expand **Warnings** and check the dependencies and mode. Fix the setup and analyze again, or disable the component to export just the character. Direct export embeds the profile automatically. Skip **Export Profile** and **Bake Profile**.

## 5. Export and locate the file

Click **Browse…** next to **Output** to choose a folder, then click **Export Warudo Mod**. If the button is disabled, check the message above it for missing details.

During `Unity 2021 startup / import`, Unity 2021 starts in the background and imports the assets. The first build may need to download dependencies. Keep Unity 2022 open and wait for the status to change.

![Background import status and the Cancel export button](building.png)

When the window shows `Exported` followed by a path, click **Show last successful export** to locate the file. If the build fails, click **View Unity 2021 log** or see [troubleshooting]({{< relref "/docs/integrations/unity/warudo-exporter#troubleshooting" >}}).

![Log and file location buttons at the bottom of the exporter](result-actions.png)

In this example, the file is in Downloads. Copy only the selected **`Salt_FT_Hash.warudo`** file to the `Characters` folder in your Warudo data directory.

![Salt_FT_Hash.warudo selected alongside the installer and SDK archive](file.png)

## Next steps

Select the model in a Warudo character asset.

For a standalone character, you are done. For face tracking, install **VMB Face Tracking 0.2.0** in Warudo. Continue with [Step 5 of Use VRChat Face Tracking in Warudo]({{< relref "/tutorials/vrchat-face-warudo#5-add-vmb-face-tracking-in-warudo" >}}). You can skip all the Unity steps there. If the creator requires extra Animator parameters, follow the [blueprint example]({{< relref "/tutorials/vrchat-face-warudo#animator-parameters" >}}).
