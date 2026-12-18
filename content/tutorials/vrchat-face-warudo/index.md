---
title: "Use VRChat Face Tracking in Warudo"
linkTitle: "VRChat Face Tracking in Warudo"
description: "Send face tracking data from VMB to Warudo so your character follows your blinks, mouth movements, and gaze."
weight: 20
categories: [Tutorial]
---

In this example, iFacialMocap on an iPhone captures your expressions and VrMocapBox (VMB) on your PC sends them to Warudo.

## Before you start

- Have a `.warudo` character file with a face tracking profile built in. If you only have a Unity project, [export your avatar]({{< relref "/tutorials/unity-warudo-exporter" >}}) and include face tracking in step 4.
- [Install and open VMB]({{< relref "/docs/vmb/install" >}}) on the computer running Warudo.
- Subscribe to **VMB Face Tracking** on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3857134932). Restart Warudo when the download finishes. If you installed the plugin manually, [update that installation to 0.2.0]({{< relref "/docs/integrations/warudo/face-tracking#installing-upgrading-and-uninstalling" >}}) and skip the subscription.

## 1. Select the character in Warudo

[Load your character]({{< relref "/tutorials/unity-warudo-exporter#load-character" >}}) in Warudo. Click **+** below the asset list and select **VMB Face Tracking** under **VMB**.

![Select VMB Face Tracking in the Add Asset window](warudo-add-vmb-face-asset.png)

In the new asset, set **Enable Receiver** to **Yes** and leave **Port** at `39590`. Set **Target Character** to your character, shown here as **Character 1**.

Look for `Ready` and `(embedded)` under **Profile Status**. This means the plugin found the character’s built-in tracking settings. Leave **Face Profile** empty.

![Profile Status is ready and the receiver is waiting for data](/img/warudo-vmb-ft-properties.png)

The message `Receiver started, waiting for data` means Warudo is ready to receive expressions from VMB.

## 2. Send expressions through VMB

### Receive face tracking from your phone

If VMB already receives your face tracking data, [add the output](#output).

1. Connect your iPhone and PC to the same local network and open iFacialMocap on the phone.
2. In VMB, click **+** in the **Sources** panel at the bottom left and choose **Face → iFacialMocap**.
3. Under **Phone IP address**, enter the address shown at the top of the phone app. Click **Apply**.
4. Click **Start** at the top right. If the button says **Stop**, VMB is already running.

Wait for the rate on the input card to rise above `0 pps` before routing expressions.

### Send expressions to Warudo {#output}

Click **+** in the **Outputs** panel at the bottom right and choose **Face → VMB face**.

![Click the plus button in Outputs and choose VMB face](vmb-add-vmb-face-out.png)

Under **Settings**, check that **Transmitter** points to `127.0.0.1:39590`. This reaches Warudo on the same PC. The output is named `Warudo face` in the screenshots. You can keep the default name.

![The transmitter points to 127.0.0.1:39590 on this computer](vmb-rename-warudo-face-out.png)

Select your **face tracking input** at the bottom left and open **Routing**. In the column for your new output, check the expression groups you want to send. The example selects **Eyes** through **Tongue** and leaves **Head** unchecked.

![The iFacialMocap input routes the expression groups to the Warudo face column](vmb-setup-ifacialmocap-forward.png)

## 3. Verify the result

In Warudo, open **VMB Face Tracking**. The message at the top changes to `Receiving face data` when the data arrives.

Open your mouth, wink, and look left and right. Once your character follows those movements, save the Warudo scene.

![The character smiles in response to face tracking in Warudo](warudo-salt-fermate-smile.png)

To make expressions stronger or adjust the range of eye movement, see [Input Mapping]({{< relref "/docs/integrations/warudo/face-tracking#input-mapping" >}}).

## Troubleshooting

| What you see | What to do |
|---|---|
| The input stays at `0 pps` | Check the phone’s IP address, network, and [firewall settings]({{< relref "/docs/inputs/ifacialmocap#status-and-diagnostics" >}}). |
| Warudo keeps waiting for data | Check the output column under **Routing** and make sure the transmitter port matches Warudo’s port. |
| **Profile Status** says `Select a profile` | The file has no built-in tracking profile. [Export it with face tracking]({{< relref "/tutorials/unity-warudo-exporter#face-tracking" >}}) or [select an existing external profile]({{< relref "/docs/integrations/warudo/face-tracking#embedded-and-external-profiles" >}}). |
| Data arrives but expressions don’t move | Check that **Profile Status** says `Ready`, then look up your avatar in the [compatibility table]({{< relref "/docs/integrations/warudo/compatibility" >}}). Hash native tracking needs a [blueprint to enable eye and lip tracking](#animator-parameters). |
| Left and right are reversed | Toggle **Mirror Tracking**. |
| Blinks work but the eyes don’t turn | Set **Eye Bone Tracking** to **On**. If the eyes turn too far, switch back to **Profile** or choose **Off**. |

If Warudo runs on another PC, [set the transmitter address to that computer]({{< relref "/docs/integrations/warudo/face-tracking#connecting-to-vmb" >}}). Only use a trusted local network.

## Enable Hash native tracking with a blueprint {#animator-parameters}

Hash native tracking has separate switches for the eyes and mouth. A blueprint can turn both on when it runs. For other avatars, use the parameters in the [compatibility table]({{< relref "/docs/integrations/warudo/compatibility" >}}) or the creator’s instructions.

1. Once the character loads, open Blueprints in Warudo and create a blueprint called `Enable FT`.
2. Add **On Enable Blueprint**, then add two **Set Animator Controller Float** nodes from **Animation**.
3. On both Float nodes, set **Asset** to the same character as **Target Character** and **Value** to `1`. Set **Parameter** to `EyeTrackingActive` on the first and `LipTrackingActive` on the second.
4. Drag from **Exit** on **On Enable Blueprint** to **Enter** on the first Float node. Connect its **Exit** to **Enter** on the second node.

![The blueprint sets EyeTrackingActive and LipTrackingActive to 1 when enabled](warudo-animator-parameters.png)

Enable the blueprint and try blinking and opening your mouth. If the blueprint was already enabled while you connected the nodes, turn it off and back on to apply both settings.
