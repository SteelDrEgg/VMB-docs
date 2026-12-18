---
title: Warudo Exporter
description: "Export Warudo avatars from Unity 2022 with optional face tracking."
weight: 10
---

Warudo Exporter ships with the [Unity plugin]({{< relref "/docs/integrations/unity" >}}) 0.2.0. It runs Unity 2021 in the background without Pumkin.

For a walkthrough with screenshots, see [Export from Unity to Warudo]({{< relref "/tutorials/unity-warudo-exporter" >}}).

## First-time setup

1. On Windows, open your Unity 2022 project with VRChat Avatars SDK 3.10.7 or later. Use a Humanoid avatar. If the avatar generates its mappings at build time, install NDMF and the dependencies specified by its creator.
2. Install Unity **2021.3.45f2** alongside Unity 2022. Get the original **Warudo SDK 0.14.5.1 Modding Project** ZIP from the [Warudo documentation](https://docs.warudo.app/docs/modding/sdk-installation). Only this SDK version is supported.
3. In Unity 2022, open **Tools → VMB → Warudo Exporter**. Check the Unity 2021 path under **Settings**. Use **Select Unity.exe** to correct it if needed.
4. Click **Initialize from SDK ZIP** and select the SDK archive. If you already extracted it in full, close the project and use **Initialize from SDK project** to select its root folder with `Library/PackageCache` intact.

Settings collapse after setup. The exporter reuses a dedicated project under `%LOCALAPPDATA%\VMB\Warudo`. Keep this project closed. Each export replaces its `Assets/VmbInput` folder, so keep personal files elsewhere.

## Export and load the character

1. Save your assets. Drag the avatar root with the VRC Avatar Descriptor from the scene into **Avatar**. The exporter runs available NDMF build steps on a copy. For a standalone character, leave **FT Profile** at None or disable the component. For face tracking, click **Add** or **Edit**, enable **VMB FT Exporter**, check Mode and click Analyze.
2. Enter **Mod name**, **Author** and **Version** (three numbers, default `1.0.0`). Optionally drag a PNG or JPEG from the Project window into **Icon**. Switching avatars resets the version and icon.
3. Choose a folder with **Output → Browse…**. The default is `Warudo Mods` under Documents. Click **Export Warudo Mod**. If you confirm an overwrite, the existing file is replaced only after a successful build.
4. Keep Unity 2022 open and avoid editing scripts. The first build may need internet access to download dependencies. Click **Show last successful export** to locate the result.
5. Copy the `.warudo` file into the `Characters` folder in Warudo’s data directory. Select the model in the character asset. For avatars with tracking, follow [Face Tracking]({{< relref "/docs/integrations/warudo/face-tracking" >}}) to connect tracking and check the embedded profile. The exporter preserves Animator defaults. Some avatars require extra parameters to enable tracking.

## Troubleshooting

| Symptom | Action |
|---|---|
| Export is disabled | Read the message above the button and click **Check setup** in **Settings**. Initialize older SDK projects again with the required version. |
| Build failed | Check the Unity 2022 Console for NDMF and source asset errors. Use **View Unity 2021 log** for background import, baking and packaging issues. Save the log before the next background build starts. |
| Need to cancel | Click **Cancel export**. Wait for the current step to finish and the worker to exit before retrying. Closing the window leaves the task running. |
| Copy failed | Recover the verified file from the path shown in the window. Check permissions and whether the destination file is in use. |
| No file generated | **Advanced → Stage Warudo Task** only stages assets. Click **Export Warudo Mod** to build the file. |
