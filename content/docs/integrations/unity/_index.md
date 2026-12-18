---
title: Unity
description: "Install VMB in your VRChat project and choose a tool for exporting characters or face tracking profiles."
weight: 10
---

Install `io.dregg.vmb.face` in the Unity project where you build your avatar. If you already have a `.warudo` file with an embedded Face Profile, go straight to [Warudo Face Tracking]({{< relref "/docs/integrations/warudo/face-tracking" >}}).


> [!NOTE]
> **Upgrading from 0.1.0 to 0.2.0**
>
> Keep VMB at 0.0.2. Existing v1 characters work without re-exporting. Newly exported v2 profiles require **VMB Face Tracking 0.2.0** in Warudo.
>
> In Unity, add and enable **VMB FT Exporter** under **Warudo Exporter → FT Profile** to embed tracking. For a standalone character, leave it at None or disable the component. Warudo can load that character without the face tracking plugin.

| Goal | Tool |
|---|---|
| Build a `.warudo` character with optional face tracking directly from a VRChat project | [Warudo Exporter]({{< relref "/docs/integrations/unity/warudo-exporter" >}}) (new in 0.2.0) |
| Inspect mappings, export JSON, use Pumkin or bake a profile manually | [FT Exporter]({{< relref "/docs/integrations/unity/ft-exporter" >}}) |

For Native or VRCFT tracking, add and enable the component under FT Profile. It is optional for character export. We tested Unity 2022.3.22f1, VRChat Avatars SDK 3.10.7 and NDMF 1.15.3. Warudo Exporter also requires Windows, Unity 2021.3.45f2 and Warudo SDK 0.14.5.1.

## Installation

Download the Unity installer (`.unitypackage`) or UPM ZIP for your version from [Releases](https://github.com/SteelDrEgg/VrMocapBox/releases).

Use only one of the two installation methods.

### Using the .unitypackage installer (recommended)

1. Double-click the downloaded `.unitypackage`, or import it with **Assets → Import Package → Custom Package...**, then click **Import**.
2. Wait for Unity to finish compiling. When the installation prompt appears, choose **Install**. If no prompt appears, open **Tools → VMB → Install FT Exporter**.
3. The installer extracts the ZIP of the same version into `Packages/io.dregg.vmb.face`.

See the [export walkthrough]({{< relref "/tutorials/unity-warudo-exporter" >}}) for screenshots of the menu and install prompt.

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

From 0.2.0, upgrades and uninstalls no longer create permanent backups. Existing files in `VmbFaceBackups/` remain untouched.
